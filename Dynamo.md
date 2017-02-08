[**Dynamo: Amazon’s Highly Available Key-value Store**](https://drive.google.com/file/d/0B_x_malbV1pXUXgtdWp5WEJScUU/view?usp=sharing)

 * [1. INTRODUCTION](#1-introduction)
 * [2. BACKGROUND](#2-background)
	 * [2.1 System Assumptions and Requirements](#21-system-assumptions-and-requirements)
	 * [2.2 Service Level Agreements (SLA)](#22-service-level-agreements-sla)
	 * [2.3 Design Considerations](#23-design-considerations)
 * [4. SYSTEM ARCHITECTURE](#4-system-architecture)
	 * [4.1 System Interface](#41-system-interface)
	 * [4.2 Paaritioning Algorithm](#42-paaritioning-algorithm)
	 * [4.3 Replication](#43-replication)
	 * [4.4 Data Versioning](#44-data-versioning)
	 * [4.5 Execution of get() and put() operations](#45-execution-of-get-and-put-operations)
	 * [4.6 Handling Failures: Hinted Handoff](#46-handling-failures-hinted-handoff)
	 * [4.7 Handling permanent failures: Replica synchronization](#47-handling-permanent-failures-replica-synchronization)
	 * [4.8 Membership and Failure Detection](#48-membership-and-failure-detection)
	 * [4.9 Addming/Removing Storage Nodes.](#49-addmingremoving-storage-nodes)
 * [5. IMPLEMENTATION](#5-implementation)
 * [6. EXPERIENCES & LESSONS LEARNED](#6-experiences--lessons-learned)
	 * [6.1 Balancing Performance and Durability.](#61-balancing-performance-and-durability)
	 * [6.2 Ensuring Uniform Load distribution](#62-ensuring-uniform-load-distribution)
	 * [6.3 Divergent Versions: When and How Many?](#63-divergent-versions-when-and-how-many)
	 * [6.4 Client-driven or Server-driven Coordination](#64-client-driven-or-server-driven-coordination)
	 * [6.5 Balancing background vs. foreground tasks](#65-balancing-background-vs-foreground-tasks)


# 1. INTRODUCTION

* E-commerce system.
* Requirement of performance, reliability and efficiency
* Highly scalable.
* Reliability is one of the most important, slightest outage cause losing customers.
* Decentralized, loosely coupled.
* Could be used when components fail, network routes flap.
* Control over availability, consistency, cost-effectiveness. (Dynamo increase availability by reducing consistency)
* Key-value model
* Data is partitioned and replicated using [consistent hashing](https://en.wikipedia.org/wiki/Consistent_hashing).

# 2. BACKGROUND

Talked about traditionally production systems (relation database).<br>
Many services handle data by primary key, do not require RDBMS.

## 2.1 System Assumptions and Requirements

***Query Model***: 
* Read and write by uniquely primary key.
* No operation spans multiple data items (No need relational schema)
* Stored objects(value) relatively small(less than 1 MB)

***ACID Properties*** : (***Atomicity***, ***Consistency***, ***Isolation***)
* Providing ACID guarantees tend to have poor availability
* Dynamo operates with poor consistency (C in ACID) -> results in high availability

***Efficiency***:
* Commodity hardware infrastructure.
* Stringent latency `99.9` percentile of the distribution.
* Tradeoffs are in performance, cost efficiency availability, and durability guarantees.

Other Assumptions:
* Used only by Amazons's internal services (non-hostile and security related requirements).
* Each services use distinct instance of Dynamo, achieve scaling up to hundreds of storage hosts.

## 2.2 Service Level Agreements (SLA)

* A property delivers services functionality in a bounded time.
* Servers provide response within `300ms`, for `99.9%` for a peak client load of `500` requests per second.
* Service have multiple dependencies (other services), service graph has multiple levels.
* Want ***all*** customers have a good experience rather than the majority.(Many papers use mean or median)
* 99.9<sup>th</sup> percentile of distribution.
* Let services control their system properties, and make their own tradeoffs between functionality, performance, and cost-effectiveness.

## 2.3 Design Considerations

* Traditional replication methods used in commercial systems perform synchronous(provide strongly consistent data access)
* Optimistic replication techniques (can always edited, background propagate to replicas)
* Dynamo is designed to be eventually consistent data store.

Optimistic require conflicts detection and resolution, two problems: ***when*** and ***who*** solve them

* ***When***: Many replication methods execute conflict resolution during write processes, keep the read processes simple. (writes may be rejected if data cannot be accepted by all or majority of replicas)
* Dynamo is "always writable" data store.
* ***Who***: Can be done by the data store or the application.
* **By the data store**: simple policies only ("last write wins")
* **Application**: More options(self defined conflict resolution method) rather than "last write wins"

Other key principles:

* ***Incremental scalability***: Scale out one storage host ("node")
* ***Symmetry***: Every node should have the same set of responsibility. 
Symmetry simplifies the process of system provisioning and maintenance.
* ***Decentralization***: Peer-to-peer over centralized control. 
* ***Heterogeneity***: Proportional capabilities of the individual servers. 
Adding new nodes with higher capacity without having to upgrade all hosts at once. (All notes are independent)


# 4. SYSTEM ARCHITECTURE

Systems techniques used in Dynamo: partitioning, replication, versioning, membership,
failure handling and scaling.

## 4.1 System Interface

* Operations: get(key) and put(key, context, object).
* Context encodes system metadata.
* MD5 hash on the key.

## 4.2 Paaritioning Algorithm

Consistent hash, ring like. Hash a key, and assign data iterms into position and walking the ring clockwise to find the first node.<br>
Departure or arrvival of a node only affects its immediate neighbors.<br>
Chanllenge:

1. no-uniform data and load distribution.<br>
2. Not considering heterogenity in the performance of the nodes.<br>

Solution: each node gets assigned to multiple points in the ring.<br>
Advantages:
* A node becomes unavailable, load handled by this ndoe is evenly dispersed.
* A node becomes available again, node accepts a roughly equivalent amount of load.
* The number of tokens is based on the node capicity.

## 4.3 Replication
To achieve high availability and durability, Dynamo replicates its data on multiple hosts.

Each key, k, is assigned to a coordinator node (fall with a range in the ring)<br>
coordinator repolicates thest keys at the N clockwise successor nodes in the ring.

Preference list: the list of nodes that is responsible for the storing a particular key.<br>
Virtual nodes (tokens) could be in the preference list. Avoid this situation by skipping positions.

## 4.4 Data Versioning

Propagate to all replicas asynchronously. So data may be insconsistent.

Treats the result of each modification as a new and immutable version of data.<br>
Allows multiple versions of data exist in the system.

Version usually subsume previous version(s).<br>
Version branching:
    ```Version(0, 1), Version(1, 0)``` cannot compare. Using specific reconciliation mechanism.<br>
Use [vecrtor clocks](https://en.wikipedia.org/wiki/Vector_clock) to capture causality.<br>
Dimension of clock vector may be infinite (when a node fails, and new node added to preference list)<br>
Truncation scheme: delete oldest dimension. (lead to inefficiency in reconciliation as the descendant relationships cannot be derived accurately)

## 4.5 Execution of get() and put() operations

Both are invoked using Amazon's infra over HTTP.
Two strategies:
1. Client route its reqeust through a generic load balance that will select a node based on load information.
2. partitio-aware client libraryu that routes requests directly.

Later strategy has lower latency.

Coordinator: handling a read or write operation<br>
A node is not coordinator: redirect requests to the nodes in the preference list.

Consistency protocol<br>
Configurable values: 
* R - the minimum number of nodes that must particapate in a successful write operation.
* W - the minimum number of nodes that must particapate in a successful write operation.


`R + W > N` yields a quorum-lioke system: Two operation must have the same node that two operations involved.

## 4.6 Handling Failures: Hinted Handoff

Temporary replicas locally store in a seperate database when node B replace node A (node A is down).<br>
A recoveries, B attempts send its replicas (should be recieved by A) to A and delete local data.
Preference list of a key spreads across multiple datacenters.

## 4.7 Handling permanent failures: Replica synchronization

[Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree): detects differences.

## 4.8 Membership and Failure Detection
### 4.8.1 Ring Membership

Command line tool or browser to connect to a Dynamo node.

### 4.8.2 External Discovery

Both A, B are joined by administrator, neither would be immediately aware of the other.<br>
Seeds: nodes that are discovered via external mechanism, and known to all nodes.<br>
SSeeds can be obtained either from static configuration or from a configuration service.

### 4.8.3 Failure Detection

Used to avoid attemps to communicate with unreachable peers during get() and put().

Gossip-style protocol.

## 4.9 Addming/Removing Storage Nodes.

Some exsiting nodes no longer have some keys, transfer those keys to X.

Distributes the load of key distribution uniformly.

Confirmation round: not duplicate transfers for a given key range.

# 5. IMPLEMENTATION

Four main software components: request coordination, membership, failure detection, and a local persistence engine.

Local persistence:<br>
 * Allows different engine to be plugged in.

Coordination component: <br>
* Collecting/store data from/to serveral nodes<br>
* State machine, following state:
    * Send read requests to the nodes.
    * wait for minimum number of required responses.
    * too fwo replise were recieved -> failure
    * performance syntactic reconciliation.
* Read repair: stale versions were returned by some nodes.
* Any of top N nodes could be coordinator.
* Optimization: write follows read, choose the fastest previous read node (stored in context).

# 6. EXPERIENCES & LESSONS LEARNED

* ***Business logic specific reconciliation***
* ***timestamp based reconciliation***
* ***High performance read engine***

Advantage:
* Client application can tune the values of N, R, W to achieve thier desired levels of performance, 
availability, and durability

## 6.1 Balancing Performance and Durability.

Recall object: 99.9% of the read and write requests execute within 300ms.

Due to commodity hardware components: far less I/O throughput,
and performance of operations is limited by slowest of the R or W replicas.

Solution: ***Obejct Buffer***
* Tradeoffs durability guarantess for performance.
* Lowers the latency by a factor of 5 during peak traffic
* Smoothes out higher percentile latencies.
* Uses a replica to perform a "durable write"

## 6.2 Ensuring Uniform Load distribution

Cannot ensure uniform load distribution by consistent hashing to partition its key space across replicas if the key
distribution is highly skewed.

* ***inbalance***: Reqeust load deviates from average load by a threshold (here 15%).
* ***out-of-balance***: Otherwise. Usually 10% nodes.


Partioning scheme:
* ***Strategy 1: T random tokens per node and partition by token value***<br>
New node steals its key ranges from other replicas by scan their local persistence.<br>
Busy shopping seanson, almost a day to complete due to put bootstrapping lowest priority to ensure availability and performance.<br>
Merkle tress have to be recalculated.<br>
No easy way to perform snapshot of the entire key space due to the randomness in key ranges. (require to retrieve keys from each node separately)
* ***Strategy 2: T random tokens per node and equal sized partitions***<br>
Ring divied into Q equally sized partitions. Each node is assigned T random tokens. `Q >> N` and `Q >> S*T`. (S - number of nodes
int the system)<br>
A parition is assigned the first N nodes encountered by clockwise from end of the partition.<br>
    * Decoupling of partitioning and partition placement.
    * Enabling the possibility of changing the placement scheme at runtime.
* ***Strategy 3: Q/S tokens per node, equal-sized partitions***<br>
Similar to strategy 2. Moreover, each node is assigned Q/S tokens.

Efficiency(mean load / max load): strategy 3 > strategy 1 > strategy 2

**strategy 3 advantages**:
* ***Faster bootstrapping/recovery***: partition can be relocated as a unit by simplify transferring the file.
* ***Ease of archival***: periodical archiving. In Strategy 1, achieving the data requires retriving the keys.

## 6.3 Divergent Versions: When and How Many?

Two scenarios:
* System facing failures.
* Large concurrent writers to a single data item.

We hope Divergent Versions as low as possible. (Need business logic reconciliation)

99.94% of requests saw exactly one version.<br>
0.00057% of reqeusts saw 2 versions.<br>
0.00047% of requests saw 3 versions.<br>
0.00009% of requests saw 4 versions.<br>

## 6.4 Client-driven or Server-driven Coordination

Any Dynamo node can act as a coordinator for a read request.<br>
Write requests on the other hand will be coordinated by a node in the key's current preference list. (Creating a new version stamp)

Client-driven coordination approach: load balancer is no longer required.
Fair load distribution is implicitly guaranteed by the near uniform assignment of keys to the storage nodes.

Almost lower latency by a factor of 2.

## 6.5 Balancing background vs. foreground tasks

Background task has lower priority than foreground task.

***admission control mechanism***:
* monotors the behavior of resource used while executing a "foreground" put/get operation.






































