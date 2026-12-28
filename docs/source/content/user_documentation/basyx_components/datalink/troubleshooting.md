# Troubleshooting

Start with the state of the mapping. It names the problem in most cases. `GET /mappings` needs a token with the role `datalink-viewer`, or the static admin token. The address depends on your setup:

```bash
# PM-200 demo
curl -H "Authorization: Bearer pm200-demo-admin-token" http://localhost:18081/mappings
# starter kit
curl -H "Authorization: Bearer $(cat datalink/admin-token)" http://localhost:8095/mappings
# Kubernetes: forward the Service port first
kubectl port-forward svc/<release>-datalink 8081:8081
curl -H "Authorization: Bearer $TOKEN" http://localhost:8081/mappings
```

Without an admin token or OIDC, the admin API serves only the probes, and the log is the only source.

```mermaid
flowchart LR
  start{Listed in /mappings?} -- no --> notfound[The mapping is missing]
  start -- yes --> state{state}
  state -- starting --> starting[No source has delivered a value yet]
  state -- invalid --> invalid[The mapping is invalid]
  state -- degraded --> degraded[A source has no value]
  state -- failing --> failing[An evaluation or a write fails]
  state -- running --> running[Values do not change in the AAS]
```

DataLink logs each change of a mapping's state with its error as JSON. With Docker Compose, read it with `docker compose logs datalink`. With Kubernetes, use `kubectl logs -l app.kubernetes.io/component=datalink`.

## The mapping is missing

* The AIMC is not saved yet.
* DataLink reads another server. Check `aas.submodelRepository`, or the registries and `aas.origins`.
* With only `aas.aasRegistry` set, DataLink finds no AIMC in BaSyx Go's descriptors. Also set `aas.submodelRegistry`.
* Without an event source, DataLink sees new AIMCs only at the next resync, every `events.resync`. Run `POST /reload` or set `events.source`.
* With several replicas, `GET /mappings` lists only the mappings of the replica that answered. Ask each pod.
* With access control on the AAS, DataLink's identity can not read the AIMC.

## No source has delivered a value yet

The state `starting` lasts until the first evaluation. An MQTT source waits for the next message on its topic, unless the broker has a retained one. A polled source delivers its first value within one polling interval.

## The mapping is invalid

The answer of `GET /mappings` has the findings. Common ones:

