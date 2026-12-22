# Scenarios

Each section solves one task with the parts of the configuration and the AID that change. They build on [Connect Your First Asset](./first_asset.md). The snippets are partial configurations. Add them to your `datalink.yaml`, or to `datalink.config` with the Helm chart, and restart DataLink.

## Devices

### Read an HTTP device with a password

In the AID, the interface's endpoint is the device's base URL, such as `http://10.20.1.15:8080/api/`, and its security scheme is `basic_sc`. Each property's path is relative to it, such as `measurements/voltage/l1`, read with `GET`.

```yaml
allowlist:
  - host: 10.20.1.15
    ports: [8080]

credentials:
  - aid: urn:example:sm:pm-200:aid
    interface: InterfaceHTTP
    scheme: basic_sc
    origin: http://10.20.1.15:8080
    username: { env: PM200_USER }
    password: { file: /run/secrets/pm200-password }
```

DataLink reads the password for each request and sends it only to `origin`. Properties with the same request (URL, form and credential) and the same interval share it, so three values of one JSON response cost one request per interval.

### Subscribe to an MQTT broker

The endpoint is `mqtt://broker.plant.local:1883` and each property names its topic, such as `plant/line1/power`. For a broker with TLS, use `mqtts://broker.plant.local` as the endpoint, port `8883` in the allowlist and `mqtts://broker.plant.local` as the `origin` below, and set up [the certificates](./security.md#mqtt-over-tls). This needs a DataLink version after 0.3.0. WebSocket is not supported. With a user name and password, the interface needs a `basic_sc` scheme and a binding:

```yaml
allowlist:
  - host: broker.plant.local
    ports: [1883]

credentials:
  - aid: urn:example:sm:line1:aid
    interface: InterfaceMQTT
    scheme: basic_sc
    origin: mqtt://broker.plant.local:1883
    username: { env: BROKER_USER }
    password: { env: BROKER_PASSWORD }
```

Use one topic per property. Wildcards `+` and `#` are not allowed in a property. To find topics, use *Browse* in Studio or `POST /browse` with a `filter`. Studio offers *Browse* for an `mqtts` endpoint since [#375](https://github.com/eclipse-basyx/basyx-studio/pull/375). DataLink listens for 5 seconds and lists the topics it got messages on. A `base` connects without credentials, apart from a client certificate in `devices.mqtt.certificates` for that broker. For a broker with a password, give the saved interface as a model reference instead, so DataLink uses the bound credential:

```bash
curl -H "Authorization: Bearer $TOKEN" -d '{
  "interface": {"type": "ModelReference", "keys": [
    {"type": "Submodel", "value": "urn:example:sm:line1:aid"},
    {"type": "SubmodelElementCollection", "value": "InterfaceMQTT"}]},
  "filter": "plant/#"}' http://localhost:8095/browse
```

### Read Modbus TCP registers

The endpoint is `modbus+tcp://10.20.1.30:502/1/`, where `1` is the unit ID. Each property names a register with its quantity, such as `40001?quantity=2`, and the function `readHoldingRegisters`. With the payload type `float`, DataLink reads two registers and decodes them as a 32 bit float. Studio can import a register list as CSV.

```yaml
allowlist:
  - host: 10.20.1.30
    ports: [502]
```

Modbus has no security, so the interface uses a `nosec` scheme. Byte and word order are `modv_mostSignificantByte` and `modv_mostSignificantWord`, both `true` by default. [Protocols](./protocols.md#modbus-tcp) lists the types and register counts.

### Read a BACnet temperature

Use DataLink 0.3.0 or later for [BACnet/IP](./protocols.md#bacnet-over-ip). Earlier versions reject `devices.bacnet`. In Studio, use a build with the [BACnet editor changes](https://github.com/eclipse-basyx/basyx-studio/pull/356).

A controller at `heater.local` reports the room temperature on analog input 1. Its BACnet device instance is 1234. Add the peer and allow its UDP port in `datalink.yaml`.

```yaml
allowlist:
  - host: heater.local
    ports: [47808]
devices:
  bacnet:
    "1234": heater.local:47808
```

1. In Studio, add a BACnet interface with base `bacnet://1234` and security `nosec`.
2. Add a property `RoomTemperature` of type `number`. Set the href to `/0,1/85`, `bacv_useService` to `ReadProperty` and `bacv_hasDataType` to `Real`.
3. Save the description. If Studio is bound to DataLink, check the temperature with *Read once*. Map the temperature to a numeric AAS Property as in [Connect Your First Asset](./first_asset.md), save the mapping and check the value in the AAS.
4. If the controller supports change-of-value notifications, choose `SubscribeCOV` and save the description to use them instead of polling.

### Read an SNMP agent

The endpoint is `snmp://switch-7.plant.example.com`, port 161 by default. Each property's `href` is an OID, such as `1.3.6.1.2.1.1.3.0` for the agent's uptime, of type `integer`. The interface's security is a `psk` scheme, and DataLink takes the community string from the credential binding:

```yaml
allowlist:
  - host: switch-7.plant.example.com
    ports: [161]

credentials:
  - aid: urn:example:sm:switch-7:aid
    interface: InterfaceSNMP
    scheme: psk_sc                       # the name of the scheme in the AID
    origin: snmp://switch-7.plant.example.com
    key: { env: SWITCH7_COMMUNITY }
```

DataLink uses SNMPv2c unless the form's `snmpv_version`, or without it the endpoint's `protocolVersion`, says `SNMPv1`. With a `nosec` scheme, it sends the community `public`. [Protocols](./protocols.md#snmp) lists the types and how they are read.

### Read an IO-Link device

DataLink reads an IO-Link device through the REST API of its IO-Link master. The endpoint is `iolink.http://master-3.plant.example.com`, and each property's `href` names the device on the master, such as `/iolink/v1/devices/master1port2` for the device on port 2. The example is a distance sensor with 4 bytes of input process data. Each property's form says where its datapoint is:

| Property | `type` | Form |
|---|---|---|
| `Distance` | `integer` | `iolv_type` `UInteger16`, `iolv_byteOffset` 0 |
| `Status` | `string` | `iolv_type` `UIntegerT`, `iolv_byteOffset` 2, `iolv_byteLength` 1, `iolv_bitOffset` 0, `iolv_bitLength` 2, and `iolv_enumeratedValues` with the `iolv_encodedPayload` 0, 1 and 2 and the `iolv_decodedPayload` `OK`, `Maintenance` and `Out of range` |
| `Switching` | `boolean` | `iolv_type` `BooleanT`, `iolv_byteOffset` 3, `iolv_byteLength` 1, `iolv_bitOffset` 0 |

If the master answers with the bytes `[1, 44, 1, 1]`, DataLink reads `Distance` 300 from the first two bytes, `Status` `Maintenance` from the two lowest bits of the third byte, and `Switching` `true` from the lowest bit of the fourth. Byte offsets count from the first byte of the payload, and bit offsets from the least significant bit of the selected bytes. Instead of three properties, one property with `iolv_type` `complex` can read the same datapoints as nested properties, each with an entry of the form's `iolv_payloadMapping`. Either way, properties with the same polling interval share one request to the master.

```yaml
allowlist:
  - host: master-3.plant.example.com
    ports: [80]
```

The master is reached over `http`, so a credential binding for a `basic` scheme, and an entry of `devices.writes.allow`, name it as `http://master-3.plant.example.com`. [Protocols](./protocols.md#io-link) lists the types and how they are read, and [writing to assets](./writing.md) how to write process data or a parameter.

### Connect to a secured OPC UA server

The interface's security has a secure channel (`uav_channelsec`) with the mode `SignAndEncrypt` and the policy `Basic256Sha256`, and a user authentication (`uav_authentication`) with the token type `username`. DataLink needs its own application certificate, the server's certificate and the user's password:

```yaml
allowlist:
  - host: plc.plant.local
    ports: [4840]

opcua:
  certificate: /etc/datalink/opcua.crt   # with DataLink's application URI as URI SAN
  key: /etc/datalink/opcua.key           # RSA key
  trust: /etc/datalink/opcua-trust.pem   # the server's certificate or its CA

credentials:
  - aid: urn:example:sm:plc:aid
    interface: InterfaceOPCUA
    scheme: uav_authentication_sc        # the name of the scheme in the AID
    origin: opc.tcp://plc.plant.local:4840
    username: { env: PLC_USER }
    password: { file: /run/secrets/plc-password }
```

Make the server trust DataLink's certificate. The server's certificate must name the host DataLink connects to, here `plc.plant.local`. A user name login is refused over a channel without encryption.

### Map one AAS element to another

A source does not have to be a device. Pick any element of any shell as a source in Studio, such as a setpoint in another submodel. DataLink reads it with `GET .../$value` at the mapping's polling interval and runs the mapping like any other. It needs read access to that submodel.

## AAS Servers

### Find AIMCs through registries

When the shells and submodels are spread over several repositories, point DataLink at the registries instead of one repository. Remove `aas.submodelRepository`: DataLink refuses both at once.

```yaml
aas:
  aasRegistry: https://aas.example.com/aas-registry
  submodelRegistry: https://aas.example.com/sm-registry
  origins:
    - https://aas.example.com
    - https://plant-b.example.com

events:
  source: feed
  feed:
    url: https://aas.example.com   # the BaSyx Go service whose feed DataLink reads
```

DataLink calls a descriptor's endpoint only if its origin is in `aas.origins`, by default the origins of the registries. Configure the submodel registry: BaSyx Go writes the descriptors in shells without semantic IDs, so with only an AAS registry DataLink finds no AIMC.

### Authenticate with a client key instead of a secret

```yaml
aas:
  auth:
    oidc:
      tokenUrl: https://login.example.com/realms/basyx/protocol/openid-connect/token
      clientId: datalink
      clientKey: { file: /run/secrets/datalink-key.pem }   # RSA or P-256 key
      keyId: datalink-1
      assertionAudience: https://login.example.com/realms/basyx   # Keycloak 26
```

Register the client at the identity provider for `private_key_jwt` with the public key. Entra ID needs a certificate thumbprint that DataLink does not send yet, so use a client secret there. For Auth0 or ADFS, set `scopes`, `audience` or `resource` as the provider asks. [Security](./security.md#aas-servers) lists the options.

### Authenticate with a client certificate

```yaml
aas:
  tls:
    ca: /etc/datalink/aas-ca.pem          # must also hold the identity provider's CA
    certificate: /etc/datalink/tls/tls.crt
    key: /etc/datalink/tls/tls.key
  auth:
    oidc:
      tokenUrl: https://login.example.com/realms/basyx/protocol/openid-connect/token
      clientId: datalink                   # no secret or key: the certificate authenticates
```

DataLink reads the certificate again for each connection, so a certificate that cert-manager renews is used from the next connection on. Where a gateway checks that tokens are bound to the certificate, restart DataLink after a renewal. BaSyx Go serves plain HTTP, so terminate mutual TLS at the ingress in front of it.

## Events

### Follow an MQTT broker

BaSyx Go publishes to a broker with `eventing.enabled: true`, `eventing.outboxEnabled: true` and the broker in `eventing.sinks`. See [eventing in BaSyx Go](../go/common/eventing.md).

For MQTT:

```yaml
events:
  source: mqtt
  mqtt:
    broker: mqtts://broker.example.com
    topicPrefix: basyx
    username: { env: DATALINK_MQTT_USER }
    password: { file: /run/secrets/datalink-mqtt-password }
```

Leave out `clientId`. DataLink then picks a random one, which several replicas need.

### Follow Kafka

```yaml
events:
  source: kafka
  kafka:
    brokers: [kafka-1.example.com:9093, kafka-2.example.com:9093]
    topic: basyx.events
    tls: true
    sasl: SCRAM-SHA-512
    username: { env: DATALINK_KAFKA_USER }
    password: { file: /run/secrets/datalink-kafka-password }
```

DataLink reads all partitions without a consumer group, so every replica gets every event. The topic must not be compacted or written in transactions.

### Follow RabbitMQ over AMQP

```yaml
events:
  source: amqp
  amqp:
    broker: amqps://rabbitmq.example.com
    address: /queues/datalink.events
    username: { env: DATALINK_AMQP_USER }
    password: { file: /run/secrets/datalink-amqp-password }
```

Create the queue `datalink.events`, bind it to the exchange BaSyx Go publishes to and give DataLink read access to the queue. AMQP works only with one replica.

## Operations

### Collect metrics and traces

```yaml
metrics:
  listen: :9090
traces:
  endpoint: http://otel-collector:4318/v1/traces
```

Scrape `GET /metrics` on port 9090. Keep that port inside the cluster, since it needs no token. [Admin API and Observability](./observability.md) lists the metrics.

### Rediscover the mappings

DataLink retries failing devices on its own, with a backoff up to 30 seconds. A change in place to a source or sink element is picked up at the next resync. To run a full discovery at once:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" http://localhost:8095/reload
```

The call answers 202 and does not wait. It acts on the replica that answers, and mappings that did not change keep running. It needs the role `datalink-operator`, or the static admin token.
