# Writing to Assets

From DataLink 0.2.0, a mapping can also write values to a device: from a submodel element, such as a setpoint that someone changes in BaSyx Studio, or from another device. Neither AID 1.2 nor AIMC 2.0 describes writes yet, so this is a BaSyx extension. Other Data Mapping Processors may refuse such an AIMC.

Writes are off until you allow them in DataLink's configuration.

## Mappings That Write

A mapping writes to a device when its sinks point to AID property definitions instead of submodel elements. All sinks of a mapping are AID properties, or all are submodel elements. A mapping that writes to both is two mappings.

A property that DataLink writes must be:

* a property directly under `properties` of an interface or a direct child of a [CAN object](#can-setpoint),
* of type `boolean`, `integer`, `number` or `string`, without `const`,
* with a form that writes:

| Binding | Form |
|---|---|
| HTTP | `htv_methodName` `PUT`, `POST` or `PATCH` |
| MQTT | `mqv_controlPacket` `publish`, optionally with `mqv_qos` and `mqv_retain`; without them DataLink publishes with QoS 0, so the result is `sent` |
| Modbus TCP | `modv_function` `writeSingleCoil`, `writeMultipleCoils`, `writeSingleHoldingRegister` or `writeMultipleHoldingRegisters`, or `modv_entity` `Coil` or `HoldingRegister` without a function; a value goes to one coil, or to one register without `modv_type` |
| OPC UA | any; DataLink converts the value to the node's data type, which must be Boolean, an integer type, Float, Double or String; writes to a node of another type, such as DateTime, are refused |
| CAN | A [signal](./protocols.md#can) and a complete frame template on its route. |
| EtherNet/IP | A writable [Logix tag or CIP attribute](./protocols.md#ethernetip) with the exact CIP type. |
| Siemens S7 | The same [address fields](./protocols.md#siemens-s7) as for reading. |
| BACnet/IP | `bacv_useService` set to `WriteProperty` and an explicit [scalar type](./protocols.md#bacnet-over-ip) in `bacv_hasDataType`. |
| SNMP | `snmpv_pduType` `SetRequestPDU`, or none; DataLink sets the OID with the type the agent reports for it. The property's type is `integer`, `number` or `string`, not `boolean`; a TruthValue is an integer, 1 for true and 2 for false |
| IO-Link | `iolv_accessRights` `W`, `WO` or `RW`, without case, and `iolv_method` `POST` or none; and the form covers the whole payload |

[MTConnect](./protocols.md#mtconnect) properties can only be sources. DataLink rejects an MTConnect device sink even if the interface has write permission.

HTTP bodies and ordinary MQTT payloads are JSON, such as `"on"` with quotes, also for content types that end in `+json`, or the plain value with `contentType` `text/plain`. MQTT also supports [Sparkplug B commands](#sparkplug-b-commands).

DataLink checks `min_max` and `enum` of the property before it sends a value, and refuses a value outside them. The value is encoded as it would be decoded when read, with the same `modv_type` and byte and word order for Modbus.

For a BACnet setpoint on analog value 1, use `/2,1/85` and `Real` on a property of type `number`. If `devices.bacnet` maps 1234 to `heater.local:47808`, set `origin` to `bacnet://heater.local`. DataLink checks the configured peer before sending the write. It sends no priority override. Integer writes must fit 32 bits.

An SNMP SET must name the object's type, which the AID does not give. DataLink reads it with a `GET` once, keeps it until it restarts, and converts the value to it:

* INTEGER takes an integer of 32 bits,
* Gauge32, TimeTicks and Unsigned32 take an integer from 0 to 2^32 - 1,
* OCTET STRING takes the value's lexical form, as `text/plain` does.

Other types, such as the counters, which SMIv2 makes read-only, are refused, and so is an OID without an object. The community is the `key` bound to the form's or the endpoint's `psk` scheme, as for reads (see [protocols](./protocols.md#snmp)). Agents commonly let a separate community write, such as `private`, so give the writable objects a form `security` of their own. A form's `security` holds for its reads too; [security](./security.md#device-credentials) describes how to keep the write community off the polls.

An IO-Link sink of a device writes its output process data with `POST .../processdata/value`, and a sink of a parameter writes `POST .../value`. DataLink encodes the value by `iolv_type` and `iolv_byteLength`, as it would decode it when read (see [protocols](./protocols.md#io-link)), and sends `{"iolink":{"valid":true,"value":[...]}}` for process data or `{"value":[...]}` for a parameter. A string is padded with NULs to `iolv_byteLength`, and an enumerated value is written as its number. A boolean sets every bit of its bytes: `true` is `0xFF` in each byte and `false` is `0x00`. A boolean sink on a byte that drives eight outputs, such as the valves of a valve block, therefore switches all eight on or off together. To set one output, write the whole byte from an integer property whose value has the bits of all outputs, with `iolv_type` `uint8`, or `UIntegerT` and `iolv_byteLength` 1. An `iolv_bitLength`, as an IODD gives it, makes the form an invalid sink.

A sink writes the whole payload. A form with an `iolv_byteOffset` other than 0, or with an `iolv_bitOffset` or `iolv_bitLength`, makes the mapping invalid, since the other bits of the payload may belong to another writer, such as the other valves of a valve block. The schema of version 1.0.0 of the API names the key `ioLink`, while the API's specification text and version 2 name it `iolink`. DataLink sends `iolink`, so a master that takes only `ioLink` refuses writes of process data. Parameter writes have no such key.

In BaSyx Studio, the element picker of the mapping editor offers such properties as targets. Studio shows the rules above as findings.

### CAN setpoint

An AAS source needs events even for a dry run. The [Helm example](./protocols.md#kubernetes-with-the-basyx-helm-chart) enables the event feed with `eventing.feed.enabled: true`. For Compose, enable the AAS Environment event feed and set `events.source: feed` in DataLink, or configure another [event source](./reconfiguration.md). With write permission configured, preview the unsaved mapping before activating it.

Use a frame your application owns and whose other bytes have fixed values. Every write starts from the configured hex template. It overwrites the selected signal and sends the **whole frame**. It does not preserve changes from other senders. Avoid frames with counters, checksums or independently changing fields. Review the full payload in a dry run before enabling live writes.

For a number `Setpoint` at `can://0x321`, offset 1, length 2, value offset −50, a requested value of 26 gives 76 on the wire and the preview `AA4C0055`. Add the route and permission below to the [gateway setup](./protocols.md#choose-the-bus), keeping its allowlist and other routes.

```yaml
devices:
  can:
    - aid: urn:example:aid
      interface: InterfaceCAN
      href: can://0x321
      bus: can0
      gateway: can-gw.plant.example:29536
      template: "aa000055"
  writes:
    allow:
      - aid: urn:example:aid
        interface: InterfaceCAN
        origin: socketcand://can-gw.plant.example:29536/can0
        properties: [Setpoint]
        from: [urn:example:data]
```

For native SocketCAN omit `gateway` and use `origin: can://can0`. Use `Frame.Setpoint` for a nested property. Loop and duplicate checks compare whole frames by route, identifier and standard or extended format. Use a single route to each physical bus so these checks can recognize it. A result of `sent` means the frame went to the local socket or the command went to TCP. Neither confirms the device acted on it.

### EtherNet/IP setpoint

For the [temperature example](./protocols.md#ethernetip), create a separate `Setpoint` property of type `number` with `enip_tag=Setpoint` and `enip_type=REAL`. Map a numeric submodel element to this property. In `devices.writes.allow`, specify the AID, interface, origin `enip://plc.example.org`, property `Setpoint` and source submodel. Include the port in the origin if it differs from 44818.

Run a dry run with 26.5. For slot 0 the target should be `enip://plc.example.org:44818/1/0/tag/setpoint`. Check the route, CIP type and value before changing the source. For a writable CIP attribute, use the class, instance and attribute fields in place of the tag. Set Attribute Single sends raw bytes, so verify the type against the device manual before enabling writes.

Loop and duplicate checks use the host, port, route and either the case-insensitive tag or the three numeric identifiers. A bare array name and its first element count as the same target. Check for aliases and alternative routes to the same device yourself.

### Siemens S7 setpoint

For the [temperature example](./protocols.md#siemens-s7), add a separate `Setpoint` property at DB1.DBD40. Choose type `number`, area `DB`, data block 1, byte offset 40 and S7 type `REAL`. Confirm that the PLC program reserves bytes 40–43 for this setpoint.

Allow the interface in `devices.writes.allow` with its AID ID, interface idShort, origin `s7://plc.example.org`, `properties: [Setpoint]` and the source submodel ID in `from`. Map an AAS property to `Setpoint`. Check the dry run for target `s7://plc.example.org:102/0/1/DB1/40` and type `REAL` before changing the AAS value.

Boolean writes address one bit. A string write replaces both length bytes and the entire declared capacity. Verify the capacity against the PLC project to avoid overwriting the next field. DataLink refuses a write that would need multiple S7 requests. The dry run cannot check the negotiated size.

### Sparkplug B commands

For the [boiler example](./protocols.md#sparkplug-b), create a separate MQTT property named `Setpoint` with type `number`. Set the operation to `publish`, topic to `spBv1.0/plant/DCMD/edge/boiler`, content type to `application/vnd.sparkplug.b` and Sparkplug metric name to `Control/Setpoint`. Use QoS 0 and leave retain off. In the write allowance below, use the MQTT interface's idShort, the broker origin `mqtt://broker.plant.example.com` and `Setpoint` in the properties list.

Check that the device accepts commands by name and expects the matching wire type. DataLink sends `number` as Double, `integer` as Int64, `boolean` as Boolean and `string` as String. Devices requiring commands by alias are unsupported.

Map an AAS property to `Setpoint`. A dry run with `26.5` previews `Control/Setpoint = 26.5` without publishing. On a real update, DataLink sends one metric with a payload timestamp and no sequence number. The result `sent` means the command left DataLink. Check the device for confirmation.

## Allowing Writes

Each AID interface that DataLink may write to needs an entry in `devices.writes.allow`:

```yaml
devices:
  writes:
    maxPerSecond: 10   # per device endpoint
    allow:
      - aid: urn:example:sm:pm-200:aid
        interface: InterfaceMODBUS
        origin: modbus+tcp://pm-200.plant.example.com:502
        properties: [setpoint, enable]             # all of the interface if left out
        from: [urn:example:sm:pm-200:setpoints]    # submodels that may drive them
```

* `aid` and `interface` name the AID submodel and the interface by its idShort.
* For CAN use [the local bus or the gateway and bus](#can-setpoint) as `origin`. For other protocols `origin` is the device's address as `scheme://host[:port]`, with `http`, `https`, `mqtt` (or `tcp`), `mqtts`, `modbus+tcp` (or `modbus`), `opc.tcp`, `enip`, `s7`, `bacnet` or `snmp`. An IO-Link interface names its master with `http` or `https`, such as `http://master-3.plant.example.com`, not with the `iolink.http` of its `base`. A write goes only to that origin, so an edit of the AID's `base` can not send writes to another host on the allowlist.
* `properties` lists the property definitions by idShort. Use [Frame.Setpoint](#can-setpoint) for a nested CAN signal. It names them only: whoever can edit the AID can still change the register, node, topic, OID, or IO-Link device and parameter behind a listed name. On SNMP, the write community usually reaches every writable object of the agent. On IO-Link, a listed property can be pointed at a parameter such as SystemCommand, and with `iolv_accessRights` `RW` DataLink also retries it. Restrict who may edit the AID where that matters.
* `from` lists the submodels whose elements may be sources of the mapping. It is required: DataLink does not start with an entry without it. For a device source, that is the submodel of its AID. Name submodels whose write access you control in the AAS server, such as with ABAC rules, since whoever can change a source element drives the device.

A mapping without a matching entry is invalid, and its finding says what is missing. The allowlist and the [device credentials](./security.md) still apply. A form with its own `security` gets that scheme's credential binding, so a device with separate users for reading and writing needs no further configuration.

Mappings with submodel elements as sources need `events.source` (see [reconfiguration](./reconfiguration.md)): DataLink reads those elements when BaSyx Go reports a change of their submodel, and does not poll them. A write follows a change within the event source's latency, with `feed` within `events.feed.interval`.

## What DataLink Writes

DataLink writes changes, not states:

* When a mapping starts, DataLink takes the current values of its sources without writing them. A restart, a moved mapping or a new replica sends nothing to the device.
* Afterwards, a mapping is evaluated only when a source value changed, and a result equal to the last value written to the sink is not sent again.
* A value that DataLink itself wrote to the source element, from another mapping, is not written to the device if the mapping's device sinks lead back to that element through the mappings running on the same replica, of any AIMC. A write to a device leads to each mapping that reads it, so the way back may pass through other devices. Since a device may report what it was sent under another address, such as a state and a command topic, also over another protocol, a write also leads to each mapping that reads from the same asset: the same AID submodel, over any of its interfaces. This holds for the mapping's own device sinks and for every device on the way. Addresses in different AIDs count as different devices, also overlapping Modbus ranges with different start addresses. The other sources' changes are still written, and the mapping is `failing` with the result `loop` until the source holds another value or the chain no longer leads back to it. A chain without a cycle is passed on, such as a sensor's value that one AIMC writes to the AAS and another writes on to a fan, as long as the sensor and the fan are described by different AIDs. A chain between two datapoints of one AID, such as a sensor and a fan of one PLC, is held back.
* DataLink also refuses a mapping whose sinks lead back to its sources through the mappings of the same AIMC, such as one that reads and writes the same Modbus register, EtherNet/IP target, S7 address, OPC UA node, HTTP URL, MQTT topic, BACnet property, SNMP object or IO-Link parameter, also through two property definitions. An HTTP property counts by its URL, an ordinary MQTT property by its broker and topic (`mqtt` and `mqtts` are one broker only on the default ports 1883 and 8883), a Sparkplug B metric by broker, group, node, device and metric name across DDATA and DCMD, an SNMP property by its agent and OID, and an IO-Link property by the URL of its parameter or process data, as written. A parameter named by its index in one property and by its name in another, or a parameter and one of its subindices, are not caught. A device's input and output process data are different datapoints, so reading one and writing the other is no loop within the AIMC. The check at run time still applies, since both belong to one AID. S7 compares host, port, rack, slot, area, block, starting byte and, for BOOL, bit. Overlapping ranges or a byte and one of its bits can still interfere. Modbus registers are compared by start address, so overlapping ranges are not caught.

Keep setpoints in a submodel of their own, apart from the values DataLink writes. Otherwise DataLink's own writes cause reads that change nothing.

## Delivery and Retries

From DataLink 0.5.0, a changed input can cancel a waiting unordered command even if Lua returns no replacement. DataLink checks [freshness](./configuration.md#freshness-and-quality) before each send and retry. A failed or expired input can stop the remaining steps of an ordered sequence, including a reset. Allow time for the whole sequence and any rate limits. A command already in flight can finish.

* Each sink is written on its own, one write at a time. A newer value replaces one that waits.
* `devices.writes.maxPerSecond` limits each device endpoint on each replica: an HTTP origin or IO-Link master, an MQTT broker, a Modbus host, port and unit, an OPC UA endpoint, a CAN bus or gateway and bus, an EtherNet/IP or S7 host and port, a BACnet peer or an SNMP agent.
* A write that did not reach the device, such as a refused connection or HTTP 408 or 429, is retried with a backoff from 1 s to 30 s while the command remains valid and no newer value replaces it.
* A write that may have reached the device without a clear answer, such as a timeout, HTTP 5xx, a Modbus exception other than 01 to 03, such as 04 or 06, or an SNMP `genErr`, `resourceUnavailable`, `commitFailed` or `undoFailed`, is retried only if repeating it does no harm: HTTP `PUT`, Modbus, OPC UA, MQTT, SNMP and IO-Link. An SNMP agent that does not answer within 5 s counts as such a write. CAN, EtherNet/IP, S7 and BACnet writes and HTTP `POST` and `PATCH` end with the result `unknown`. So does an IO-Link write to a parameter with `iolv_accessRights` `W` or `WO`: DataLink takes it as a command, such as SystemCommand for a teach-in or a reset, which would run again if sent again.
* A write that the device refused, such as with another HTTP 4xx or a redirect, Modbus exception 01 to 03, an OPC UA `BadUserAccessDenied`, an SNMP `notWritable`, `noAccess`, `wrongType`, `wrongValue` or `tooBig`, or another 4xx of an IO-Link master, such as 400 with the API's code 206 for a value of the wrong length, is not retried, and the same value is not sent again unless the mapping writes in order. The mapping stays `failing` until a write to that sink goes through.

Some devices need writes in order, such as a setpoint before the bit that starts the motion. Set `orderRelevant` to true on the mapping's `Sinks` list, or switch on *Write in order* in Studio. A `Sinks` list without `orderRelevant` is ordered too, as the metamodel's default is true; the AIMC template sets it to false. DataLink then writes all sinks of an evaluation in the order of the list, also those that did not change. A write that failed is retried before the sequence goes on. A refused write, an `unknown` result, or a newer evaluation during a retry drops the rest of the sequence. Two sinks may then point to the same property, or to the same Modbus register, EtherNet/IP target, S7 address, OPC UA node, SNMP object or IO-Link process data or parameter, such as for setting a bit and clearing it again. Without `orderRelevant`, DataLink refuses such a mapping.

OPC UA writes over a channel without security are allowed. DataLink logs a warning when such a mapping starts, and Studio shows one in the editor.

SNMPv1 and SNMPv2c send the community in clear text, so anyone on the network path can read it and change a write. DataLink logs a warning when a mapping that writes over SNMP starts.

## Status and Dry Runs

`GET /mappings` of the admin API lists, in `deviceSinks` of a writing mapping, for each sink the target, the last value, the last result with its time, the device's answer to a refused write, the error of a failed write and a value that waits:

| Result | Meaning |
|---|---|
| `written` | the device confirmed the write; for MQTT with QoS 1 or 2, the broker did |
| `sent` | sent over CAN or published with MQTT QoS 0, without confirmation |
| `refused` | the device refused the value, or DataLink did, for a value outside `min_max` or `enum` or one that does not fit the property's type, the `modv_type`, the OPC UA data type, the SNMP object's type or the `iolv_type` |
| `failed` | the write failed and is retried |
| `unknown` | a CAN, EtherNet/IP, S7 or BACnet write, an HTTP `POST` or `PATCH`, or an IO-Link command, may or may not have arrived; it is not retried |
| `loop` | the source value came from DataLink's own write to the AAS, and the mapping's device sinks lead back to that element through the mappings running on the replica |

The asset interfaces app of BaSyx Studio shows this status in the AIMC view, with the role `datalink-viewer`.

`POST /dry-run` takes the values of the mapping's submodel element sources in the request, in `values` by SourceId, reads its device sources once, and answers with the request each sink would send: method and URL, Modbus function and registers, OPC UA node and data type, MQTT topic, QoS and retain, CAN frame and hex payload, EtherNet/IP or S7 address and type, BACnet property and type, or SNMP agent, OID and type, with the payload. In order, a refused sink ends the sequence, and the sinks after it show no request. A device the dry run could not reach does not end it, since DataLink retries such a write. It writes nothing, but for an OPC UA sink it connects to the server with the bound credentials to read the node's data type, and for an SNMP sink it reads the object's type with a `GET` and the bound community. The admin API has no endpoint that writes to a device.

Each write is logged at info level with the mapping, the sink, the target, the value (cut to 1 KiB), the result and the event or source that caused it, and counted in `datalink_device_writes_total{endpoint,result}` (see [observability](./observability.md)). For an IO-Link interface, the log and the `endpoint` label name the master as in the AID's `base`, such as `iolink.http://master-3.plant.example.com`, not by its `http` origin.

## Next

[Security](./security.md) covers who decides what DataLink writes. [Limits](./limits.md) lists what writing does not cover yet.
