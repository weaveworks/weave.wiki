From the user's POV, the key requirement is the ability to join containers to a multi-host group without having to specify an IP address (and hence w/o having to think of an IP address, making sure it's unique, etc.).

The user should be able to fire up the system and add containers without any static configuration, i.e. it should ideally be as simple as:

    $ weave launch --dns --ips 10.1.0.1/16
    $ docker run -h shell.weave.local ubuntu /bin/bash

####Other details:

1. There should be no conflict in IP address assignment, i.e., at any given instant of time there should not be two or more containers with the same IP address.
2. One host should not run out of addresses if there are free addresses available somewhere else in the network (in the absence of network partition or host failure)
3. An IP address is assigned only for the duration the container stays in the network. When the container exits or departs the network, its IP address should become available for assignment to other containers. 
4. The protocol should handle network partitioning and merging - a single Weave network can be split into two or more parts that are unable to communicate across the partition, then recover when communication is restored.
5. Main mode of use will be to request IP addresses for new containers before they are running, i.e. we need to operate in a different way to that envisaged for DHCP-like protocols that are used by nodes already on the network
6. Should also be able to claim a specific IP address, for backwards-compatibility with existing `weave run` command syntax
7. Subnet configuration: Administrator should be able to set up multiple subnets for isolation and join containers to specific subnets.

One from @yaronr in [issue #22](https://github.com/zettio/weave/issues/22): 
- "The ability to lease IPs, CIDR ranges, and maybe even Strings with regex (server names?) and reclaim them"
- "The specifications of this service also reflect on multi-tenancy capabilities, since I could envision multiple customers each with a different CIDR range, and these CIDR ranges are also an asset that needs proper administration"

####Non-functionals:
- Scalability: The protocol should avoid significant performance degradation as the size of the network increases.
- Robustness - need to recover from crash of the process managing IP addresses
- "Normal" sizing expected to be up to hundreds of containers per host, and up to 100 hosts in a network. Should be able to install and run on a single host. 
- Start/stop rate of containers on one host expected to be up to 10/sec
- Time to request an IP address should be less than 10ms in 95% of cases

#### Non-requirements:
- We do not require the system to be able to take two independently-running Weave networks that have existing IP addresses allocated, and merge the reservations so as to work as one bigger network.