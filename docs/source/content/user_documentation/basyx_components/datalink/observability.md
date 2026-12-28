# Admin API and Observability

The admin API listens on `admin.listen`, port 8081 by default, and describes itself at `GET /openapi.yaml`. The [security](./security.md#admin-api) page describes its roles and tokens.

| Request | Purpose | Role |
|---|---|---|
| `GET /mappings` | the status of all mappings on this replica | `datalink-viewer` |
| `GET /mappings/{id}` | the status of one mapping | `datalink-viewer` |
| `POST /reload` | run a full discovery | `datalink-operator` |
| `POST /dry-run` | evaluate a mapping from the request once, without writing | `datalink-device` |
| `POST /read` | read one AID property once | `datalink-device` |
| `POST /browse` | list the nodes of an OPC UA server or the topics of an MQTT broker | `datalink-device` |
| `GET /healthz`, `GET /readyz` | probes | none |

## Mapping Status

`GET /mappings` lists each mapping on this replica, sorted by ID. A mapping's ID is the AIMC submodel ID and the index of the mapping, such as `urn:example:sm:pm-200:aimc#1`. In `GET /mappings/{id}` the ID is base64url encoded.

Each mapping is in one of these states:

| State | Meaning |
|---|---|
| `starting` | not evaluated yet |
| `running` | evaluated without error. Check `sinkValues` and their times to see what was written. |
| `degraded` | running, but a source has no fresh value |
| `failing` | the last evaluation failed, such as with a Lua error, writes to the AAS or to a device fail, or a source value came from DataLink's own write and the mapping's device sinks lead back to it (a loop) |
| `invalid` | the AIMC content is wrong, and the mapping does not run |

The status also has the last error with its source or sink, the findings of an invalid mapping, the last value of each source and the last value written to each sink.

From DataLink 0.5.0, check these fields when a Property stops changing.

* `sourceValues` keeps the last usable reading and its receipt time. OPC UA can also supply source and server timestamps, a status code and severity. Check `sourceFailures` for a later failed observation.
* `sourceFreshness` lists inputs outside their [configured limits](./configuration.md#freshness-and-quality). The reason can be silence, age, a missing timestamp or a future timestamp.
* `outputs` shows the inputs, quality and freshness for each SinkId. Compare `lastUsable` with `pending`, `active`, `failed` and `written`. An unchanged result can renew the evidence without another write.

## Browse, Read and Dry Run

BaSyx Studio uses these requests while you edit mappings.

`POST /browse` takes a reference to an interface of a stored AID, or a `base`. With the reference, DataLink uses the interface's security and the bound credential. With a `base`, it connects without security and credentials, but with an `mqtts` base over TLS and with the client certificate that `devices.mqtt.certificates` has for that broker. For OPC UA, it lists the objects and variables one level below a node, the Objects folder by default. For MQTT, it subscribes to a `filter` (`#` by default) for 5 s and lists the topics it got messages on. Topics that publish nothing in that time are missing.

`POST /read` reads one property of a stored AID once. `POST /dry-run` compiles a mapping from the request, reads each source once, runs the transformation and returns each sink's value. Its sources and sinks must point to stored submodels. AAS sources are not read in a dry run. From 0.5.0, a failed device read blocks dependent results even when Lua supplies a default. A dry run has no stored mapping ID, so it cannot test the optional source and output policies in YAML.

All three go through the allowlist. At most 4 of them run at once, each has 15 s, and a request body has at most 1 MiB. Dry runs run one transformation at a time. The [OpenAPI description](https://github.com/eclipse-basyx/basyx-datalink/blob/main/internal/admin/openapi.yaml) has the request formats: a dry run takes the mapping as `mapping`, an AIMC 2.0 MappingConfiguration in the AAS JSON format with the transformation base64 encoded, and the values of its AAS sources as `values`, by SourceId.

## Probes

`GET /healthz` reports that the process is alive. `GET /readyz` reports ready once a discovery has been applied and, with Leases, the replica counts itself as live.

## Logs

DataLink logs JSON to standard error, one record per change of a mapping's state, with the mapping's ID and the error. Further errors while the state stays the same are not logged again. Failed writes are logged per retry. Written values are logged only at debug level, except writes to devices, which are logged at info level with their value (see [writing to assets](./writing.md)).

## Metrics

With `metrics.listen` set, such as `:9090`, DataLink serves Prometheus metrics at `GET /metrics`:

| Metric | Meaning |
|---|---|
| `datalink_plans{state}` | the mappings on this replica by state |
| `datalink_evaluation_duration_seconds{result}` | evaluations by result: `ok`, `error` or `waiting` |
| `datalink_lua_errors_total` | evaluations that failed in the transformation |
| `datalink_sources_stale` | sources outside their configured limits on this replica from 0.5.0 |
| `datalink_freshness_transitions_total{result}` | transitions to `stale` or `recovered` from 0.5.0 |
| `datalink_reads_total{endpoint,result}` | values and errors of sources, by device origin or `aas` |
| `datalink_writes_total{result}` | writes to the AAS: `ok`, `refused` or `failed` |
| `datalink_device_writes_total{endpoint,result}` | writes to devices by origin: `written`, `sent`, `refused`, `failed`, `unknown` |
| `datalink_connections{protocol}` | open MQTT, Modbus, EtherNet/IP, S7 and OPC UA connections |
| `datalink_event_lag_seconds` | from a change in BaSyx Go until DataLink takes the event |

The metrics name device origins but no values. An IO-Link master is named as in the AID's `base`, such as `iolink.http://master-3.plant.example.com`, not by its `http` origin. The endpoint needs no token.

## Traces

With `traces.endpoint` set, DataLink sends OpenTelemetry traces over OTLP/HTTP. Each evaluation is an `evaluate` span, and each attempt to write a sink is a `write` span below it. Spans carry no source or sink values, but an error message may quote a value that did not fit. The `OTEL_` environment variables of the OpenTelemetry SDK set headers, certificates, the sampler and resource attributes. The service name is `datalink` by default.

## Next

[Troubleshooting](./troubleshooting.md) explains what to do for each state.
