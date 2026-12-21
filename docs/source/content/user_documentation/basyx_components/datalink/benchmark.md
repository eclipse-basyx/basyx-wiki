# MQTT benchmark

A device publishes a JSON message every 100 ms. When can an application
that subscribes to AAS updates see the new value?

The benchmark maps the message's `value` field to one string Property.
The timer starts just before the device publishes to Mosquitto with QoS 1.
It stops when the same test process receives the first matching update
from the BaSyx Java submodel repository. The test compares the whole
string, including a sequence number, timestamp and padding.

## Results on December 21, 2026

| Path | 256 B median | 256 B p95 | 16 KiB median | 16 KiB p95 |
| --- | ---: | ---: | ---: | ---: |
| BaSyx DataLink 0.3.0 | 4.41 ms | 9.94 ms | 4.84 ms | 10.61 ms |
| AAS-Camel-DMP | 7.08 ms | 12.56 ms | 7.54 ms | 12.13 ms |
| Node-RED 5.0.8 with nodered-dmp | 9.59 ms | 14.45 ms | 10.13 ms | 14.60 ms |
| Direct PATCH | 4.52 ms | 11.22 ms | 4.89 ms | 11.00 ms |

The run used Docker Desktop on an Apple M4 Pro (Linux ARM64, 14 virtual
CPUs, 23.4 GiB). Other containers were running on the host. The Java
repository kept the data in memory. All four paths produced exactly one
matching notification for each of the 300 measured values per size.

| Path | 256 B trial medians (ms) | 16 KiB trial medians (ms) |
| --- | --- | --- |
| BaSyx DataLink 0.3.0 | 8.46, 5.54, 3.45 | 6.22, 7.97, 4.05 |
| AAS-Camel-DMP | 7.14, 8.91, 6.66 | 8.92, 8.62, 6.60 |
| Node-RED 5.0.8 with nodered-dmp | 9.83, 9.45, 9.08 | 10.97, 10.02, 8.63 |
| Direct PATCH | 6.97, 4.31, 3.85 | 9.07, 4.91, 4.10 |

The same host ran Mosquitto, the mapper, the repository and the driver.
Each mapper had a limit of two CPUs and 2 GiB. These numbers describe one
mapping at ten messages per second. They do not predict the maximum number
of devices a deployment can handle.

## How to read the results

The median describes a typical update. The 95th percentile (p95) is the
time by which the subscriber received 95% of the matched updates.
Check the number of matches alongside the latency. When the repository
falls behind, DataLink can replace a pending value with a newer one.
An application that needs every sample should check for gaps under its
own load.

The direct PATCH sends the extracted value straight to the repository.
It skips the first trip through MQTT and the mapping, but the subscriber
still waits for the same repository event. The generated Node-RED flow
reads the Property and replaces it with a PUT. DataLink and AAS-Camel-DMP
PATCH the value directly. A different flow can give different results.

## Reproduce the comparison

From a checkout of [BaSyx DataLink](https://github.com/eclipse-basyx/basyx-datalink),
run the following commands with Git, Docker Compose, a POSIX shell and
Python 3.9 or later.

```sh
./benchmark/run.sh quick
./benchmark/run.sh
```

The first command checks the setup with 20 measured messages per system.
The second runs three trials. Each trial starts a fresh mapper and uses
five seconds of warm-up and ten seconds of measurement for each message
size. The broker and repository run throughout. The script prints the
directory containing the individual samples.

See the [benchmark files](https://github.com/eclipse-basyx/basyx-datalink/tree/main/benchmark)
for image versions, the mapping setup and the original CSV. The test
uses the [Aalborg fixture](https://github.com/AAU-AASPIRE/aas-camel-dmp/tree/67d26f89aecb49f4680a5a35fadd1af8502724a7/evaluation)
with a different timer and storage backend. Compare systems from the same
run on the same host.
