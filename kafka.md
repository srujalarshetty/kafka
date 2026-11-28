
# Apache Kafka — Short Notes

## Introduction
Apache Kafka is a distributed event streaming platform used for asynchronous communication between services, real-time data processing, and handling high-volume data streams.

## Why Kafka?
Without Kafka, microservices communicate directly, leading to:
- Tight coupling
- Synchronous dependencies
- Cascading failures
- Scalability issues
- Potential data loss

Kafka acts as an intermediary, allowing services to communicate independently through events.

## Core Concepts

| Concept | Meaning |
|---|---|
| Producer | Sends events to Kafka |
| Consumer | Reads and processes events |
| Topic | Logical category for events |
| Partition | Divides a topic for parallel processing and scalability |
| Broker | Kafka server that stores and serves data |
| Consumer Group | Multiple consumers working together to process events |
| Offset | Position of a record in a partition |
| Replication | Copies data across brokers for fault tolerance |
| Retention | Duration for which Kafka stores events |
| Kafka Streams | Library for real-time stream processing |
| KRaft | Built-in Kafka cluster coordination and metadata management |

## How Kafka Works

```text
Producer
   |
   v
Kafka Topic
   |
   v
Partitions (distributed across brokers)
   |
   v
Consumer Group
   |
   v
Process Events
```

1. A producer generates an event.
2. The event is published to a Kafka topic.
3. Kafka stores the event in a partition.
4. Consumers subscribe to topics.
5. Consumers read and process events.
6. Consumer offsets track processing progress.

## Key Features

- Asynchronous communication
- High throughput
- Horizontal scalability
- Fault tolerance through replication
- Event replay using offsets
- Real-time stream processing
- Decoupled microservices

## Kafka vs Database

- **Database:** Stores the current state of application data.
- **Kafka:** Stores and distributes events representing changes that occurred.

Kafka is not a replacement for a traditional database.

## Kafka vs Traditional Message Queue

Traditional queues often remove messages after consumption, whereas Kafka retains events according to its retention policy, allowing consumers to replay them.

## Example

When an order is placed, Kafka publishes an `OrderCreated` event.

```text
                Order Service
                     |
                     v
              OrderCreated Event
                     |
                     v
                   Kafka
              /      |       \
             v       v        v
        Inventory  Payment  Notification
         Service   Service   Service
```

Each service independently consumes the event and performs its respective task.

## Important Points

- Kafka guarantees ordering **within a partition**, not across all partitions of a topic.
- Consumer groups enable parallel processing.
- Multiple consumer groups can independently consume the same topic.
- Events are retained based on retention policies, not simply deleted after consumption.
- Kafka uses brokers to store and distribute data.
- KRaft eliminates the need for ZooKeeper in modern Kafka architectures.

## Summary

Apache Kafka is a distributed event streaming platform that enables services to communicate asynchronously through events. It provides scalability through partitions, parallel processing through consumer groups, fault tolerance through replication, and replayability through persistent event storage.