| Finding is about | Fix |
|---|---|
| a reference that does not resolve | the source or target was deleted or renamed. Pick it again in Studio. |
| a sink that is no Property | DataLink writes only to `Property` elements of the AAS, or to device properties. Use a Property as target. |
| `devices.can` or no CAN frame | Match the AID, interface idShort and hexadecimal ID to the [route](./protocols.md#choose-the-bus). Check that the bus is up and transmitting, including standard versus extended ID and Classical versus FD. For a gateway check the allowed host and port, daemon bus list and outbound TCP access. |
| a binding, method, control packet, `snmpv_pduType` or `iolv_accessRights` | the interface is not HTTP, MTConnect, MQTT, Modbus, [CAN](./protocols.md#can), [EtherNet/IP](./protocols.md#ethernetip), [Siemens S7](./protocols.md#siemens-s7), OPC UA, BACnet/IP, SNMP or IO-Link, or the form does not fit the use: a source's form must read, a device sink's form must write. An IO-Link sink needs `iolv_accessRights` `W`, `WO` or `RW`; without it, the property counts as `R`. |
| `htv_headers`, a topic filter, `nsu=`, SNMPv3, `iolink.profinet` or `iolv_referenceToCondition` | not supported, see [Limits](./limits.md#protocols-and-submodels) |
| a security scheme | the scheme is missing in `securityDefinitions`, or the login is not supported. A user name login on OPC UA needs `SignAndEncrypt`. SNMP takes one `psk` scheme or `nosec`; define a separate write community's scheme in `securityDefinitions` and refer to it from the `security` of the writing form, not from the endpoint's `security`. |
| `devices.bacnet` has no address | Add the device instance or `.this` to [the address map](./scenarios.md#read-a-bacnet-temperature) and allow its peer. |
| `bacv_useService` or `bacv_hasDataType` | Check the [service and wire type](./protocols.md#bacnet-over-ip). For writes select `WriteProperty` and a scalar type. |
| `iolv_type`, an offset, `iolv_enumeratedValues` or `iolv_payloadMapping` | the IO-Link form has no `iolv_type` or one DataLink does not know, the bits do not fit their bytes, the property's `type` does not fit the datapoint, an encoded payload is no number or a number or text appears twice, a nested property has no entry in `iolv_payloadMapping`, or a sink's form has an `iolv_byteOffset` other than 0 or bit terms, see [Protocols](./protocols.md#io-link) |
| Lua | the code does not compile in Lua 5.1, or is larger than 64 KiB |
| AIMC 1.0 | the AIMC has the semantic ID of version 1.0. Convert it to 2.0 in Studio. |
| `SourceId` or `SinkId` | IDs are empty or repeated, or without a transformation they do not pair one to one |
| `devices.writes.allow` | the written interface, its origin, the property or a source's submodel is missing from the allowlist, see [writing to assets](./writing.md#allowing-writes) |
| `events.source` | a mapping that writes to devices from AAS sources needs update events, see [Reconfiguration](./reconfiguration.md) |
| `orderRelevant` | two sinks write the same property, register, node, BACnet property, SNMP object or IO-Link process data or parameter, which needs *Write in order* |
| a loop | the mapping's sinks lead back to its sources through the AIMC's mappings |

## A source has no value

The state `degraded` means the mapping runs, but a source failed. Its last error says why:

* `not on the allowlist`: add the host and port to `allowlist` and restart DataLink.
* A refused connection or a timeout: check that the device is reachable from DataLink's container or pod, and that the endpoint in the AID is right. After three failed reads, DataLink waits up to 30 s before it tries the device again.
* A missing credential, or a credential for another origin: the binding in `credentials` must match the AID submodel ID, the interface, the scheme name and the origin of the endpoint.
* A timeout of an SNMP agent: the agent drops a request with a community or version it does not take, without an answer, so a wrong community shows as a timeout, not as a refusal. Check the `key` of the credential binding, the form's `snmpv_version` or the endpoint's `protocolVersion`, and the agent's port, 161 by default. With only `nosec`, DataLink sends the community `public`.
* An IO-Link master's answer with process data that is not valid: the device marks its input process data as not valid. Check the device's state at the master.
* A missing [MTConnect](./protocols.md#mtconnect) value. Check the exact `dataItemId` in the agent's XML at `/current`. An `UNAVAILABLE` value can mean that the adapter is disconnected. For duplicate IDs across devices or responses over 1 MiB, use a device-specific base. Multiple active conditions on one ID cannot be read as one scalar.
* A [Sparkplug B](./protocols.md#sparkplug-b) metric without updates. Check the exact metric name and broker permissions for the device and node topics. Alias-only updates need a DBIRTH seen on this connection. After a device or node death, check that the device has sent a fresh DBIRTH.
* An MQTT topic without messages: DataLink waits for the next message. Retained messages arrive at once.
* An untrusted OPC UA certificate: put the server's certificate or its CA in `opcua.trust`. The certificate must name the host in the endpoint URL.
* An untrusted certificate of an `mqtts` broker: put the certificate or its CA in `devices.mqtt.ca` and restart DataLink. The file replaces the system's CAs, see [MQTT over TLS](./security.md#mqtt-over-tls). The certificate must name the host of the `base` in its subject alternative names, the common name does not count.
* A value that does not decode: check the property's type and content type. Text that is no JSON, such as `on`, needs the content type `text/plain`.

## An evaluation or a write fails

With `failing`, the error names the transformation or the sink:

* A Lua error, such as indexing a `nil` value. Raise no error while a source is still `nil`, or return `{}` then. Try the code with *Test* or *Run with live data* in Studio.
* From 0.5.0, `lua: execution deadline exceeded` means the worker reported a timeout at `lua.timeout` (100 ms by default). Check the script for long loops. Compare `workerElapsed` and `workerCPU` when available.
* `lua: worker response deadline exceeded` means DataLink stopped the worker after waiting twice `lua.timeout` for the request and reply. Check `roundTrip` and host load. A late reply alone cannot identify a slow Lua function.
* The memory limit of `lua.memoryLimitMiB`. Look for a loop without end that makes a string or a table longer, such as `s = s .. s`, or for a very large source value. If the transformation needs that much, raise the limit and [the memory of the container](./transformations.md#memory). If transformations that need little fail with this error, or a pod restarts with `OOMKilled`, the container has too little memory for its workers.
* A value that does not fit the sink's value type, such as a fraction for an `xs:int` sink. Round in the transformation, or change the value type.
* A write the AAS server refused with 401 or 403: DataLink's identity needs write access to the sink. See [Security](./security.md#aas-servers).
* A device write with the result `refused`: the status has the device's answer. Check the value against the property's type and limits, and the device's access rights for DataLink's credentials. An SNMP `noAccess` often means the community may only read, and `notWritable` that the object can not be written at all, so check the OID. SNMPv1 agents answer both with `noSuchName`. An IO-Link master answers with an error code of its API, such as 206 for a value of the wrong length; check `iolv_type` and `iolv_byteLength` against the device's IODD. The same value is not sent again unless the mapping writes in order.
* A device write to an SNMP agent that `failed` without an answer: as for reads, the agent drops a request with a community or version it does not take. Check the `key` bound to the scheme of the writing form. DataLink retries the write until it goes through or a newer value comes.
* A device write with the result `unknown`: a BACnet write, an HTTP `POST` or `PATCH`, or an IO-Link command to a parameter with `iolv_accessRights` `W` or `WO`, got no clear answer and is not retried. A mapping that writes in order sends it again with the next evaluation. Check on the device whether it arrived.
* A device write with the result `loop`: the source element holds a value another mapping wrote, and the mapping's device sinks lead back to that element through other mappings running on the replica. The error names the mapping that wrote the element, the last step of the way back. Follow the chain from there and break it. Reading a device property as the source instead does not break a real loop, and DataLink may then no longer see it. The result can also mean that the source holds what a mapping read from the AID of an asset that this mapping, or a mapping on the way, writes to. For a fan's state and command topic, keep the reported state and the setpoint in separate AAS elements. For a chain without a cycle between two datapoints of one AID, such as a sensor and a fan of one PLC, let the mapping read the sensor's property definition instead of the AAS element.

## Values do not change in the AAS

* The source value does not change. DataLink skips a write when the value equals the last one it wrote.
* The polling interval is long. Without one in the mapping, DataLink polls every 10 s.
* The AAS server is slow. DataLink keeps only the newest value per sink and writes at most `aas.writes.maxPerSecond` per replica.
* Studio shows values only when you read them again. Turn on auto refresh in Studio.

## DataLink does not start

DataLink checks the configuration at startup and exits with a list of problems, such as both registries and a repository or an invalid allowlist entry. Device credentials are read only when they are needed, so a missing device secret shows as an error of the mapping, not at startup. The log of the failed container shows them.

`readyz` reports not ready until a discovery has been applied. If the AAS server can not be reached, the pod stays not ready, and DataLink retries the discovery with a backoff.
