### Where to start with Graph Infrastructure Architecture
### Physical servers? Hypervisors?
For a baremetal Graph Indexing operation you will want to try and separate your most resource-intensive loads either with separate physical servers or high performance servers using a hypervisor. My preference is to use a hypervisor which allows an admin to run certain loads as isolated virtual machines (KVM) and other, more basic loads as Linux containers (LXC). There are pros and cons to both options, however for your more intensive loads - your Ethereum node and your Postgres Database, I would strongly recommend using physical servers or virtual machines over Linux containers. Physical servers/virtual machines have a number of benefits over containers including direct mapping to physical CPUs and access to advanced CPU features that, due to the nature of Linux containers, cannot be used by an LXC. On the other hand, containers are highly scalable and easy to automate with very small footprints, so can be useful for components that need to scale horizontally, such as your graph nodes and indexer services.

### Storage
Storage options are mostly down to personal preference, however if you plan to run a highly performant Graph Indexing service, you need to think about the following things

#### Graph Database
Fastest, most redundant storage within budget. With a single database you will be constantly reading and writing to your main indexing database. New subgraphs will be writing intensively as they churn through old blocks to sync the subgraph, existing synced subgraphs will be constantly working to stay at the chainhead and the database will be serving queries to your query node and out to your customers. The more you can reduce the latency within the database on the read side, the higher the utility of your queries served to your customer. During the Mission Control Testnet, which include ~60 subgraphs, the Postgres database was closing in on 2TiB total size, so if you plan to offer data for many subgraphs you can expect your database to have significant expansion needs on the storage front.

#### Ethereum Node
In order to support all types of subgraphs an Indexer needs access to an Ethereum Archive node with tracing. Usually this is an OpenEthereum node. Using the fastest storage, many cpus and a lot of memory, this will take weeks to months to sync from scratch. As of early February 2021, an OE Archive node with tracing takes up 6.23TiB of storage. There are alternative third party options such as Infura, Alchemy, Chainstack and many others, but these services are relatively expensive compared to managing your own node - well over $1000 per month.

### Redundancy and Disaster Recovery
Disk layer redundancy can be very expensive for the database and Ethereum node, because both require very fast storage in large quantities. Indexers will often sacrifice disk redundancy for total storage capacity and IOPS/throughput simply because of the huge performance and capacity requirements of an Ethereum Archive node with tracing. My recommendation would be to find a happy medium between ultimate disk redundancy and a battle-tested backup schedule that covers both the vm,container and applications layers - how you choose to add redundancy and disaster recovery features **will** have a significant impact on your business bottom line and the speed at which you can recover from a disaster.

Here is my existing disk redundancy strategy
* Database, graph nodes, indexer agent, indexer service - 4x 2TB Gen4 nvme in a ZFS pool, RAID-Z1 (can withstand one disk failure out of the four in the pool)
* Ethereum node - 8x 2TB Gen4 nvmw in a ZFS pool, RAID0 (no disk-level redundancy, maximum performance - this may be changed to RAID-Z1 depending on chain growth trend)

Here is my existing backup strategy
* Database, graph nodes, indexer agent, indexer service - Daily ZFS snapshots, weekly full (live) backups to a spinner (3 backups retained per vm/container), replicated to NAS - full live backups will move to daily when more NAS capacity is added
* Ethereum node - Eth chain database rsync'd to NAS daily - future plans to do rsync via the rsync daemon (constantly syncing)

Here is my disaster recovery strategy
On-site DR - Running two near-identical host servers, compute loads can be migrated between the servers using the Hypervisor. Automated migration and a shared SAN are planned for the future.


