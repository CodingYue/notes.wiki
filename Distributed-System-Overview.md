[Article Link](http://book.mixu.net/distsys/index.htmlevel)
 * [Basics : Distributed systems at a high level](#basics--distributed-systems-at-a-high-level)
	 * [What we want to achieve: Scalability and other good things.](#what-we-want-to-achieve-scalability-and-other-good-things)
	 * [What prevents us from achieving good things?](#what-prevents-us-from-achieving-good-things)
	 * [Abstractions and models](#abstractions-and-models)
	 * [Design techniques: partition and replicate](#design-techniques-partition-and-replicate)
	 * [Partitioning](#partitioning)
	 * [Replication](#replication)
 * [Up and down the level of abstraction](#up-and-down-the-level-of-abstraction)
	 * [A system model](#a-system-model)
	 * [Communication links in our system model](#communication-links-in-our-system-model)
	 * [Timing / ordering assumptions](#timing--ordering-assumptions)
	 * [The consensus problem](#the-consensus-problem)
	 * [The FLP impossibility result](#the-flp-impossibility-result)
	 * [The CAP theorem](#the-cap-theorem)
	 * [Strong consistency vs. other consistency models](#strong-consistency-vs-other-consistency-models)
	 * [Client-centric consistency models](#client-centric-consistency-models)
	 * [Eventual consistency](#eventual-consistency)
 * [Time and order](#time-and-order)
	 * [Total and partial order](#total-and-partial-order)
	 * [What is time?](#what-is-time)
	 * [Time with a "global-clock" assumption](#time-with-a-global-clock-assumption)
	 * [Time with a "Local-clock" assumption](#time-with-a-local-clock-assumption)
	 * [Time with a "No-clock" assumption](#time-with-a-no-clock-assumption)
	 * [How is time used in a distributed system?](#how-is-time-used-in-a-distributed-system)
	 * [Failure detectors (time for cutoff)](#failure-detectors-time-for-cutoff)
	 * [Time, order and performance](#time-order-and-performance)
 * [Replication](#replication-1)
	 * [Synchronous replication](#synchronous-replication)
	 * [Asynchronous replication](#asynchronous-replication)
	 * [Primary/backup replication](#primarybackup-replication)
	 * [Two phase commit (2PC)](#two-phase-commit-2pc)
	 * [Paxos Algorithm](#paxos-algorithm)
	 * [Partition-tolerant consensus algorithms: Paxos, Raft, ZAB](#partition-tolerant-consensus-algorithms-paxos-raft-zab)
	 * [Replication methods with strong consistency](#replication-methods-with-strong-consistency)
 * [Replication: weak consistency model protocols](#replication-weak-consistency-model-protocols)
	 * [Reconciling different operation orders](#reconciling-different-operation-orders)
	 * [Amazon's Dynamo](#amazons-dynamo)
	 * [Consistent hashing](#consistent-hashing)
	 * [Partial quorums](#partial-quorums)
	 * [Is R + W > N the same as "strong consistency"?](#is-r--w--n-the-same-as-strong-consistency)
	 * [Conflict detection and read repair](#conflict-detection-and-read-repair)
	 * [Replica synchronization: gossip and Merkle trees](#replica-synchronization-gossip-and-merkle-trees)


<a id=1></a>

## Basics : Distributed systems at a high level 

Distributed programming is the art of solving the same problem that you can solve on a single computer using multiple computers.

<a id=1.1></a>

### What we want to achieve: Scalability and other good things.

- Scalability - from small to large, things shouldn't get incrementally worse.
- Performance - **Low** latency. **High** throughput. **Low** utilization of resourecs.
- Availability - `uptime / (uptime + downtime)`
- Fault Tolerance - ability of a system to behave in a well-defined manner once faults occur

<a id=1.2></a>

### What prevents us from achieving good things?

Distributed systems are constrained by two physical factors:
- the number of nodes
- the distance between nodes

Working within those constraints:

- an increase in the number of independent nodes increases the probability of failure in a system (reducing availability and increasing administrative costs)
- an increase in the number of independent nodes may increase the need for communication between nodes(reducing performance as scale increases)
- an increase in geographic distance increases the minimum latency for communication between distant nodes(reducing performance for certain operations)

<a id=1.3></a>

### Abstractions and models

Abstractions make things more manageble.  
Models describe the key properties of a distributed system in a precise manner.

<a id=1.4></a>

### Design techniques: partition and replicate

It can be split over multiple nodes (partitioning) to allow for more parallel processing.  
It can also be copied or cached on different nodes to reduce the distance between the client and the server and for greater fault tolerance (replication).

<a id=1.5></a>

### Partitioning

Partitioning is dividing the dataset into smaller distinct independent sets; this is used to reduce the impact of dataset growth since each partition is a subset of the data.

- Partitioning improves performance by limiting the amount of data to be examined and by locating related data in the same partition
- Partitioning improves availability by allowing partitions to fail independently, increasing the number of nodes that need to fail before availability is sacrificed

<a id=1.6></a> 

### Replication

Replication is making copies of the same data on multiple machines; this allows more servers to take part in the computation.

- Replication improves performance by making additional computing power and bandwidth applicable to a new copy of the data
- Replication improves availability by creating additional copies of the data, increasing the number of nodes that need to fail before availability is sacrificed

<a id=2></a>

## Up and down the level of abstraction

<a id=2.1></a>

### A system model

Programs in a distributed system:
- run concurrently on independent nodes
- are connected by a network that may introduce nondeterminism and message loss 
- and have no shared memory or shared clock.
 
There are many implications:

- each node executes a program concurrently
- knowledge is local: nodes have fast access only to their local state, and any information about global state is potentially out of date
- nodes can fail and recover from failure independently
- messages can be delayed or lost (independent of node failure; it is not easy to distinguish network failure and node failure)
- and clocks are not synchronized across nodes (local timestamps do not correspond to the global real time order, which cannot be easily observed)

<a id=2.2></a>

### Communication links in our system model

**network partition**

![image](http://book.mixu.net/distsys/images/system-of-2.png)

<a id=2.3></a>

### Timing / ordering assumptions

#### Synchronous system model  
Processes execute in lock-step; there is a known upper bound on message transmission delay; each process has an accurate clock

#### Asynchronous system model
No timing assumptions - e.g. processes execute at independent rates; there is no bound on message transmission delay; useful clocks do not exist

<a id=2.4></a>

### The consensus problem

Several computers (or nodes) achieve consensus if they all agree on some value. 

1. Agreement: Every correct process must agree on the same value.
2. Integrity: Every correct process decides at most one value, and if it decides some value, then it must have been proposed by some process.
3. Termination: All processes eventually reach a decision.
4. Validity: If all correct processes propose the same value V, then all correct processes decide V.

<a id=2.5></a>

### The FLP impossibility result

Consensus problem cannot be solved if delay was not permitted (Async algorithm failed).

<a id=2.6></a>

### The CAP theorem

- Consistency: all nodes see the same data at the same time.
- Availability: node failures do not prevent survivors from continuing to operate.
- Partition tolerance: the system continues to operate despite message loss due to network and/or node failure

![image](http://book.mixu.net/distsys/images/CAP.png)

<a id=2.7></a>

### Strong consistency vs. other consistency models

Strong consistency models (capable of maintaining a single copy)

- Linearizable consistency
- Sequential consistency

Weak consistency models (not strong)

- Client-centric consistency models
- Causal consistency: strongest model available
- Eventual consistency models

<a id=2.8></a>

### Client-centric consistency models
A client-centric consistency model might guarantee that a client will never see older versions of a data item

This is often implemented by building additional caching into the client library, so that if a client moves to a replica node that contains old data, then the client library returns its cached value rather than the old value from the replica.

<a id=2.9></a>

### Eventual consistency

The eventual consistency model says that if you stop changing values, then after some undefined amount of time all replicas will agree on the same value.

<a id=3></a>

## Time and order 

Traditional model is: a single program, one process, one memory space running on one CPU.<br>
In reality, a distributed program runs on multiple nodes; with multiple CPUs and multiple streams of operations coming in.You can still assign a total order, but it requires either accurate clocks or some form of communication. 

<a id=3.1></a>

### Total and partial order

The natural state in a distributed system is partial order. <br>

Git branches are an example of a partial order. As you probably know, the git revision control system allows you to create multiple branches from a single base branch - e.g. from a master branch. Each branch represents a history of source code changes derived based on a common ancestor:

```
[ branch A (1,2,0)]  [ master (3,0,0) ]  [ branch B (1,0,2) ]
[ branch A (1,1,0)]  [ master (2,0,0) ]  [ branch B (1,0,1) ]
                  \  [ master (1,0,0) ]  /
```

<a id=3.2></a>

### What is time?

Time is a source of order - it allows us to define the order of operations - which coincidentally also has an interpretation that people can understand

- Order
- Duration
- Duration

<a id=3.3></a>

### Time with a "global-clock" assumption

There are many different scenarios where a simple failure - such as
 a user accidentally changing the local time on a machine, 
 or an out-of-date machine joining a cluster, 
 or synchronized clocks drifting at slightly different rates 
 and so on that can cause hard-to-trace anomalies.

Facebook's Cassandra is an example of a system that assumes clocks are synchronized.

Google's Spanner: the paper describes their TrueTime API, which synchronizes time but also estimates worst-case clock drift.

<a id=3.4></a>

### Time with a "Local-clock" assumption

The local clock assumption corresponds more closely to the real world. 
It assigns a partial order: events on each system are ordered but events cannot 
be ordered across systems by only using a clock.

<a id=3.5></a>

### Time with a "No-clock" assumption

This way, we can determine the order of events between different machines, but cannot say anything about intervals and cannot use timeouts (since we assume that there is no "time sensor"). This is a partial order: events can be ordered on a single system using a counter and no communication, but ordering events across systems requires a message exchange.

**[Vector Timestamp](#https://en.wikipedia.org/wiki/Vector_clock)** rather than assuming that nodes have access to a global clock of perfect accuracy. 

<a id=3.6></a>

### How is time used in a distributed system?
What is the benefit of time?
1. Time can define order across a system (without communication)
2. Time can define boundary conditions for algorithms

The order of events is important in distributed systems, because many properties of distributed systems are defined in terms of the order of operations/events:

* where correctness depends on (agreement on) correct event ordering, for example serializability in a distributed database
* order can be used as a tie breaker when resource contention occurs, for example if there are two orders for a widget, fulfill the first and cancel the second one

<a id=3.7></a>

### Failure detectors (time for cutoff)

Given a program running on one node, how can it tell that a remote node has failed? In the absence of accurate information, we can infer that an unresponsive remote node has failed after some reasonable amount of time has passed.

They characterize failure detectors using two properties, completeness and accuracy:

* Strong completeness. - Every crashed process is eventually suspected by every correct process.
* Weak completeness. - Every crashed process is eventually suspected by some correct process.
* Strong accuracy. - No correct process is suspected ever.
* Weak accuracy. - Some correct process is never suspected.

<a id=3.8></a>

### Time, order and performance

Algorithms don't really care about time as much as they care about more abstract properties:

* the causal ordering of events
* failure detection (e.g. approximations of upper bounds on message delivery)
* consistent snapshots (e.g. the ability to examine the state of a system at some point in time; not discussed here)

<a id=4></a>
## Replication

[Replication](https://en.wikipedia.org/wiki/Replication_(computing)) in computing involves sharing information so as to ensure 
consistency between redundant resources, such as software or hardware components, to improve reliability, fault-tolerance, or accessibility.

<a id=4.1></a>

### Synchronous replication

![replication-sync](http://book.mixu.net/distsys/images/replication-sync.png)

First, client sends the request. Client is blocked - waiting for reply from the
system.

During the synchronized phase, the first server contacts two other servers and
waits until it has recieved the reply from all the other servers. Finally, it sends 
response to client informing it of the result (eg. success or failure).

The system will also be very sensitive to changes in the network latency, since it requires 
every server to reply before proceeding.

In this case, the system cannot tolerate the loss of any servers. 
When a server is lost, the system can no longer write to all the nodes, 
and so it cannot proceed. It might be able to provide read-only access to the data,
but modifications are not allowed after a node has failed in this design.

Strong durability guarantees (Data lost only if N copies lost.)

<a id=4.2></a>

### Asynchronous replication

First, client sneds the request, and recieved reply from the first server.
First server sends the data to all replicas.

From a performance perspective, this means that the system is fast, and is also more
tolerant of network latency.<br>
The system can remain available as long as at least one node is up.<br>
But provide weak durability guarantees: if the first server fails before it sends the
data to any other servers.<br>
Finally, cannot ensure the all nodes in the system always contain the same state.
(Some of them recieved the data, others didn't)

<a id=4.3></a>

### Primary/backup replication

Primary/backup replication (also known as primary copy replication master-slave replication or log shipping) is perhaps the most commonly used replication method, and the most basic algorithm.

Consider the following simple failure scenario (inconsistency) :

* the primary receives a write and sends it to the backup
* the backup persists and ACKs the write
* and then primary fails before sending ACK to the client

The client now assumes that the commit failed, but the backup committed it; if the backup is promoted to primary, it will be incorrect.

<a id=4.4></a>

### Two phase commit (2PC)

To prevent inopportune failures from causing consistency guarantees to be violated; we need to add another round of messaging, which gets us the two phase commit protocol (2PC).
```
[ Coordinator ] -> OK to commit?     [ Peers ]
                <- Yes / No

[ Coordinator ] -> Commit / Rollback [ Peers ]
                <- ACK
```

First phase, Coordinator send the update to all the peers. Each peer process the update
and votes whether commit or abort. When voting to commit, the peers stores the update 
onto a temporary area.<br>
Second phase, the Coordinator decides the outcome and informs every peer about it.
If all peers voted to commit, then the update is taken from the temporary area and made permanent.

2PC is prone to blocking, since a single node failure (participant or coordinator) blocks progress until the node has recovered.
As we learned in the chapter regarding CAP, 2PC is a CA - it is not partition tolerant. <br>

<a id=4.5></a>

### Paxos Algorithm

#### What is network partition.

**network partition**

![image](http://book.mixu.net/distsys/images/system-of-2.png)

#### Majority decisions

Requiring a majority of nodes - rather than all of the nodes - to agree on updates allows a minority of the nodes to be down, or slow, or unreachable due to a network partition.<br>
`(N/2+1)-of-N` nodes are up and accessible, the system can continue to operate.

#### Roles

Consensus algorithms for replication generally opt for having distinct roles for each node.

Having distinct roles doesn't prevent the system from recovering from the failure of leader(or any other role).
Just because the system can reassign the roles after a failure.

Both Paxos and Raft make use of distinct node roles.


#### Epochs

Each period of normal operation in both Paxos and Raft is called an epoch ("term" in Raft).
During each epoch only one node is the designated leader

![epoch](http://book.mixu.net/distsys/images/epoch.png)

After a successful election, the same leader coordinates until the end of the epoch. As shown in the diagram above (from the Raft paper), some elections may fail, causing the epoch to end immediately.

#### Leader changes via duels

All nodes start as followers; one node is elected to be a leader at the start. During normal operation, the leader maintains a heartbeat which allows the followers to detect if the leader fails or becomes partitioned.

When a node detects that a leader has become non-responsive (or, in the initial case, that no leader exists), it switches to an intermediate state (called "candidate" in Raft) where it increments the term/epoch value by one, initiates a leader election and competes to become the new leader.

In order to be elected a leader, a node must receive a majority of the votes. One way to assign votes is to simply assign them on a first-come-first-served basis; this way, a leader will eventually be elected. Adding a random amount of waiting time between attempts at getting elected will reduce the number of nodes that are simultaneously attempting to get elected.

#### Numbered proposals within an epoch

During each epoch, the leader proposes one value at a time to be voted upon. Within each epoch, each proposal is numbered with a unique strictly increasing number. The followers (voters / acceptors) accept the first proposal they receive for a particular proposal number.

#### Normal operation

During normal operation, all proposals go through the leader node. When a client submits a proposal (e.g. an update operation), the leader contacts all nodes in the quorum. If no competing proposals exist (based on the responses from the followers), the leader proposes the value. If a majority of the followers accept the value, then the value is considered to be accepted.

Since it is possible that another node is also attempting to act as a leader, we need to ensure that once a single proposal has been accepted, its value can never change. Otherwise a proposal that has already been accepted might for example be reverted by a competing leader. Lamport states this as:
```
P2: If a proposal with value v is chosen, 
then every higher-numbered proposal that is chosen has value v.
```

This property is the same as 

```
All proposals decide the same final value v
```

Ensuring that this property holds requires that both followers and proposers are constrained by the algorithm from ever changing a value that has been accepted by a majority.

In order to enforce this property, the proposers must first ask the followers for their (highest numbered) accepted proposal and value. If the proposer finds out that a proposal already exists, then it must simply complete this execution of the protocol, rather than making its own proposal. Lamport states this as:

```
P2b. If a proposal with value v is chosen, 
then every higher-numbered proposal issued by any proposer has value v.
```

More specifically:

```
P2c. For any v and n, if a proposal with value v and number n is issued [by a leader], 
then there is a set S consisting of a majority of acceptors [followers] such that either 
(a) no acceptor in S has accepted any proposal numbered less than n, 
or (b) v is the value of the highest-numbered proposal among all proposals 
numbered less than n accepted by the followers in S.
```

This is the core of the Paxos algorithm, as well as algorithms derived from it. The value to be proposed is not chosen until the second phase of the protocol. Proposers must sometimes simply retransmit a previously made decision to ensure safety (e.g. clause b in P2c) until they reach a point where they know that they are free to impose their own proposal value (e.g. clause a).

If multiple previous proposals exist, then the highest-numbered proposal value is proposed. Proposers may only attempt to impose their own value if there are no competing proposals at all.

To ensure that no competing proposals emerge between the time the proposer asks each acceptor about its most recent value, the proposer asks the followers not to accept proposals with lower proposal numbers than the current one.

```
[ Proposer ] -> Prepare(n)                                [ Followers ]
             <- Promise(n; previous proposal number
                and previous value if accepted a
                proposal in the past)

[ Proposer ] -> AcceptRequest(n, own value or the value   [ Followers ]
                associated with the highest proposal number
                reported by the followers)
                <- Accepted(n, value)
```

The prepare stage allows the proposer to learn of any competing or previous proposals. The second phase is where either a new value or a previously accepted value is proposed. In some cases - such as if two proposers are active at the same time (dueling); if messages are lost; or if a majority of the nodes have failed - then no proposal is accepted by a majority. But this is acceptable, since the decision rule for what value to propose converges towards a single value (the one with the highest proposal number in the previous attempt).

Indeed, according to the FLP impossibility result, this is the best we can do: algorithms that solve the consensus problem must either give up safety or liveness when the guarantees regarding bounds on message delivery do not hold. Paxos gives up liveness: it may have to delay decisions indefinitely until a point in time where there are no competing leaders, and a majority of nodes accept a proposal. This is preferable to violating the safety guarantees.

Of course, implementing this algorithm is much harder than it sounds. There are many small concerns which add up to a fairly significant amount of code even in the hands of experts. These are issues such as:

* practical optimizations:
    * practical optimizations:
    * avoiding repeated propose messages when in a stable state where the leader identity does not change
* ensuring that followers and proposers do not lose items in stable storage and that results stored in stable storage are not subtly corrupted (e.g. disk corruption)
* enabling cluster membership to change in a safe manner (e.g. base Paxos depends on the fact that majorities always intersect in one node, which does not hold if the membership can change arbitrarily)
* procedures for bringing a new replica up to date in a safe and efficient manner after a crash, disk loss or when a new node is provisioned
* procedures for snapshotting and garbage collecting the data required to guarantee safety after some reasonable period (e.g. balancing storage requirements and fault tolerance requirements)

<a id=4.6></a>

### Partition-tolerant consensus algorithms: Paxos, Raft, ZAB
#### Paxos
Paxos is one of the most important algorithms when writing strongly consistent partition tolerant replicated systems. It is used in many of Google's systems, including the Chubby lock manager used by BigTable/Megastore, the Google File System as well as Spanner.

The issues mostly relate to the fact that Paxos is described in terms of a single round of consensus decision making, but an actual working implementation usually wants to run multiple rounds of consensus efficiently.

#### ZAB - the Zookeeper Atomic Broadcast protocol

Zookeeper is a system which provides coordination primitives for distributed systems, and is used by many Hadoop-centric distributed systems for coordination (e.g. HBase, Storm, Kafka). Zookeeper is basically the open source community's version of Chubby. Technically speaking atomic broadcast is a problem different from pure consensus, but it still falls under the category of partition tolerant algorithms that ensure strong consistency.

#### Raft
Raft is a recent (2013) addition to this family of algorithms. It is designed to be easier to teach than Paxos, while providing the same guarantees. In particular, the different parts of the algorithm are more clearly separated and the paper also describes a mechanism for cluster membership change. It has recently seen adoption in etcd inspired by ZooKeeper.

<a id=4.7></a>

### Replication methods with strong consistency

####Primary/Backup

* Single, static master
* Replicated log, slaves are not involved in executing operations
* No bounds on replication delay
* Not partition tolerant
* Manual/ad-hoc failover, not fault tolerant, "hot backup"

#### 2PC
* Unanimous vote: commit or abort
* Static master
* 2PC cannot survive simultaneous failure of the coordinator and a node during a commit
* Not partition tolerant, tail latency sensitive

####
* Majority vote
* Dynamic master
* Robust to n/2-1 simultaneous failures as part of protocol
* Less sensitive to tail latency



## Replication: weak consistency model protocols

Perhaps what we want is a system where we can write code that doesn't use expensive coordination, and yet returns a "usable" value. Instead of having a single truth, we will allow different replicas to diverge from each other - both to keep things efficient but also to tolerate partitions - and then try to find a way to deal with the divergence in some manner.

**Eventual consistency with probabilistic guarantees.**
This type of system can detect conflicting writes at some later point, but does not guarantee that the results are equivalent to some correct sequential execution. In other words, conflicting updates will sometimes result in overwriting a newer value with an older one and some anomalies can be expected to occur during normal operation (or during partitions).

**Eventual consistency with strong guarantee**his type of system guarantees that the results converge to a common value equivalent to some correct sequential execution. In other words, such systems do not produce any anomalous results; without any coordination you can build replicas of the same service, and those replicas can communicate in any pattern and receive the updates in any order, and they will eventually agree on the end result as long as they all see the same information.

CRDT's (convergent replicated data types)

CALM (consistency as logical monotonicity)

### Reconciling different operation orders

```
[Clients]   - > [A]

--- Partition ---

[Clients]   - > [B]

--- Partition ---

[Clients]   - > [C]
```

```
[A] \
    --> [merge]
[B] /     |
          |
[C] ----[merge]---> result
```
Another way to think about systems with weak consistency guarantees is to imagine a set of clients sending messages to two replicas in some order. Because there is no coordination protocol that enforces a single total order, the messages can get delivered in different orders at the two replicas:
```
[Clients]  --> [A]  1, 2, 3
[Clients]  --> [B]  2, 3, 1
```

### Amazon's Dynamo

Dynamo is an eventually consistent, highly available key-value store. A key value store is like a large hash table: a client can set values via
 `set(key, value)` and retrieve them by key using `get(key)`. A Dynamo cluster consists of N peer nodes; each node has a set of keys which is it responsible for storing.


Prioritizes availability over consistency.<br>
When a key is read, there is a read reconciliation phase that attempts to reconcile differences between replicas before returning the value back to the client.

```
[ Client ]
    |
( Mapping keys to nodes )
    |
    V
[ Node A ]
    |     \
( Synchronous replication task: minimum durability )
    |        \
[ Node B]  [ Node C ]
    A
    |
( Conflict detection; asynchronous replication task:
  ensuring that partitioned / recovered nodes recover )
    |
    V
[ Node D]
```

### Consistent hashing
Locate where the data should live on the system.

Consistent hashing is a special kind of hashing such that when a hash table is
 resized, only `K/n` keys need to be remapped on average, where `K` is the number of keys, and `n` is the number of slots.

### Partial quorums

The user can choose the number of nodes to write to and read from:

* The user can choose some number W-of-N nodes required for a write to succeed; 
* The user can specify the number of nodes (R-of-N) to be contacted during a read.

`W` and `R` specify the number of nodes that need to be involved to a write or a read. Writing to more nodes makes writes slightly slower but increases the probability that the value is not lost; reading from more nodes increases the probability that the value read is up to date.
The usual recommendation is that `R + W > N`, because this means that the read and write quorums overlap in one node - making it less likely that a stale value is returned.

### Is R + W > N the same as "strong consistency"?

No.
```
 1     2    N/2+1    N/2+2    N
[...] [R]  [R + W]    [W]   [...]
```

This guarantees that a previous write will be seen by a subsequent read. However, this only holds if the nodes in N never change. Hence, Dynamo doesn't qualify, because in Dynamo the cluster membership can change if nodes fail.

Dynamo is designed to be always writable. It has a mechanism which handles node failures by adding a different, unrelated server into the set of nodes responsible for certain keys when the original server is down. This means that the quorums are no longer guaranteed to always overlap.

So calling R + W > N "strongly consistent" is misleading; the guarantee is merely probabilistic - which is not what strong consistency refers to.

### Conflict detection and read repair

When reading a value, the client contacts R of N nodes and asks them for the latest value for a key. It takes all the responses, discards the values that are strictly older (using the vector clock value to detect this). If there is only one unique vector clock + value pair, it returns that. If there are multiple vector clock + value pairs that have been edited concurrently (e.g. are not comparable), then all of those values are returned.

### Replica synchronization: gossip and Merkle trees

Gossip is a probabilistic technique for synchronizing replicas.
Nodes have some probability `p` of attempting to synchronize with each other. Every `t` seconds, each node picks a node to communicate with.

Merkle trees, key idea is that a data store can be hashed at multiple different levels of granularity: a hash representing the whole content, half the keys, a quarter of the keys and so on.




