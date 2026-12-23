# Catena-X EDC BFF

The Catena-X backend for frontend (BFF) connects the BaSyx AAS Web UI to your Eclipse Dataspace Connector (EDC). The browser selects an EDC by proxy ID. The Management API URL, API key and credentials for partner data planes stay on the server.

## Feature Overview

The Web UI ships with a Node.js server that handles requests to a [Tractus-X EDC](https://github.com/eclipse-tractusx/tractusx-edc) for two modules.

- [CatenaXplorer](./modules/catenaxplorer.md) reads Digital Twin Registry (DTR) descriptors and Submodels from business partners.
- [Eclipse Dataspace Connector](./modules/eclipse_dataspace_connector.md) lets you manage assets, policies and contracts on your EDC and exchange data with partners.

In the integrated deployment, requests follow this path.

```text
Browser
  -> http(s)://<web-ui-host>/api/catena-x/edc/<proxyId>/...
  -> nginx of the aas-web-ui container (port 3000)
  -> Catena-X EDC BFF (port 3001, not published)
  -> consumer EDC Management API and provider data planes
```

| Term | Meaning |
| --- | --- |
| EDC proxy | A configuration entry for one EDC. It groups the Management API URL, API key, allowlists and roles under a proxy ID. |
| DSP endpoint | The address your EDC uses for catalog and contract requests over the Dataspace Protocol (DSP). |
| Endpoint Data Reference (EDR) | After contract negotiation, the EDC gives the BFF the address of the partner’s data plane and a token to access it. Both stay in the BFF. |

---

## Deployment

The BFF is disabled by default. You can run it inside the Web UI container, in a separate container or alongside the Vite development server.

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

Build the `edc-bff-stage` target in the Web UI Dockerfile to run the BFF in its own container. Set `CX_EDC_BFF_UPSTREAM_URL` in the Web UI to point to that container. When the integrated BFF is disabled, the default upstream is `http://catena-x-edc-bff:3001`.

### Local Development

To run the BFF alongside Vite, see the [Catena-X EDC BFF guide](https://github.com/eclipse-basyx/basyx-aas-web-ui/blob/main/Docs/CatenaXEdcBffDevelopment.md). It covers `pnpm bff:build`, `pnpm bff:start` and `pnpm bff:dev`.

If you use your own reverse proxy or ingress, allow 16 MB request bodies on `/api/catena-x/edc/` and set the read timeout above the longest expected [data transfer](#data-transfers).

---

## Infrastructure Configuration

Choose the `catena-x` template and list the proxy ID and partners in the `catenaX` section. Keep credentials out of this file.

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
| `catenaX.accessMode` | `edc` reaches DTR and Submodels of partners through the EDC. `direct` uses the `digitalTwinRegistry` and `submodelService` endpoints of the infrastructure without an EDC |
| `catenaX.edc.proxyId` | ID of the [EDC proxy](#multiple-edc-proxies). Set `proxyId: default` to use the default proxy with configured partners. If omitted, requests still use `default`, but the YAML parser discards the partner settings. |
| `catenaX.edc.partners` | Business partners, each with `id`, optional `name`, `counterPartyId` (the BPN of the partner) and `counterPartyAddress` (its DSP endpoint) |
| `catenaX.edc.defaultPartnerId` | Preselected partner ID. If omitted, the Web UI selects the first partner |
| `catenaX.edc.defaultCounterPartyId`, `defaultCounterPartyAddress` | Older way to configure a single partner, still supported |
| `catenaX.edc.dspEndpoint`, `catenaX.edc.dataplaneUrl` | DSP endpoint and public data plane URL of your own EDC (optional). CatenaXplorer fills them in when you [add a DSP endpoint](modules/catenaxplorer.md#dsp-endpoints) to a Submodel descriptor. |

`components` may be omitted for an infrastructure that only uses the EDC.

For interactive sign-in with `CX_EDC_BFF_AUTH_MODE=jwt`, set `security.type: oauth2` and supply the issuer and client ID of your identity provider. See [Authentication](#authentication).

The DSP endpoint of each partner must match an entry in the proxy’s [allowlist](#allowlists). With `ENDPOINT_CONFIG_AVAILABLE=true`, users can also manage partners in **Settings → Manage Infrastructures**. The browser stores these changes locally. Credentials, allowlists and roles remain in the BFF.

---

## Environment Variables

`CX_EDC_DEFAULT_*` variables configure the `default` proxy. Other variables apply to the BFF or to all proxies. Use the *JSON field* column when configuring [multiple EDC proxies](#multiple-edc-proxies).

### Server and Authentication

| Variable | Description | Default |
| --- | --- | --- |
| `CX_EDC_BFF_ENABLED` | Starts the BFF inside the Web UI container (Web UI image only) | `false` |
| `CX_EDC_BFF_UPSTREAM_URL` | URL nginx forwards `/api/catena-x/edc/` to (Web UI image only) | `http://127.0.0.1:<CX_EDC_BFF_PORT>` if integrated, otherwise `http://catena-x-edc-bff:3001` |
| `CX_EDC_BFF_PORT` | Port of the BFF | `3001` |
| `CX_EDC_BFF_AUTH_MODE` | `jwt` or `none`, see [Authentication](#authentication) | `jwt` |
| `CX_EDC_BFF_AUTH_JWKS_URL` | Identity provider’s JWKS URL. Required for `jwt`. Tokens must use RS256. | - |
| `CX_EDC_BFF_AUTH_ISSUER` | When set, the `iss` claim of the token must match it | - |
| `CX_EDC_BFF_AUTH_AUDIENCE` | When set, the `aud` claim of the token must contain it | - |
| `CX_EDC_BFF_AUTH_CLIENT_ID` | Client whose roles the BFF reads from `resource_access`. If neither this variable nor `CX_EDC_BFF_AUTH_AUDIENCE` is set, only `roles` and `realm_access.roles` count. See [Authentication](#authentication). | `CX_EDC_BFF_AUTH_AUDIENCE` |
| `CX_EDC_BFF_REQUIRED_ROLES` | Comma-separated list of roles. If set, every request to any proxy requires one of these roles in addition to any proxy-specific roles. | - |
| `CX_EDC_PROXY_CONFIG_JSON`, `CX_EDC_PROXY_CONFIG_FILE` | Several EDC proxies as JSON or as path to a JSON file, see [Multiple EDC proxies](#multiple-edc-proxies) | - |
| `NODE_USE_ENV_PROXY` | `1` routes outgoing requests through `HTTP_PROXY`/`HTTPS_PROXY` (respecting `NO_PROXY`) | disabled |

### EDC Connection of the Default Proxy

| Variable | JSON field | Description | Default |
| --- | --- | --- | --- |
| `CX_EDC_DEFAULT_MANAGEMENT_URL` | `managementUrl` | Management API URL of your (consumer) EDC, ending with `/management`. Required | - |
| `CX_EDC_DEFAULT_API_KEY` | `apiKey` | Management API key of your EDC. Required | - |
| `CX_EDC_DEFAULT_API_KEY_HEADER` | `apiKeyHeader` | Header of the API key | `X-Api-Key` |
| `CX_EDC_DEFAULT_PARTICIPANT_ID` | `participantId` | Your own participant ID, shown in the status (optional) | - |
| `CX_EDC_DEFAULT_DSP_ENDPOINT` | `dspEndpoint` | Your own DSP endpoint (optional). The BFF reads its DSP versions to pick one your EDC speaks, see [Dataspace Protocol versions](#dataspace-protocol-versions) | - |
| `CX_EDC_DEFAULT_DATA_PLANE_PROXY_URL` | `dataPlaneProxyUrl` | Data plane proxy URL (optional, metadata only) | - |

### Access of the Default Proxy

In environment variables, separate role names with commas, as in `CX_EDC_DEFAULT_READ_ROLES=tenant-a,tenant-b`. In the JSON proxy configuration, `readRoles`, `managementWriteRoles` and `dataPushRoles` also accept arrays of strings such as `["tenant-a", "tenant-b"]`.

| Variable | JSON field | Description | Default |
| --- | --- | --- | --- |
| `CX_EDC_DEFAULT_READ_ROLES` | `readRoles` | A user needs one of these roles to access the proxy. If unset, any user who passes the token checks can use the proxy. Ignored with `none`. | - |
| `CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES` | `allowManagementWrites` | Allows creating, updating and deleting assets, policies and contracts, see [Writes](#writes) | `false` |
| `CX_EDC_DEFAULT_MANAGEMENT_WRITE_ROLES` | `managementWriteRoles` | A user needs one of these roles for management writes. Required with `jwt` when management writes are enabled. Ignored with `none`. | - |
| `CX_EDC_DEFAULT_ALLOW_DATA_PUSH` | `allowDataPush` | Allows sending data to the push assets of partners, see [Writes](#writes) | `false` |
| `CX_EDC_DEFAULT_DATA_PUSH_ROLES` | `dataPushRoles` | A user needs one of these roles to send data. Required with `jwt` when data push is enabled. Ignored with `none`. | - |

### Allowlists, Timeouts and Polling of Every Proxy

The BFF adds the global addresses to each proxy’s allowlists. For timeouts and polling, a proxy’s JSON settings override the global values.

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

For multiple EDCs, such as one per tenant, define a proxy for each in `CX_EDC_PROXY_CONFIG_JSON` or `CX_EDC_PROXY_CONFIG_FILE`. Select the proxy in the infrastructure with `catenaX.edc.proxyId`.

Use the JSON field names in the tables above. The BFF stops at startup if a field is unknown (such as `readrole`) or has the wrong type. Supply roles and addresses as a string or list of strings, flags as `true` or `false`, and timeouts and polling values as integers.

- Each proxy uses its own allowlists plus the addresses in `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` and `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`.
- Nonempty `CX_EDC_DEFAULT_*` variables override the matching fields of the `default` entry. If the entry is missing, the BFF creates it only when you supply `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY`.

```{important}
Users can choose a proxy ID in the browser. To keep tenants separate, use `jwt` and set `readRoles` for each proxy. Without `readRoles`, anyone who passes the token checks can read that EDC’s assets, policies and contracts.
```

#### Example: Two Tenants

In this example, each tenant has its own EDC. Tenant A also allows administrators to create, update and delete assets, policies and contracts.

Save the proxy configuration as `edc-proxies.json`.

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

Set these environment variables on the BFF.

```bash
CX_EDC_BFF_AUTH_MODE=jwt
CX_EDC_BFF_AUTH_JWKS_URL=https://identity.example.com/realms/catena-x/protocol/openid-connect/certs
CX_EDC_BFF_AUTH_ISSUER=https://identity.example.com/realms/catena-x
CX_EDC_BFF_AUTH_AUDIENCE=basyx-aas-web-ui
CX_EDC_PROXY_CONFIG_FILE=/config/edc-proxies.json
```

Omit `CX_EDC_DEFAULT_*` for this setup. Setting `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY` would add a `default` proxy without `readRoles`. Also omit `CX_EDC_ALLOWED_*` to avoid sharing the same addresses across tenants.

In `basyx-infra.yml`, create one infrastructure per tenant. Set `catenaX.edc.proxyId` to the tenant’s proxy ID and `security.type: oauth2`. The table shows which requests the BFF allows.

| User's roles | Tenant A | Tenant B |
| --- | --- | --- |
| `tenant-a` | browse | `403 EDC_PROXY_READ_ROLE_MISSING` |
| `tenant-a`, `tenant-a-admin` | browse, create, update and delete | `403 EDC_PROXY_READ_ROLE_MISSING` |
| `tenant-b` | `403 EDC_PROXY_READ_ROLE_MISSING` | browse |
| `tenant-a-admin` only | `403 EDC_PROXY_READ_ROLE_MISSING`: a write role doesn't replace the read role | `403 EDC_PROXY_READ_ROLE_MISSING` |

Both infrastructures appear in the Web UI. The BFF checks the tenant’s read role when a user selects a proxy. You can leave `CX_EDC_BFF_REQUIRED_ROLES` unset in this example.

---

## Security

### Authentication

| | `none` | `jwt` (default) |
| --- | --- | --- |
| Identity | The BFF trusts every client that can reach it | The BFF verifies the bearer token against `CX_EDC_BFF_AUTH_JWKS_URL` and checks the issuer and audience when configured |
| Read access | Everyone can use every proxy. The BFF ignores `readRoles`. | Users who meet the global and proxy role requirements below |
| Writes and data push | Anyone can perform an enabled operation. The BFF ignores roles. | Users with read access and a matching role for the enabled operation |
| Use for | Local development on an isolated network with trusted clients | Shared deployments |

In `jwt` mode, users must pass each applicable check.

1. If `CX_EDC_BFF_REQUIRED_ROLES` is set, the token must contain at least one role from that list.
2. If the selected proxy sets `readRoles`, the token must also contain at least one of those roles.
3. For an enabled write, the token must also contain a role from `managementWriteRoles` or `dataPushRoles`, depending on the operation.

The BFF reads `roles`, `realm_access.roles` and the roles of one client in `resource_access`. Set `CX_EDC_BFF_AUTH_CLIENT_ID` to select the client. It defaults to `CX_EDC_BFF_AUTH_AUDIENCE`. The BFF ignores `scope` and roles from other clients.

In Keycloak, assign realm roles or client roles for the selected client. A composite role can grant both read and write access. For example, in the two-tenant example, create an `edc-admin` composite role that includes `tenant-a` and `tenant-a-admin`.

With `jwt`, the BFF expects a valid bearer JWT. For interactive sign-in, configure the selected infrastructure with `security.type: oauth2`. The Web UI can also send a bearer token configured for that infrastructure. A request without a bearer token fails with `401 MISSING_BEARER_TOKEN`. Keep tokens and OAuth2 client secrets out of the public `basyx-infra.yml` file.

The BFF checks access to the proxy before it checks the requested operation. In `none` mode it skips token and role checks.

```mermaid
flowchart TD
  accTitle: BFF proxy access checks
  accDescr: In jwt mode, the BFF verifies the token and checks global roles before looking up the proxy and checking its read roles. In none mode, it only looks up the proxy.
  mode{"Auth mode?"} -->|jwt| token["Verify token and<br/>check global roles"]
  mode -->|none| proxy["Look up proxy"]
  token --> proxy
  proxy --> read["Check read roles<br/>(jwt only)"]
```

If `CX_EDC_BFF_REQUIRED_ROLES` is set and the token contains none of those roles, the BFF returns `403 JWT_ROLE_MISSING`.

An unknown proxy ID returns `404` in `none` mode. In `jwt` mode, an unknown proxy and a missing read role both return `403 EDC_PROXY_READ_ROLE_MISSING`.

| Request | What the BFF checks or returns next |
| --- | --- |
| [Status](#status) | Reports the caller’s write permissions. |
| Query assets, policies or contracts | Calls the EDC Management API with the proxy’s API key. |
| Create, update or delete a resource | Checks `allowManagementWrites` and, in `jwt` mode, `managementWriteRoles` before calling the Management API. |
| Browse a catalog | Checks the partner’s DSP endpoint against the [allowlist](#allowlists) before calling the Management API. |
| Load DTR descriptors or Submodels, or fetch data | Checks the DSP endpoint when requested and the data plane address before accessing the partner’s data. |
| Push data | Checks `allowDataPush` and, in `jwt` mode, `dataPushRoles` before applying the same endpoint checks as for a fetch. |

See [Writes](#writes) and [Allowlists](#allowlists) for the error codes returned when these checks fail.

<details id="edc-request-flow">
<summary><strong>Full request sequence</strong></summary>

Follow the branch for your request (`alt`). An optional step (`opt`) runs only when its condition applies. A `break` ends the request with the indicated HTTP status.

For [data transfers](#data-transfers), the BFF can reuse an Endpoint Data Reference (EDR) or negotiate a new one. On narrow screens, scroll the diagram sideways to see the EDC and the partner’s data plane.

```{uml} charts/catena_x_edc_request.puml
:html_format: svg_img
:alt: The BFF checks proxy access, handles status locally and forwards management requests to the EDC. Transfers use an existing or newly negotiated EDR to access the partner’s data plane.
```

</details>

#### Signing Keys

The BFF caches the signing keys from `CX_EDC_BFF_AUTH_JWKS_URL`.

- It fetches the JWKS at most every 30 seconds, even for tokens with an unknown key ID. After a key rotation, tokens with the new key can get `401 JWT_SIGNING_KEY_NOT_FOUND` for up to 30 seconds.
- It fetches the JWKS again after 10 minutes. Requests with a cached key don’t wait for this. A key that the identity provider removed is rejected once the new JWKS has arrived.
- A fetch times out after 10 seconds. If it fails, the BFF logs `JWKS refresh from … failed: …` and keeps using the keys it fetched before. Without cached keys, it answers `500 COULD_NOT_FETCH_JWKS_<status>` until the next attempt.

If `iss` or `aud` of a token differ from the configured values, the BFF answers `401` and logs the expected and the received value. The Web UI then asks the user to sign in again, which does not help. Compare the logged values with `CX_EDC_BFF_AUTH_ISSUER` and `CX_EDC_BFF_AUTH_AUDIENCE`.

### Allowlists

If you can browse a partner’s catalog but cannot load data, check both allowlists. The BFF checks the origin and path of each endpoint.

- `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` lists partner DSP endpoints for catalog requests, contract negotiations and the lookup of the partner’s [DSP versions](#dataspace-protocol-versions). An unlisted address returns `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED`. List the address without a version path such as `/2025-1`, so every DSP version can be reached.
- `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` lists the data plane endpoints that partners supply in their EDRs. These often use a different host or path. The BFF returns `502 DATA_PLANE_ADDRESS_NOT_ALLOWED` with the rejected origin if the endpoint does not match.

The data plane allowlist has no default and inherits nothing from the DSP allowlist. If it is empty, the BFF logs a warning for that proxy at startup. Catalog requests can still succeed, but you cannot load DTR descriptors, Submodels or other data through that proxy.

Both errors identify the setting to change. They indicate a configuration problem, so the Web UI displays the message instead of a `403` access error.

The BFF applies `requestTimeoutMs` to each data plane call and rejects redirects with `502 DATA_PLANE_REDIRECT_REFUSED`. It reads up to 16 MiB per EDC or data plane response. Data planes must return text, such as JSON. The BFF uses the charset in `Content-Type` or defaults to UTF-8.

Use `https:` addresses. For local testing only, `CX_EDC_ALLOW_INSECURE_COUNTER_PARTY_ADDRESSES=true` also permits `http:` for both lists. The BFF rejects other schemes. Reserve the wildcard `*` for local tests.

### Writes

Read access lets users browse the catalog, query the DTR, load Submodels and fetch data. Both write operations are **disabled by default**, even in `none` mode. Enable each operation per proxy. In `jwt` mode, users also need a matching role.

| Write | Flag (variable for the `default` proxy) | Roles with `jwt` (variable for the `default` proxy) | Refused with | Why it needs an opt-in |
| --- | --- | --- | --- | --- |
| Creating, updating and deleting assets, policies and contracts | `allowManagementWrites` (`CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES`) | `managementWriteRoles` (`CX_EDC_DEFAULT_MANAGEMENT_WRITE_ROLES`) | `403 EDC_MANAGEMENT_WRITES_DISABLED`, without the role `403 EDC_MANAGEMENT_WRITE_ROLE_MISSING` | The BFF sends these requests with its own Management API key. |
| Sending data to a partner's push asset (`data/push`, up to 16 MB) | `allowDataPush` (`CX_EDC_DEFAULT_ALLOW_DATA_PUSH`) | `dataPushRoles` (`CX_EDC_DEFAULT_DATA_PUSH_ROLES`) | `403 EDC_DATA_PUSH_DISABLED`, without the role `403 EDC_DATA_PUSH_ROLE_MISSING` | The data goes to the partner's system in the name of your connector. |

- Management write access does not grant data push access. The BFF checks push permission before reading the body or negotiating a contract.
- In `jwt` mode, the BFF refuses to start if you enable an operation without configuring its roles. In `none` mode, any client that can reach the BFF can perform every enabled operation.
- The connector module reads `managementWritesAllowed` and `dataPushAllowed` from the current user’s [status](#status). If management writes are disabled, a lock replaces the create, edit and delete actions. If data push is disabled, **Send Data** is unavailable. Hover over the lock or button for an explanation.

If you only use CatenaXplorer, leave both flags disabled.

Choose resource IDs without `/`. The EDC rejects an encoded slash (`%2F`) in request paths, which would prevent later deletions or policy updates. The BFF therefore returns `400 EDC_ID_NOT_ADDRESSABLE` even on creation. For updates, `@id` must match the ID in the path or the BFF returns `400 EDC_ID_MISMATCH`.

### Secrets in Assets

Before returning an asset to the browser, the BFF replaces the following values with `<redacted>`.

- In the data address, it masks `authCode`, `oauth2:clientSecret`, all `header:*` values and other fields with names that indicate secrets.
- In private properties, it masks values under keys such as `apiKey`, `password` and `token`, including nested keys.

Names of secrets in the EDC vault, such as `secretName` or `oauth2:clientSecretKey`, and URLs stay visible.

When editing an asset, leave `<redacted>` in place to reuse a stored secret. Keep the top-level `@context` exactly as the asset query returned it and avoid nested `@context` entries. A different context could change the meaning of a field, for example by mapping `apiKey` to `baseUrl`.

- For data address secrets, keep the rest of the address unchanged. If you change `baseUrl` or any other property, or add, remove or rename a secret, enter the secrets again. This prevents the BFF from sending a stored secret to a new target.
- For private properties, the BFF reuses a stored secret only at the same path.

The BFF returns `400 EDC_REDACTED_SECRET` if it cannot resolve a placeholder, including when you use one in a new asset.

### Queries

Asset and catalog queries support a search by ID and an asset type filter. Policy and contract queries support only a search by ID. The BFF rejects unsupported criteria with `400 EDC_QUERY_SPEC_UNSUPPORTED`. This prevents clients from probing redacted values through filters on the data address.

---

## Data Transfers

`data/fetch`, `data/push` and CatenaXplorer requests for DTR descriptors or Submodels require a contract with the partner and an EDR.

For `data/fetch` and `data/push`, the BFF requests the five newest EDRs for the asset and partner. It skips entries with a missing or mismatched asset or partner and reuses the first EDR it can refresh.

The BFF identifies the partner by BPN. If that partner offers the same asset ID through several connectors, the BFF may reuse an EDR from another connector.

If the lookup fails or none of the EDRs can be refreshed, the BFF negotiates a new contract. Each negotiation adds an agreement on both connectors and prevents the partner from deleting the asset. If the EDC rejects the lookup, check the BFF log for `EDR lookup of EDC proxy "<id>" failed (…), negotiating the asset instead`.

The BFF waits for negotiation, EDR polling and the data plane request to finish before responding. With the default settings, polling alone can take about a minute. The bundled nginx waits up to 300 seconds (`proxy_read_timeout 300s`) and accepts 16 MB request bodies (`client_max_body_size 16m`).

If you increase polling or request timeouts, check that the read timeout on every reverse proxy or ingress exceeds the longest expected transfer.

If the client disconnects or a proxy times out, the BFF stops polling and sends no further requests. A push already sent to the data plane may still reach the partner.

---

## Dataspace Protocol and Supported EDC Versions

### Dataspace Protocol Versions

The BFF picks the DSP version for each partner. It ignores any `protocol` value sent by the browser.

1. Before a catalog request, the BFF reads `/.well-known/dspace-version` below the partner’s DSP address, for example `https://partner.example.com/api/v1/dsp/.well-known/dspace-version`. For an address that ends in a version path such as `/2025-1`, it looks up to two path segments above it.
2. It reads the same list at the `dspEndpoint` of your own EDC. Without `dspEndpoint`, or if your EDC doesn’t answer, every version of the partner counts.
3. It uses the first version that both lists contain, in the order 2025-1, 0.8, 2024/1.

| Version | Partner address used | Protocol |
| --- | --- | --- |
| 2025-1 | `https://partner.example.com/api/v1/dsp/2025-1` | `dataspace-protocol-http:2025-1` |
| 0.8 | `https://partner.example.com/api/v1/dsp` | `dataspace-protocol-http` |
| 2024/1 | `https://partner.example.com/api/v1/dsp/2024/1` | `dataspace-protocol-http:2024/1` |

The BFF keeps the query string. For example, `https://partner.example.com/api/v1/dsp?tenant=a` becomes `https://partner.example.com/api/v1/dsp/2025-1?tenant=a` for DSP 2025-1.

If the partner gives no usable answer or the lists have no version in common, the BFF tries DSP 2025-1 and then DSP 0.8. It tries 0.8 only if the error shows that 2025-1 isn’t spoken: your EDC reports `No provider dispatcher registered for protocol`, or the partner answers `404 Not Found`. Other errors, such as a missing credential, an unreachable partner or a DSP error, are returned at once. The BFF never tries 2024/1 this way.

The contract negotiation uses the version of its catalog request. The BFF caches the version per proxy and partner for 10 minutes, a failed lookup for 1 minute. The lookup uses the [allowlist](#allowlists) and `CX_EDC_REQUEST_TIMEOUT_MS` and doesn’t follow redirects.

```{note}
The BFF ranks DSP 2024/1 below 0.8. Tractus-X EDC 0.10 lists both, but can’t read the tokens of 0.11 in DSP 2024/1 (`Invalid JWS header`).

A consumer EDC on 0.13.0 can read the catalog of a partner on 0.10 with DSP 0.8, but its contract negotiations end in `TERMINATED`. It rejects the agreement of 0.10, whose `odrl:assigner` and `odrl:assignee` have no `@id`. The BFF can’t work around this.
```

Set `dspEndpoint` for each proxy, so the BFF only picks versions your EDC speaks.

### Supported Tractus-X EDC Versions

Run **Tractus-X EDC 0.12.x or 0.13.x** on your side. The BFF uses the following Management API endpoints.

| Endpoint | Available in |
| --- | --- |
| `/v3/assets`, `/v3/policydefinitions`, `/v3/contractdefinitions` | 0.8.0 to 0.13.0, deprecated in 0.13.0 |
| `/v3/catalog/request` | 0.8.0 to 0.13.0, deprecated in 0.13.0 |
| `/v3/edrs`, `/v3/edrs/request`, `/v3/edrs/{id}/dataaddress` | 0.8.0 to 0.13.0 |
| `/v4alpha/connectordiscovery/dspversionparams` | from 0.11.0, deprecated in 0.13.0 |
| `/v4alpha/connectordiscovery/connectors` | from 0.12.0, deprecated in 0.13.0 |

Versions before 0.12 lack some connector discovery endpoints. Versions before 0.11 also lack DSP 2025-1 and the Catena-X 2025/9 policy context used by the module’s templates.

The BFF sends the same request bodies to 0.12.x and 0.13.0. Version 0.13.0 also exposes connector discovery under `/v3/connectordiscovery` and still accepts `/v4alpha`. You do not need to configure an EDC version in the BFF.

---

## API Reference

All routes are below `/api/catena-x/edc/<proxyId>/`. Request and response bodies are JSON.

| Route | Method | Purpose | Needs |
| --- | --- | --- | --- |
| `status` | GET | Configuration status of the proxy, without secrets | |
| `connectors/discover` | POST | Discovers the connectors of a partner | |
| `catalog/request` | POST | Queries a partner’s catalog. Supply `assetId` for a single dataset. See [Queries](#queries) for supported filters. | |
| `assets/request` | POST | Queries assets by ID or type. The BFF redacts asset secrets. | |
| `policydefinitions/request`, `contractdefinitions/request` | POST | Queries policies or contracts. Only the ID filter is supported. | |
| `assets`, `policydefinitions`, `contractdefinitions` | POST | Creates a resource | management writes |
| `assets/<id>`, `policydefinitions/<id>`, `contractdefinitions/<id>` | PUT | Updates a resource | management writes |
| `assets/<id>`, `policydefinitions/<id>`, `contractdefinitions/<id>` | DELETE | Deletes a resource | management writes |
| `dtr/shell-descriptors`, `dtr/shell-descriptors/by-id` | POST | Shell descriptors from the DTR of a partner (CatenaXplorer). Supply `dtrAssetId` to use a specific DTR, otherwise the BFF uses the first DTR in the partner’s catalog. The dataset must have the type `cx-taxo:DigitalTwinRegistry`. | |
| `submodels/fetch` | POST | Submodel from the data plane of a partner (CatenaXplorer) | |
| `data/fetch` | POST | Gets the data of a partner's asset from its data plane, with a cached EDR or after a negotiation | |
| `data/push` | POST | Posts data to the data plane of a partner's push asset, with a cached EDR or after a negotiation (body at most 16 MB) | data push |

For a container health check, send `GET /health` directly to the BFF, for example `http://127.0.0.1:3001/health` inside the integrated container. It returns `{"status": "ok"}`. The bundled nginx on port `3000` only forwards `/api/catena-x/edc/` to the BFF. A request to `/health` on port `3000` can return the Web UI HTML instead.

### Status

`GET /api/catena-x/edc/<proxyId>/status` reports the proxy configuration without exposing credentials. The values of `managementWritesAllowed` and `dataPushAllowed` reflect the proxy flags and, in `jwt` mode, the caller’s roles.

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
| 400 | `INVALID_JSON` | The request body contains invalid JSON |
| 400 | `INVALID_PATH_ENCODING` | Invalid percent-encoding in the request path |
| 400 | `EDC_ID_MISSING` | The update body needs a nonempty string `@id` matching the ID in the URL. |
| 400 | `EDC_ID_NOT_ADDRESSABLE` | The resource ID contains a `/` |
| 400 | `EDC_ID_MISMATCH` | The `@id` of an update differs from the ID in the path |
| 400 | `EDC_REDACTED_SECRET` | `<redacted>` can't be replaced by a stored secret |
| 400 | `EDC_QUERY_SPEC_UNSUPPORTED` | The query contains an unsupported field, filter or sort order. See [Queries](#queries). |
| 400 | `EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | The DSP address of the partner is not in `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` |
| 401 | `MISSING_BEARER_TOKEN` | `jwt` mode, but the request has no token |
| 401 | `JWT_EXPIRED`, `JWT_EXPIRATION_MISSING`, `JWT_NOT_ACTIVE_YET`, `INVALID_JWT_FORMAT`, `UNSUPPORTED_JWT_HEADER`, `JWT_SIGNING_KEY_NOT_FOUND`, `INVALID_JWT_SIGNATURE` | The token is not accepted. A token without a numeric `exp` is always rejected. |
| 401 | `JWT_ISSUER_MISMATCH`, `JWT_AUDIENCE_MISMATCH` | `iss` or `aud` of the token differ from `CX_EDC_BFF_AUTH_ISSUER` or `CX_EDC_BFF_AUTH_AUDIENCE`. The BFF logs the expected and the received value. |
| 403 | `JWT_ROLE_MISSING` | None of the [accepted token claims](#authentication) contains a role in `CX_EDC_BFF_REQUIRED_ROLES` |
| 403 | `EDC_PROXY_READ_ROLE_MISSING` | The user lacks a required read role. In `jwt` mode an unknown proxy ID produces the same error. |
| 403 | `EDC_MANAGEMENT_WRITES_DISABLED`, `EDC_DATA_PUSH_DISABLED` | The write is not allowed for the proxy |
| 403 | `EDC_MANAGEMENT_WRITE_ROLE_MISSING`, `EDC_DATA_PUSH_ROLE_MISSING` | The write is allowed, but the user has none of the proxy's roles for it |
| 404 | - | Unknown proxy ID in `none` mode |
| 404 | `ROUTE_NOT_FOUND` | No route with this path and method |
| 413 | `REQUEST_BODY_IS_TOO_LARGE` | The request body is larger than 64 KiB, or 16 MB for `data/push` |
| 500 | `COULD_NOT_FETCH_JWKS_<status>`, `COULD_NOT_FETCH_JWKS_TIMEOUT`, `COULD_NOT_PARSE_JWKS` | The BFF can't load or parse the JWKS, see [Signing keys](#signing-keys) |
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

### From a Version Without the Eclipse Dataspace Connector Module

If your Web UI already runs CatenaXplorer and predates the Eclipse Dataspace Connector module, check these settings before upgrading.

1. Set `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` to your partners’ public data plane endpoints. It has no default and inherits nothing from `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES`. Without it, the BFF warns at startup and transfers fail with `502 DATA_PLANE_ADDRESS_NOT_ALLOWED`. The error identifies the rejected origin.
2. Set `dspEndpoint` of each proxy (`CX_EDC_DEFAULT_DSP_ENDPOINT` for the `default` proxy), so the BFF picks only [DSP versions](#dataspace-protocol-versions) your EDC speaks. The BFF ignores `protocol` in requests.
3. Use `https:` for DSP and data plane addresses. `CX_EDC_ALLOW_INSECURE_COUNTER_PARTY_ADDRESSES` now permits only `http:` as an alternative. Previously it allowed any scheme.
4. Review the `default` entry in `CX_EDC_PROXY_CONFIG_*`. Nonempty `CX_EDC_DEFAULT_*` variables now override only their matching fields. Previously, setting `CX_EDC_DEFAULT_MANAGEMENT_URL` or `CX_EDC_DEFAULT_API_KEY` cleared the other fields.
5. If you run another reverse proxy, allow 16 MB request bodies and set its read timeout above the longest expected [data transfer](#data-transfers).
6. In `jwt` mode, check the source of `CX_EDC_BFF_REQUIRED_ROLES`. The BFF now accepts only `roles`, `realm_access.roles` and client roles for `CX_EDC_BFF_AUTH_CLIENT_ID` (default `CX_EDC_BFF_AUTH_AUDIENCE`). A role supplied only through `scope` or another client now results in `403 JWT_ROLE_MISSING`. Assign a realm role or a role on the selected client, or set `CX_EDC_BFF_AUTH_CLIENT_ID` to the client that holds the role.
7. Remove unknown fields from `CX_EDC_PROXY_CONFIG_*` and check value types. A comment field, a misspelled key, a numeric role or `yes` as a flag now prevents startup. The [startup error](#the-bff-doesnt-start) names the proxy and field.

If you call the BFF directly, update your error handling for these responses.

| Change | Response |
| --- | --- |
| The BFF restricts [query criteria](#queries) by resource. Only assets and catalog support asset type filters. | `400 EDC_QUERY_SPEC_UNSUPPORTED` |
| A DSP address off the allowlist is a configuration error, no longer a `403`. | `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` |
| The BFF rejects data plane redirects. | `502 DATA_PLANE_REDIRECT_REFUSED` |
| The BFF limits EDC and data plane responses to 16 MiB. | `502 EDC_RESPONSE_TOO_LARGE`, `502 DATA_PLANE_RESPONSE_TOO_LARGE` |
| Data planes must return text such as JSON in the charset specified by `Content-Type` or UTF-8 if omitted. | `502 DATA_PLANE_RESPONSE_NOT_TEXT` |
| In `jwt` mode an unknown proxy ID now returns the same error as a missing read role. Previously it returned `404`. | `403 EDC_PROXY_READ_ROLE_MISSING` |
| The BFF translates a 401 or 403 on direct management, catalog or discovery requests so the Web UI does not ask the user to sign in again. | `502 EDC_MANAGEMENT_API_UNAUTHORIZED` |

Management writes and data push remain disabled by default. See [Writes](#writes) to enable either operation.

### From v2-261215

The BFF now picks the [DSP version](#dataspace-protocol-versions) of each partner and reaches partners that only support DSP 0.8 again. Set `dspEndpoint` of each proxy, so it picks only versions your EDC speaks.

In `jwt` mode, the BFF checks tokens more strictly. The Web UI needs no change, because the tokens of common identity providers such as Keycloak carry `exp`. If you call the BFF directly, check your error handling.

| Change | Response |
| --- | --- |
| A token without `exp`, or with an `exp` that is not a number, is rejected. Previously it never expired. | `401 JWT_EXPIRATION_MISSING` |
| A token of another issuer or for another audience is not authenticated. Previously it got a `403`. | `401 JWT_ISSUER_MISMATCH`, `401 JWT_AUDIENCE_MISMATCH` |
| After a key rotation, tokens with the new key can be rejected for up to 30 seconds, see [Signing keys](#signing-keys). | `401 JWT_SIGNING_KEY_NOT_FOUND` |
| The BFF rejects a removed signing key after the next successful JWKS refresh. Requests using cached keys trigger a background refresh after 10 minutes, see [Signing keys](#signing-keys). | `401 JWT_SIGNING_KEY_NOT_FOUND` |

---

## Troubleshooting

### The BFF Doesn't Start

The BFF logs the reason before it exits. For a Compose deployment, run `docker compose logs`.

| Message | Solution |
| --- | --- |
| `CX_EDC_BFF_AUTH_JWKS_URL is required when CX_EDC_BFF_AUTH_MODE=jwt` | Set the JWKS URL, or `CX_EDC_BFF_AUTH_MODE=none` for local development. The auth mode defaults to `jwt`. |
| `CX_EDC_BFF_AUTH_MODE must be "jwt" or "none"` | Fix the value. |
| `EDC proxy "<id>" sets allowManagementWrites without managementWriteRoles, …` (or `allowDataPush` without `dataPushRoles`) | Set the roles of the proxy, or set the flag to `false`, see [Writes](#writes). |
| `EDC proxy "<id>" has the unknown key "<key>". Known keys: …` | Correct the field name in `CX_EDC_PROXY_CONFIG_*` or remove unsupported fields such as comments. |
| `EDC proxy "<id>" sets <key> to <value>, but it must be …` | Fix the value in `CX_EDC_PROXY_CONFIG_*`, or the matching `CX_EDC_DEFAULT_*` variable for the default proxy. |
| Port `3001` is already in use | Stop the other process or set another `CX_EDC_BFF_PORT`. |

The following warnings allow startup but may affect transfers or write access.

| Warning | Solution |
| --- | --- |
| `EDC proxy "<id>" has no data plane allowlist, …` | Set `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` or `allowedDataPlaneAddresses` of the proxy. Without it, every DTR, Submodel and data transfer request of the proxy fails with `502 DATA_PLANE_ADDRESS_NOT_ALLOWED`. |
| `EDC proxy "<id>" sets allowManagementWrites with CX_EDC_BFF_AUTH_MODE=none, …` (or `allowDataPush`) | Every client that reaches the BFF may write through the proxy. Use `CX_EDC_BFF_AUTH_MODE=jwt` with roles, see [Writes](#writes), or set the flag to `false`. Expected in local development. |

### Requests Fail

| Problem | Solution |
| --- | --- |
| `404` from `/api/catena-x/edc/...` for every request | In `none` mode, check `catenaX.edc.proxyId` against the configured proxies. In `jwt` mode an unknown proxy ID returns `403 EDC_PROXY_READ_ROLE_MISSING`. If nginx itself answers, check `CX_EDC_BFF_ENABLED` or `CX_EDC_BFF_UPSTREAM_URL`. |
| `401` from `/api/catena-x/edc/...` | In `jwt` mode, check that the selected infrastructure sends a valid bearer JWT with `exp` and that its claims match `CX_EDC_BFF_AUTH_*`. For `JWT_ISSUER_MISMATCH` or `JWT_AUDIENCE_MISMATCH`, compare the values in the BFF log. |
| `403 JWT_ROLE_MISSING` | Compare `CX_EDC_BFF_REQUIRED_ROLES` with the [roles in the token](#authentication). |
| `403 EDC_PROXY_READ_ROLE_MISSING` | Check `catenaX.edc.proxyId` first. An unknown ID gives the same error. Then compare the proxy's `readRoles` with the token. |
| `403 EDC_MANAGEMENT_WRITE_ROLE_MISSING` or `403 EDC_DATA_PUSH_ROLE_MISSING` | Check the proxy's `managementWriteRoles` or `dataPushRoles` respectively. The message identifies the setting without listing its roles. |
| `502 EDC_MANAGEMENT_API_UNAUTHORIZED` | Check the proxy’s API key and header (`CX_EDC_DEFAULT_API_KEY`, `CX_EDC_DEFAULT_API_KEY_HEADER`). |
| `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | Add the prefix of the partner's DSP address to `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES`. |
| `502 DATA_PLANE_ADDRESS_NOT_ALLOWED` | Add the origin named in the error to `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`. |
| `502 CATALOG_REQUEST_FAILED` or `502 CONTRACT_NEGOTIATION_FAILED` | Check the upstream status and `details`. For 401 or 403, check the EDC API key and header. For 400, check the partner address, DSP version and policy requirements. |
| EDR polling timeout | Check the EDC logs and confirm that your EDC meets the partner’s policy requirements. If negotiations take longer than expected, increase `CX_EDC_EDR_POLLING_ATTEMPTS`. |
| A data transfer fails with `504` from the reverse proxy | Raise the read timeout of the proxy above the longest transfer, see [Data transfers](#data-transfers). |
| Create, edit or delete actions are missing, or **Send Data** is disabled | Hover over the lock or button to see why. Check the proxy flags and the user’s roles under [Writes](#writes). |
