# Catena-X EDC BFF

> **As a** system administrator  
> **I want to** connect the BaSyx AAS Web UI to the Eclipse Dataspace Connector (EDC) of my company  
> **so that** users can browse partner data and manage the EDC without the browser ever seeing the EDC credentials.

## Feature Overview

The **Catena-X EDC BFF** (backend for frontend) is a small Node.js server that ships with the BaSyx AAS Web UI. It sits between the browser and a [Tractus-X EDC](https://github.com/eclipse-tractusx/tractusx-edc) and is used by:

- the **[CatenaXplorer](./modules/catenaxplorer.md)**, which loads Digital Twin Registry (DTR) descriptors and Submodels of business partners through the EDC (read-only), and
- the **[Eclipse Dataspace Connector](./modules/eclipse_dataspace_connector.md)** module, which manages assets, policies and contracts of your EDC and fetches data from and sends data to business partners.

The basic security rule: **the browser only knows an EDC proxy ID.** The EDC Management API URL, its API key, the Endpoint Data References (EDRs) and the authorization for the data planes of the partners stay in the BFF.

```text
Browser
  -> http(s)://<web-ui-host>/api/catena-x/edc/<proxyId>/...
  -> nginx of the aas-web-ui container (port 3000)
  -> Catena-X EDC BFF (port 3001, not published)
  -> consumer EDC Management API and provider data planes
```

Terms used on this page:

- **EDC proxy**: an entry in the BFF configuration for one EDC, with its Management API URL, API key, allowlists and roles. The Web UI selects it by its proxy ID. It is no HTTP proxy.
- **DSP endpoint**: the address of a partner's EDC for catalog and contract requests, in the Dataspace Protocol.
- **EDR and data plane**: after a contract negotiation, the EDC returns an Endpoint Data Reference (EDR). It names the partner's data plane, which serves the actual data, and the token for it.

---

## Deployment

The BFF is disabled by default. There are three ways to run it.

### Integrated in the Web UI Container

With `CX_EDC_BFF_ENABLED=true`, the `eclipsebasyx/aas-gui` container starts the BFF alongside nginx. By default, nginx forwards `/api/catena-x/edc/` to `http://127.0.0.1:3001`. The BFF itself listens on all container interfaces on `CX_EDC_BFF_PORT` (default `3001`).

```{warning}
Use this example only for local testing on a trusted host and an isolated container network. With `CX_EDC_BFF_AUTH_MODE=none`, anyone who can reach nginx or the BFF can read EDC resources and initiate transfers. Leave management writes and data push disabled. For shared deployments, use [JWT authentication](#authentication) and [roles for writes](#writes).
```

Set `CX_EDC_DEFAULT_API_KEY` in your environment and create [basyx-infra.yml](#infrastructure-configuration) next to the Compose file. Replace the example addresses in both files.

```yaml
services:
  aas-web-ui:
    image: eclipsebasyx/aas-gui
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - ./basyx-infra.yml:/basyx-infra.yml:ro
    environment:
      CX_EDC_BFF_ENABLED: "true"
      CX_EDC_BFF_AUTH_MODE: "none"
      CX_EDC_DEFAULT_MANAGEMENT_URL: "https://consumer-edc.example.com/management"
      CX_EDC_DEFAULT_API_KEY: "${CX_EDC_DEFAULT_API_KEY:?Set the EDC Management API key}"
      CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES: "https://provider-edc.example.com/api/v1/dsp"
      CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES: "https://provider-dataplane.example.com/api/public"
```

The [CatenaXplorer EDC Standalone example](https://github.com/eclipse-basyx/basyx-aas-web-ui/tree/main/examples/CatenaXplorerEdcStandalone) includes the Compose file and infrastructure configuration. Its `.env.example` disables sign-in and writes. The `.env.jwt.example` file shows how to allow writes by role with an identity provider.

### Separate BFF Container

The Dockerfile of the Web UI has a build target `edc-bff-stage` that contains only the BFF. Run it as a separate container and point the Web UI to it with `CX_EDC_BFF_UPSTREAM_URL`. Without `CX_EDC_BFF_ENABLED=true`, the Web UI forwards to `http://catena-x-edc-bff:3001` by default.

### Local Development

For running the BFF next to the Vite dev server (`pnpm bff:build`, `pnpm bff:start`, `pnpm bff:dev`), see the [Catena-X EDC BFF guide](https://github.com/eclipse-basyx/basyx-aas-web-ui/blob/main/Docs/CatenaXEdcBffDevelopment.md) in the Web UI repository.

If you run the BFF behind your own reverse proxy or ingress, allow request bodies of 16 MB and a read timeout above the longest data transfer for `/api/catena-x/edc/`, see [Data transfers](#data-transfers).

---

## Infrastructure Configuration

The Web UI finds the BFF through an infrastructure with the `catena-x` template. Its `catenaX` section names the BFF proxy and the business partners. It contains **no** credentials.

```yaml
infrastructures:
  default: catena-x-edc

  catena-x-edc:
    name: Catena-X EDC
    template: catena-x
    components: {}
    catenaX:
      accessMode: edc
      edc:
        proxyId: default
        defaultPartnerId: provider-a
        partners:
          - id: provider-a
            name: Provider A
            counterPartyId: "BPNL000000000001"
            counterPartyAddress: "https://provider-edc.example.com/api/v1/dsp"
    security:
      type: none
```

| Field | Description |
| --- | --- |
| `catenaX.accessMode` | `edc` reaches DTR and Submodels of partners through the EDC; `direct` uses the `digitalTwinRegistry` and `submodelService` endpoints of the infrastructure without an EDC |
| `catenaX.edc.proxyId` | ID of the [EDC proxy](#multiple-edc-proxies). Set `proxyId: default` to use the default proxy with configured partners. If omitted, requests still use `default`, but the YAML parser discards the partner settings. |
| `catenaX.edc.partners` | Business partners, each with `id`, optional `name`, `counterPartyId` (the BPN of the partner) and `counterPartyAddress` (its DSP endpoint) |
| `catenaX.edc.defaultPartnerId` | Partner selected by default; without it the first partner |
| `catenaX.edc.defaultCounterPartyId`, `defaultCounterPartyAddress` | Older way to configure a single partner, still supported |

`components` may be omitted for an infrastructure that only uses the EDC.

For interactive sign-in with `CX_EDC_BFF_AUTH_MODE=jwt`, set `security.type: oauth2` and supply the issuer and client ID of your identity provider. See [Authentication](#authentication).

The DSP endpoint of each partner must match an entry in the proxy’s [allowlist](#allowlists). With `ENDPOINT_CONFIG_AVAILABLE=true`, users can also manage partners in **Settings → Manage Infrastructures**. The browser stores these changes locally. Credentials, allowlists and roles remain in the BFF.

---

## Environment Variables

Variables named `CX_EDC_DEFAULT_*` configure the proxy `default`; the others apply to the whole BFF or to every proxy. The column *JSON field* names the matching field of a proxy in [Multiple EDC proxies](#multiple-edc-proxies).

### Server and Authentication

| Variable | Description | Default |
| --- | --- | --- |
| `CX_EDC_BFF_ENABLED` | Starts the BFF inside the Web UI container (Web UI image only) | `false` |
| `CX_EDC_BFF_UPSTREAM_URL` | URL nginx forwards `/api/catena-x/edc/` to (Web UI image only) | `http://127.0.0.1:<CX_EDC_BFF_PORT>` if integrated, otherwise `http://catena-x-edc-bff:3001` |
| `CX_EDC_BFF_PORT` | Port of the BFF | `3001` |
| `CX_EDC_BFF_AUTH_MODE` | `jwt` or `none`, see [Authentication](#authentication) | `jwt` |
| `CX_EDC_BFF_AUTH_JWKS_URL` | JWKS URL of the identity provider; required for `jwt`. Tokens must be signed with RS256 | - |
| `CX_EDC_BFF_AUTH_ISSUER` | When set, the `iss` claim of the token must match it | - |
| `CX_EDC_BFF_AUTH_AUDIENCE` | When set, the `aud` claim of the token must contain it | - |
| `CX_EDC_BFF_AUTH_CLIENT_ID` | The client whose roles in `resource_access` count as roles of the user, see [Authentication](#authentication). When neither it nor `CX_EDC_BFF_AUTH_AUDIENCE` is set, only the `roles` and `realm_access.roles` claims count | `CX_EDC_BFF_AUTH_AUDIENCE` |
| `CX_EDC_BFF_REQUIRED_ROLES` | Comma-separated roles: every request, to every proxy, needs one of them. When unset, every valid token is accepted | - |
| `CX_EDC_PROXY_CONFIG_JSON`, `CX_EDC_PROXY_CONFIG_FILE` | Several EDC proxies as JSON or as path to a JSON file, see [Multiple EDC proxies](#multiple-edc-proxies) | - |
| `NODE_USE_ENV_PROXY` | `1` routes outgoing requests through `HTTP_PROXY`/`HTTPS_PROXY` (respecting `NO_PROXY`) | disabled |

### EDC Connection of the Default Proxy

| Variable | JSON field | Description | Default |
| --- | --- | --- | --- |
| `CX_EDC_DEFAULT_MANAGEMENT_URL` | `managementUrl` | Management API URL of your (consumer) EDC, ending with `/management`. Required | - |
| `CX_EDC_DEFAULT_API_KEY` | `apiKey` | Management API key of your EDC. Required | - |
| `CX_EDC_DEFAULT_API_KEY_HEADER` | `apiKeyHeader` | Header of the API key | `X-Api-Key` |
| `CX_EDC_DEFAULT_PARTICIPANT_ID` | `participantId` | Your own participant ID, shown in the status (optional) | - |
| `CX_EDC_DEFAULT_DSP_ENDPOINT` | `dspEndpoint` | Your own DSP endpoint (optional, metadata only) | - |
| `CX_EDC_DEFAULT_DATA_PLANE_PROXY_URL` | `dataPlaneProxyUrl` | Data plane proxy URL (optional, metadata only) | - |

### Access of the Default Proxy

| Variable | JSON field | Description | Default |
| --- | --- | --- | --- |
| `CX_EDC_DEFAULT_READ_ROLES` | `readRoles` | Roles (comma-separated, a list in JSON), one of which a user needs for any request to the proxy. When unset, every user who passes the token checks may use the proxy. Ignored with `none` | - |
| `CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES` | `allowManagementWrites` | Allows creating, updating and deleting assets, policies and contracts, see [Writes](#writes) | `false` |
| `CX_EDC_DEFAULT_MANAGEMENT_WRITE_ROLES` | `managementWriteRoles` | Roles, one of which a user needs for management writes. Required with `jwt` when management writes are allowed, ignored with `none` | - |
| `CX_EDC_DEFAULT_ALLOW_DATA_PUSH` | `allowDataPush` | Allows sending data to the push assets of partners, see [Writes](#writes) | `false` |
| `CX_EDC_DEFAULT_DATA_PUSH_ROLES` | `dataPushRoles` | Roles, one of which a user needs to send data. Required with `jwt` when data push is allowed, ignored with `none` | - |

### Allowlists, Timeouts and Polling of Every Proxy

The addresses in the allowlist variables are added to the allowlists of every proxy. The timeout and polling variables set the value for every proxy; a JSON field of a proxy overrides it.

| Variable | JSON field | Description | Default |
| --- | --- | --- | --- |
| `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` | `allowedCounterPartyAddresses` | Comma-separated DSP endpoint prefixes of partners, or `*`. Without it, no partner is reached | - |
| `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` | `allowedDataPlaneAddresses` | Comma-separated data plane endpoint prefixes of partners, or `*`. **Required** to reach any data plane, see [Allowlists](#allowlists) | - |
| `CX_EDC_ALLOW_INSECURE_COUNTER_PARTY_ADDRESSES` | `allowInsecureCounterPartyAddresses` | Allows `http:` DSP and data plane addresses, for local testing only | `false` |
| `CX_EDC_REQUEST_TIMEOUT_MS` | `requestTimeoutMs` | Timeout of requests to the EDC and to data planes, 1000 to 120000 | `30000` |
| `CX_EDC_EDR_POLLING_ATTEMPTS` | `edrPollingAttempts` | Attempts to get the EDR after a contract negotiation, 1 to 120 | `30` |
| `CX_EDC_EDR_POLLING_INTERVAL_MS` | `edrPollingIntervalMs` | Delay between these attempts, 250 to 30000 | `2000` |

```{note}
Blank `CX_EDC_DEFAULT_*` variables do not override the corresponding proxy fields in `CX_EDC_PROXY_CONFIG_*`. To use the defaults for `CX_EDC_BFF_AUTH_MODE` and `CX_EDC_BFF_UPSTREAM_URL`, omit those variables. An empty auth mode prevents startup. An empty upstream URL selects `http://catena-x-edc-bff:3001` even with the integrated BFF enabled.
```

### Multiple EDC Proxies

The `CX_EDC_DEFAULT_*` variables configure the proxy `default`. For several EDCs, e.g. one per tenant, configure the proxies with `CX_EDC_PROXY_CONFIG_JSON` or `CX_EDC_PROXY_CONFIG_FILE`. Each entry takes the JSON fields of the tables above, and an infrastructure selects one with `catenaX.edc.proxyId`. The BFF doesn't start with a field it doesn't know, e.g. `readrole`, or a value of the wrong type: roles and addresses take a string or a list of strings, flags `true` or `false`, timeouts and polling values an integer. A typo must not leave a proxy open to every user.

- The allowlists of a proxy are **added** to the global allowlists `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` and `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`.
- The `CX_EDC_DEFAULT_*` variables that are set override only the matching fields of the `default` entry. Without a `default` entry, they create one only together with `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY`.

```{important}
Users choose the proxy ID in the browser, so a separate proxy protects nothing by itself, only its roles and flags do. A proxy without `readRoles` serves every user who passes the token checks, including the assets, policies and contracts of its EDC. To separate users or tenants, give each proxy its own `readRoles`.
```

#### Example: Two Tenants

Two tenants, each with their own EDC. Every user reaches only the EDC of their tenant, and in tenant A some users may also create, update and delete assets, policies and contracts.

`edc-proxies.json`:

```json
{
  "proxies": {
    "tenant-a": {
      "managementUrl": "https://edc-a.example.com/management",
      "apiKey": "<TENANT_A_MANAGEMENT_API_KEY>",
      "participantId": "<TENANT_A_PARTICIPANT_ID>",
      "allowedCounterPartyAddresses": ["https://partner-a.example.com/api/v1/dsp"],
      "allowedDataPlaneAddresses": ["https://partner-a-dataplane.example.com/api/public"],
      "readRoles": ["tenant-a"],
      "allowManagementWrites": true,
      "managementWriteRoles": ["tenant-a-admin"]
    },
    "tenant-b": {
      "managementUrl": "https://edc-b.example.com/management",
      "apiKey": "<TENANT_B_MANAGEMENT_API_KEY>",
      "participantId": "<TENANT_B_PARTICIPANT_ID>",
      "allowedCounterPartyAddresses": ["https://partner-b.example.com/api/v1/dsp"],
      "allowedDataPlaneAddresses": ["https://partner-b-dataplane.example.com/api/public"],
      "readRoles": ["tenant-b"]
    }
  }
}
```

Environment of the BFF:

```bash
CX_EDC_BFF_AUTH_MODE=jwt
CX_EDC_BFF_AUTH_JWKS_URL=https://identity.example.com/realms/catena-x/protocol/openid-connect/certs
CX_EDC_BFF_AUTH_ISSUER=https://identity.example.com/realms/catena-x
CX_EDC_BFF_AUTH_AUDIENCE=basyx-aas-web-ui
CX_EDC_PROXY_CONFIG_FILE=/config/edc-proxies.json
```

Leave out the `CX_EDC_DEFAULT_*` variables: `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY` would add a proxy `default` without `readRoles`, which every user could use. Leave out `CX_EDC_ALLOWED_*` as well, as they would add their addresses to both tenants.

In `basyx-infra.yml`, configure one infrastructure per tenant, each with `catenaX.edc.proxyId` set to its proxy and `security.type: oauth2`. With these files:

| User's roles | Tenant A | Tenant B |
| --- | --- | --- |
| `tenant-a` | browse | `403 EDC_PROXY_READ_ROLE_MISSING` |
| `tenant-a`, `tenant-a-admin` | browse, create, update and delete | `403 EDC_PROXY_READ_ROLE_MISSING` |
| `tenant-b` | `403 EDC_PROXY_READ_ROLE_MISSING` | browse |
| `tenant-a-admin` only | `403 EDC_PROXY_READ_ROLE_MISSING`: a write role doesn't replace the read role | `403 EDC_PROXY_READ_ROLE_MISSING` |

Every user sees both infrastructures in the Web UI; the BFF refuses the one of the other tenant. `CX_EDC_BFF_REQUIRED_ROLES` isn't needed here, as the read roles already decide who may use which EDC.

---

## Security

### Authentication

| | `none` | `jwt` (default) |
| --- | --- | --- |
| Who is asking | Unknown: the BFF trusts every client that reaches it | The user of the bearer token, checked against `CX_EDC_BFF_AUTH_JWKS_URL` and, when set, issuer and audience |
| Reading | Everyone, through every proxy; `readRoles` are ignored | Every user with one of `CX_EDC_BFF_REQUIRED_ROLES` (when set) and, on a proxy with `readRoles`, one of them |
| Writes and data push | Everyone, once the flag of the proxy is set; roles are ignored | Users who may read through the proxy and have one of its roles for the write, once its flag is set |
| Use for | Local development on an isolated network with trusted clients | Shared deployments |

The roles add up: every request needs one of `CX_EDC_BFF_REQUIRED_ROLES`, a request to a proxy with `readRoles` one of them as well, and a write one of the proxy's roles for it on top. Roles are read from the `roles` and `realm_access.roles` claims of the token and from the roles of one client in `resource_access`: `CX_EDC_BFF_AUTH_CLIENT_ID`, by default `CX_EDC_BFF_AUTH_AUDIENCE`. Roles of other clients and the `scope` don't count, as other clients' roles are managed for other applications and users can request optional scopes themselves. In Keycloak, create them as realm roles or as client roles of that client, by default the client in the audience; a composite role, e.g. `edc-admin` containing `tenant-a`, saves assigning both.

With `jwt`, the BFF expects a valid bearer JWT. For interactive sign-in, configure the selected infrastructure with `security.type: oauth2`. The Web UI can also send a bearer token configured for that infrastructure. A request without a bearer token fails with `401 MISSING_BEARER_TOKEN`. Keep tokens and OAuth2 client secrets out of the public `basyx-infra.yml` file.

The diagram shows the permission checks for common requests. The error code identifies the failed check.

```mermaid
flowchart TD
  request["Request to /api/catena-x/edc/{proxyId}/…"] --> mode{"CX_EDC_BFF_AUTH_MODE"}
  mode -- none --> proxy
  mode -- jwt --> token{"Valid bearer token?"}
  token -- no --> e401["401, e.g. MISSING_BEARER_TOKEN"]
  token -- yes --> required{"One of CX_EDC_BFF_REQUIRED_ROLES?<br/>(when set)"}
  required -- no --> e403required["403 JWT_ROLE_MISSING"]
  required -- yes --> proxy{"Proxy {proxyId} configured?"}
  proxy -- "no, auth mode none" --> e404["404"]
  proxy -- "no, jwt" --> e403readRole
  proxy -- yes --> readRole{"jwt: one of the proxy's readRoles?<br/>(when set)"}
  readRole -- no --> e403readRole["403 EDC_PROXY_READ_ROLE_MISSING"]
  readRole -- "yes, or auth mode none" --> kind{"What does the request do?"}
  kind -- "status" --> status["Proxy status with the user's write permissions"]
  kind -- "query assets, policies, contracts" --> management["Management API of the EDC, with the proxy's API key"]
  kind -- "create, update, delete" --> writeFlag{"allowManagementWrites?"}
  writeFlag -- no --> e403writeFlag["403 EDC_MANAGEMENT_WRITES_DISABLED"]
  writeFlag -- yes --> writeRole{"jwt: one of managementWriteRoles?"}
  writeRole -- no --> e403writeRole["403 EDC_MANAGEMENT_WRITE_ROLE_MISSING"]
  writeRole -- "yes, or auth mode none" --> management
  kind -- "catalog" --> dsp{"Partner DSP endpoint allowed?"}
  dsp -- no --> eDsp["400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED"]
  dsp -- yes --> management
  kind -- "DTR, Submodels, fetch data" --> allowlists
  kind -- "push data" --> pushFlag{"allowDataPush?"}
  pushFlag -- no --> e403pushFlag["403 EDC_DATA_PUSH_DISABLED"]
  pushFlag -- yes --> pushRole{"jwt: one of dataPushRoles?"}
  pushRole -- no --> e403pushRole["403 EDC_DATA_PUSH_ROLE_MISSING"]
  pushRole -- "yes, or auth mode none" --> allowlists
  allowlists{"DSP endpoint allowed when requested<br/>and data plane allowed?"}
  allowlists -- no --> eAllowlist["400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED,<br/>502 DATA_PLANE_ADDRESS_NOT_ALLOWED"]
  allowlists -- yes --> partner["Consumer EDC and partner data plane"]
```

### Allowlists

The BFF checks the origin and path of partner endpoints against two separate allowlists. A catalog request only needs the DSP allowlist.

- **`CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES`** covers the DSP endpoints of partners, used for catalog requests and contract negotiations. Other addresses are refused with `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED`.
- **`CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`** covers the data planes of partners. A partner names its data plane in the EDR, usually on another host or path than its DSP endpoint, so this allowlist is separate and **does not inherit** from the DSP allowlist. It has no default: without it, the BFF reaches no data plane, so neither the CatenaXplorer nor the module can load DTR descriptors, Submodels or data, and the BFF logs a warning for each such proxy at startup. Refused data planes fail with `502 DATA_PLANE_ADDRESS_NOT_ALLOWED`, naming the refused origin.

Both refusals concern the server configuration, not the rights of the user, so they are no `403`s: the Web UI shows the message naming the variable to set instead of "Access denied".

Every data plane call uses `requestTimeoutMs` and doesn't follow redirects (`502 DATA_PLANE_REDIRECT_REFUSED`). Responses of the EDC and of data planes are read up to 16 MiB, and a data plane response has to be text, e.g. JSON: in the charset of its `Content-Type`, and UTF-8 without one.

Only `https:` addresses are allowed. `CX_EDC_ALLOW_INSECURE_COUNTER_PARTY_ADDRESSES=true` additionally allows `http:`, for DSP and data plane addresses; other schemes are always refused. The wildcard `*` and `http:` are meant for local testing, not for shared or production environments.

### Writes

Reading the catalog, the DTR and Submodels and fetching data works with every proxy the user may read through. Two kinds of writes are **disabled by default**, in every auth mode including `none`, and are allowed per proxy. With `CX_EDC_BFF_AUTH_MODE=jwt`, a write also needs one of the proxy's roles for it:

| Write | Flag (variable for the `default` proxy) | Roles with `jwt` (variable for the `default` proxy) | Refused with | Why it needs an opt-in |
| --- | --- | --- | --- | --- |
| Creating, updating and deleting assets, policies and contracts | `allowManagementWrites` (`CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES`) | `managementWriteRoles` (`CX_EDC_DEFAULT_MANAGEMENT_WRITE_ROLES`) | `403 EDC_MANAGEMENT_WRITES_DISABLED`, without the role `403 EDC_MANAGEMENT_WRITE_ROLE_MISSING` | The BFF sends these requests with its own Management API key. |
| Sending data to a partner's push asset (`data/push`, up to 16 MB) | `allowDataPush` (`CX_EDC_DEFAULT_ALLOW_DATA_PUSH`) | `dataPushRoles` (`CX_EDC_DEFAULT_DATA_PUSH_ROLES`) | `403 EDC_DATA_PUSH_DISABLED`, without the role `403 EDC_DATA_PUSH_ROLE_MISSING` | The data goes to the partner's system in the name of your connector. |

- The flags and the roles are independent: a push is no management write, so neither `allowManagementWrites` nor a management write role allows it. A push is refused before the BFF reads the body or negotiates a contract.
- With `jwt`, the BFF doesn't start when a proxy sets a flag without its roles. With `none` there are no users and the flags alone decide, so every client that reaches the BFF can write once a flag is set.
- The [status](#status) reports `managementWritesAllowed` and `dataPushAllowed` for the user who asks. The Eclipse Dataspace Connector module reads them: without management writes, it shows a lock with the reason instead of its create, edit and delete actions; without data push, it disables **Send Data** and shows the reason as tooltip.

A CatenaXplorer-only deployment needs neither.

Resource IDs containing `/` are refused with `400 EDC_ID_NOT_ADDRESSABLE`, also on create: the EDC refuses an encoded `/` (`%2F`) in the request path, so such a resource could not be deleted (or, for a policy, updated) later. An update whose `@id` differs from the ID in the path is refused with `400 EDC_ID_MISMATCH`.

### Secrets in Assets

Asset queries never return secrets to the browser. The BFF replaces them with `<redacted>`:

- in the data address: `authCode`, `oauth2:clientSecret`, the values of all `header:*` properties and other secret-like keys,
- in the private properties: secret-like values such as `apiKey`, `password` or `token`, also nested ones.

Names of secrets in the EDC vault, such as `secretName` or `oauth2:clientSecretKey`, and URLs stay visible.

When an asset is updated with `<redacted>` still in place, the BFF takes the stored secret from the EDC. It does so only while the asset keeps the `@context` of the stored asset, as asset queries return it, and has no `@context` below the top level: the context decides what the property names mean, so another one could e.g. map `apiKey` to `baseUrl`. In addition:

- **Data address**: only while the rest of the data address is unchanged. A new `baseUrl`, any other changed property or a renamed, added or removed secret needs the secret to be entered again, so a stored secret never goes to a new target.
- **Private properties**: from the same path, as the EDC sends them nowhere.

A placeholder the BFF can't resolve, also in a new asset, is refused with `400 EDC_REDACTED_SECRET`.

### Queries

Asset and catalog queries support a search by ID and an asset type filter. Policy and contract queries support only a search by ID. The BFF rejects unsupported criteria with `400 EDC_QUERY_SPEC_UNSUPPORTED`. This prevents clients from probing redacted values through filters on the data address.

---

## Data Transfers

`data/fetch`, `data/push` and the DTR and Submodel requests of the CatenaXplorer need a contract with the partner and an EDR:

- For `data/fetch` and `data/push`, the BFF requests the five newest EDRs for the asset and partner. It tries them in order and reuses the first one it can refresh. It skips entries with a missing or mismatched asset or partner. The partner is identified by its BPN. If that partner offers the same asset ID through several connectors, the BFF may reuse an EDR from another connector.
- If the lookup fails or none of the returned EDRs can be refreshed, the BFF negotiates a new contract. Each negotiation adds an agreement on both connectors and prevents the partner from deleting the asset. If the EDC rejects the lookup, check the BFF log for `EDR lookup of EDC proxy "<id>" failed (…), negotiating the asset instead`.
- The BFF answers only once the contract negotiation, the EDR polling and the data plane request are done. With the defaults, the EDR polling alone can take about a minute, so the bundled nginx waits up to 300 seconds (`proxy_read_timeout 300s`) and accepts request bodies of 16 MB (`client_max_body_size 16m`). If you raise the polling or request timeouts, or run the BFF behind another proxy or ingress, set its read timeout above the longest transfer as well.
- When the client closes the connection before the answer, e.g. because a proxy timed out, the BFF stops the transfer: it polls no more and sends nothing more to the EDC or the data plane. A push that was already posted to the data plane may still reach the partner.

---

## Dataspace Protocol and Supported EDC Versions

### Dataspace Protocol 2025-1

The BFF uses the Dataspace Protocol (DSP) **`dataspace-protocol-http:2025-1`** for all catalog, DTR and contract requests. It decides the DSP version alone: a `protocol` in a request from the browser is ignored.

The BFF adds the version path `/2025-1` to the DSP address of a partner, unless the address already has one; a query stays at the end. For example, `https://partner.example.com/api/v1/dsp?tenant=a` becomes `https://partner.example.com/api/v1/dsp/2025-1?tenant=a`.

```{important}
**Partner connectors must support DSP 2025-1**, i.e. Tractus-X EDC 0.11 or later (0.12.3 or later is recommended, as it fixes a security issue). Partners that only speak DSP 0.8 can't be reached, neither from the CatenaXplorer nor from the Eclipse Dataspace Connector module.
```

### Supported Tractus-X EDC Versions

Your own EDC, the one the BFF talks to, has to be **Tractus-X EDC 0.12.x or 0.13.x**. The BFF uses these Management API endpoints:

| Endpoint | Available in |
| --- | --- |
| `/v3/assets`, `/v3/policydefinitions`, `/v3/contractdefinitions` | 0.8.0–0.13.0, deprecated in 0.13.0 |
| `/v3/catalog/request` | 0.8.0–0.13.0, deprecated in 0.13.0 |
| `/v3/edrs`, `/v3/edrs/request`, `/v3/edrs/{id}/dataaddress` | 0.8.0–0.13.0 |
| `/v4alpha/connectordiscovery/dspversionparams` | from 0.11.0, deprecated in 0.13.0 |
| `/v4alpha/connectordiscovery/connectors` | from 0.12.0, deprecated in 0.13.0 |

Older versions miss parts of the connector discovery, and versions before 0.11 support neither DSP 2025-1 nor the Catena-X 2025/9 policy context that the policy templates of the module use. The request bodies are the same in 0.12.x and 0.13.0. 0.13.0 also serves the connector discovery under `/v3/connectordiscovery`; `/v4alpha` still works there, so the BFF keeps using it. The BFF has no setting for the EDC version.

---

## API Reference

All routes are below `/api/catena-x/edc/<proxyId>/`. Request and response bodies are JSON.

| Route | Method | Purpose | Needs |
| --- | --- | --- | --- |
| `status` | GET | Configuration status of the proxy, without secrets | |
| `connectors/discover` | POST | Discovers the connectors of a partner | |
| `catalog/request` | POST | Catalog of a partner; with `assetId` only the dataset of this asset. Only the search by ID and the asset type filter, see [Queries](#queries) | |
| `assets/request` | POST | Queries assets by ID or type. The BFF redacts asset secrets. | |
| `policydefinitions/request`, `contractdefinitions/request` | POST | Queries policies or contracts. Only the ID filter is supported. | |
| `assets`, `policydefinitions`, `contractdefinitions` | POST | Creates a resource | management writes |
| `assets/<id>`, `policydefinitions/<id>`, `contractdefinitions/<id>` | PUT | Updates a resource | management writes |
| `assets/<id>`, `policydefinitions/<id>`, `contractdefinitions/<id>` | DELETE | Deletes a resource | management writes |
| `dtr/shell-descriptors`, `dtr/shell-descriptors/by-id` | POST | Shell descriptors from the DTR of a partner (CatenaXplorer) | |
| `submodels/fetch` | POST | Submodel from the data plane of a partner (CatenaXplorer) | |
| `data/fetch` | POST | Gets the data of a partner's asset from its data plane, with a cached EDR or after a negotiation | |
| `data/push` | POST | Posts data to the data plane of a partner's push asset, with a cached EDR or after a negotiation (body at most 16 MB) | data push |

For a container health check, send `GET /health` directly to the BFF, for example `http://127.0.0.1:3001/health` inside the integrated container. It returns `{"status": "ok"}`. The bundled nginx on port `3000` only forwards `/api/catena-x/edc/` to the BFF. A request to `/health` on port `3000` can return the Web UI HTML instead.

### Status

`GET /api/catena-x/edc/<proxyId>/status` shows whether a proxy is configured, without revealing secrets. `managementWritesAllowed` and `dataPushAllowed` apply to the user who asks: the flag of the proxy and, with `jwt`, one of its roles for the write. Example:

```json
{
  "id": "default",
  "configured": true,
  "managementUrlConfigured": true,
  "apiKeyConfigured": true,
  "participantId": "BPNL000000000000",
  "dspEndpointConfigured": false,
  "dataPlaneProxyUrlConfigured": false,
  "allowedCounterPartyAddressCount": 1,
  "allowedDataPlaneAddressCount": 1,
  "allowInsecureCounterPartyAddresses": false,
  "managementWritesAllowed": true,
  "dataPushAllowed": false
}
```

An unknown proxy ID returns `404` with `"configured": false` in auth mode `none`. With `jwt` it returns the same `403 EDC_PROXY_READ_ROLE_MISSING` as a proxy the user may not read, so users can't find out which proxy IDs exist.

### Error Codes

BFF errors include `status`, `error`, `code` and sometimes `details`. For direct management and catalog requests, the BFF passes through EDC errors and their HTTP status, except for 401 and 403.

During a DTR, Submodel or data transfer, a failed catalog request or contract negotiation returns HTTP 502. The error message includes the upstream status. For example, `Catalog request failed (401)` means the EDC rejected the BFF's credentials.

| Status | Code | Cause |
| --- | --- | --- |
| 400 | `INVALID_JSON` | The request body is no valid JSON |
| 400 | `INVALID_PATH_ENCODING` | Invalid percent-encoding in the request path |
| 400 | `EDC_ID_MISSING` | The update body needs a nonempty string `@id` matching the ID in the URL. |
| 400 | `EDC_ID_NOT_ADDRESSABLE` | The resource ID contains a `/` |
| 400 | `EDC_ID_MISMATCH` | The `@id` of an update differs from the ID in the path |
| 400 | `EDC_REDACTED_SECRET` | `<redacted>` can't be replaced by a stored secret |
| 400 | `EDC_QUERY_SPEC_UNSUPPORTED` | The query contains an unsupported field, filter or sort order. See [Queries](#queries). |
| 400 | `EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | The DSP address of the partner is not in `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` |
| 401 | `MISSING_BEARER_TOKEN` | `jwt` mode, but the request has no token |
| 401 | `JWT_EXPIRED`, `JWT_NOT_ACTIVE_YET`, `INVALID_JWT_FORMAT`, `UNSUPPORTED_JWT_HEADER`, `JWT_SIGNING_KEY_NOT_FOUND`, `INVALID_JWT_SIGNATURE` | The token is not accepted |
| 403 | `JWT_ISSUER_MISMATCH`, `JWT_AUDIENCE_MISMATCH` | `iss` or `aud` of the token differ from `CX_EDC_BFF_AUTH_ISSUER` or `CX_EDC_BFF_AUTH_AUDIENCE` |
| 403 | `JWT_ROLE_MISSING` | None of the [accepted token claims](#authentication) contains a role in `CX_EDC_BFF_REQUIRED_ROLES` |
| 403 | `EDC_PROXY_READ_ROLE_MISSING` | The proxy has `readRoles`, and the user has none of them. With `jwt`, also a proxy that doesn't exist |
| 403 | `EDC_MANAGEMENT_WRITES_DISABLED`, `EDC_DATA_PUSH_DISABLED` | The write is not allowed for the proxy |
| 403 | `EDC_MANAGEMENT_WRITE_ROLE_MISSING`, `EDC_DATA_PUSH_ROLE_MISSING` | The write is allowed, but the user has none of the proxy's roles for it |
| 404 | - | Auth mode `none`: no proxy with this ID |
| 404 | `ROUTE_NOT_FOUND` | No route with this path and method |
| 413 | `REQUEST_BODY_IS_TOO_LARGE` | The request body is larger than 64 KiB, or 16 MB for `data/push` |
| 500 | `COULD_NOT_FETCH_JWKS_<status>`, `COULD_NOT_PARSE_JWKS` | The BFF can't load or parse the JWKS |
| 502 | `EDC_MANAGEMENT_API_UNAUTHORIZED` | The EDC returned 401 or 403 on a direct management, catalog or discovery request |
| 502 | `CATALOG_REQUEST_FAILED`, `CONTRACT_NEGOTIATION_FAILED` | The EDC rejected the catalog request or negotiation during a transfer. Check the upstream status and details. |
| 502 | `DATA_PLANE_ADDRESS_NOT_ALLOWED` | The data plane is not in `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` |
| 502 | `DATA_PLANE_REDIRECT_REFUSED` | The data plane answered with a redirect |
| 502 | `EDC_RESPONSE_TOO_LARGE`, `DATA_PLANE_RESPONSE_TOO_LARGE` | The response of the EDC or the data plane is larger than 16 MiB |
| 502 | `DATA_PLANE_RESPONSE_NOT_TEXT` | The data plane answered with binary data, or with text in a charset the BFF can't decode |
| 503 | `EDC_PROXY_IS_NOT_FULLY_CONFIGURED` | The proxy has no Management API URL or API key |
| 504 | `EDC_REQUEST_TIMEOUT` | The EDC or data plane didn't answer within `CX_EDC_REQUEST_TIMEOUT_MS` |
| 504 | `EDC_EDR_WAS_NOT_AVAILABLE_BEFORE_POLLING_TIMED_OUT` | The contract negotiation didn't produce an EDR in time |

---

## Upgrading

When upgrading a BFF that serves the CatenaXplorer from a Web UI version without the Eclipse Dataspace Connector module:

1. **Set `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`**, e.g. to the public data plane endpoints of your partners. It has no default and doesn't inherit from `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES`. Without it, every DTR descriptor, Submodel and data transfer fails with `502 DATA_PLANE_ADDRESS_NOT_ALLOWED`, and the BFF warns about each such proxy at startup. A refused request names the origin to add.
2. **Check that your partners speak DSP 2025-1**, i.e. run Tractus-X EDC 0.11 or later. Partners that only speak DSP 0.8 can't be reached anymore, and a `protocol` in a request is ignored.
3. **Use `http:` or `https:` addresses.** `CX_EDC_ALLOW_INSECURE_COUNTER_PARTY_ADDRESSES` used to let any scheme through. Now it allows only `http:` besides `https:`, for DSP and data plane addresses alike.
4. **Check the `default` entry of `CX_EDC_PROXY_CONFIG_*`**, if you combine it with `CX_EDC_DEFAULT_*` variables. The variables that are set now override only their own fields of the entry, and blank ones are ignored. Before, setting `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY` cleared the entry's other fields.
5. **Check your reverse proxy**, if the BFF runs behind one other than the bundled nginx: allow request bodies of 16 MB and a read timeout above the longest data transfer, see [Data transfers](#data-transfers).
6. **Check where your users get `CX_EDC_BFF_REQUIRED_ROLES` from**, with `jwt`. Only the `roles` and `realm_access.roles` claims and the roles of `CX_EDC_BFF_AUTH_CLIENT_ID` (by default `CX_EDC_BFF_AUTH_AUDIENCE`) count now. Before, the roles of every client and the `scope` of the token counted as well. A user who had a required role only as a scope or as a role of another client gets `403 JWT_ROLE_MISSING` after the upgrade: assign it as a realm role or as a role of that client, or set `CX_EDC_BFF_AUTH_CLIENT_ID` to the client that holds it.
7. **Check the fields of `CX_EDC_PROXY_CONFIG_*`.** The BFF now refuses to start with a field it doesn't know, e.g. a comment field or a typo, or a value of the wrong type, e.g. a number as role or `yes` as flag. Before, it ignored them. The error names the proxy and the field, see [The BFF doesn't start](#the-bff-doesnt-start).

The BFF also refuses more than before. Callers other than the Web UI may notice:

| Change | Answer |
| --- | --- |
| The BFF restricts [query criteria](#queries) by resource. Only assets and catalog support asset type filters. | `400 EDC_QUERY_SPEC_UNSUPPORTED` |
| A DSP address off the allowlist is a configuration error, no longer a `403`. | `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` |
| A data plane that redirects is not followed. | `502 DATA_PLANE_REDIRECT_REFUSED` |
| Responses of the EDC and of a data plane are read up to 16 MiB. | `502 EDC_RESPONSE_TOO_LARGE`, `502 DATA_PLANE_RESPONSE_TOO_LARGE` |
| A data plane response has to be text, e.g. JSON: in the charset of its `Content-Type`, and UTF-8 without one. | `502 DATA_PLANE_RESPONSE_NOT_TEXT` |
| With `jwt`, a proxy ID the BFF doesn't know gets the same answer as a proxy the user may not read, no longer `404`. | `403 EDC_PROXY_READ_ROLE_MISSING` |
| The BFF translates a 401 or 403 on direct management, catalog or discovery requests so the Web UI does not ask the user to sign in again. | `502 EDC_MANAGEMENT_API_UNAUTHORIZED` |

The module's writes and data pushes are off by default and need no change when upgrading. To use them, see [Writes](#writes).

---

## Troubleshooting

### The BFF Doesn't Start

The BFF prints the reason and exits. In the Web UI container, `docker compose logs` shows it.

| Message | Solution |
| --- | --- |
| `CX_EDC_BFF_AUTH_JWKS_URL is required when CX_EDC_BFF_AUTH_MODE=jwt` | Set the JWKS URL, or `CX_EDC_BFF_AUTH_MODE=none` for local development. The auth mode defaults to `jwt`. |
| `CX_EDC_BFF_AUTH_MODE must be "jwt" or "none"` | Fix the value. |
| `EDC proxy "<id>" sets allowManagementWrites without managementWriteRoles, …` (or `allowDataPush` without `dataPushRoles`) | Set the roles of the proxy, or set the flag to `false`, see [Writes](#writes). |
| `EDC proxy "<id>" has the unknown key "<key>". Known keys: …` | Fix the spelling of the field in `CX_EDC_PROXY_CONFIG_*`, or remove it, e.g. a comment field. |
| `EDC proxy "<id>" sets <key> to <value>, but it must be …` | Fix the value in `CX_EDC_PROXY_CONFIG_*`, or the matching `CX_EDC_DEFAULT_*` variable for the default proxy. |
| Port `3001` is already in use | Stop the other process or set another `CX_EDC_BFF_PORT`. |

The BFF starts, but warns about a configuration that can't work:

| Warning | Solution |
| --- | --- |
| `EDC proxy "<id>" has no data plane allowlist, …` | Set `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` or `allowedDataPlaneAddresses` of the proxy. Without it, every DTR, Submodel and data transfer request of the proxy fails with `502 DATA_PLANE_ADDRESS_NOT_ALLOWED`. |
| `EDC proxy "<id>" sets allowManagementWrites with CX_EDC_BFF_AUTH_MODE=none, …` (or `allowDataPush`) | Every client that reaches the BFF may write through the proxy. Use `CX_EDC_BFF_AUTH_MODE=jwt` with roles, see [Writes](#writes), or set the flag to `false`. Expected in local development. |

### Requests Fail

| Problem | Solution |
| --- | --- |
| `404` from `/api/catena-x/edc/...` for every request | Auth mode `none`: the BFF doesn't know the proxy ID. Check `catenaX.edc.proxyId` and the configured proxies; with `jwt`, an unknown proxy ID gets `403 EDC_PROXY_READ_ROLE_MISSING` instead. If nginx itself answers, check `CX_EDC_BFF_ENABLED` or `CX_EDC_BFF_UPSTREAM_URL`. |
| `401` from `/api/catena-x/edc/...` | In `jwt` mode, check that the selected infrastructure sends a valid bearer JWT and that its claims match `CX_EDC_BFF_AUTH_*`. |
| `403 JWT_ROLE_MISSING` | Compare `CX_EDC_BFF_REQUIRED_ROLES` with the [roles in the token](#authentication). |
| `403 EDC_PROXY_READ_ROLE_MISSING` | Check `catenaX.edc.proxyId` first. An unknown ID gives the same error. Then compare the proxy's `readRoles` with the token. |
| `403 EDC_MANAGEMENT_WRITE_ROLE_MISSING` or `403 EDC_DATA_PUSH_ROLE_MISSING` | Check the proxy's `managementWriteRoles` or `dataPushRoles` respectively. The message identifies the setting without listing its roles. |
| `502 EDC_MANAGEMENT_API_UNAUTHORIZED` | The EDC refuses the BFF: check the API key of the proxy and its header (`CX_EDC_DEFAULT_API_KEY`, `CX_EDC_DEFAULT_API_KEY_HEADER`). |
| `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | Add the prefix of the partner's DSP address to `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES`. |
| `502 DATA_PLANE_ADDRESS_NOT_ALLOWED` | Add the origin named in the error to `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`. |
| `502 CATALOG_REQUEST_FAILED` or `502 CONTRACT_NEGOTIATION_FAILED` | Check the upstream status and `details`. For 401 or 403, check the EDC API key and header. For 400, check the partner address, DSP version and policy requirements. |
| EDR polling timeout | The negotiation didn't produce an EDR in time. Check whether your EDC fulfills the policy of the partner and look at the EDC logs; raise `CX_EDC_EDR_POLLING_ATTEMPTS` if negotiations are slow. |
| A data transfer fails with `504` from the reverse proxy | Raise the read timeout of the proxy above the longest transfer, see [Data transfers](#data-transfers). |
| The module offers no create, edit or delete actions, or **Send Data** is disabled | The write is not allowed for the proxy or the user; the lock icon or the tooltip names the reason. See [Writes](#writes). |
