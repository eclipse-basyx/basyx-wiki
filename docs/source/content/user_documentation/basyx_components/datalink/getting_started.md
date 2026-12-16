# Try the Demo

The DataLink repository has a Docker Compose demo. It runs DataLink with BaSyx Go, Mosquitto and a simulator of the PM-200 power meter. The PM-200 is also the demo asset of BaSyx Studio's asset interfaces app, so its shell already has an AID and an AIMC. You need Git and Docker with Compose.

## Start It

```bash
git clone https://github.com/eclipse-basyx/basyx-datalink.git
cd basyx-datalink
docker compose --file examples/pm-200/docker-compose.yml up --build
```

The simulator offers the four protocols DataLink supports. The demo's AID uses the host names `pm-200.local` and `broker.local`, which the Compose network provides.

## Watch the Values Change

BaSyx Go serves the shell at `http://localhost:18181`. The demo has no UI. Read the values of the submodel `urn:studio:test:sm:asset-interfaces:operational-data` with its ID encoded as base64url:

```bash
ID=$(printf %s urn:studio:test:sm:asset-interfaces:operational-data | base64 | tr '+/' '-_' | tr -d '=')
curl http://localhost:18181/submodels/$ID/\$value
```

Run the command a few times. The values change as DataLink writes them:

* power and energy, from MQTT,
* the average voltage and the voltage imbalance, computed in Lua from three HTTP readings,
* the currents and the frequency, from Modbus TCP registers,
* the device temperature, from an OPC UA subscription.

## Look at the Mappings

The admin API is published on port 18081. The demo uses a static admin token:

```bash
curl -H "Authorization: Bearer pm200-demo-admin-token" http://localhost:18081/mappings
```

Each mapping shows its state, such as `running`, the last value of each source and the last value written to each sink. [Admin API and Observability](./observability.md#mapping-status) explains the states.

The admin API can also browse the simulator's OPC UA server, as BaSyx Studio does when you add properties. Without a node, it lists the Objects folder:

```bash
curl -H "Authorization: Bearer pm200-demo-admin-token" \
  -d '{"base": "opc.tcp://pm-200.local:4840"}' \
  http://localhost:18081/browse
```

## Read the Configuration

The demo's whole DataLink configuration is [examples/pm-200/datalink.yaml](https://github.com/eclipse-basyx/basyx-datalink/blob/main/examples/pm-200/datalink.yaml):

```yaml
aas:
  submodelRepository: http://basyx:5004

allowlist:
  - host: pm-200.local
    ports: [8080, 502, 4840]
  - host: broker.local
    ports: [1883]

credentials:
  - aid: urn:studio:test:sm:asset-interfaces:aid
    interface: InterfaceHTTP
    scheme: basic_sc
    origin: http://pm-200.local:8080
    username: { env: PM200_USER }
    password: { env: PM200_PASSWORD }

admin:
  listen: ":8081"
  token: { env: PM200_ADMIN_TOKEN }

events:
  source: feed
  feed:
    interval: 1s
  resync: 10m
```

It holds no mapping. Its parts are:

* `aas` says where the AIMC submodels are.
* `allowlist` lists the hosts and ports DataLink may connect to. The AID can name any address, but DataLink connects only to these.
* `credentials` gives the HTTP interface of the PM-200 its user and password. The AID only says that the interface uses basic authentication (`basic_sc`).
* `admin` protects the admin API with a token.
* `events` makes DataLink follow BaSyx Go's event feed, so changes to the mappings take effect within a few seconds.

All credentials in the demo are test values.

## Next

[Connect Your First Asset](./first_asset.md) walks you through the same steps for a device of your own.
