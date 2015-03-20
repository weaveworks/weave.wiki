This page contains ideas and observations that were originally part of the [design](https://github.com/zettio/weave/wiki/IP-allocation-design), but were moved here to make it easier to read.

## CAP

We have to choose amongst:
 - Consistency - no two containers are given the same IP
 - Availability - we can always ask for an IP
 - Partition-tolerant - we can carry on allocating and releasing when some nodes cannot communicate

We take Consistency and Partition-tolerance as paramount, so we weaken Availability to the extent that we will refuse to allocate an IP when we cannot reach the peer that reserved it, even though that peer may not have allocated it.

## reservations

There are other suitable representations for reservations.

For a possibly more compact representation, which also happens to
neatly align with sub-nets and CIDR notation, think of the IP space as
a binary tree, with reservations being represented as leaves labelled
by the node holding the reservation for all IPs below it. Unlabelled
leaves then represent lost IP addresses.  Non-leaf nodes get the label
of the left-most labelled leaf of their children. The heir of a lost
reservation is the node identified by the label on the sibling of the
unlabelled leaf corresponding to the lost reservation.

## heirs

This is the mathematical basis of the Heir concept:

We require that every IP address has a unique heir. Formally,

    Forall x,y,z in U. heir(x,z) & heir(y,z) -> x=y

where `U` is the universal set of all IP addresses we are dealing
with, aka 'IP space', and `heir(x,y)` reads as "`x` is the heir of
`y`".

Furthermore, we require that the heir relationship bridges any
possible division of the IP space:

    X+Y=U & X#Y=0 & X=/=0 & Y=/=0 -> Exists x in X, y in Y. heir(x,y)

where `+` is set union and `#` is set intersection.

(This does require the IP space to contain at least two addresses. It
also ensures that an IP cannot be its own heir).

We can extend the heir relationship from individual IP addresses to
reservations, by defining it as the predecessor relationship on ring
segments.

## CRDT and gossipping

*TODO* figure out exactly what should be gossipped when; we need to
ensure that all entries get propagated everywhere eventually, with a
propagation delay of no worse than log(number-of-nodes) and a per-node
message rates and volumes being no worse than log(number-of-nodes).


## initialisation

*TODO* deal with nodes being given different ranges and multiple ranges;
the effect should be that all ranges specified anywhere are used for
reservations everywhere.

How long to wait before electing a leader:

This time can be quite short; it needs to be just long enough for
any alive nodes to gossip their state. Unless we want to cater for
situations where a partition has occurred and all nodes on our side
were subsequently stopped, or we are trying to add a new node to a
network of existing nodes which is presently unreachable. We could
conceivably have two start-up modes for nodes; one which permits the
above range grabbing, and another where we simply wait for a non-empty
map. This mode selection could happen based on whether any IP ranges
were specified on start-up. However, one issue here is that weave
backs off connection re-establishment quite aggressively, so a node
that starts up and cannot establish any outbound connections due to
firewalls, may have to wait a very long time for inbound connections
to occur. *TODO* work this out.

[2] Ordinarily nodes will always hold some reservations, i.e. once a
node has managed to get hold of some reservations it is never going to
transfer them all entirely. Therefore the situation of all node
entries being empty only arises on formation of a new network.

Failures:
- repeated appearance and sudden death (after sending map) of nodes
  with lower ids - perhaps make the MSB of the id a time-stamp? Then
  the max delay is bounded by the clock difference.

## reservation

The criteria for selecting a node to ask for reservations can include:
- proximity
- number of available IPs
- mergeability of donations with our existing reservations, so that we
  can reduce fragmentation

*TODO* figure out what selection criteria we should use. This also has
an impact on what additional data about nodes we need to include in
the CRDT, and the update frequency of that.

*TODO* improve handling case where we run out of "next best nodes". Probably we
should just sleep and try again, essentially waiting for either better
luck next time (i.e. less message loss/delay), some node recovery /
partition-healing, or a map update.

*TODO* might it be worth considering proactive donation, perhaps based
on gossiped "time until I run out of IPs based on current allocation
rate"?

## claiming a specific IP

*TODO* what if it the IP is already *allocated*? In the protocol, the
node we are asking could tell us that. The question is what we do
about it. We could use the same process as for dealing with
"reservations reclaimed too early" below. Which begs the questions
whether instead of all the protocol above, the node should simply
assert that it holds reservations for the IPs it wants to claim, and
then we let the "reservations reclaimed too early" logic sort out any
clashes. This has one other advantage: claiming an IP would no longer
require synchronous interactions with other nodes, delays due to
waiting for map updates, etc.

## reclaiming leaked IPs

*TODO* Can we end up in a situation where a reservation moves rapidly
between nodes, with none of corresponding map updates ever making it
to the node which is the potential heir of that reservation?  It would
result in the reservation being reclaimed in error. Surely unlikely,
but can we quantify this somehow?

## node failure

*TODO* We may want some way of garbage collecting tombstones.

### Can we do better?...
It would be nice if we were able to identify a single node to perform
this failure marking, so we don't needlessly perform the same cleanup
operation on multiple nodes. Various options for identifying a single
node:

1. node with the lowest id overall - this is rather unbalanced
2. node with the "next lowest" id compared to dead node - this can
   still be rather unbalanced, especially if ids have the time-stamp as
   the MSB.

Here's another idea... when marking a node as dead, we move its
reservations into another part of the CRDT, which collects
reservations from all dead nodes. Alive nodes can then remove
reservations from that data structure for which they are the heir. It
*should* be possible to construct a convergent data structure for
this.

# (Tom's) Problems / enhancements with design A:

- automatically removing failed nodes will lead to issue the same IP addresses twice on either side of a split brain
  - make removal of failed hosts a manual, user-initiated operation

- not persisting anything will lead to issuing the same IPs on either side of a split brain, if one side reboots
  - persist the CRDT to disk

- the entropy of the crdt only increases with time (merging is not always possible) and therefore there exists workloads which could cause it to degrade into gossiping reservations for size 1.
  - adding a minimum reservations size does not help; minimum reservation size of n means worst case utilisation could be 1/n and maximum number of hosts would be N/n

- when we have high concurrency, the gossiped state might be old, and therefore we might say we cannot allocate space when there is some free somewhere (says its moving around the cluster).  Use 50 clients and 50 allocators in big test tickle.
  - when an allocator asks another allocator for space, if the result it negative, it could include the version of the gossiped state.  The original allocator could use this information to detect that it has a stale CRDT and repeat until this is not the case.

## Alternative design B:

### The ring
- The ring is an append-only CRDT made up of a sorted mapping for token -> host
- Host identified must be unique and survive across restarts.
- A token is an ip address.
- A host owns space on ring define by ranges from its token(s) to next token(s); at the end of the space this operation wraps.
- A token can only be inserted by the host owning the range it is inserted into
- Once a mapping from token -> host is gossiped, it cannot be changed
  - this makes the map always mergable; disjoint tokens can always be added
- The map is always gossiped it its entirely
- Removal of entries from this map are via tombstones
  - This implies map is from token -> {host, tombstone timestamp}
  - Tombstones can be removed after a very long timeout (order weeks).  Partitions must not last longer than said timeout.
  - Tombstones are only inserted by an administrative action
  - For the purpose of ranges, tombstones are ignored - ie ranges extend past tombstones.  This prevents ranges from leaking.
  - If a node know it is leaving and never coming back (as the same node), it can insert its own tombstones.

### Extension for exchanging tokens

- We want to enable hosts to give their tokens to other hosts, to reduce fragmentation 
  - NB this doesn't solve the fragmentation issue
- We extend the CRDT to be a map from token -> {host, tombstone timestamp, version}
- Entries in the map can only be  updated by the owning host, and when this is done the version is incremented
  - we always pick the record with the highest version
  - this maintains the always mergable property
  - this also works correctly in the presence of tombstones (the host replacing a tombstone must increment the version, just as if it was changing the host)

### The allocator

- The allocator can allocate freely to containers on your machine from ranges you own
  - This data does not need to be persisted (assumed to have the same failure domain)
- If the allocator runs out of space (all owned ranges are full), it can ask other hosts for space
  - exact behaviour TBD, there are a bunch of options and avenues to explore:
  - heuristics can be to ask for space from hosts with the largest range; or from hosts with empty ranges
  - to not maintain state of who we have asked; we could ask a random host
  - we could extend the gossip to include how full a range is, and use this to weight the random selection
  - we will continue to ask for space until we receive some via gossip (there is no explicit message, although we can proactively gossip to a host, when giving space to said host)
  - this could also timeout, and we could define a period for repeating the request for space.
- When hosts are asked for space, there are 4 scenarios:
  1. We have an empty range; we can change the host associated with the token at the beginning of the range, increment the version and gossip that
  2. We have a range which can be subdivided by a single token to form a free range.  We insert said token, mapping to the host requesting space and gossip that.
  3. We have a 'hole' in the middle of a range; an empty range can be created by inserting two tokens, one at the beginning of the hole mapping to the host requesting the space, and one at the end of the hole mapping to us.
  4. We have no space.

- NB in this scheme there are only 2 messages hosts can exchange: 
  1. This is the state of the ring (the gossip)
  2. Can I haz space plz?

- If we need claiming, we can extend message (ii) to optionally include an IP address.
  - This extension requires a message in response to message (ii) when it cannot be satisfied.
- Alternatively, we can keep claim in the API, and forgo it in the protocol.
  - The implementation would therefore be - claim can only succeed if we already own a range containing the IP.  Otherwise the claim will fail.
  - This is the minimum requirement for restart the router with running containers.

## Alternative design C:

### The ring
- The ring is an append-only CRDT made up of a sorted mapping for token -> (host, state, version)
- each entry needs a version; entries are only updated by the owning version, version is incremented with every update (to state, for instance)
  - this maked the CRDT always mergable
- a token is a uint32 (not an ip address, could be 64 if needed)
- state is one of {joining, active, leaving}
  - we could also gossip number of free IPs to help with lending
- this crdt is gossiped in the usual way
- host owns space on ring define by ranges from its tokens to next {active, leaving} token
- pick N random tokens on startup; negotiate with current owners of ranges to subdivide them.  If subdividing range with IPs past the division, they become lent IPs (see later)
- the ring/crdt does not change in normal operation, only on host addition or removal.  This fixes any fragmentation problem.
- There is a single ring shared by all allocators.
- removal of entries from this crdt are via tombstones (which can eventually time out, order weeks.)

### The allocator
- allocator maps IP ranges onto ring (entries on the ring are not IPs)
- you can allocate freely to containers on your machine from ranges you own; this data does not need to be persisted (assumed to have the same failure domain)

### Lending and borrowing
- if you run out of ips in locally owned ranges, you ask another host to lend you a single ip each time
- list of IPs lent to other hosts need to be persisted locally; list of IPs borrowed from hosts needs to also be persisted
- on explict host removal (a tombstone in the crdt), you can remove IPs lent to said host
- locally, if you detect a containers has gone away and it has a borrowed IP, you must inform the other host it can be freed.  This action must be persisted locally until it is successful.
- This add explict support for claims

### Open questions
- What to do if you have IPs borrowed from dead host that has been tombstoned?
  - we could only allow host removal if all (other) hosts are reachable
    - this wouldn't work when there are >1 failed hosts
    - would need to be able to remove multiple hosts are once
  - when removing hosts, need to transfer lent ips to host that will gain new range
- Could all the lending / borrowing be simplified with a garbage collection scheme?