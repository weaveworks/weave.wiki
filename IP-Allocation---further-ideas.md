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