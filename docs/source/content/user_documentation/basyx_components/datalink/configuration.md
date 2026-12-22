# Configuration

DataLink reads one YAML file, given with `-config`. The file is read at startup, so a change needs a restart. `POST /reload` of the admin API runs a full discovery but does not read the file again.

Each scalar setting can be overridden by an environment variable with the prefix `DATALINK_`, such as `DATALINK_POLLING_DEFAULT=5s` for `polling.default`. Lists such as the allowlist and the credential bindings can only be set in the file.

## Secrets

Every secret in the file is an object with one of three sources:

```yaml
password: { env: PM200_PASSWORD }                       # an environment variable
password: { file: /run/secrets/pm200-password }         # a file, such as a mounted Kubernetes secret
password: { vault: { path: datalink/pm-200, key: password } }   # a field in HashiCorp Vault or OpenBao
```

The [security](./security.md) page describes when secrets are read again.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `aas.submodelRepository` | | The submodel repository that holds the AIMC submodels. |
| `aas.aasRegistry`, `aas.submodelRegistry` | | The registries to find the AIMC submodels through, instead of a repository. One of them is enough. |
| `aas.origins` | the origins of the registries | The origins DataLink may call and send its AAS credentials to. |
| `aas.tls.ca` | the system's CAs | PEM file of the CAs for the AAS servers, the event feed and the identity provider. |
| `aas.tls.certificate`, `aas.tls.key` | | A client certificate for mutual TLS. |
| `aas.auth.oidc` | | OIDC client credentials toward the AAS servers, see [security](./security.md). |
| `aas.writes.maxPerSecond` | `50` | Writes per second of this replica, to all AAS servers together. At most 10000. |
| `aas.writes.queues` | none | Mappings that write every value in the order of arrival instead of only the latest, each with the size of its queue, such as `"urn:example:aimc#0": 1024`. The key is the AIMC ID and the position of the mapping. A full queue drops incoming values. See [ordered delivery](https://github.com/eclipse-basyx/basyx-datalink/blob/main/docs/design.md#ordered-delivery-to-aas-properties). Needs DataLink 0.4.0 or later. |
| `polling.default` | `10s` | The polling interval when neither the source nor the mapping sets one. |
| `polling.minimum` | `100ms` | Lower intervals from AIMC content are raised to this. |
| `allowlist` | empty | The networks and hosts DataLink may connect to for assets. Empty denies all. |
| `devices.can` | empty | [CAN routes](./protocols.md#choose-the-bus) by AID, interface and identifier. Set `gateway` for socketcand over TCP. |
| `devices.bacnet` | | Optional map from BACnet device instances or `.this` to a host and optional UDP port. The [example](./scenarios.md#read-a-bacnet-temperature) also sets the allowlist. |
| `devices.mqtt.ca` | the system's CAs | PEM file of the CAs to trust for brokers with an `mqtts` base, see [MQTT over TLS](./security.md#mqtt-over-tls). Needs DataLink 0.4.0 or later. |
| `devices.mqtt.certificates` | empty | Client certificates for such brokers, each with `origin`, `certificate` and `key`. |
| `credentials` | | Device credentials, bound to an AID interface, a security scheme and an origin. A binding has a `username` and a `password`, or a `key` for a `psk` scheme, such as SNMP's community string, not both. |
| `vault` | | The Vault or OpenBao server for secrets with `vault`. |
| `opcua.certificate`, `opcua.key`, `opcua.trust` | | DataLink's OPC UA application certificate, its RSA key and the server certificates and CAs to trust. |
| `devices.writes.maxPerSecond` | `10` | Writes per second to each device endpoint, per replica, at most 10000, see [writing to assets](./writing.md). |
| `devices.writes.allow` | empty | The AID interfaces DataLink may write to, with the device's origin, the properties and the source submodels. Empty turns writes off. |
| `events.source` | `none` | `feed`, `mqtt`, `amqp`, `kafka` or `none`, see [events and reconfiguration](./reconfiguration.md). |
| `events.feed.url`, `events.feed.interval` | interval `2s` | The BaSyx Go service whose event feed DataLink polls. |
| `events.mqtt`, `events.amqp`, `events.kafka` | | The broker BaSyx Go publishes its events to. |
| `events.resync` | `10m` | The interval of a full rediscovery. |
| `lua.timeout` | `100ms` | The time limit of one transformation. |
| `lua.callStackSize` | `256` | The call depth of a transformation. |
| `lua.registryMaxSize` | `65536` | The size of the Lua value stack. |
| `lua.memoryLimitMiB` | `128` | The memory one transformation can take, from 16 to 2048, see [Memory](./transformations.md#memory). Needs DataLink 0.4.0 or later. |
| `lua.workers` | the number of CPUs, at most 4; a CPU limit below 2 counts as 2 | How many transformations run at the same time, each in a process of its own, from 1 to 64. Needs DataLink 0.4.0 or later. |
| `admin.listen` | `:8081` | The address of the admin API. `""` turns it off, the probes included. |
| `admin.oidc` | | The OIDC issuer whose tokens the admin API accepts. |
| `admin.token` | | A static admin token with every role, instead of `admin.oidc`. |
| `replicas.lease` | `none` | `kubernetes` lets replicas share the AIMCs, see [scaling](./scaling.md). |
| `replicas.group` | `datalink` | The name of the replicas that share the AIMCs. |
| `metrics.listen` | `""` (off) | The address of `GET /metrics` for Prometheus. |
| `traces.endpoint` | `""` (off) | The OTLP/HTTP URL of the trace collector. |

Set either the registries or `aas.submodelRepository`, not both.

## Example

A larger example. It is a sketch of the options, not a setup to copy as a whole: you need only the parts that fit your installation.

```yaml
aas:
  aasRegistry: https://aas.example.com/aas-registry
  submodelRegistry: https://aas.example.com/sm-registry
  origins:
    - https://aas.example.com
  auth:
    oidc:
      tokenUrl: https://login.example.com/realms/basyx/protocol/openid-connect/token
      clientId: datalink
      clientSecret:
        file: /run/secrets/datalink-client-secret
  writes:
    maxPerSecond: 50

polling:
  default: 10s
  minimum: 100ms

allowlist:
  - 10.20.0.0/16
  - host: broker.plant.example.com
    ports: [8883]

credentials:
  - aid: urn:example:sm:pm-200:aid
    interface: InterfaceHTTP
    scheme: basic_sc
    origin: http://pm-200.plant.example.com:8080
    username: { env: PM200_USER }
    password: { file: /run/secrets/pm200-password }
  - aid: urn:example:sm:switch-7:aid
    interface: InterfaceSNMP
    scheme: psk_sc
    origin: snmp://switch-7.plant.example.com
    key: { env: SWITCH7_COMMUNITY }   # the community string of a psk scheme

opcua:
  certificate: /etc/datalink/opcua.crt
  key: /etc/datalink/opcua.key
  trust: /etc/datalink/opcua-trust.pem

events:
  source: feed
  feed:
    url: https://aas.example.com
    interval: 2s
  resync: 10m

admin:
  listen: :8081
  oidc:
    issuer: https://keycloak.example.com/realms/basyx
    audience: datalink
    rolesClaim: realm_access.roles

replicas:
  lease: kubernetes
  group: datalink

metrics:
  listen: :9090
traces:
  endpoint: http://collector:4318/v1/traces
```

The full annotated example, with the options for Vault, mutual TLS and the brokers, is in the [configuration section of the design document](https://github.com/eclipse-basyx/basyx-datalink/blob/main/docs/design.md#configuration).

## Discovery

With one repository, DataLink lists the submodels with the AIMC semantic ID and reads each one. With registries, DataLink lists the descriptors, keeps those with the AIMC semantic ID and reads each submodel at the endpoint of its descriptor. DataLink calls a descriptor's endpoint only if its origin is in `aas.origins`.

BaSyx Go writes the descriptors in shells without the semantic ID. With only an AAS registry, DataLink finds no AIMC in BaSyx Go's descriptors and logs a warning, so also configure the submodel registry.

AIMC 1.0 submodels are reported as unsupported and not run. BaSyx Studio converts AIMC 1.0 to 2.0.

## Next

See [Scenarios](./scenarios.md) for complete configurations of common setups, and [Security](./security.md) for the allowlist, credentials and secrets.
