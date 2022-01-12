# Design Concepts
## Web Protocols
## [Load Balancers](https://github.com/dpkcode/SystemDesign/wiki/Load-Balancers)

## Content Delivery Networks
Geographically distributed group of servers which work together to provide fast delivery of Internet content primarily assets like HTML pages, javascript files, stylesheets, images, and videos. CDN will place servers at the exchange points between different networks.
These Internet exchange points (IXPs) are the primary locations where different Internet providers connect in order to provide each other access to traffic originating on their different networks. Reliability(availability), Redundancy, reduced latency primary advt.

## APIs

## [Consistent Hashing](https://www.acodersjourney.com/system-design-interview-consistent-hashing/)

## CAP Theorem
C-Consistency : Every read receives the most recent write or an error.

A-Availability: Every request receives a (non-error) response, without the guarantee that it contains the most recent write.

P-Partition Tolerance: The system continues to operate despite an arbitrary number of messages being dropped (or delayed) by the network between nodes.

When a network partition(division of network into relatively independent subnets) failure happens, it must be decided whether to cancel the operation and thus decrease the availability but ensure consistency or to proceed with the operation and thus provide availability but risk inconsistency. Thus, if there is a network partition, one has to choose between consistency and availability.

Theorem states out of these three any distributed data store can only provide two
The choice is between consistency and availability only when a network partition or failure happens. When there is no network failure, both availability and consistency can be satisfied

## Caching Strategies
## SQL vs. NoSQL
## Replication
## Database Sharding
## Asynchronous Processing
## How Do Computers Handle Memory Management?
## Encryption
## Authentication and Authorization
## Cloud Architecture
## Reliability Strategies
## Availability Strategies