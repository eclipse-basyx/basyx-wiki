# Events and Reconfiguration

Changes to an AIMC, or to an AID it uses, take effect without a restart. DataLink restarts only the mappings that a change affects.

## Event Sources

DataLink follows the CloudEvents that BaSyx Go publishes when a submodel is created, updated or deleted. `events.source` selects where they come from:

| `events.source` | Where DataLink reads the events | BaSyx Go setting |
|---|---|---|
| `feed` | the event feed `GET /events` of `events.feed.url`, every `events.feed.interval` | `BASYX_EVENTING_FEED_ENABLED=true` |
| `mqtt` | `{topicPrefix}/submodelrepository/submodel/+` on the broker | `BASYX_EVENTING_SINKS=mqtt` with eventing and the outbox enabled |
| `amqp` | a queue of DataLink's own, bound to BaSyx Go's exchange | `BASYX_EVENTING_SINKS=amqp` |
| `kafka` | all partitions of the topic, `basyx.events` by default | `BASYX_EVENTING_SINKS=kafka` |
| `none` | no events, only the periodic resync (the default); mappings that write to devices from AAS sources are invalid | |

```yaml
events:
  source: feed
  feed:
    url: https://aas.example.com   # API base of the BaSyx Go service
    interval: 2s
  resync: 10m
```

The brokers take TLS with their own CA and a client certificate (`ca`, `certificate`, `key`), and a user name and password as secrets. Kafka takes SASL `PLAIN`, `SCRAM-SHA-256` or `SCRAM-SHA-512`. [Scenarios](./scenarios.md#events) has an example for each broker.

With AMQP, consumers of one queue share its messages. Create a queue for DataLink, bind it to the exchange BaSyx Go publishes to and give DataLink read access to it.

With registries, set `events.feed.url` to the BaSyx Go service whose feed DataLink reads. BaSyx Go's registries publish no events, so a changed descriptor takes effect at the next resync.

## Resync

A full rediscovery runs every `events.resync`, 10 minutes by default. It catches lost events and changes in the registries. Without an event source, changes wait for the next resync.

`POST /reload` of the admin API starts a full discovery at once.

## Applying a Change

```mermaid
sequenceDiagram
  participant S as BaSyx Studio
  participant G as BaSyx Go
  participant D as DataLink
  S->>G: save the AIMC
  G-->>D: event submodel updated (feed, MQTT, AMQP or Kafka)
  Note over D: collect events for 500 ms
  D->>G: read the AIMC and the AIDs it uses
  Note over D: compile, compare with the running mappings
  D->>D: restart changed mappings, keep the others
```


DataLink collects events for 500 ms after the first one and applies them together, since one save in BaSyx Studio can produce several events. It recompiles each affected AIMC once and compares the result with the running mappings. Mappings that did not change keep running. Changed mappings restart, and removed mappings stop. A deleted AIMC stops its mappings.

Updates of sink submodels, such as DataLink's own writes, restart nothing. A change in place to an AAS source or a sink, such as a renamed element or a new value type, is picked up at the next resync.

If an AAS server can not be read during a discovery, the running mappings that need it keep running, and DataLink retries the discovery with a backoff from 1 s up to `events.resync`.

## Next

[Scenarios](./scenarios.md#events) has a configuration for each broker. With several replicas, read [Scaling and Failover](./scaling.md).
