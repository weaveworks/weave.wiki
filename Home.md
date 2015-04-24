# Weave, the Docker network

Please note the primary documentation for Weave products starts with the [README](https://github.com/zettio/weave/blob/master/README.md), then carries on [here](http://zettio.github.io/weave/).
Having documentation in the main repo makes it easier to discuss and accept updates via PR.  

#### Coverage and discussion

 * The discussion at launch on [Hacker News](https://news.ycombinator.com/item?id=8289786).
 * Discussion of weaveDNS on [Hacker News](https://news.ycombinator.com/item?id=8557203).
 * Forbes: [Weaving A Network Layer Into Docker](http://www.forbes.com/sites/benkepes/2014/09/09/weaving-a-network-layer-into-docker-weave-launches/)
 * InfoQ: [Zettio Releases Weave for Docker Networking](http://www.infoq.com/news/2014/09/zettio_releases_weave)
 * Infoworld: [Weave project knits together networks for Docker containers](http://www.infoworld.com/article/2608941/application-virtualization/weave-project-knits-together-networks-for-docker-containers.html)

#### Making Weave work with ...

 * [Azure](https://github.com/chanezon/azure-linux/blob/master/coreos/weave/README.md)
 * [Puppet](https://github.com/hesco/hesco-weave)
 * [Puppet Alternative](https://github.com/tayzlor/puppet-weave)
 * [Mesos and Marathon](http://sttts.github.io/docker/weave/mesos/2015/01/22/weave.html)
 * [Multicast](https://github.com/cazcade/weave-multicast-test)
 * [Scalaris](https://github.com/abronan/scalaris-weave) and explanatory [blog post](http://www.abronan.com/using-weave-to-create-a-docker-container-network/)
 * [Riak](http://www.slideshare.net/DuncanJohnstonWatt/2014-10-clocker-the-docker-cloud-maker)
 * [Cassandra](http://weaveblog.com/2014/10/08/i-just-created-a-cassandra-cluster-that-spans-3-different-network-domains-by-using-2-simple-shell-commands-how-cool-is-that/)
 * [Virtual Machines](https://github.com/davedoesdev/fold)
 * [Clocker orchestration](http://www.cloudsoftcorp.com/blog/2014/10/clocker-update-adding-sdn-support-weave-new-goodies/)
 * [CoreOS](http://weaveblog.com/2014/10/28/running-a-weave-network-on-coreos/) and [CoreOS cluster](https://github.com/stlalpha/coreos-vagrant-gonkulator/blob/master/README.md)
 * [Kubernetes](http://weaveblog.com/2014/11/11/weave-for-kubernetes/)
 * [Kubernetes and Flocker](https://clusterhq.com/blog/data-migration-kubernetes-flocker/)
 * [Docker Machine](http://weaveblog.com/2015/04/22/using-docker-machine-with-weave-0-10/)
 * [Crate](http://weaveblog.com/2015/01/07/crate-with-docker-weave/)
 * [Elasticsearch](http://weaveblog.com/2015/01/20/elasticsearch-and-weave/)
 * [Apache Spark](https://www.youtube.com/watch?v=BSY9rnK9QBs)
 * [Nginx and Amazon Web Services](https://github.com/fintanr/weave-gs/blob/master/aws-nginx-ubuntu-simple/README.md)
 * [PanOptix HotRod](https://github.com/panoptix-za/HotRod)
 * [Ubuntu](https://insights.ubuntu.com/2015/03/09/weave/)

#### What our users say about Weave

 - [David Lauzon, ÉTS](http://www.slideshare.net/davidonlaptop/bdm32-adam-cloud-part-2-43514904/55)
 - [Stefan Schimanskim](http://de.slideshare.net/sttts/docker-clusternetworking/14)
 - [Johann Romefort](https://speakerdeck.com/romefort/microservices-with-docker-and-weave)

#### Other Use Cases ...

We are asking people if they would like to document their use of Weave on our [blog](http://weaveblog.com).  Please [get in touch](http://github.com/zettio/weave#contact-us)!

#### Technical notes

- [IP allocation requirements](IP-allocation-requirements)
- [IP allocation design](IP-allocation-design)
- [IP Allocation - further-ideas](IP-Allocation---further-ideas)
- [ConnectionMaker requirements](ConnectionMaker_requirements)