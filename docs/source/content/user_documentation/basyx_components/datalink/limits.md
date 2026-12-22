# Limits

These limits apply to the bindings described in [Protocols](./protocols.md). Check them before you plan a deployment.

## No Buffering

DataLink does not store values. While an AAS server is down or refuses writes, DataLink keeps only the latest value per sink and drops older ones. When the server is back, it writes that latest value. Values between are lost. Use a time series database if you need the history.

A failed write, such as a timeout or a server error, holds back its sink for a backoff from 1 s to 30 s and is retried. A value the server refused, such as with 400 or 403, is not retried at once. It is sent again when it changes, or when an evaluation 30 s or more after the refusal gives it again.

Writes are not batched. Each sink is written with its own `PATCH .../$value` request, at most `aas.writes.maxPerSecond` per replica.

## High Availability Only on Kubernetes

Several replicas can share the AIMCs only through Kubernetes Leases. Outside Kubernetes, run one replica. When it stops, no mapping runs until it is back. Failover on Kubernetes takes about 30 s. See [scaling and failover](./scaling.md).

## Writing to Assets

DataLink 0.1.0 only reads from assets. From 0.2.0, it writes to properties of AID interfaces that the operator allows (see [writing to assets](./writing.md)), with these limits:

* AID actions can not be written; AID 1.2 does not define how.
* DataLink does not write a status to the AAS. The person who changes a setpoint sees whether the device took it only in the admin API, the metrics or Studio's AIMC view.
* A change of a source element while no replica runs the mapping is not written later.
* Loops are detected within one AIMC, and through the AAS across AIMCs that run on the same replica, also when they pass through other devices on the way. Not detected: loops through devices alone across AIMCs; a collection read by one AIMC that another writes into; overlapping Modbus ranges, an IO-Link parameter named by its index and by its name, or a parameter and one of its subindices, or an address that is read and another that is written, such as a state and a command topic, when the loop does not pass through the AAS or the two are in different AIDs; loops across replicas, also through the AAS, so a loop between two AIMCs that one replica holds back can run once the AIMCs are on different replicas (see [scaling](./scaling.md#how-replicas-share-the-work)); and loops through the physics of the plant.
* DataLink reads an OPC UA node's data type for writes once and keeps it until it restarts. If the type changes on the server, writes are refused with `Bad_TypeMismatch` until then. DataLink also keeps an SNMP object's type until it restarts. If the type changes on the agent, the agent refuses the writes, such as with `wrongType`.
* SNMP writes set INTEGER, Gauge32, TimeTicks, Unsigned32 and OCTET STRING objects only.
* IO-Link writes cover the whole process data, or the whole parameter or subindex that the `href` names. A datapoint inside a larger payload, such as one valve of a valve block, can not be written on its own. To set one valve, write the whole byte from an integer property, see [writing to assets](./writing.md#mappings-that-write). DataLink sends process data with the key `iolink`, so a master that takes only `ioLink`, as in version 1.0.0 of the API's schema, refuses writes of process data.

## Protocols and Submodels

* Device sources: HTTP, MTConnect, MQTT, Modbus TCP, CAN, EtherNet/IP, Siemens S7, OPC UA, BACnet/IP, SNMP and IO-Link. No other protocols.
* An HTTP response or an MQTT message may have at most 1 MiB.
* [MTConnect](./protocols.md#mtconnect) polls XML snapshots of `/current` up to 1 MiB. Changes between polls can be missed. No sequence replay via `/sample`, JSON, time series, data sets, tables or device writes.
* [Sparkplug B](./protocols.md#sparkplug-b) supports scalar device metrics and named commands over MQTT. DataLink does not act as a Sparkplug host application.
* MQTT devices over WebSocket are not supported. MQTT over TLS (`mqtts`) needs a DataLink version after 0.3.0.
* HTTP forms with `htv_headers` are not supported.
* Modbus RTU is not supported.
* [CAN](./protocols.md#can) supports byte-aligned scalars in Classical CAN and CAN FD data frames. No bit fields, signed or floating-point wire formats, DBC import, ISO-TP, CANopen or J1939 decoding. A route selects one bus and frame format per identifier.
* [EtherNet/IP](./protocols.md#ethernetip) uses explicit messaging only. No implicit I/O, whole arrays, structures, bit suffixes, tag discovery or CIP Security.
* [Siemens S7](./protocols.md#siemens-s7) uses absolute addresses and polling. No symbolic addressing, optimized DBs, S7comm-plus or encrypted channels. Each scalar read or write must fit one negotiated request. A long STRING can exceed that limit.
* BACnet/IP uses IPv4 unicast over UDP and scalar properties. No broadcast discovery, MS/TP, secure connect, nested values, command priorities or query parameters. `SubscribeCOV` requires a present value without an array index.
* SNMP: only SNMPv1 and SNMPv2c, no SNMPv3, and no traps. Both send the community in clear text with every read and write. DataLink polls with `GET`. SNMP properties have no booleans and no nested properties. An OCTET STRING is read only as text, so binary values, such as a MAC address, can not be read. Integers above 2^53 - 1, such as a Counter64 of a fast interface after some weeks, can not be read either.
* IO-Link: only through the REST API of the IO-Link master, not over PROFINET, and no `iolv_referenceToCondition`. DataLink polls the master. Numbers are read big-endian, byte offsets count from the first byte of the payload, and bit offsets from the least significant bit of the selected bytes, since AID 1.2 does not say. Integers above 2^53 - 1 can not be read.
* OPC UA: no namespace URIs (`nsu=`) in node IDs, no `uav_browsePath` without an `id`, no nested properties, and no certificate or issued token logins.
* Only AID 1.2 and AIMC 2.0. AID 1.0 and 1.1 and AIMC 1.0 are not supported.
* AAS sinks must be `Property` elements. Device sinks are AID property definitions.

## Transformations

* Lua 5.1 only.
* Transformations are stateless. A mapping can not remember values from earlier evaluations.
* The memory of a transformation is limited to 128 MiB by default, on Linux only. DataLink up to 0.3.0 limits only its time. See [Memory](./transformations.md#memory).
* A transformation can return at most 4 MiB, in versions after 0.3.0.

## Other Limits

* The configuration file is read only at startup.
* Changes to registry descriptors take effect only at the next resync, since BaSyx Go's registries publish no events.
* DataLink writes its status only to the admin API and the metrics, not to the AAS.

## Next

Plans for later releases are in the [design document](https://github.com/eclipse-basyx/basyx-datalink/blob/main/docs/design.md#open-questions) and the [issues](https://github.com/eclipse-basyx/basyx-datalink/issues) of the DataLink repository.
