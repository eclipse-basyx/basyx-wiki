# BaSyx DataLink

BaSyx DataLink keeps values in your Asset Administration Shells in sync with your devices. It reads device data, optionally transforms it in Lua and writes the results to submodel elements. Since 0.2.0, you can also allow mappings to write to devices.

DataLink 0.3.0 adds BACnet/IP, CAN, EtherNet/IP, IO-Link, MTConnect, Siemens S7, SNMP and Sparkplug B over MQTT. Check the [protocol table](./protocols.md) for the version each example needs. DataLink 0.4.0 adds [MQTT over TLS](./security.md#mqtt-over-tls), a [memory limit](./transformations.md#memory) for transformations and ordered delivery with [`aas.writes.queues`](./configuration.md).

DataLink is written in Go and succeeds the archived [BaSyx DataBridge](../databridge/index.md). The source code is in [eclipse-basyx/basyx-datalink](https://github.com/eclipse-basyx/basyx-datalink), and the image is [eclipsebasyx/datalink](https://hub.docker.com/r/eclipsebasyx/datalink) on Docker Hub.

```{warning}
DataLink is at version 0.x. Expect breaking changes between releases, and test it carefully before you rely on it in production.
```

## Upgrading from 0.4.1

DataLink 0.5.0 can [detect a silent publisher and check measurement quality](./configuration.md#freshness-and-quality). The checks are optional. Keep your AID and AIMC. Test these cases even if you keep the defaults.

* A failed device read blocks outputs that depend on that input, even if Lua returns a default. This also applies to a dry run. If DataLink cannot determine which inputs an output uses, it assumes all of them.
* A changed input can cancel a waiting unordered device command that used it, even if Lua returns no replacement. An ordered device sequence without Lua needs all its inputs. A failure can stop later steps, including a reset. A send already in flight can finish.

## Upgrading from 0.4.0

DataLink 0.4.1 needs no changes to your configuration. It fixes two problems:

* The memory of the container grew over hours on hosts that have transparent huge pages set to `always`, such as Docker Desktop. The image now sets `GODEBUG=disablethp=1`. Set it yourself if you run the binary without the image, and keep it if you set `GODEBUG` for something else. [Memory](./kubernetes.md#memory) has the values to expect.
* Some OPC UA servers refused anonymous sessions with `BadIdentityTokenInvalid`.

## Upgrading from 0.3.0

Lua transformations now run in worker processes with a memory limit. If your mappings have transformations, check the memory of the container before you upgrade. With the defaults and 4 or more CPUs, the workers can need up to about 630 MiB on top of DataLink's own memory. A transformation that needs more than 128 MiB makes its mapping `failing`, and at most 4 transformations run at the same time. [Memory](./transformations.md#memory) explains the settings.

The [changelog](https://github.com/eclipse-basyx/basyx-datalink/blob/main/CHANGELOG.md) lists all changes.

## Upgrading from 0.2.0

Device writes remain off by default. If you have entries in `devices.writes.allow`, review the mappings that read AAS values before upgrading. In 0.3.0, a mapping can forward a value another mapping wrote to the AAS. For example, a reading from one asset can now control a fan on another asset.

The [loop check](./writing.md#what-datalink-writes) treats all interfaces of one AID as the same asset. It only sees mappings on the same replica. Check for [loops between AIMCs on different replicas](./scaling.md#how-replicas-share-the-work). Within one AIMC, cycles through the same HTTP URL or MQTT broker and topic now make a mapping invalid even if the read and write use separate property definitions.

## How It Works

DataLink has no mapping configuration of its own and no UI. You describe your assets and mappings in two standard submodels of the shell:

* The *Asset Interfaces Description* (AID 1.2, IDTA 02017) says how to reach the asset: its interfaces, endpoints, security schemes and properties.
* The *Asset Interfaces Mapping Configuration* (AIMC 2.0, IDTA 02027) says which asset properties go to which submodel elements. Each mapping has sources, an optional Lua transformation and sinks.

The asset interfaces app of [BaSyx Studio](https://github.com/eclipse-basyx/basyx-studio) creates and edits both submodels. DataLink finds every AIMC submodel in your BaSyx infrastructure, connects to the assets and writes their values. When you save a change in Studio, DataLink picks it up and restarts only the mappings you changed.

```mermaid
flowchart LR
  studio[BaSyx Studio<br/>asset interfaces app] -- edits AID and AIMC --> aas[(BaSyx Go<br/>AAS Environment)]
  aas -- AIMC, AID, events --> dl[DataLink]
  dl -- reads over HTTP, MTConnect, MQTT,<br/>Modbus TCP, CAN, EtherNet/IP, Siemens S7, OPC UA,<br/>BACnet/IP, SNMP, IO-Link --> dev[Assets]
  dl -- writes values<br/>PATCH .../$value --> aas
  studio -. browse, read, dry run .-> dl
```

```{figure} images/studio-mapping-blocks.webp
:alt: BaSyx Studio with the mapping editor of its asset interfaces app: three voltage readings of a power meter over HTTP flow through Combine, Calculate, Scale and Round blocks into the average voltage and the voltage imbalance

A mapping in BaSyx Studio. DataLink runs it: it reads the three voltages over HTTP, runs the blocks as Lua and writes the two results to the shell.
```

DataLink's own configuration file says where the AAS servers are, which networks DataLink may connect to, and where device passwords and other secrets come from.

## Where to Start

If you are new to DataLink, start with [Try the Demo](./getting_started.md). It runs a simulated power meter with Docker Compose, and you see values arrive in the shell within a few minutes. [Connect Your First Asset](./first_asset.md) then walks you through a device of your own, from the AID in Studio to a transformation built from blocks.

For a cluster, [Run on Kubernetes](./kubernetes.md) adds DataLink to the BaSyx Helm chart in three stages: the plain setup, then Keycloak and Studio, then access control and failover.

The [device benchmarks](./benchmark.md) compare latency, distinct writes and resource use for DataLink, AAS-Camel-DMP and Node-RED on BaSyx Go with PostgreSQL.

Once DataLink runs, [Scenarios](./scenarios.md) covers the setups that come after the first device: a secured OPC UA server, a Modbus device, registries instead of one repository, or events over Kafka. When a mapping does not write what you expect, go to [Troubleshooting](./troubleshooting.md). [Limits](./limits.md) lists what DataLink does not do. Read it before you plan a production setup.

```{toctree}
:hidden:
:maxdepth: 1
:caption: Guides

getting_started
first_asset
kubernetes
scenarios
troubleshooting
```

```{toctree}
:hidden:
:maxdepth: 1
:caption: Reference

configuration
protocols
writing
transformations
security
reconfiguration
scaling
observability
benchmark
limits
```

## Coming from the DataBridge

The DataBridge was configured with JSON files for routes, sources, sinks and JSONata transformations. DataLink reads the same information from the AID and AIMC submodels, so there are no files to migrate one to one. Model the asset in an AID, the routes as mappings in an AIMC, and rewrite JSONata transformations in Lua or with the blocks of BaSyx Studio.

DataLink reads devices over HTTP, MTConnect, MQTT, Modbus TCP, CAN, EtherNet/IP, Siemens S7, OPC UA, BACnet/IP, SNMP and IO-Link. It has no counterpart for the DataBridge integrations of Kafka, ActiveMQ, Eclipse Hono or PLC4X as data sources.

## Further Reading

The [design document](https://github.com/eclipse-basyx/basyx-datalink/blob/main/docs/design.md) in the DataLink repository explains each step and the boundaries of trust in detail. The admin API is described in [openapi.yaml](https://github.com/eclipse-basyx/basyx-datalink/blob/main/internal/admin/openapi.yaml).
