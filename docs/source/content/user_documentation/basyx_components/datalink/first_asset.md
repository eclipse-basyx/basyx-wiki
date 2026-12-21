# Connect Your First Asset

This page connects one device to a shell, from an empty DataLink setup to a value that updates in the AAS. The example is a machine with an OPC UA server at `192.168.10.20:4840`, without security, whose spindle temperature is the node `ns=2;s=Spindle.Temperature`. The value goes to the Property `SpindleTemperature` in a submodel `OperationalData` of the machine's shell.

For another protocol the steps are the same. [Scenarios](./scenarios.md) has the parts that change for HTTP, MQTT, Modbus TCP, BACnet/IP, SNMP and IO-Link.

You need:

* a BaSyx Go AAS Environment that holds the machine's shell, run with Docker Compose,
* BaSyx Studio with its asset interfaces app, or another way to create the AID and AIMC submodels,
* network access from the DataLink container to the device.

## 1. Add DataLink to Your Setup

The quickest way is the [BaSyx starter kit](https://github.com/eclipse-basyx/basyx-starter-kit). Turn on DataLink in the wizard step *Asset Connections* and enter the device as an allowlist entry, such as `192.168.10.20:4840`. The downloaded setup then has:

* a `datalink` service with the image `eclipsebasyx/datalink:latest` and the admin API on `127.0.0.1:8095`,
* `datalink/datalink.yaml`, which points DataLink to the AAS Environment and holds your allowlist,
* `datalink/admin-token`, a random admin token.

Unpack the download. To use the version in this guide, set `services.datalink.image` in the Compose file to `eclipsebasyx/datalink:0.3.0`. Then start the stack.

```bash
docker compose up -d
```

Continue with step 3.

To add DataLink to a Compose file of your own, add a service next to the AAS Environment:

```yaml
services:
  datalink:
    image: eclipsebasyx/datalink:0.3.0
    command: ["-config", "/etc/datalink/datalink.yaml"]
    ports:
      - "127.0.0.1:8095:8081"
    volumes:
      - ./datalink:/etc/datalink:ro
    depends_on:
      - aas-environment
    restart: unless-stopped
```

Put a random admin token of at least 16 characters in `datalink/admin-token`:

```bash
mkdir -p datalink
openssl rand -hex 32 > datalink/admin-token
```

## 2. Write the Configuration

Create `datalink/datalink.yaml`. Replace `aas-environment:8081` with the service name and port of your AAS Environment inside the Compose network:

```yaml
aas:
  submodelRepository: http://aas-environment:8081

allowlist:
  - host: 192.168.10.20
    ports: [4840]

events:
  source: feed
  feed:
    url: http://aas-environment:8081

admin:
  token: { file: /etc/datalink/admin-token }
```

`events.source: feed` needs `BASYX_EVENTING_FEED_ENABLED=true` on the AAS Environment. Without the feed, use `events: { source: none, resync: 1m }`. DataLink then picks up new and changed mappings once a minute.

The allowlist is the only place that decides which devices DataLink may reach. Add an entry for each device. Ranges such as `192.168.10.0/24` work too, but do not add ranges that hold your Docker networks, or the AIMC content could make DataLink connect to your own services.

Start DataLink:

```bash
docker compose up -d datalink
docker compose logs datalink
```

The log is JSON. With no AIMC in the AAS yet, DataLink runs no mapping.

## 3. Describe the Device in an AID

Open the machine's shell in BaSyx Studio and its *Asset Interfaces* tab. If the shell has no AID yet, add the tab with *+* next to the shell's tabs. Choose *Add interface* and *OPC UA*. The dialog *New interface* asks for the interface in three steps:

1. *Protocol*: `OPC UA` and a title, such as `Machine OPC UA`.
2. *Connection*: the endpoint `opc.tcp://192.168.10.20:4840`.
3. *Security*: no security (`nosec`).

```{figure} images/studio-add-interface-dialog.png
:alt: The New interface dialog of BaSyx Studio's asset interfaces app at its first step, with the protocol OPC UA selected

The first step of a new OPC UA interface in BaSyx Studio.
```

Under *Properties*, add the values the device offers. For an OPC UA property, Studio asks for the node and writes it as the form's href, here `?id=ns=2;s=Spindle.Temperature`. Give it the type `number` and the unit `Cel`.

If the infrastructure binds Studio to DataLink, *Browse* lists the server's nodes through DataLink. Open a folder, tick the variables you need and choose *Add*. Studio fills in the node, the browse path and the type.

```{figure} images/studio-browse-opcua.png
:alt: The Browse the OPC UA server dialog listing the variable Device.Temperature of the PM-200 simulator with its type Double, number

Browsing the OPC UA server of the PM-200 demo through DataLink. Studio itself never connects to the device.
```

Without the binding, call the same request yourself with the admin token. Add `"node"` with a node ID from the answer to list the level below it:

```bash
curl -H "Authorization: Bearer $(cat datalink/admin-token)" \
  -d '{"base": "opc.tcp://192.168.10.20:4840"}' \
  http://localhost:8095/browse
```

For OPC UA, DataLink subscribes to an `observable` property and polls any other. Save the AID.

```{figure} images/studio-aid-interface.png
:alt: The HTTP interface of the PM-200 in BaSyx Studio with its connection, security and a list of properties with type, unit and path

A finished interface of the PM-200 demo, here over HTTP: connection and security at the top, properties below.
```

## 4. Map the Value in an AIMC

Switch the editor to *Mappings* and choose *Add mapping*:

1. *Add sources*: pick the temperature property from the AID.
2. *Add targets*: pick the Property `SpindleTemperature` in `OperationalData`, with the value type `xs:double`. If it does not exist yet, *Create targets* creates it.
3. Draw a line from the source to the target. Without a transformation, a source writes to the target with the same ID, shown as *Pairs by ID*.
4. If the property is polled, set the interval in the bar above the graph. Without one, DataLink polls every 10 seconds.

```{figure} images/studio-mapping-pairs.png
:alt: A mapping in BaSyx Studio with two MQTT sources, Active power and Active energy, each wired to a Property in OperationalData

A mapping of the PM-200 demo without transformation: each source writes to its target.
```

DataLink writes only to `Property` elements of the AAS, or to device properties as described in [writing to assets](./writing.md). Studio also offers Range, MultiLanguageProperty, Blob, File and ReferenceElement targets, which DataLink reports as invalid.

*Run with live data* asks DataLink to read each source once and shows what each target would get. Nothing is written. Use it to check the mapping before you save.

Save the AIMC. With the event feed, DataLink starts the mapping within a few seconds.

## 5. Check That It Runs

```bash
curl -H "Authorization: Bearer $(cat datalink/admin-token)" http://localhost:8095/mappings
```

The mapping's state should be `running`, with the last source value and the last value written. Read `SpindleTemperature` in the AAS, or turn on auto refresh in Studio to watch it change.

If the state is not `running`, the mapping's error says why. The most common causes in a first setup:

* `not on the allowlist`: add the device's host and port to `allowlist` and restart DataLink.
* `invalid`: the findings name what is wrong in the AID or AIMC, such as a target that is no Property.
* Writes refused with 401 or 403: access control is on in the AAS Environment, and DataLink needs a client of its own, see [Security](./security.md#aas-servers).

[Troubleshooting](./troubleshooting.md) goes through every state.

## 6. Compute a Value

To publish the temperature in Fahrenheit as well, add a second Property `SpindleTemperatureF` of type `xs:double` as a target. Then put a block between the source and the new target:

1. *Add block*, then *Scale* from the family *Math*.
2. Wire the source `spindleTemperature` to the block's input, and the block's output to `SpindleTemperatureF`.
3. In the block's settings, set the factor to `1.8` and the offset to `32`.

The source keeps its direct wire to `SpindleTemperature`, so both targets are written.

```{figure} images/studio-block-scale.png
:alt: A Scale block in the mapping graph of BaSyx Studio with its settings panel: the input, a factor and an offset

The settings of a Scale block, here in the PM-200 demo with the factor 0.001 for W to kW.
```

Studio turns the blocks into Lua, which DataLink runs. *Test* tries the blocks in your browser with values you type in. *Run with live data* runs them in DataLink with the device's values:

```{figure} images/studio-mapping-live.png
:alt: A mapping of the PM-200 with three HTTP voltage sources, a Lua node and two targets, each source and target showing the value of a live run through DataLink

A live run in the PM-200 demo: three voltages read over HTTP and the two values its transformation would write.
```

[Transformations](./transformations.md) lists all blocks and explains the Lua behind them, for cases the blocks do not cover.

## 7. Devices with a Password

If a device needs a password, the AID only names the security scheme, such as `basic_sc`. The password goes into DataLink's configuration, bound to the AID, the interface and the scheme:

```yaml
credentials:
  - aid: urn:example:sm:machine-1:aid    # the ID of the AID submodel
    interface: InterfaceHTTP             # the idShort of the interface
    scheme: basic_sc                     # the name of the security scheme
    origin: http://192.168.10.20:8080    # where the credential may be sent
    username: { env: MACHINE1_USER }
    password: { file: /etc/datalink/machine1-password }
```

The allowlist also needs the device's HTTP port, here `{host: 192.168.10.20, ports: [4840, 8080]}`. Put the password in a file and the user name in the environment of the `datalink` service:

```yaml
services:
  datalink:
    environment:
      MACHINE1_USER: operator
    volumes:
      - ./datalink:/etc/datalink:ro   # also holds machine1-password
```

DataLink reads the configuration only at startup. After a change to `datalink.yaml`, restart it. After a change to the Compose file, recreate it:

```bash
docker compose restart datalink
docker compose up -d datalink
```

## Next

* [Scenarios](./scenarios.md) has configurations for other protocols, event brokers and identity providers.
* [Security](./security.md) explains the allowlist, credentials, secrets and the admin API roles before you go to production.
* [Limits](./limits.md) lists what DataLink does not do yet.
