# Distributed System Overview

[Link](#http://book.mixu.net/distsys/index.html)

* [Basics : Distributed systems at a high level](#1)
    * [What we want to achieve: Scalability and other good things.](#1.1)
    * [What prevents us from achieving good things?](#1.2)
    * [Abstractions and models](#1.3)
    * [Design techniques: partition and replicate](#1.4)
    * [Partitioning](#1.5)
    * [Replication](#1.6)
* [Up and down the level of abstraction](#2)
    * [A system model](#2.1)
    * [Communication links in our system model](#2.2)
    * [Timing / ordering assumptions](#2.3)
    * [The consensus problem](#2.4)
    * [The FLP impossibility result](#2.5)
    * [The CAP theorem](#2.6)
    * [Strong consistency vs. other consistency models](#2.7)
    * [Client-centric consistency models](#2.8)
* [Time and order](#3)
    * [Total and partial order](#3.1)
    * [What is time?](#3.2)
    * [Time with a "global-clock" assumption](#3.3)
    * [Time with a "Local-clock" assumption](#3.4)
    * [Time with a "No-clock" assumption](#3.5)
    * [How is time used in a distributed system?](#3.6)
    * [Failure detectors (time for cutoff)](#3.7)
    * [Time, order and performance](#3.8)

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


 