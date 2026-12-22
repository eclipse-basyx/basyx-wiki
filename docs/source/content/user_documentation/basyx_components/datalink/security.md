# Security

Anyone who can write an AIMC or AID submodel that DataLink reads decides which hosts DataLink connects to, which Lua it runs and which AAS elements it writes. The operator of DataLink decides which networks it may reach, which device credentials exist and for which AID interfaces they are used, and with which identity DataLink writes to the AAS.

Writes to devices add two groups: whoever edits an AIMC decides which device properties are written from which sources, and whoever can change a source element drives the device. DataLink does not learn who changed a value. So writes stay off until the operator allows each AID interface with its origin, properties and source submodels in `devices.writes.allow` (see [writing to assets](./writing.md)). DataLink's AAS identity needs only read access to the sources of writing mappings.

## Allowlist

Every network connection to an asset goes through the allowlist. It also covers dry runs, single reads and browsing through the admin API. An empty allowlist denies all asset network connections. Local SocketCAN access is controlled separately by `devices.can`.

```yaml
allowlist:
  - 10.20.0.0/16              # a CIDR range
  - host: broker.plant.example.com
    ports: [8883]             # a host name with optional ports
```

DataLink checks the resolved IP address right before the socket connects, so DNS rebinding and redirects can not lead around the check. Brokers for events, the AAS servers and Vault come from the configuration and are not checked against the allowlist.

Avoid ranges that hold the networks of your own BaSyx services. The starter kit suggests host names for this reason, since Docker's default address pools hold the stack's own network.

## Device Credentials

Device credentials never come from the AID. The AID only names the security scheme of an interface, such as `basic_sc`. DataLink looks up the credential by the AID submodel ID, the interface and the scheme name:

```yaml
credentials:
  - aid: urn:example:sm:pm-200:aid
    interface: InterfaceHTTP
    scheme: basic_sc
    origin: http://pm-200.plant.example.com:8080
    username: { env: PM200_USER }
    password: { file: /run/secrets/pm200-password }
```

The binding also names the origin the credential is for. If the AID's `base` points to another origin, DataLink refuses to send the credential and the mapping fails. So whoever can edit the AID can not point the interface at a host of their own and receive the password. For an IO-Link interface, the origin is the master's `http` or `https` origin, such as `http://master-3.plant.example.com`, not the `iolink.http` of the AID's `base`.

A binding has a `username` and a `password`, for HTTP `basic`, MQTT and the OPC UA user name login, or a `key` for a `psk` scheme, not both. SNMP's community string is such a key:

```yaml
credentials:
  - aid: urn:example:sm:switch-7:aid
    interface: InterfaceSNMP
    scheme: psk_sc
    origin: snmp://switch-7.plant.example.com
    key: { env: SWITCH7_COMMUNITY }
```

