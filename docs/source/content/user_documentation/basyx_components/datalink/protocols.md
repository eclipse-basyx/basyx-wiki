# Protocols

The supplemental semantic ID of the AID interface selects the binding. MTConnect is read-only. For the other bindings, see [writing to assets](./writing.md).

The versions below are the first DataLink releases that can read each source. Studio ships separately. For the new protocols, the Studio links identify the editor changes needed to configure them.

| Source | DataLink | How DataLink reads | Studio change |
|---|---|---|---|
| [HTTP](#http) | 0.1.0 | Poll with `GET` | |
| [MQTT](#mqtt) | 0.1.0 | Subscribe to a topic | |
| [Modbus TCP](#modbus-tcp) | 0.1.0 | Poll coils, inputs or registers | |
| [OPC UA](#opc-ua) | 0.1.0 | Subscribe if `observable`, otherwise poll | |
| [AAS element](#aas-sources) | 0.1.0 | Poll with `GET …/$value`. Device write mappings read on update events. | |
| [BACnet/IP](#bacnet-over-ip) | 0.3.0 | Poll with `ReadProperty` or subscribe with `SubscribeCOV` | [#356](https://github.com/eclipse-basyx/basyx-studio/pull/356) |
| [CAN](#can) | 0.3.0 | Subscribe to a frame ID via SocketCAN or socketcand | [#370](https://github.com/eclipse-basyx/basyx-studio/pull/370) |
| [EtherNet/IP](#ethernetip) | 0.3.0 | Poll a Logix tag or CIP attribute | [#364](https://github.com/eclipse-basyx/basyx-studio/pull/364) |
| [IO-Link](#io-link) | 0.3.0 | Poll through the master's REST API | [#347](https://github.com/eclipse-basyx/basyx-studio/pull/347) |
| [MTConnect](#mtconnect) | 0.3.0 | Poll the agent's XML `/current` snapshot by data item ID | [#362](https://github.com/eclipse-basyx/basyx-studio/pull/362) |
| [Siemens S7](#siemens-s7) | 0.3.0 | Poll absolute addresses | [#360](https://github.com/eclipse-basyx/basyx-studio/pull/360) |
| [SNMP](#snmp) | 0.3.0 | Poll OIDs with `GET`. Traps are unsupported. | [#346](https://github.com/eclipse-basyx/basyx-studio/pull/346) |
| [Sparkplug B](#sparkplug-b) | 0.3.0 | Subscribe to MQTT device metrics | [#358](https://github.com/eclipse-basyx/basyx-studio/pull/358) |

## Polling

The interval of a polled source is its `PollingInterval` in the AIMC, else the mapping's `DefaultPollingInterval`, else `polling.default` (10 s). Intervals below `polling.minimum` (100 ms) are raised to it, so AIMC content can not make DataLink poll a device in a tight loop.

Sources with the same request (endpoint, form and credential) and the same interval share one request per tick, also across mappings. Each source takes its own value from the answer, such as another key of the same JSON response.

After three polled reads in a row that did not reach an HTTP origin, an IO-Link master, an EtherNet/IP route, an S7 station, an OPC UA endpoint or an SNMP agent, such as a refused connection or a timeout, its reads fail at once for a backoff from 1 s to 30 s, instead of each waiting for a timeout. An answer of the device, such as an HTTP 404, a bad status of a node or an error status of an agent, does not count. A Modbus device backs off from the first failure.

## Decoding Values

DataLink decodes a value by the form's `contentType`, else the endpoint's, and the property's `type`. Without a content type in the AID, it uses the content type of the response or message, else JSON.

* `application/json` is parsed as JSON. Nested properties are taken out by key.
* `text/plain` is parsed according to `type` (`number`, `integer`, `boolean` or `string`).
* Numbers are 64 bit floating point numbers. An `integer` above 2^53 - 1 is an error, not a rounded value.

A value that does not decode is an error of the source.

## HTTP

The `base` must be `http` or `https`. The form must use `htv_methodName` `GET`, and its `href` must keep the origin of `base`. HTTP redirects are not followed. `htv_headers` is not supported yet, so a form with headers makes the mapping invalid.

## MTConnect

MTConnect is a read-only BaSyx extension to AID 1.2 in DataLink 0.3.0 and later.

### Read a spindle speed

1. Request `https://agent.example.org/OKUMA/probe` on your agent. Find the spindle's actual rotary velocity and copy the data item's `id`. The [reference agent's demo model](https://github.com/mtconnect/cppagent/blob/v2.8.0.7/demo/agent/Devices.xml) uses `LS1speed`. The name `S1speed` and the programmed speed ID `LS1cmd` refer to different fields.
2. [Allow the agent host and port](./security.md) in DataLink. In Studio's Asset Interfaces app add **MTConnect** and set the base to `https://agent.example.org/OKUMA`. Omit `/OKUMA` to poll the entire agent. Leave off `/current`, queries, fragments and credentials. Choose `nosec` or configure HTTP Basic over HTTPS.
3. Add a property named `SpindleSpeed`, choose `number` and enter `LS1speed` in **Data item ID**. Save the interface. **Read once** should match the value with `dataItemId="LS1speed"` at `https://agent.example.org/OKUMA/current`.
4. Add a mapping with `SpindleSpeed` as source and a numeric AAS property as target. Choose a polling interval and save. Sources at the same interval using the same URL and credentials share one XML snapshot.

When creating the AID directly, give the interface the supplemental semantic ID `https://eclipse.dev/basyx/datalink/mtconnect`. Set `EndpointMetadata.base` as above and put the case-sensitive ID in the top-level property's `forms.mtconnect_dataItemId`. Leave `href` empty. DataLink uses HTTP GET and requests `application/xml`.

Use `number`, `integer`, `string` or `boolean` for scalar samples and events. For a single condition, choose `string` to read the level such as `Normal` or `Fault`. Missing, repeated and `UNAVAILABLE` observations supply no value. The last AAS value can remain visible during an outage. Check the mapping status for freshness.

## MQTT

The `base` must be `mqtt` or `tcp`, or `mqtts` for TLS on port 8883 by default. `mqtts` needs DataLink 0.4.0 or later and [the certificates](./security.md#mqtt-over-tls) it checks. MQTT over WebSocket is not supported. The form must use `mqv_controlPacket` `subscribe`. The `href` is the topic name, with one leading `/` removed. Topic filters with `+` or `#` make the mapping invalid.

DataLink holds one connection per broker and credential, and subscriptions of all mappings share it. A failed subscription is tried again with a backoff from 1 s to 30 s.

### Sparkplug B

DataLink 0.3.0 adds Sparkplug B device metrics to the MQTT binding.

To read a boiler temperature, add an MQTT interface in Studio with the broker as its base, for example `mqtt://broker.plant.example.com`. Allow `broker.plant.example.com` on port `1883` in DataLink's [network allowlist](./configuration.md). Create a top-level property named `RoomTemperature` with these settings.

| Field | Value |
|---|---|
| Type | `number` |
| Topic (`href`) | `spBv1.0/plant/DDATA/edge/boiler` |
| Operation (`mqv_controlPacket`) | `subscribe` |
| Content type | `application/vnd.sparkplug.b` |
| Sparkplug metric name (`sparkplug_metric`) | `Room/Temp` |

The metric name is case-sensitive and can include a slash. Studio stores it as an `xs:string` Property in `forms`. Save the interface, then select the property as a source in the mapping editor. No polling interval is needed.

Give the MQTT client read access to these topics.

* `spBv1.0/plant/DBIRTH/edge/boiler` supplies the initial values and replaces the previous aliases.
* `spBv1.0/plant/DDATA/edge/boiler` carries updates by name or by the alias from that birth.
* `spBv1.0/plant/DDEATH/edge/boiler`, `spBv1.0/plant/NDEATH/edge` and `spBv1.0/plant/NBIRTH/edge` invalidate previous aliases. A running source reports an error until the device sends another DBIRTH.

A fresh subscription, including *Read once* and *Run with live data*, can miss DBIRTH. DataLink also forgets aliases on disconnect. If the device sends only aliases, arrange for a device birth (DBIRTH) while the read is waiting. A node birth (NBIRTH) alone supplies no device values. A one-off read ends on the first value, error or timeout, so a death during the read ends it early. A running mapping stays subscribed and recovers on DBIRTH. DataLink sends neither host STATE messages nor rebirth requests.

DataLink reads signed and unsigned integers within its exact numeric range, Float, Double, Boolean, String, Text, UUID and DateTime (epoch milliseconds). It skips historical values and updates to other metrics. Null and unsupported values such as datasets fail the selected source. For setpoints see [writing to assets](./writing.md#sparkplug-b-commands).

## Modbus TCP

The `base` is `modbus+tcp` or `modbus`, with port 502 by default. The `href` is `/unit/address?quantity=n`, as in the W3C WoT Modbus binding. The address is sent as written.

`modv_entity`, else `modv_function`, must be one of `readCoil`, `readDiscreteInput`, `readHoldingRegisters` and `readInputRegisters`. A read takes up to 2000 coils or discrete inputs, or up to 125 registers.

`modv_type` sets the number of registers:

| `modv_type` | Registers |
|---|---|
| `boolean`, `short`, `unsignedShort` | 1 |
| `int`, `unsignedInt`, `float` | 2 |
| `long`, `unsignedLong`, `double` | 4 |
| `integer` | 1, 2 or 4 (1 by default) |
| `decimal` | 2 or 4 (2 by default) |
| `string` | the `quantity` |

`byte`, `unsignedByte` and `hexBinary` are not supported. Without `modv_type`, a register is an unsigned 16 bit number and several registers are an array. `modv_mostSignificantByte` and `modv_mostSignificantWord` set the byte and word order, `true` by default. `modv_timeout` is the timeout in milliseconds, 5 s by default and at most one minute.

Modbus has no security, so only `nosec` is accepted. Modbus RTU is not supported. DataLink sends one request at a time over one connection per host, port and unit.

## OPC UA

The `base` is `opc.tcp`, with port 4840 by default. The node is the `id` parameter of the `href`, such as `?id=ns=2;s=Device.Temperature`. A `#` or `&` in the node ID must be encoded as `%23` or `%26`. Node IDs with a namespace URI (`nsu=`), `uav_browsePath` without an `id` and nested properties are not supported yet.

An `observable` property is subscribed. Its interval is the sampling interval of the monitored item. Mappings that monitor the same node share one monitored item. DataLink holds one session per endpoint, security and login, with one subscription for all mappings.

OPC UA values are converted to numbers, strings, booleans or arrays. `DateTime` becomes an RFC 3339 string and `ByteString` becomes base64. A value whose status is not good is an error.

Channel security comes from `uav_channelsec` in the AID:

* `uav_securityMode`: `None`, `Sign` or `SignAndEncrypt`,
* `uav_securityPolicy`: `Basic256Sha256`, `Aes128_Sha256_RsaOaep` or `Aes256_Sha256_RsaPss`. The deprecated `Basic128Rsa15` and `Basic256` are refused.

`uav_authentication` with `uav_userIdentityToken` `anonymous` or `username` sets the login. A user name login needs `SignAndEncrypt`. Certificate and issued token logins are not supported. Without `uav_channelsec`, DataLink connects with security policy None and an anonymous session. The [security](./security.md) page describes the certificates.

## CAN

DataLink 0.3.0 adds the CAN binding of AID 1.2. The frame identifier selects the message. DataLink ignores the endpoint base. The operator chooses which bus each identifier can reach.

### Read two signals from one frame

1. In Studio's Asset Interfaces app add a **CAN** interface with `nosec`. Keep `application/octet-stream`. In this example the AID is `urn:example:aid` and the interface idShort is `InterfaceCAN`.
2. Create an object property named `Frame` with CAN ID `can://0x123`. Use the row menu to add two nested properties. Set `LiveTemp` to number, offset 1, length 2, value offset −50. Set `Counter` to integer, offset 3, length 1. Studio puts the references and byte positions in `canv_payloadMapping` on the object's form. For a single signal, put the identifier and positions on a scalar property directly.
3. Configure a route below and restart DataLink. Map each nested property to an AAS property. With an authenticated Studio connection to DataLink, choose **Read once** while the sender is transmitting. DataLink waits up to ten seconds for the next matching frame.
4. For ID `0x123` and bytes `AA 47 00 2D`, the little-endian temperature is 71 − 50 = 21 and the counter is 45. A short frame gives a read error. The next valid frame can supply a value again.

Offsets start at zero. Lengths count bytes, from 1 to 8 per signal. DataLink reads unsigned integers in the exact range through 2⁵³ − 1 and adds the optional value offset. Booleans use 0 and 1. For a string, map distinct integer codes to distinct labels in `canv_enumeratedValues`. Unknown codes give a read error. For sending frames see [CAN setpoint](./writing.md#can-setpoint).

### Choose the bus

Each `devices.can` entry matches one AID identifier, interface idShort and CAN ID. By default DataLink reads Classical CAN, standard IDs through `0x7ff` and extended IDs above that through `0x1fffffff`. Set `extended: true` for a low extended ID, `fd: true` for CAN FD and `byteOrder: big` for big-endian signals. The frame format must match the sender.

For **native SocketCAN** omit `gateway` from the route below. Set up the Linux CAN interface and bring it up in DataLink's network namespace before starting DataLink. The local bus needs no network allowlist entry.

For **socketcand over TCP** run [socketcand](https://github.com/linux-can/socketcand) on a reachable Linux host connected to the bus. For example, with the CAN interface already configured and up, run `socketcand -i can0 -l eth0 -p 29536 -n`. Substitute the gateway's actual network and CAN interfaces. The daemon opens a BCM socket before switching to RAW mode, so its kernel needs both CAN BCM and CAN RAW. For CAN FD use a daemon supporting `fdframe` and `fdsend` and an FD-capable bus. Restrict this unauthenticated, plaintext service to a trusted network or protected tunnel.

The DataLink client needs DNS resolution and outbound TCP to the gateway. It can run without a CAN device, host networking or privileged mode. Allow the same destination in firewalls and Kubernetes egress policies. Replace the sample host in **both** the gateway and the allowlist. Keep existing entries for other assets.

### Docker Compose with the Starter Kit

Enable DataLink in the [Starter Kit](https://github.com/eclipse-basyx/basyx-starter-kit). In the downloaded project edit `datalink/datalink.yaml`. The Compose service mounts `./datalink` read-only at `/etc/datalink`. Merge these keys into the file and keep its AAS, event and admin settings.

```yaml
allowlist:
  - host: can-gw.plant.example
    ports: [29536]
devices:
  can:
    - aid: urn:example:aid
      interface: InterfaceCAN
      href: can://0x123
      bus: can0
      gateway: can-gw.plant.example:29536
```

Set `services.datalink.image` in the Compose file to `eclipsebasyx/datalink:0.4.1`. For a locally built image, set the Compose service's `image` to your tag and change its `pull_policy` from `always` to `never`. Start the stack with `docker compose up -d`. After editing the mounted configuration, run `docker compose restart datalink` and check `docker compose logs datalink`.

### Kubernetes with the BaSyx Helm chart

Set `BASYX_CHART_VERSION` to **3.20.0 or later** before downloading the minimal profile. Earlier versions omit DataLink. This example was tested with 3.22.0. Use it as an overlay on the [BaSyx installation values](../../helm/installation.md#5-prepare-the-values-files). Keep the release-matched minimal profile or your existing internal certificate issuer settings. A fresh cluster with chart defaults alone expects the `internal-issuer-ca` Secret and the pods can stall on a missing volume.

Chart 3.24.0 defaults to DataLink 0.3.0, and 3.22.0 to 0.2.0. The overlay selects 0.4.1, since CAN needs 0.3.0 or later. If you use `datalink.image.digest`, update the digest too because it takes precedence over the tag. The chart merges `datalink.config` into the generated DataLink configuration. Include all existing allowlist entries and routes because Helm replaces lists.

```yaml
eventing:
  feed:
    enabled: true
aasEnvironment:
  enabled: true
datalink:
  enabled: true
  image:
    tag: "0.4.1"
  config:
    allowlist:
      - host: can-gw.plant.example
        ports: [29536]
    devices:
      can:
        - aid: urn:example:aid
          interface: InterfaceCAN
          href: can://0x123
          bus: can0
          gateway: can-gw.plant.example:29536
```

Apply the overlay last in the [Helm install command](../../helm/installation.md#7-install-the-release). Omit `--wait` and `--atomic` on the first Helm 3 install so the post-install job can initialize the database. For write-back merge the [CAN setpoint](./writing.md#can-setpoint) under `datalink.config`.

Every replica that can own this mapping needs access to the gateway. Check the mapped value in the AAS and read the logs using the context and namespace selected during installation.

```bash
kubectl --context "$BASYX_CONTEXT" -n "$BASYX_NAMESPACE" logs -l app.kubernetes.io/component=datalink
```

For Studio's mapping status and **Read once**, follow [Stage 2 with Keycloak and Studio](./kubernetes.md#stage-2-keycloak-and-basyx-studio) and grant the required roles.

## EtherNet/IP

DataLink 0.3.0 adds EtherNet/IP as a BaSyx extension to AID 1.2. Use the supplemental semantic ID `https://eclipse.dev/basyx/datalink/ethernetip` on the interface.

### Read a Logix tag or a CIP attribute

1. On a trusted network, allow the controller host and TCP port in DataLink's [allowlist](./security.md). Use a test controller first.
2. In Studio's Asset Interfaces app, add an **EtherNet/IP** interface. Choose `nosec` and enter `enip://plc.example.org` as the base. The default port is 44818. For a different port, use a base such as `enip://plc.example.org:44847`.
3. Leave the slot empty for direct access. Enter a slot from 0 to 255 to route through backplane port 1. Slot 0 sends a routed request.
4. Create a top-level property called `LiveTemp` of type `number`. For a Logix controller with a REAL tag called `Temp`, choose CIP type `REAL` and enter `Temp` as the tag. Leave the class, instance, attribute and href empty.
5. For a device with a DINT counter at class 100, instance 1, attribute 5, create a second property called `Counter` of type `integer`. Choose `DINT`, enter those three decimal numbers and leave the tag and href empty. Check the device manual for the actual address and type. A Get Attribute Single response contains bytes without a type identifier.
6. Use **Read once** to verify the values. Map each property to a matching submodel element and set the polling interval. For the other direction, see [writing a setpoint](./writing.md#ethernetip-setpoint).

### Address fields

| Location | idShort | Value |
|---|---|---|
| EndpointMetadata | `base` | `enip://host[:port]` |
| EndpointMetadata | `enip_slot` | Optional backplane slot |
| forms | `enip_type` | CIP type from the table below |
| forms | `enip_tag` | Logix tag, for example `Program:Main.Line[2].Speed` |
| forms | `enip_class`, `enip_instance`, `enip_attribute` | Alternative to a tag. Class and attribute 1–65535, instance 0–4294967295 |

| Property type | CIP type |
|---|---|
| `boolean` | `BOOL` |
| `number` | `REAL`, `LREAL` |
| `integer` or `number` | `SINT`, `INT`, `DINT`, `LINT`, `USINT`, `UINT`, `UDINT`, `ULINT` |

Integers must fit the device type and stay within −9007199254740991 to 9007199254740991. Use one scalar per property. Tag paths support controller and program scope, members and individual array elements with up to three indices per member. Use decimal indices without leading zeros. Each name starts with a letter or underscore and has up to 40 ASCII letters, digits or underscores. The whole path can have up to 120 characters.

A Logix controller packs BOOL arrays into 32-bit words. You cannot address their individual bits as BOOL properties. Use a scalar BOOL tag or a Boolean member of a structure instead.

## Siemens S7

DataLink 0.3.0 adds Siemens S7 as a BaSyx extension to AID 1.2. Use the supplemental semantic ID `https://eclipse.dev/basyx/datalink/s7` on the interface.

### Read a temperature

Check the address in the PLC project first. On S7-1200 and S7-1500, the PLC must permit PUT/GET access from remote partners. Use standard, non-optimized DBs for absolute addresses. See the [Siemens PUT/GET instructions](https://docs.tia.siemens.cloud/r/simatic_s7_1200_manual_collection_enus_20/communication/s7-communication/get-and-put-read-and-write-from-a-remote-cpu). Classic S7comm has no authentication or encryption. Only use it on a trusted, isolated network.

1. In DataLink's [allowlist](./security.md), permit the PLC host and TCP port 102, or the port configured on the gateway.
2. In Studio's Asset Interfaces app, add a **Siemens S7** interface. Use `nosec`, enter `s7://plc.example.org` as the base and supply the rack and slot from the PLC configuration. This example uses rack 0 and slot 1.
3. Add a property named `RoomTemperature` of type `number`. For DB1.DBD32, choose area `DB`, block 1, byte offset 32 and S7 type `REAL`. Leave out `href`.
4. Save the AID and select **Read once** to verify the address. In the AIMC, map the property to a numeric AAS property. Choose a polling interval and save.

### Address fields

| Location | AID field | Value |
|---|---|---|
| EndpointMetadata | `base` | `s7://host[:port]`, default TCP port 102 |
| EndpointMetadata | `s7_rack`, `s7_slot` | Rack 0–7 and slot 0–31 |
| forms | `s7_area` | `DB` data block, `I` inputs, `Q` outputs or `M` markers |
| forms | `s7_db` | 1–65535, required only for `DB` |
| forms | `s7_offset` | Byte offset from zero. The entire value must fit in the area. |
| forms | `s7_type` | One scalar type from the table below |
| forms | `s7_bit` | 0–7, required only for `BOOL` |
| forms | `s7_length` | Declared capacity 1–254, required only for `STRING` |

| Property type | S7 type | Size |
|---|---|---|
| `boolean` | `BOOL` | One bit, e.g. DB1.DBX4.2 has offset 4 and bit 2 |
| `integer` or `number` | `SINT`, `USINT`, `BYTE` | 1 byte |
| `integer` or `number` | `INT`, `UINT`, `WORD` | 2 bytes |
| `integer` or `number` | `DINT`, `UDINT`, `DWORD` | 4 bytes |
| `number` | `REAL`, `LREAL` | 4 or 8 bytes |
| `string` | `STRING` | Two header bytes followed by the declared number of ASCII bytes |

The PLC determines which addresses are accessible. If a STRING exceeds the negotiated request size, DataLink refuses the read instead of combining separate readings. `BYTE`, `WORD` and `DWORD` are unsigned. The offset of a `STRING` points to its capacity byte. The next byte holds the current length. For a setpoint, see [S7 writes](./writing.md#siemens-s7-setpoint).

## BACnet over IP

BACnet/IP requires DataLink 0.3.0 or later.

In AID 1.2, a BACnet interface has the supplemental semantic ID `http://www.w3.org/2022/bacnet`. The base `bacnet://1234` names device instance 1234. Map that number to a UDP peer in [`devices.bacnet`](./configuration.md). The placeholder `.this` also needs a mapping. DataLink accepts a host or IPv4 address directly, for example `bacnet://heater.local`. The default UDP port is 47808. In both cases the peer must be on the allowlist.

The form's `href` identifies an object and property. For example, `/0,1/85` reads the present value of analog input 1. You can also write `/analog-input,1/present-value`. Append an array index to read a single element of an array. An absolute href must stay at the same endpoint.

* Leave `bacv_useService` empty or choose `ReadProperty` to poll.
* Choose `SubscribeCOV` to receive changes to the present value of an object that supports it. DataLink renews the subscription every 30 seconds. If the device refuses the subscription, change the service to `ReadProperty`. *Read once* and dry runs always use `ReadProperty`.
* Use a separate property with `WriteProperty` for a [write target](./writing.md).

The supplemental semantic ID of the `bacv_hasDataType` collection gives the wire type, for example `http://www.w3.org/2022/bacnet#Real`. On reads DataLink can take it from the reply. A write needs an explicit type.

| BACnet type | AID property type |
|---|---|
| `Real` or `Double` | `number` |
| `Signed` or `Unsigned` | `integer` or `number` with a whole value |
| `Boolean` | `boolean` |
| `String` | `string` |
| `Enumerated` | `integer` or `number`, or the logical type of a value map |

For an enumeration, `bacv_hasValueMap` inside `bacv_hasDataType` pairs each integer `bacv_hasProtocolVal` with a `bacv_hasLogicalVal`. For example, map 0 to `false` and 1 to `true` for a boolean. Each code and each logical value must be unique. A code missing from the map fails the read. A write uses the reverse mapping.

## SNMP

The `base` is `snmp`, with the agent's host and port, 161 by default. The `href` is the OID, such as `1.3.6.1.2.1.1.5.0`, with or without a leading `.` or `/`, or `snmp://host:port/OID` at the agent of `base`. An OID that BER can not encode, such as one whose first number is above 2, makes the mapping invalid.

The version is the form's `snmpv_version`, else `protocolVersion` of the endpoint metadata: `SNMPv1` or `SNMPv2c`, the default. SNMPv3 makes the mapping invalid. The form's `snmpv_pduType` is optional. It must be `GetRequestPDU` for a source and `SetRequestPDU` for a sink; without it, a form does both.

A property of type `integer`, `number` or `string` can be read, or one without a type. SNMP has no booleans and no nested properties. The integer types (INTEGER, Counter32, Gauge32, TimeTicks, Unsigned32, Counter64) become numbers, up to 2^53 - 1. An Opaque float becomes the shortest decimal of the float32. An OCTET STRING becomes text without trailing NULs, and must be UTF-8 without control characters other than tab and line breaks. An IpAddress and an OID become text. Text is then parsed by `type`, as for `text/plain`. No object at the OID, or an error status of the agent, is an error.

The community string comes from DataLink's configuration, never from the AID. The interface uses a `psk` scheme, and the community is the `key` of its [credential binding](./security.md#device-credentials), not the scheme's `identity`, which would put it in the AID. With only `nosec`, DataLink sends `public`, the common read-only community. Any other scheme, or two `psk` schemes, make the mapping invalid. A form with its own `security` gives that object its own community, as AID 1.2 suggests for subtrees.

Each request goes over a UDP socket of its own, which the allowlist checks like a connection. Answers from any other address than the agent's are dropped. DataLink waits 5 s for the answer and does not resend. The backoff after three failed reads (see [Polling](#polling)) is kept per agent, version and community, since an agent drops, without an answer, a request with a version or community it does not take.

## IO-Link

DataLink reaches an IO-Link device through the REST API of its IO-Link master (JSON Integration for IO-Link). The `base` is `iolink.http` or `iolink.https` with the master's host, such as `iolink.http://master-3.plant.example.com`. DataLink sends the requests over `http` or `https` to that host, so the allowlist needs the master's host with port 80 or 443, or the port in `base`, and the [credential bindings](./security.md#device-credentials) and `devices.writes.allow` name the master as an `http://` or `https://` origin. Security is `nosec` or `basic`, as for HTTP. IO-Link over PROFINET (`iolink.profinet`) makes the mapping invalid.

The `href` names a device, as in the AID's example `/iolink/v1/devices/Motor_1`, or a parameter of one, `/iolink/v1/devices/{alias}/parameters/{index or name}`, optionally with `/subindices/{subindex}`. An `href` may also end in `/processdata`, `/processdata/value` or `/processdata/getdata/value` after a device, or in `/value` after a parameter; DataLink sets the path for a read or a write itself. The path before `/devices` is kept, so a master with version 2 of the API, under `/iolink/v2`, works too. An absolute `href` must have the scheme and host of `base`, such as `iolink.http://master-3.plant.example.com/iolink/v1/devices/master1port2`. A query or fragment makes the mapping invalid, since DataLink sets the query itself.

A source of a device reads its input process data with `GET .../processdata/getdata/value`, and a source of a parameter reads `GET .../value`, both with the query `format=byteArray`. [Writing to assets](./writing.md) describes the sinks. `iolv_method` is `GET` for a source, or not set. `iolv_accessRights` must be `R`, `RO` or `RW` for a source, without case, so an IODD's `ro` and `rw` work too. Without it, a property counts as `R`, as in AID 1.2. `iolv_referenceToCondition` makes the mapping invalid, since AID does not say how a condition is checked.

The master answers with the bytes as an array of numbers: `{"value":[...]}` for a parameter and `{"iolink":{"valid":true,"value":[...]}}` for process data, also under `getData` or with the key `ioLink`, as in version 1.0.0 of the API's schema. Process data that the device marks as not valid is an error of the source.

`iolv_type` says how the datapoint is encoded, and DataLink needs it. DataLink takes these types, without case:

* `boolean` and `BooleanT`,
* `uint8` to `uint64` and `UInteger8` to `UInteger64`, `int8` to `int64` and `Integer8` to `Integer64`,
* `UIntegerT` and `IntegerT`, with an `iolv_bitLength`, or an `iolv_byteLength` of at most 8,
* `float32` and `Float32T`,
* `string` and `StringT`, as UTF-8 without trailing NULs.

Numbers are big-endian, as in IO-Link. `iolv_byteOffset` and `iolv_byteLength` select bytes, counted from the first byte of the payload. Without `iolv_byteLength`, a field takes the size of its type, else the rest of the payload, so an `iolv_byteOffset` needs an `iolv_byteLength` unless the type has a fixed size or is a string. `BooleanT`, `UIntegerT` and `IntegerT` have no fixed size. `iolv_bitOffset` and `iolv_bitLength` then select bits of those bytes, read as one big-endian number, with bit 0 its least significant bit, as an IODD counts them. Bits can be taken of booleans and integers, at most 64. A boolean with bit terms is one bit; without them, it is `true` if any bit of its bytes is set. A `float32` becomes the shortest decimal of the float32, and integers are exact up to 2^53 - 1.

`iolv_enumeratedValues` turns an integer into the text of its `iolv_decodedPayload`. The AID template has the value types of `iolv_encodedPayload` and `iolv_decodedPayload` the other way round, so DataLink reads the encoded payload as a decimal number, such as `10`, or a hexadecimal one, such as `0x0A`. A number or a text that appears twice makes the mapping invalid. A value that is not in the list is an error of the source, and a sink refuses a text that is not in it.

The property's `type` must fit what the datapoint decodes to: `number` or `integer` for numbers, `boolean` for booleans, and `string` for strings and enumerated values, or no `type`. Any other, or bits that do not fit their bytes, make the mapping invalid.

A property with `iolv_type` `complex` is read through its nested properties. Each nested property takes its place in the payload from the entry of the form's `iolv_payloadMapping` whose `iolv_referenceToProperty` refers to it, with the terms above. The reference is compared from the top-level property on, since the AID's own example points to the PROFINET interface there. A nested property without an entry makes the mapping invalid, and so does a mapping that uses the `complex` property itself as a source. [Scenarios](./scenarios.md#read-an-io-link-device) has an example.

## AAS Sources

A source that points to any element other than an AID property definition is an AAS source. DataLink reads its value from the AAS server with `GET .../$value` at the polling interval. In a mapping that writes to devices, it reads the value when an update event names its submodel, so such a mapping needs `events.source`.

## Next

[Scenarios](./scenarios.md) has a configuration for each protocol. If a device does not deliver values, see [Troubleshooting](./troubleshooting.md#a-source-has-no-value).
