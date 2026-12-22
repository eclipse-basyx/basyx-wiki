# Device benchmarks

For ordered updates on a small CPU and memory budget, DataLink had the
best results of the three configurations we tested. At 1,000 MQTT updates/s
to one AAS Property, only ordered DataLink confirmed every value in sequence
in all five trials. Node-RED PATCH had the lowest p95 and p99 latency.
All three mappers returned the correct final value in every valid trial.

We used BaSyx Go 1.1.7 with PostgreSQL 18 on a shared Apple M4 Pro running
Docker Desktop. Each mapper had two CPUs and 2 GiB. The ordered results
use development builds. The [0.3.0 release baseline](#release-baseline)
uses latest-value delivery.

## One minute at 1,000 updates/s

We ran each mapper separately on a fresh stack. Each trial sent 60,000
distinct 256 B messages over MQTT QoS 1, one per millisecond after warm-up.
The observer counted the first successful PATCH response for each exact
target and value. It allowed one second of grace after the minute.

| Mapper | Confirmed by grace | Complete in order | Inversions | Peak concurrent PATCHes | Backlog checks |
| --- | ---: | ---: | ---: | ---: | ---: |
| DataLink ordered | 300,000/300,000 | 5/5 | 0 | 1 | 4/5 |
| Node-RED PATCH | 300,000/300,000 | 0/5 | 5,862 | 507 | 5/5 |
| AAS-Camel-DMP | 299,830/300,000 | 4/5 | 0 | 1 | 3/5 |

Complete in order requires all 60,000 confirmations in sequence by grace
and a matching final GET. An inversion means the next confirmation had
a lower sequence number than the previous one. The observer saw inversions
in every Node-RED trial. Camel missed 170 values in one trial. A final GET
alone would have missed both problems.

The DataLink writer waits for the response before sending the next PATCH.
The Node-RED flow allowed requests to overlap. The proxy counted concurrent
write handlers and recorded response order. These observations cannot
establish database commit order. The backlog check allows the mean number
of outstanding writes to rise by at most ten from the first ten seconds
to the last ten.

![Mean CPU and Docker working set. Ordered DataLink used 15.82% and 18.05 MiB, Node-RED PATCH 31.44% and 274.98 MiB, and AAS-Camel-DMP 37.37% and 419.87 MiB.](images/mapper-resources.svg)

| Mapper | Mean CPU % | Mean MiB | Peak MiB | p50 ms | p95 ms | p99 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DataLink ordered | 15.82 | 18.05 | 21.71 | 0.768 | 95.906 | 268.630 |
| Node-RED PATCH | 31.44 | 274.98 | 284.45 | 0.870 | 8.707 | 149.312 |
| AAS-Camel-DMP | 37.37 | 419.87 | 552.75 | 0.874 | 420.785 | 835.323 |

CPU and working set cover the mapper container alone. We averaged the
five trial means. CPU is a percentage of one logical core. Peak memory
is the largest sample. Latency runs from dispatch to first confirmation.
The percentiles pool individual intervals per mapper using nearest rank,
including grace. Missing values have no latency sample.

Only one DataLink trial met both targets of p95 below 50 ms and p99 below
100 ms. These measurements do not establish a sustained 1,000/s guarantee.

The [trial logs and reproduction steps](https://github.com/eclipse-basyx/basyx-datalink/tree/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/benchmarks/reliability/results/mappers)
include all 15 valid trials and one excluded Node-RED attempt. Its driver
fell 69 ms behind the schedule, above the 50 ms limit. The December 22,
2026 run used `b61bde6` with the DataLink application from `fbf3c2f`,
Node-RED 5.0.8 and AAS-Camel-DMP `67d26f8` with its default 1,024 waiting
evaluations. DataLink used a queue of 4,096 including active work and
a write limit of 10,000/s.

## Short MQTT sweeps

The [short sweeps](https://github.com/eclipse-basyx/basyx-datalink/blob/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/benchmarks/README.md#latency-and-burst-rates)
used DataLink `7eb6d8b` before merge. The default keeps the latest pending
value per sink and caps writes at 50/s per replica. Raising the limit
still allows intermediate values to be replaced. The [ordered mode](https://github.com/eclipse-basyx/basyx-datalink/blob/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/docs/design.md#ordered-delivery-to-aas-properties)
uses a bounded queue for each selected mapping. A full queue drops the incoming
update.

![Peak confirmed writes per second and p95 latency at 10 updates/s. Ordered DataLink reached 1,624 and 9.46 ms, Node-RED PATCH 1,985.50 and 10.77 ms, and AAS-Camel-DMP 1,450.75 and 14.16 ms.](images/mapper-speed.svg)

The chart uses the higher DataLink limit. Peak counts distinct confirmations
per second during the fastest four-second burst with valid input. It
excludes grace and can include a burst with missing values. The p95
comes from a separate test at 10 updates/s. Both used 256 B messages.

The latency columns show median / p95 milliseconds over 90 values per
payload. The other columns give updates/s. All is the highest tested
rate where every valid trial confirmed every value by grace. First gap
is the lowest rate with a miss. Flat requires at least 99.9% delivery
and no increase in outstanding writes from midpoint to end.

| Path | 256 B (ms) | 16 KiB (ms) | All | First gap | Flat | Peak |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| DataLink latest · 50/s | 4.90 / 9.55 | 6.34 / 11.31 | 50 | 56 | 50 | 50.25 |
| DataLink latest · 10,000/s | 6.94 / 11.02 | 6.10 / 11.83 | 300 | 400 | 300 | 1,346.75 |
| DataLink ordered · 50/s | 5.02 / 9.09 | 8.20 / 11.59 | 62 | 68 | 50 | 50.25 |
| DataLink ordered · 10,000/s | 6.43 / 9.46 | 6.35 / 11.25 | 2,000 | 2,500 | 500 | 1,624 |
| Node-RED PATCH | 5.67 / 10.77 | 8.54 / 13.73 | 2,000 | 2,500 | 1,000 | 1,985.50 |
| AAS-Camel-DMP | 7.89 / 14.16 | 7.20 / 14.02 | 1,500 | 2,000 | 1,000 | 1,450.75 |
| Node-RED RWTH | 39.39 / 325.45 | 39.60 / 346.55 | 400 | 450 | 400 | 457 |
| Direct PATCH | 2.47 / 7.29 | 3.42 / 9.48 | 1,500 | — | 1,500 | 1,500 |

Node-RED PATCH had the highest peak. At 2,000 inputs/s, it confirmed all
8,000 values twice, but the final GET differed from the last input on the
repeat. Ordered DataLink also confirmed all 8,000 twice. It needed grace
for 1,529 and 1,536 confirmations. Its peak came at 2,500 inputs/s, when
only 8,385 of 10,000 values arrived by grace.

Direct PATCH bypasses MQTT and the mapper. Its driver used up to 24
persistent connections. No valid trial had a gap, but four trials failed
the input checks. The test did not establish the repository's limit.

At 1,000/s with the higher limit, latest delivery confirmed 3,924/4,000
and ordered delivery confirmed 4,000/4,000. One ordered confirmation
arrived during grace. The [short-trial resource table](https://github.com/eclipse-basyx/basyx-datalink/blob/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/benchmarks/README.md#four-seconds-at-1000-updatess)
covers this four-second workload. The one-minute results above use
separate trials that also check order.

## Mapping scale and recovery

The scale test used eight queue slots per ordered mapping. The table
compares `7eb6d8b` with the release baseline. The newer driver checked each
response timestamp against the end of grace. The baseline counted the
first batch collected after grace, which could extend the window.

Across 1,000 mappings at one update/s each, both modes on `7eb6d8b`
at 10,000 writes/s confirmed 8,000/8,000 over two trials. At 50/s,
latest confirmed 501/8,000 by grace and ordered confirmed 500/8,000.
Node-RED PATCH confirmed 1,520/4,000 and 4,000/4,000. Camel did not
complete the startup check at this scale.

Late counts confirmations during grace. Extra counts later confirmations
as the queue drained. Missing counts values still absent after drain.
Writes/s excludes grace. CPU is the mean percentage of one logical core. Idle, mean and peak show Docker working set in MiB.

| Mode · limit/s | Valid trials | Late | Extra | Missing | Writes/s | CPU % | Idle MiB | Mean MiB | Peak MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.3.0 · 50 | 2 | 100 | 1818 | 5680 | 50.25 | 9.68 | 136.15 | 157.72 | 167.33 |
| 0.3.0 · 10,000 | 2 | 35 | 0 | 0 | 995.62 | 17.76 | 132.48 | 141.27 | 145.71 |
| latest · 50 | 2 | 100 | 1818 | 5681 | 50.12 | 9.57 | 132.58 | 156.24 | 169.82 |
| latest · 10,000 | 2 | 1 | 0 | 0 | 999.88 | 15.05 | 123.56 | 105.87 | 124.30 |
| queued · 50 | 2 | 100 | 7500 | 0 | 50.00 | 10.55 | 147.38 | 141.59 | 150.91 |
| queued · 10,000 | 2 | 0 | 0 | 0 | 1000.00 | 14.84 | 135.27 | 147.54 | 172.43 |

### Sustained load and recovery

Each hour scheduled 3,600,000 updates over 1,000 mappings. Both
ordered runs confirmed every value. Latest delivery missed 5,000 and
3,000 values. All four runs are inconclusive because maximum driver
lag reached 69 to 86 ms against a 50 ms limit. The mean working set rose
27% to 56% between the first and last ten minutes. All 1,000 final values
matched in every run, with zero restarts.

After a 30-second interruption all six repository tests and three of
six broker tests recovered all final values within a minute. Recovery
does not restore every reading missed during an outage.

[Five loaded handoffs](https://github.com/eclipse-basyx/basyx-datalink/tree/b7779432bba22a19f1218a51c10fb3a7be96b490/benchmarks/reliability/results/handoff) on the Go 1.1.6 integration fixture
had zero repeats across 2,810 successful Property PATCHes. One extra
attempt returned HTTP 502 at scale-down. Every device command arrived
once in order. The slowest takeovers took 7.28 seconds after shutdown
and 23.30 seconds after a freeze.

[Candidate comparison and raw data](https://github.com/eclipse-basyx/basyx-datalink/blob/fbf3c2fa79b22d51bc2d5acc2c13e9bde1683f34/benchmarks/results/comparison.md) include the
simulated devices, working set and CPU samples and individual failures.

## Earlier ordered trials

### One minute of ordered delivery

[These nine trials](https://github.com/eclipse-basyx/basyx-datalink/tree/2a07e2603b1fb991b78ac807b05fcfa7dc1cec88/benchmarks/reliability/results/hot)
used the strict PATCH check from [#72](https://github.com/eclipse-basyx/basyx-datalink/pull/72).
Each configuration ran three times in a fresh stack with one Property,
1,000 distinct 256 B messages per second, MQTT QoS 1, two CPUs and 2 GiB.
DataLink `4f190db` used a write limit of 10,000/s. All nine inputs were valid.
Every value arrived in order by the end of one second of grace.

| Configuration | By grace | Backlog checks | CPU % | Mean MiB | Peak MiB | p50 ms | p95 ms | p99 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DataLink · 4,096 | 180,000/180,000 | 3/3 | 16.32 | 17.73 | 20.36 | 0.779 | 228.839 | 581.467 |
| Camel · 1,024 | 180,000/180,000 | 2/3 | 37.25 | 401.28 | 494.73 | 0.911 | 234.649 | 495.499 |
| Camel · 4,096 | 180,000/180,000 | 1/3 | 37.17 | 411.75 | 489.20 | 0.901 | 688.262 | 1013.013 |

The percentiles pool 180,000 dispatch-to-first-success intervals per
row using nearest rank. CPU is the mean percentage of one logical core.
Mean memory averages the three trial means of Docker working set and
peak memory is the largest sample. The backlog check allows an increase
of at most ten values between the first and last ten-second means.

DataLink used less CPU and memory in these trials. Default Camel had
the lower pooled p99. All 4,497 DataLink delays above 500 ms occurred
in a single run, whose peak backlog reached 716. The host was shared.
Three trials per setting cannot isolate the effect of queue size.
DataLink counts active work toward its limit. Camel counts waiting
evaluations and merges a trigger into the newest one when full.
Preliminary runs used a different observer and are excluded.

### Before and after replica handoff changes

[Individual trials, configurations and raw responses](https://github.com/eclipse-basyx/basyx-datalink/tree/b7779432bba22a19f1218a51c10fb3a7be96b490/benchmarks/reliability/results/handoff)
cover five valid runs per revision with the same method as the nine
trials above. The first row is the build before the replica changes.
Both revisions delivered all 300,000 values in order by grace, with
no repeated successes, failed requests, replacements, overflows or
restarts. The rows pool the individual dispatch-to-first-success
intervals by revision. Peak memory is the highest sampled working set.

| Configuration | By grace | Backlog checks | CPU % | Mean MiB | Peak MiB | p50 ms | p95 ms | p99 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| d6f6de6 | 300,000/300,000 | 3/5 | 15.51 | 19.16 | 21.94 | 0.736 | 35.134 | 153.070 |
| 7eb6d8b | 300,000/300,000 | 4/5 | 15.92 | 19.13 | 22.24 | 0.754 | 90.628 | 211.407 |

In this earlier series on `7eb6d8b`, two trials met both latency
targets. The other three missed both. One also
exceeded the backlog growth limit. The pooled tail increased from
d6f6de6. Both revisions used less mean CPU and memory than the earlier
Camel controls. These measurements do not establish a sustained
1,000/s guarantee for one Property.

## Release baseline

The following tables use DataLink 0.3.0 and the controls from the
December 21, 2026 run. The higher limit was 10,000 AAS writes/s.

### MQTT to one Property

| Path | 256 B median / p95 (ms) | 16 KiB median / p95 (ms) | All values (updates/s) | First gap (updates/s) |
| --- | --- | --- | --- | --- |
| DataLink 0.3.0 | 3.96 / 9.52 | 6.47 / 10.96 | 50 | 56 |
| DataLink, higher limit | 3.68 / 7.98 | 5.71 / 12.16 | 200 | 250 |
| AAS-Camel-DMP | 6.49 / 13.41 | 7.59 / 12.10 | 1000 | 1500 |
| Node-RED, PATCH | 5.45 / 7.43 | 6.47 / 9.14 | 1500 | — |
| Node-RED, RWTH flow | 40.12 / 311.10 | 40.83 / 489.88 | 300 | 500 |
| Direct PATCH | 3.70 / 7.83 | 4.86 / 8.89 | 1000 | — |

“All values” is the highest tested rate where every valid trial
confirmed every distinct value by the first collection after a
one-second grace period. Collection overhead could extend that window.
“First gap” is the lowest tested rate with a missing value. A dash
means the test found no gap in the valid trials. At 1,500/s the
Node-RED PATCH flow had one valid trial. The sender fell behind
on the repeat. Its highest rate without backlog growth was 1,000/s.

Each latency cell gives the median and 95th percentile in milliseconds.
The three trials sent 90 values per path and size. Times cover matched
values. Direct PATCH bypasses MQTT and the mapper. The explicit Node-RED
flow uses PATCH. The flow generated by RWTH reads the whole Property
with GET and replaces it with PUT.

DataLink keeps the latest pending value for each sink. At its default
limit of 50 AAS writes/s, both four-second trials confirmed 200 of 200
values at 50/s and 202 of 224 at 56/s. Raising the limit to 10,000/s
allows more writes. It still permits intermediate values to be replaced.
At 200/s the higher limit delivered 800 of 800. At 250/s it delivered
1,000 of 1,000 once and 990 of 1,000 on repeat.

### Throughput and pending writes

| Path | 100% (updates/s) | ≥99.9% and no backlog growth (updates/s) | Peak writes/s | Excluded trials |
| --- | --- | --- | --- | --- |
| DataLink 0.3.0 | 50 | 50 | 50.25 | 0 |
| DataLink, higher limit | 200 | 200 | 1265.00 | 0 |
| AAS-Camel-DMP | 1000 | 500 | 1145.00 | 1 |
| Node-RED, PATCH | 1500 | 1000 | 1298.50 | 5 |
| Node-RED, RWTH flow | 300 | 200 | 250.00 | 1 |
| Direct PATCH | 1000 | 1000 | 1000.00 | 5 |

The 99.9% column also requires the number of unconfirmed writes at
the end of the run to be at most the midpoint count. Peak writes/s
counts distinct successes during the scheduled load. Writes during
the grace period can improve delivery without raising the peak.
A short run with no backlog growth cannot establish long-term capacity.

A successful response for each value does not guarantee their order.
At 300/s, the valid RWTH trial confirmed all 1,200 writes but a GET
returned a different value from the last one sent. Check the final
value column in the raw results if order matters.

The driver schedules inputs independently of responses. It checks
publish acknowledgements, MQTT reference receipt and timing.
The excluded trials missed an input check. For instance, direct
PATCH delivered 4,000 of 4,000 updates twice at 1,000/s. The sender
fell behind at 1,500/s. The test did not find the repository's limit.

### CPU and working set

The table shows warm idle memory followed by the four-second test at
ten 256 B updates/s. Peak is the largest sample taken during that load.
The last column estimates CPU time per distinct write during the load.

| Container | Idle MiB | Loaded MiB | Peak MiB | CPU mean / p95 (%) | CPU ms/write |
| --- | --- | --- | --- | --- | --- |
| DataLink 0.3.0 | 10.70 | 13.89 | 14.36 | 0.87 / 1.65 | 0.87 |
| DataLink, higher limit | 8.65 | 12.30 | 12.58 | 0.92 / 1.80 | 0.92 |
| AAS-Camel-DMP | 357.56 | 435.41 | 436.46 | 7.26 / 15.90 | 7.26 |
| Node-RED, PATCH | 215.11 | 143.76 | 144.12 | 2.56 / 5.31 | 2.56 |
| Node-RED, RWTH flow | 215.58 | 154.87 | 155.34 | 2.60 / 6.03 | 2.60 |
| BaSyx Go (direct) | 18.04 | 20.62 | 21.30 | 1.81 / 3.46 | 1.81 |

Each mapper row covers just that container. The direct row covers
BaSyx Go alone. The driver, observer, broker and PostgreSQL are
excluded. CPU usage of 100% corresponds to one logical CPU. Docker
counters were sampled about every 200 ms. Short spikes can fall
between samples.

### More mappings

Each mapping has its own MQTT topic and AAS Property. Inputs are
staggered at one update/s per mapping. The cells combine distinct
writes from two four-second trials. Memory growth compares the idle
working sets with one and 1,000 mappings.

| Container | 10 mappings | 100 mappings | 1,000 mappings | Idle MiB per 1,000 added |
| --- | --- | --- | --- | --- |
| DataLink 0.3.0 | 80/80 | 502/800 | 502/8,000 | 125.57 |
| DataLink, higher limit | 80/80 | 800/800 | 8,000/8,000 | 123.96 |
| AAS-Camel-DMP | 80/80 | 800/800 | Unavailable | — |
| Node-RED, PATCH | 80/80 | 800/800 | 7,228/8,000 | 169.06 |
| BaSyx Go (direct) | 80/80 | 800/800 | 8,000/8,000† | 120.90 |

† At least one trial missed an input check. Direct PATCH fell behind
in both 1,000-mapping trials. Camel did not complete the first
verified write in 360 attempts at 1,000 mappings. We have no delivery
or steady-state resource figure for that case. The detailed tables
normalize Camel's memory change from one to 100 mappings.

At 1,000 mappings the default DataLink writer confirmed 251 of 4,000
values per trial within the grace period. Another 909 arrived later
in each trial. The higher limit delivered 4,000 of 4,000 twice. Of
those 8,000 responses, 35 arrived during the grace period.
The Node-RED PATCH flow delivered the remaining 772 values after
the grace period. All 8,000 eventually arrived.

### Other protocols

The driver changes simulated device values in groups, with 237 ms
between rounds. These times include the simulator command and any
wait for a poll or subscription. The configured poll interval is
100 ms. A change between polls may never reach the mapper. Repeated
writes of the same value count once.

Each cell shows median / p95 in milliseconds and matched changes.

| Protocol | DataLink | AAS-Camel-DMP | Node-RED, PATCH |
| --- | --- | --- | --- |
| HTTP | 56.45 / 102.80 (90/90) | 56.45 / 102.61 (90/90) | 61.05 / 107.68 (90/90) |
| Modbus TCP | 53.04 / 97.84 (90/90) | 47.29 / 96.57 (90/90) | 57.17 / 104.28 (90/90) |
| OPC UA | 58.01 / 103.48 (90/90) | 58.46 / 102.93 (90/90) | 58.88 / 106.65 (90/90) |
| SNMP | 60.94 / 106.44 (90/90) | 54.72 / 97.91 (90/90) | 57.50 / 103.78 (90/90) |

DataLink also ran against seven other simulated sources. The other
mappers were outside the scope of these runs.

| Protocol | Median (ms) | p95 (ms) | Distinct changes |
| --- | --- | --- | --- |
| BACnet/IP | 92.64 | 117.22 | 90/90 |
| CAN | 3.69 | 13.64 | 90/90 |
| EtherNet/IP | 54.53 | 122.12 | 90/90 |
| IO-Link | 110.23 | 135.50 | 90/90 |
| MTConnect | 78.07 | 98.33 | 90/90 |
| Siemens S7 | 62.84 | 109.59 | 90/90 |
| Sparkplug B | 14.30 | 38.04 | 90/90 |

## Reproduce the measurements

We ran the 0.3.0 short tests on December 21, 2026 on a shared Apple M4 Pro
with Docker Desktop.
Each mapper had two CPUs and 2 GiB. Measure your own workload before
choosing a write limit, especially if every reading matters.

To run the 0.3.0 workloads from a [DataLink checkout](https://github.com/eclipse-basyx/basyx-datalink/tree/98bf7d0bea98cb8ec461f447a4e417d10c235c9d),
use Git, a POSIX shell, Python 3.9 or later and Docker Compose with a
local Linux Docker Engine over a Unix socket.

```sh
cd benchmarks
./run.sh quick
./run.sh full
```

Each run prints its own results directory and saves the report there as
`summary.md`. The current driver checks each response timestamp against
the end of grace. The original run included the first batch collected
after grace, so counts near the cutoff can differ.

To print the archived 0.3.0 report from the saved data, run this
separate command from `benchmarks/`.

```sh
python3 report.py results/0.3.0
```

For the development builds, use the [short sweep procedure](https://github.com/eclipse-basyx/basyx-datalink/tree/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/benchmarks/results/fixture)
or the [one-minute procedure](https://github.com/eclipse-basyx/basyx-datalink/tree/98bf7d0bea98cb8ec461f447a4e417d10c235c9d/benchmarks/reliability/results/mappers#reproduction-and-data).

The [benchmark guide](https://github.com/eclipse-basyx/basyx-datalink/tree/main/benchmarks)
describes the images, workload and input checks. The
[trial tables and CSV files](https://github.com/eclipse-basyx/basyx-datalink/tree/main/benchmarks/results/0.3.0)
include the measured rates, late writes, repeats and resource samples.
