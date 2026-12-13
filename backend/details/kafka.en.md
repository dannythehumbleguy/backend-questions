[Русский](kafka.md) | English

# Kafka

## Overall architecture

<img src="../images/kafka-1.png" alt="" width="600">

## Topic structure

A **segment** is part of a partition’s log on disk.

An **offset** identifies a record’s position in a partition. The **committed offset** tells a group where to resume after a restart. In Confluent.Kafka, `Commit(result)` for record 42 commits position 43.

<img src="../images/kafka-2.png" alt="" width="600">

## Parallel consumption

A **partition** is an ordered part of a topic. Consumers can read different partitions in parallel. Kafka preserves record order within each partition.

With hash partitioning, identical keys map to the same partition as long as key serialization, the partitioning algorithm and the partition count stay the same. The producer selects a partition for records without a key.

Each partition has a leader that accepts writes. Followers copy its data. If the leader fails, Kafka can elect a new one from the available replicas.

<img src="../images/kafka-3.png" alt="" width="600">

## Producer

The `acks` setting controls which acknowledgements the producer waits for.

- `0` — send without waiting for a response.
- `1` — wait for the leader to append the record to its log.
- `all` — wait for every in-sync replica (ISR) of the partition to acknowledge the write.

With `acks=all`, `min.insync.replicas` sets the minimum ISR size, including the leader.

| ISR size | Result with `min.insync.replicas=2` and `acks=all` |
|---|---|
| 3 | All three must acknowledge |
| 2 | Both must acknowledge |
| 1 | The write fails |

In Confluent.Kafka, `BatchSize` limits bytes per batch, `BatchNumMessages` limits records per batch and `LingerMs` limits how long the producer waits to fill a batch.

## Consumer

A **consumer group** is a set of consumers that share the work of reading a topic. Kafka assigns each partition to one consumer in the group at a time. One consumer can read several partitions.

### Manual offset commits

**At-most-once** commits the offset first. A crash after the commit can lose the record.

```csharp
var result = consumer.Consume(cancellationToken);
consumer.Commit(result);
Process(result);
```

**At-least-once** commits after successful processing. A crash before the commit can cause the record to be processed again.

```csharp
var result = consumer.Consume(cancellationToken);
Process(result);
consumer.Commit(result);
```

`Consume` advances the read position before processing. If the loop skips a failure at offset 11 and commits record 12 in the same partition, the group resumes at 13. Retry record 11 or stop consuming that partition.

### Background commits

```csharp
// EnableAutoCommit = true, EnableAutoOffsetStore = false
var result = consumer.Consume(cancellationToken);
Process(result);
consumer.StoreOffset(result);
```

`StoreOffset` stores the position locally. The client sends it to the broker at the interval set by `AutoCommitIntervalMs`.

## Advantages

- Persistent data stored on disk.
- High throughput and efficient network processing.
- Independent processing pipelines.
- Ability to replay events.
- Flexible usage thanks to a simple model.

## Limitations

- Delayed messages.
- Dead-letter queues.
- AMQP / MQTT.
- Priority queues.
