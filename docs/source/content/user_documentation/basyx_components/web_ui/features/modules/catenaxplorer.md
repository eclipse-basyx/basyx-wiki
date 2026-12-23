# CatenaXplorer

Use CatenaXplorer to find a digital twin by asset ID, inspect its Asset Administration Shell (AAS) descriptor and open its Submodels. You can browse your own Digital Twin Registry (DTR) or a business partner’s registry.

The selected infrastructure determines how CatenaXplorer connects to the registry.

| Access mode | Source of the descriptors | What you can do |
| --- | --- | --- |
| **direct** | The DTR configured in `digitalTwinRegistry`, typically your own | Browse, search, create, edit, duplicate and delete descriptors. Add, edit and delete the DSP endpoints of Submodel descriptors. Open Submodels in the viewer or editor. |
| **edc** | A partner’s DTR via your Eclipse Dataspace Connector (EDC) and the [Catena-X EDC BFF](../catena_x_edc_bff.md) | Browse and search descriptors and load Submodels. Access is **read-only**. |

---

## Requirements

Select an infrastructure that uses the `catena-x` template.

For **direct** access, configure the **Digital Twin Registry** endpoint. The browser must be able to reach each Submodel endpoint you want to open. Its origin must match an infrastructure endpoint or an entry in `trustedOrigins`. On desktop, enable the standalone Submodel viewer and editor (`SM_VIEWER_EDITOR`).

For **edc** access, set `catenaX.accessMode: edc` and start the [Catena-X EDC BFF](../catena_x_edc_bff.md).

