# Protocols

DataLink reads device sources over HTTP, MQTT, Modbus TCP, OPC UA and SNMP. The binding comes from the supplemental semantic ID of the AID interface. Any other binding makes the mapping invalid. DataLink can also write to properties of these bindings; [writing to assets](./writing.md) describes the forms it needs.

| Binding | How DataLink reads |
|---|---|
| HTTP | polled with `GET` |
| MQTT | subscribed |
| Modbus TCP | polled |
| OPC UA | subscribed if the property is `observable`, else polled |
| SNMP | polled with `GET`; traps are not supported |
| AAS source | polled with `GET .../$value`; in a mapping that writes to devices, read on update events instead |

## Polling

The interval of a polled source is its `PollingInterval` in the AIMC, else the mapping's `DefaultPollingInterval`, else `polling.default` (10 s). Intervals below `polling.minimum` (100 ms) are raised to it, so AIMC content can not make DataLink poll a device in a tight loop.

Sources with the same request (endpoint, form and credential) and the same interval share one request per tick, also across mappings. Each source takes its own value from the answer, such as another key of the same JSON response.

After three polled reads in a row that did not reach an HTTP origin, an OPC UA endpoint or an SNMP agent, such as a refused connection or a timeout, its reads fail at once for a backoff from 1 s to 30 s, instead of each waiting for a timeout. An answer of the device, such as an HTTP 404, a bad status of a node or an error status of an agent, does not count. A Modbus device backs off from the first failure.

## Decoding Values

DataLink decodes a value by the form's `contentType`, else the endpoint's, and the property's `type`. Without a content type in the AID, it uses the content type of the response or message, else JSON.

* `application/json` is parsed as JSON. Nested properties are taken out by key.
* `text/plain` is parsed according to `type` (`number`, `integer`, `boolean` or `string`).
* Numbers are 64 bit floating point numbers. An `integer` above 2^53 - 1 is an error, not a rounded value.

A value that does not decode is an error of the source.

## HTTP

The `base` must be `http` or `https`. The form must use `htv_methodName` `GET`, and its `href` must keep the origin of `base`. HTTP redirects are not followed. `htv_headers` is not supported yet, so a form with headers makes the mapping invalid.

## MQTT

The `base` must be `mqtt` or `tcp`. MQTT over TLS or WebSocket is not supported for devices yet. The form must use `mqv_controlPacket` `subscribe`. The `href` is the topic name, with one leading `/` removed. Topic filters with `+` or `#` make the mapping invalid.

DataLink holds one connection per broker and credential, and subscriptions of all mappings share it. A failed subscription is tried again with a backoff from 1 s to 30 s.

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

## SNMP

The `base` is `snmp`, with the agent's host and port, 161 by default. The `href` is the OID, such as `1.3.6.1.2.1.1.5.0`, with or without a leading `.` or `/`, or `snmp://host:port/OID` at the agent of `base`. An OID that BER can not encode, such as one whose first number is above 2, makes the mapping invalid.

The version is the form's `snmpv_version`, else `protocolVersion` of the endpoint metadata: `SNMPv1` or `SNMPv2c`, the default. SNMPv3 makes the mapping invalid. The form's `snmpv_pduType` is optional. It must be `GetRequestPDU` for a source and `SetRequestPDU` for a sink; without it, a form does both.

A property of type `integer`, `number` or `string` can be read, or one without a type. SNMP has no booleans and no nested properties. The integer types (INTEGER, Counter32, Gauge32, TimeTicks, Unsigned32, Counter64) become numbers, up to 2^53 - 1. An Opaque float becomes the shortest decimal of the float32. An OCTET STRING becomes text without trailing NULs, and must be UTF-8 without control characters other than tab and line breaks. An IpAddress and an OID become text. Text is then parsed by `type`, as for `text/plain`. No object at the OID, or an error status of the agent, is an error.

The community string comes from DataLink's configuration, never from the AID. The interface uses a `psk` scheme, and the community is the `key` of its [credential binding](./security.md#device-credentials), not the scheme's `identity`, which would put it in the AID. With only `nosec`, DataLink sends `public`, the common read-only community. Any other scheme, or two `psk` schemes, make the mapping invalid. A form with its own `security` gives that object its own community, as AID 1.2 suggests for subtrees.

Each request goes over a UDP socket of its own, which the allowlist checks like a connection. Answers from any other address than the agent's are dropped. DataLink waits 5 s for the answer and does not resend. The backoff after three failed reads (see [Polling](#polling)) is kept per agent, version and community, since an agent drops, without an answer, a request with a version or community it does not take.

## AAS Sources

A source that points to any element other than an AID property definition is an AAS source. DataLink reads its value from the AAS server with `GET .../$value` at the polling interval. In a mapping that writes to devices, it reads the value when an update event names its submodel, so such a mapping needs `events.source`.

## Next

[Scenarios](./scenarios.md) has a configuration for each protocol. If a device does not deliver values, see [Troubleshooting](./troubleshooting.md#a-source-has-no-value).
