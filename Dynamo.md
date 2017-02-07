[**Dynamo: Amazon’s Highly Available Key-value Store**](https://drive.google.com/file/d/0B_x_malbV1pXUXgtdWp5WEJScUU/view?usp=sharing)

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

* ***incremental scalability***: Scale out one storage host ("node")
* ***Symmetry***: Every node should have the same set of responsibility. 
Symmetry simplifies the process of system provisioning and maintenance.
* ***Decentralization***: Peer-to-peer over centralized control. 
* ***Heterogeneity***: Proportional capabilities of the individual servers. 
Adding new nodes with higher capacity without having to upgrade all hosts at once. (All notes are independent)


    