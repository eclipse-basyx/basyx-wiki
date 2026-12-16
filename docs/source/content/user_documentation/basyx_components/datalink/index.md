# BaSyx DataLink

BaSyx DataLink keeps the values in your Asset Administration Shells in step with your assets. It reads values from devices over HTTP, MQTT, Modbus TCP and OPC UA, can compute new values from them in Lua, and writes the results to submodel elements.

DataLink is written in Go and succeeds the archived [BaSyx DataBridge](../databridge/index.md). The source code is in [eclipse-basyx/basyx-datalink](https://github.com/eclipse-basyx/basyx-datalink), and the image is [eclipsebasyx/datalink](https://hub.docker.com/r/eclipsebasyx/datalink) on Docker Hub.

```{warning}
DataLink is at version 0.x. Expect breaking changes between releases, and test it carefully before you rely on it in production.
```

## How It Works

DataLink has no mapping configuration of its own and no UI. You describe your assets and mappings in two standard submodels of the shell:

* The *Asset Interfaces Description* (AID 1.2, IDTA 02017) says how to reach the asset: its interfaces, endpoints, security schemes and properties.
* The *Asset Interfaces Mapping Configuration* (AIMC 2.0, IDTA 02027) says which asset properties go to which submodel elements. Each mapping has sources, an optional Lua transformation and sinks.

The asset interfaces app of [BaSyx Studio](https://github.com/eclipse-basyx/basyx-studio) creates and edits both submodels. DataLink finds every AIMC submodel in your BaSyx infrastructure, connects to the assets and writes their values. When you save a change in Studio, DataLink picks it up and restarts only the mappings you changed.

```mermaid
flowchart LR
  studio[BaSyx Studio<br/>asset interfaces app] -- edits AID and AIMC --> aas[(BaSyx Go<br/>AAS Environment)]
  aas -- AIMC, AID, events --> dl[DataLink]
  dl -- reads over HTTP, MQTT,<br/>Modbus TCP, OPC UA --> dev[Assets]
  dl -- writes values<br/>PATCH .../$value --> aas
  studio -. browse, read, dry run .-> dl
```

```{figure} images/studio-mapping-blocks.webp
:alt: BaSyx Studio with the mapping editor of its asset interfaces app: three voltage readings of a power meter over HTTP flow through Combine, Calculate, Scale and Round blocks into the average voltage and the voltage imbalance

A mapping in BaSyx Studio. DataLink runs it: it reads the three voltages over HTTP, runs the blocks as Lua and writes the two results to the shell.
```

DataLink's own configuration file says where the AAS servers are, which networks DataLink may connect to, and where device passwords and other secrets come from.

## Where to Start

| You want to | Read |
|---|---|
| see DataLink work in a few minutes | [Try the Demo](./getting_started.md) |
| connect a device of your own with Docker Compose or the starter kit | [Connect Your First Asset](./first_asset.md) |
| run DataLink on Kubernetes with the BaSyx Helm chart | [Run on Kubernetes](./kubernetes.md) |
| solve a specific task, such as a secured OPC UA server, a Modbus device, registries or Kafka events | [Scenarios](./scenarios.md) |
| find out why a mapping does not run | [Troubleshooting](./troubleshooting.md) |
| know what DataLink does not do | [Limits](./limits.md) |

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
transformations
security
reconfiguration
scaling
observability
limits
```

## Coming from the DataBridge

The DataBridge was configured with JSON files for routes, sources, sinks and JSONata transformations. DataLink reads the same information from the AID and AIMC submodels, so there are no files to migrate one to one. Model the asset in an AID, the routes as mappings in an AIMC, and rewrite JSONata transformations in Lua or with the blocks of BaSyx Studio.

DataLink reads devices over HTTP, MQTT, Modbus TCP and OPC UA. It has no counterpart for the DataBridge integrations of Kafka, ActiveMQ, Eclipse Hono or PLC4X as data sources.

## Further Reading

The [design document](https://github.com/eclipse-basyx/basyx-datalink/blob/main/docs/design.md) in the DataLink repository explains each step and the boundaries of trust in detail. The admin API is described in [openapi.yaml](https://github.com/eclipse-basyx/basyx-datalink/blob/main/internal/admin/openapi.yaml).
