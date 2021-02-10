### Physical servers? Hypervisors?
For a baremetal Graph Indexing operation you will want to try and separate your most resource-intensive loads either with separate physical servers or high performance servers using a hypervisor. My preference is to use a hypervisor which allows an admin to run certain loads as isolated virtual machines (KVM) and other, more basic loads as Linux containers (LXC). There are pros and cons to both options, however for your more intensive loads - your Ethereum node and your Postgres Database, I would strongly recommend using physical servers or virtual machines over Linux containers. Physical servers/virtual machines have a number of benefits over containers including direct mapping to physical CPUs and access to advanced CPU features that, due to the nature of Linux containers, cannot be used by an LXC. On the other hand, containers can share spare resources so are exceptionally efficient,  highly scalable and easy to automate with very small footprints, so can be useful for components that need to scale horizontally, such as your graph nodes and indexer services. Depending on your own infrastucture and the performance of individual components, you may find that specific components required migration from container to VM if they become particularly resource-intensive e.g. when you have very high query load you might need to move your query nodes to a virtual machine.

### Graph nodes (container)
For the purposes of this guide we will deploy two graph nodes at 8vcpu,16GB, however you can scale them horizontally as much as you like. Two nodescan provide ample capacity for indexing multiple subgraphs.

### Query nodes (container)
For the purposes of this guide we will deploy one query node at 8vcpu,16GB, however you can scale them horizontally with a load balancer if the level of query traffic demands it.

### Indexer agent (container)
You will only ever deploy one Indexer Agent per the current architecture. We will deploy one Indexer agent at 8vcpu,4GB

### Indexer services (container)
For the purposes of this guide we will deploy two Indexer services of 8vcpu,4GB and 6 worker threads each, and we will sit them behind an nginx load balancer

### Graph database (virtual machine, Postgres12)
32vcpu,16GB - you can start smaller than this but be prepared to expand resources if you do.

### Eth archive node (virtual machine, OpenEthereum/v3.0.1-stable-8ca8089-20200601) 
16vcpu,64GB - the more subgraphs you are indexing, the more resources this server will need

### Storage
Storage performance requirements for the total infrastructure are high (SSD/nvme for the Eth node and database as a minimum.) More importantly, you need to consider your redundancy and backup strategy - the high performance storage is generally so expensive that full mirrored redundancy is prohibitively expensive. Some strategies being used in production are described below.

#### Graph Database (Virtual Machine)
Fastest, most redundant storage within budget. With a single database you will be constantly reading and writing to your main indexing database. New subgraphs will be writing intensively as they churn through old blocks to sync the subgraph, existing synced subgraphs will be constantly working to stay at the chainhead and the database will be serving queries to your query node and out to your customers. The more you can reduce the latency within the database on the read side, the higher the utility of your queries served to your customer. During the Mission Control Testnet, which include ~60 subgraphs, the Postgres database was closing in on 2TiB total size, so if you plan to offer data for many subgraphs you can expect your database to have significant expansion needs on the storage front.

#### Ethereum Node (Virtual Machine)
In order to support all types of subgraphs an Indexer needs access to an Ethereum Archive node with tracing. Usually this is an OpenEthereum node. Using the fastest storage, many cpus and a lot of memory, this will take weeks to months to sync from scratch. As of early February 2021, an OE Archive node with tracing takes up 6.23TiB of storage. There are alternative third party options such as Infura, Alchemy, Chainstack and many others, but these services are relatively expensive compared to managing your own node - well over $1000 per month.

#### Other components - graph-node, indexer-agent, indexer-service
Basic SSD storage will do here

### Redundancy and Disaster Recovery
Disk layer redundancy can be very expensive for the database and Ethereum node, because both require very fast storage in large quantities. Indexers will often sacrifice disk redundancy for total storage capacity and IOPS/throughput simply because of the huge performance and capacity requirements of an Ethereum Archive node with tracing. My recommendation would be to find a happy medium between ultimate disk redundancy and a battle-tested backup schedule that covers both the vm,container and applications layers - how you choose to add redundancy and disaster recovery features **will** have a significant impact on your business bottom line and the speed at which you can recover from a disaster.

Example minimum viable disk redundancy strategy
* Database, graph nodes, indexer agent, indexer service - 4x 2TB Gen4 nvme in a ZFS pool, RAID-Z1 (can withstand one disk failure out of the four in the pool)
* Ethereum node - 8x 2TB Gen4 nvme in a ZFS pool, RAID0 (no disk-level redundancy, maximum performance - ideally this should be RAID-Z2 minimum (can withstand two disk failures out of the eight, if budget can stretch to it.)

Note: Above is **minimum viable strategy.** The ideal local disk redundancy strategy would be full mirrors, so a full disk set failure can be tolerated. However this is prohibitively expensive for the high performance storage needed for alot of the Graph infrastructure. There are many other potential configurations, this is just one example.

Example minimum viable backup strategy
* Database, graph nodes, indexer agent, indexer service - Daily PGDump, Daily ZFS snapshots, weekly full (live) backups to a spinner (3 backups retained per vm/container), replicated to NAS - ideally, live backups should be daily if NAS capacity is available
* Ethereum node - Eth chain database rsync'd to NAS daily - future plans to do rsync via the rsync daemon (constantly syncing)

Example on-site catastrophic failure recovery
Run two near-identical host servers, compute loads can be migrated between the servers using the Hypervisor. Automated migration and a shared SAN would be ideal to minimise recovery time, but not mandatory.