[MTConnect](./protocols.md#mtconnect) uses the HTTP allowlist and credential bindings. For Basic authentication, use HTTPS and bind the credential to the agent origin, such as `https://agent.example.org`, without the device path.

[CAN](./protocols.md#can) uses operator-defined routes. Allow only the buses and IDs needed. A socketcand RAW connection receives all traffic on that bus and filters locally. Anyone with access to the daemon may also be able to send frames. Restrict access at the gateway and protect the network path.

[EtherNet/IP](./protocols.md#ethernetip) uses unencrypted TCP without authentication. Restrict connectivity to trusted hosts and ports. A single gateway can reach multiple slots. Check the slot and the target address before allowing writes.

[Siemens S7](./protocols.md#siemens-s7) uses classic S7comm over TCP without authentication or encryption. Limit network access to the PLC and allow only the required host and port. PUT/GET permits remote memory access. Restrict write permissions to specific properties and protect their AID and AIMC from unauthorized changes.

BACnet/IP uses `nosec`. It provides no authentication or encryption. Use it on a trusted network and restrict the allowlist to the required hosts and UDP ports. A device instance is a lookup key. The allowlist and write permission apply to the peer that `devices.bacnet` names.

SNMPv1 and SNMPv2c send the community in clear text with every request, also with each poll. Anyone on the network path can read it. Give mappings that only read a community that may only read. A form's `security` holds for its reads too, so a property whose form names the write community sends it with each poll. To keep it off the polls, describe a writable object twice: one property with `snmpv_pduType` `GetRequestPDU` to read it, and one with `SetRequestPDU` and the write community in its form's `security` to write it.

## Secrets and Vault

Every secret, device credentials as well as broker passwords, OIDC client secrets and the admin token, comes from an environment variable (`env`), a file (`file`) or a field of a secret in a KV version 2 engine of HashiCorp Vault or OpenBao (`vault`):

```yaml
vault:
  address: https://vault.example.com:8200
  mount: secret
  kubernetes:
    role: datalink   # logs in with the pod's service account token
  # token: { file: /vault/token }   # instead, a token such as Vault Agent keeps

credentials:
  - aid: urn:example:sm:pm-200:aid
    interface: InterfaceHTTP
    scheme: basic_sc
    origin: http://pm-200.plant.example.com:8080
    username: { env: PM200_USER }
    password: { vault: { path: datalink/pm-200, key: password } }
```

`vault.address` must be `https`, or `http` on localhost. DataLink logs in with a token from `env` or `file`, or with the Kubernetes auth method.

Secrets are read when they are needed: for HTTP, MTConnect, IO-Link and SNMP on each request, for MQTT on each connection attempt and for OPC UA when a session is created. A rotated secret is used without a restart. A Vault secret is cached and asked for again once its value is a minute old. While Vault can not be reached, DataLink keeps using the last value and logs a warning. The admin token is read at startup, so a new one needs a restart.

Secrets are never logged, written to the AAS or returned by the admin API.

## AAS Servers

DataLink authenticates to the AAS servers with OIDC client credentials or with a client certificate. Its identity needs to list the AIMC submodels, read the AIMC, AID, source and sink submodels, and write the sink elements. DataLink reads the sink submodels to check the value types before it writes. With ABAC on BaSyx Go, you can restrict its writes to exactly the sinks. DataLink can not do more than its identity allows, whatever an AIMC says.

```yaml
aas:
  submodelRepository: https://aas.example.com   # the API base of the AAS Environment
  auth:
    oidc:
      tokenUrl: https://login.example.com/realms/basyx/protocol/openid-connect/token
      clientId: datalink
      clientSecret: { file: /run/secrets/datalink-client-secret }
```

The client authenticates at the identity provider in one of three ways:

* with a client secret (`clientSecret`, sent as `client_secret_basic`),
* with a key that signs an assertion (`clientKey` and `keyId`, `private_key_jwt`), an RSA key with RS256 or a P-256 key with ES256. Keycloak 26 needs `assertionAudience` set to the issuer,
* with the client certificate of `aas.tls.certificate` and `aas.tls.key` alone (`tls_client_auth`).

`scopes`, `audience` and `resource` cover what some identity providers ask for in the token request, such as Entra ID, Auth0 or ADFS. Keycloak and Ory Hydra are tested. Entra ID identifies a client key by its certificate thumbprint (`x5t`), which DataLink does not send yet, so use a client secret there.

DataLink sends the token only to the AAS origins: those of `aas.origins`, the registries, the repository and the event feed. It fetches a new token shortly before the old one expires, and once more after a 401.

With `aas.tls.certificate` and `aas.tls.key`, DataLink sends a client certificate to the AAS servers, the event feed and the identity provider when they ask for one. The files are read again for each TLS handshake, so a renewed certificate is used from the next connection on. Connections that stay open keep their certificate. Where a server or gateway checks that a token is bound to the certificate, restart DataLink after a renewal. BaSyx Go serves plain HTTP, so with BaSyx Go, mutual TLS ends at the ingress or reverse proxy in front of it.

## Admin API

The admin API has three roles. None includes another.

| Role | Requests |
|---|---|
| `datalink-viewer` | `GET /mappings`, `GET /mappings/{id}` |
| `datalink-operator` | `POST /reload` |
| `datalink-device` | `POST /dry-run`, `POST /read`, `POST /browse` |

Reads and browsing of a stored AID interface reach devices with the bound credentials. Dry runs also run the caller's Lua. Give the `datalink-device` role only to those who may write AIMC submodels. Dry runs of mappings that write to devices write nothing; they read device sources as other dry runs do, and for an OPC UA or SNMP sink read the node's data type or the object's type with the bound credentials.

With `admin.oidc`, callers send an access token of the issuer whose `aud` has the configured audience:

```yaml
admin:
  oidc:
    issuer: https://keycloak.example.com/realms/basyx
    audience: datalink
    rolesClaim: realm_access.roles   # the default, Keycloak's realm roles
    # jwksUrl: only if the keys are not found by discovery at the issuer
```

`rolesClaim` names the claim that holds the roles, such as `resource_access.datalink.roles` for Keycloak's client roles. Use an audience that only DataLink accepts, not that of the AAS API. The URL of the keys must be `https`, or `http` on localhost.

Instead of OIDC, `admin.token` sets a static token with every role, at least 16 characters long. It is for a single operator or for development, and can not be combined with `admin.oidc`.

The probes `/healthz` and `/readyz` and the description `/openapi.yaml` need no token. Without authentication configured, the admin API serves only those. `GET /metrics` on `metrics.listen` also needs no token, so make that port reachable only by your monitoring.

## MQTT over TLS

This section needs a DataLink version after 0.3.0.

DataLink connects to a broker with an `mqtts` base with TLS 1.2 or later. It checks that the broker's certificate names the host of the base in its subject alternative names and comes from a CA it trusts. There is no switch to accept any certificate.

```yaml
devices:
  mqtt:
    ca: /etc/datalink/plant-ca.pem
    certificates:
      - origin: mqtts://broker.plant.example.com
        certificate: /etc/datalink/device-tls/tls.crt
        key: /etc/datalink/device-tls/tls.key
```

`ca` replaces the system's CAs for all device brokers. The file can hold several certificates, also the self-signed certificate of a broker. If some of your brokers have certificates of a public CA, add that CA too. DataLink reads the file at startup.

`certificates` is for brokers that ask for a client certificate. DataLink sends each one only to the broker of its `origin`, `mqtts://host[:port]`, with port 8883 by default. The files are read again for each connection, so a renewed certificate is used from the next connection on.

A client certificate is not bound to an AID interface as a password is. Every AID interface with that origin uses it, and so does browsing the broker's topics. If the broker takes the certificate as the login, such as Mosquitto with `use_identity_as_username`, allow that login only the topics that all of these mappings may use.

A credential or an entry of `devices.writes.allow` for `mqtts://broker.plant.example.com` does not apply to `mqtt://broker.plant.example.com`. When you change a `base` to `mqtts`, change the `origin` of its entries and the port in the allowlist too.

## OPC UA Certificates

A channel with a security policy needs DataLink's application certificate and its RSA key (`opcua.certificate` and `opcua.key`). The certificate's URI subject alternative name is the application URI DataLink sends. The servers must trust this certificate. DataLink does not create one.

DataLink trusts a server certificate only if it is in `opcua.trust` or issued by a CA in it, and it must name the host of the endpoint URL. There is no trust on first use and no switch to accept any certificate. Servers in containers often put only the container's host name in their certificate. Such a server needs a certificate for the name DataLink connects to.

## Next

To set this up with the Helm chart, see [Run on Kubernetes](./kubernetes.md).