- Add partner DSP endpoints to `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` and data plane addresses to `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES`.
- Set `dspEndpoint` of the proxy, so the BFF picks a [DSP version](../catena_x_edc_bff.md#dataspace-protocol-versions) that your EDC and the partner both support.
- If you use `CX_EDC_BFF_AUTH_MODE=jwt` and the proxy specifies `readRoles`, you need at least one of those roles.

On a phone, switch between the **Browse** and **Details** tabs to see the list and the selected descriptor.

```{note}
CatenaXplorer only reads from the BFF. You can leave management writes disabled unless you use the [Eclipse Dataspace Connector](eclipse_dataspace_connector.md) module to manage EDC resources.
```

---

## Accessing the CatenaXplorer

1. Select an infrastructure with the `catena-x` template.
2. Open the **Modules** menu in the navigation bar.
3. Select **CatenaXplorer**.

To open CatenaXplorer when the Web UI starts, set `START_PAGE_ROUTE_NAME=CatenaXplorer`. See the [CatenaXplorer EDC Standalone example](https://github.com/eclipse-basyx/basyx-aas-web-ui/tree/main/examples/CatenaXplorerEdcStandalone).

---

## Choosing a Business Partner (edc)

Open **Business partner** in the sidebar. When the page opens or the infrastructure changes, CatenaXplorer loads the descriptors of the default or [linked](#opening-a-partner-from-a-link) partner at once. Changing partners clears the previous results. CatenaXplorer then waits until you select **Load all descriptors** before it sends a request. After a login, select **Load all descriptors** again.

- **Configured partners** lists the entries in `catenaX.edc.partners`. The partner specified by `defaultPartnerId` is selected by default, otherwise the first configured partner, or the most recently used one if none is configured.
- **Recently used** lists up to eight partners per EDC proxy that you entered manually and loaded successfully in this browser.
- Select **Use another partner…** to enter a **Counterparty ID** (the partner’s BPN) and **Counterparty DSP Address** (for example, `https://partner.example/api/v1/dsp`).

When you select **Load all descriptors**, the BFF requests the partner’s catalog, negotiates access to the Digital Twin Registry asset (`cx-taxo:DigitalTwinRegistry`) and queries the registry through the partner’s data plane. If the partner offers several registries, the BFF uses the first one in the catalog, unless you [opened the partner from a link](#opening-a-partner-from-a-link).

The status changes from **Not loaded** to **Loading** and then **Ready**. If loading fails, check the [troubleshooting table](#troubleshooting). Use **Reload all descriptors** to refresh the list.

CatenaXplorer reuses the DTR transfer for further pages and searches. The first request for a different Submodel asset needs a separate negotiation. Later requests can reuse its transfer for the same proxy, partner, DSP endpoint and asset ID.

### Opening a Partner from a Link

In the [Eclipse Dataspace Connector catalog](eclipse_dataspace_connector.md#fetch-data), select **Open in CatenaXplorer** on a Digital Twin Registry dataset. CatenaXplorer opens with that partner and loads the descriptors of that registry.

The link passes the partner in the query parameters `counterPartyId`, `counterPartyAddress` and `dtrAssetId`. CatenaXplorer removes them from the URL after reading them. The BFF only uses a `dtrAssetId` whose dataset has the type `cx-taxo:DigitalTwinRegistry`. If you select another partner or infrastructure, CatenaXplorer forgets the registry.

### Saving a Partner

Once you’ve loaded a partner you entered manually, select **Save partner**. You can also make it the default. This requires `ENDPOINT_CONFIG_AVAILABLE=true` and saves the partner in this browser only. To make a partner available to everyone, add it to `basyx-infra.yml`.

To add, edit or remove partners or change the default, open **Settings → Manage Infrastructures** and edit the Catena-X infrastructure.

```{important}
The BFF checks the partner’s DSP address against the proxy’s [allowlist](../catena_x_edc_bff.md#allowlists). Adding a partner in the browser does not change this allowlist.
```

---

## Browsing and Searching Descriptors

The list shows each descriptor’s name, ID and last modification time, if available. Scroll down or select **Load more** for the next page.

In **edc** mode, load the partner’s descriptors before searching.

1. Choose an **asset ID key**. The default is `manufacturerPartId`. Other options include `manufacturerId`, `customerPartId`, `digitalTwinType`, `partInstanceId`, `intrinsicId`, `batchId` and `van`. CatenaXplorer also suggests keys from the loaded descriptors.
2. Enter the value in **Search asset ID** and start the search.
3. Clear the search to list all descriptors again.

The search uses the registry’s `assetIds` filter (`GET /shell-descriptors?assetIds=…`).

Select **Request as cURL** to copy the search request as a `curl` command.

- In **direct** mode, the command calls the DTR and replaces credentials with a placeholder such as `Bearer <ACCESS_TOKEN>`.
- In **edc** mode, the command calls the BFF, which adds the EDC credentials on the server.

The `descriptor` query parameter identifies the selected descriptor. Open the link with the same infrastructure selected. In `edc` mode the link omits the partner, so CatenaXplorer starts with the default partner. If the descriptor belongs to another partner, select that partner, load its descriptors and select the descriptor again.

---

## Descriptor Details

Select a descriptor to inspect it in **Details** or view the raw **JSON**.

In **Details**, you can check the **Global Asset ID**, **Asset Kind**, **Asset Type**, **Description** and **specific asset IDs**.

Under **Submodel Descriptors**, check the **Semantic ID**, **Supplemental Semantic IDs** and **Endpoints** for each Submodel. Markers next to each Submodel name show the supplemental semantic IDs.

The endpoint table marks DSP endpoints with a **DSP** chip and lists their **EDC Asset** and **DSP** endpoint below the `href`. The last column holds the actions of each endpoint.

### Loading Submodels

In **direct** mode, select **Open Submodel** in the row of an endpoint. The button appears for `SUBMODEL-3.x` and `SUBMODEL-REPOSITORY-3.x` endpoints, not for DSP endpoints. The `href` of the row must return the Submodel identified by the descriptor. CatenaXplorer checks that the Submodel ID matches the descriptor, then opens the editor if `ALLOW_EDITING` is enabled or the viewer otherwise. On a phone, it opens the visualization.

In **edc** mode, select **Load Submodel** in the row of a DSP endpoint. Below the descriptor, you can view the SubmodelElements as a **Table** or inspect the **JSON**. The title names the endpoint the Submodel came from. To refresh the data, select **Load Submodel** again in the same row. These Submodels are read-only. While one endpoint loads, the others wait.

A DSP endpoint has `subprotocol: DSP` in its `protocolInformation` object. CatenaXplorer hides the row if `href` is missing or empty. If `subprotocolBody` lacks the asset ID or provider DSP endpoint, the row appears with **Load Submodel** disabled. Check both fields in `protocolInformation`.

- `href` with the Submodel URL
- `subprotocolBody` with the asset ID and provider DSP endpoint, for example `id=<asset ID>;dspEndpoint=https://provider.example/api/v1/dsp`

The BFF uses the asset ID to negotiate access and fetches the Submodel through the provider's data plane.

```{tip}
Use the [Eclipse Dataspace Connector catalog](eclipse_dataspace_connector.md#catalog) to fetch other assets or send an AAS or Submodel to a partner.
```

---

## Managing Descriptors (direct)

In **direct** mode, changes apply to the configured DTR.

- **Create descriptor** opens a form for a new AAS descriptor.
- Open a descriptor’s menu to **Edit**, **Delete**, **Duplicate** or **Copy as JSON**.

The form groups the fields by section.

| Section | Fields |
| --- | --- |
| **Details** | ID, IdShort, Description |
| **Asset** | Asset Kind, Asset Type, Global Asset ID (can be generated) |
| **Specific Asset IDs** | Name, Value and External Subject Markers for each specific asset ID. You can generate the values. |
| **Submodel Descriptors** | ID, IdShort, Semantic ID, Supplemental Semantic IDs and **Endpoints** (Interface, Href, Protocol) of each Submodel descriptor |

**Duplicate** immediately creates a copy. CatenaXplorer assigns new IDs to the AAS descriptor and its Submodel descriptors and appends `_copy` to each `idShort`.

After you confirm, **Delete** removes the AAS descriptor from the registry. It leaves the Submodels intact.

### DSP Endpoints

A DSP endpoint lets partners fetch a Submodel of your registry through your EDC. With `ALLOW_EDITING` enabled, you can add, edit and delete the DSP endpoints of each Submodel descriptor. Without it, the endpoint table only shows them.

To fill in the values, CatenaXplorer uses a second Catena-X infrastructure with `edc` access whose `catenaX.edc.proxyId` points to your own EDC. Optionally set its `catenaX.edc.dspEndpoint` and `catenaX.edc.dataplaneUrl`, see [Infrastructure Configuration](../catena_x_edc_bff.md#infrastructure-configuration).

1. Open a Submodel descriptor and select **Add DSP Endpoint** below its endpoints.
2. Select the **EDC Infrastructure**. The dialog fills in **DSP Endpoint** and **Data Plane URL** from its configuration. You can change both.
3. Check the **Asset ID**. The dialog lists the Submodel Service assets (`cx-taxo:SubmodelBundle`) of that EDC and preselects the one whose `baseUrl` is the root of your Submodel Service, otherwise the first one. You can also type an asset ID.
4. Check the **Submodel Descriptor** preview and select **Add**.

The new endpoint looks like this:

```json
{
  "interface": "SUBMODEL-3.0",
  "protocolInformation": {
    "href": "<Data Plane URL>/submodels/<base64url-encoded Submodel ID>",
    "endpointProtocol": "https",
    "subprotocol": "DSP",
    "subprotocolBody": "id=<Asset ID>;dspEndpoint=<DSP Endpoint>"
  }
}
```

The new DSP endpoint copies the `interface` of the descriptor’s first non-DSP `SUBMODEL-3.x` endpoint, for example `SUBMODEL-3.2`. If none exists, it uses `SUBMODEL-3.0`. `endpointProtocol` is the scheme of the data plane URL.

The data plane forwards the path `/submodels/<ID>` to the `baseUrl` of the asset. Point the asset at the root of your Submodel repository, not at its `/submodels` path, so the path is not doubled.

Select **Edit DSP Endpoint** in the row of a DSP endpoint when your data plane or EDC asset has changed. The dialog opens with the current values. Selecting an EDC infrastructure is optional here: it refills the DSP endpoint and data plane URL and keeps the asset ID. Saving changes only `href`, `endpointProtocol` and the `id` and `dspEndpoint` values in `subprotocolBody`. Other fields and body values stay.

Select **Delete DSP Endpoint** to remove a DSP endpoint after confirming. The last endpoint of a Submodel descriptor can't be deleted.

CatenaXplorer saves only the changed Submodel descriptor and then reloads its AAS descriptor. Changes that others have made to the AAS descriptor in the meantime are kept.

### Registry API Calls

CatenaXplorer uses the infrastructure’s authentication settings to call the DTR’s AAS Registry API: `POST`, `PUT` and `DELETE` on `/shell-descriptors` for AAS descriptors, `PUT` on `/shell-descriptors/{aasId}/submodel-descriptors/{submodelId}` for DSP endpoints.

---

## Troubleshooting

| Message or problem | Solution |
| --- | --- |
| *The selected infrastructure has no Digital Twin Registry URL.* | Add the Digital Twin Registry endpoint to the infrastructure, or use the `edc` access mode. Until then, **Create descriptor** and **Request as cURL** are hidden. If you switched to an infrastructure with another template, select a `catena-x` infrastructure. |
| *Enter an EDC counterparty ID and DSP address.* | Select a partner or enter both values under **Use another partner…**. |
| *Load descriptors for the selected business partner before searching.* | Select **Load all descriptors** first. |
| `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | Add the prefix of the partner's DSP address to `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` of the BFF. |
| `502 DATA_PLANE_ADDRESS_NOT_ALLOWED` | Add the data plane origin named in the error to `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` of the BFF. |
| `403 EDC_PROXY_READ_ROLE_MISSING` | Ask your administrator to check `catenaX.edc.proxyId` first. An unknown ID gives the same error. For a known proxy, compare its `readRoles` with the [roles in your token](../catena_x_edc_bff.md#authentication). |
| `502 CATALOG_REQUEST_FAILED` or `502 CONTRACT_NEGOTIATION_FAILED` | Check the upstream status in the message. For example, `Catalog request failed (401)` means the administrator should check the EDC API key and header. |
| The upstream status is 400 during a transfer | Check the error details, the partner’s DSP endpoint, DSP version and policy requirements. |
| EDR polling timeout | Check whether your EDC meets the policy requirements for the partner’s DTR asset. If negotiations take longer than expected, increase `CX_EDC_EDR_POLLING_ATTEMPTS`. |
| *This submodel descriptor has no complete DSP endpoint information.* | No endpoint of the Submodel descriptor has `subprotocol: DSP`. Ask the partner to add a [DSP endpoint](#loading-submodels). |
| **Load Submodel** is disabled: *This DSP endpoint has no asset ID or DSP endpoint.* | Ask the partner to check the endpoint. Its `protocolInformation` needs a nonempty `href` and a `subprotocolBody` containing both `id` and `dspEndpoint`. |
| *Could not load the submodel service assets of EDC proxy "…"* | Check `catenaX.edc.proxyId` of the selected EDC infrastructure. With HTTP 404, the BFF knows no proxy with this ID, or the EDC behind it has no Management API at the configured URL. You can still type the asset ID. |
| *No submodel service asset found in this EDC.* | Create a Submodel Service asset in the [Eclipse Dataspace Connector](eclipse_dataspace_connector.md#assets) module, or type the asset ID. |
| *Could not derive the data plane URL from the current href: …* | The `href` of the DSP endpoint doesn't end in `/submodels/<base64url-encoded Submodel ID>`. Enter the data plane URL. |
| *This DSP endpoint already exists.* | Another DSP endpoint of the Submodel descriptor has the same `href`, asset ID and DSP endpoint. |
| *The endpoint resolved to Submodel "…", but the descriptor identifies "…".* | Correct the `href` in the Submodel descriptor. It points to a different Submodel. |
| *The standalone Submodel viewer/editor is disabled in this deployment.* | Enable `SM_VIEWER_EDITOR` to open Submodels from the CatenaXplorer. |
| *Untrusted endpoint blocked.* | Check the origin of the Submodel endpoint. If you trust it, add it to the infrastructure’s `trustedOrigins`. |

See [BFF error codes](../catena_x_edc_bff.md#error-codes) for other failures.
