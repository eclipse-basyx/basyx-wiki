# Eclipse Dataspace Connector

Use the **Eclipse Dataspace Connector** module to offer an AAS or its Submodels to business partners and exchange data through their catalogs. The BaSyx AAS Web UI supports [Tractus-X EDC](https://github.com/eclipse-tractusx/tractusx-edc) 0.12.x and 0.13.x.

| Tab | Purpose |
| --- | --- |
| **Assets** | Manage EDC assets or create them from an AAS and its Submodels |
| **Policies** | Define who can see an asset and how they can use it |
| **Contracts** | Link an asset to an access policy and a usage policy |
| **Catalog** | Browse a partner’s offers, fetch data, import Submodels or send an AAS or Submodel |

The module sends requests through the [Catena-X EDC BFF](../catena_x_edc_bff.md). The EDC Management API URL and API key stay on the server.

---

## Requirements

The **Modules** menu shows the connector on desktop when the selected infrastructure uses the `catena-x` template with `catenaX.accessMode: edc`. For an infrastructure with `direct` access, the menu hides the module and its URL opens the AAS Viewer. If you switch to such an infrastructure, or edit the selected one to `direct` access, the open module closes and the AAS Viewer opens. The menu does not check whether the [Catena-X EDC BFF](../catena_x_edc_bff.md) is reachable at `/api/catena-x/edc/` on the Web UI host.

Set `catenaX.edc.proxyId` in the selected infrastructure. Even if you use the default proxy, specify `proxyId: default` to keep your configured partners in **Catalog**. The YAML parser drops the list if you omit this field. See [Infrastructure configuration](../catena_x_edc_bff.md#infrastructure-configuration).

```{important}
The BFF disables both [write permissions](../catena_x_edc_bff.md#writes) by default. Enable them separately for each proxy.

- To create, edit or delete assets, policies and contracts, enable `allowManagementWrites` (`CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES=true` for the `default` proxy). Otherwise, a lock replaces the create menu. Hover over it to see why.
- For [Send Data](#send-data), enable `allowDataPush` (`CX_EDC_DEFAULT_ALLOW_DATA_PUSH=true`). If the button is disabled, hover over it to see why.

With `CX_EDC_BFF_AUTH_MODE=jwt`, you also need a role for the requested write. If the proxy specifies `readRoles`, you need at least one of those roles to use the module.
```

```{note}
When both connectors advertise their Dataspace Protocol (DSP) versions, the BFF prefers `2025-1`, then `0.8`, then `2024/1` among the versions they share. See [Dataspace Protocol versions](../catena_x_edc_bff.md#dataspace-protocol-versions).
```

---

## Accessing the Module

1. Select an infrastructure with the `catena-x` template and `edc` access.
2. Open the **Modules** menu in the navigation bar.
3. Select **Eclipse Dataspace Connector**.

The module opens on **Assets**. Each tab has its own URL (`…/modules/eclipsedataspaceconnector/assets`, `…/policies`, `…/contracts`, `…/catalog`). The URL also records an open create dialog so you can return to it after signing in.

---

## Working with Assets, Policies and Contracts

On the **Assets**, **Policies** and **Contracts** tabs, select a resource on the left to view, search, copy or download its **JSON** on the right.

- Scroll to load more names and IDs. Use the reload button next to the search field to refresh the list.
- Enter part of an ID in **Search for …**. The search ignores case. Use the filter below it to narrow the results by type.
- Open the three-dot menu next to the search field to create a resource. Use the menu on a list item to **Edit** or **Delete** it.

**Edit** opens the resource in a JSON editor. Keep the original `@id`. The BFF rejects updates that change it.

```{note}
Choose an ID without `/`. The EDC cannot address such IDs in a request path for later updates or deletions, so the BFF rejects them on creation.
```

### Assets

![Eclipse Dataspace Connector - Assets](../images/modules/edc/edc_assets.png)

Use **Filter by Asset Type** to narrow the list.

| Filter | Assets shown |
| --- | --- |
| **All** | All assets |
| **Digital Twin Registry** | Assets with the Catena-X type `cx-taxo:DigitalTwinRegistry` |
| **Submodel Service** | Assets with the Catena-X type `cx-taxo:SubmodelBundle` |
| **Push Asset** | Assets whose ID, `displayName` or `description` contains the word `push`, excluding assets typed as `cx-taxo:DigitalTwinRegistry` |
| **Digital Product Passport** | Assets whose ID, `displayName` or `description` contains `DPP` or `Digital Product Passport` |
| **Asset Administration Shell** | ID, `displayName` or `description` contains `AAS` or `Asset Administration Shell`. The filter excludes matches classified as Submodels or services. |
| **Submodel** | Assets typed as `cx-taxo:Submodel` or matching `Submodel` or the whole word `SM` in the same fields. The filter excludes services. |

The ID is `@id`, or `id` if a compacted catalog omits `@id`. The EDC evaluates the Digital Twin Registry and Submodel Service filters. The browser applies the remaining filters page by page. Text matches ignore case. An AAS asset labelled only `Motor` with no `AAS` or `Asset Administration Shell` in its ID, display name or description will not match the AAS filter.

For browser filters, the module requests up to 10 pages of 500 entries at a time. After three consecutive batches without a match (up to 15,000 entries), it pauses and offers **Load more**. This limits how much of a partner’s catalog is queried automatically.

![Eclipse Dataspace Connector - Create Menu](../images/modules/edc/edc_assets_create_menu.png)

Open the create menu and choose how to define the asset.

- Select **Create Asset** to start with the default template. Enter at least the **Asset ID** and **Asset Endpoint** (the `baseUrl` of the data address).
- Select **Create Asset from Template** to choose **Default Asset**, **Digital Twin Registry**, **Submodel Service** or **Push Asset**. The registry and service templates set the corresponding Catena-X asset type. To take their **Endpoint** from an infrastructure, use the button next to the field. The dialog lists the Catena-X infrastructures with `direct` access and fills in their Digital Twin Registry or Submodel Service URL. It removes a trailing `/shell-descriptors` or `/submodels`, because consumers of the asset append that path themselves. Infrastructures without that URL are listed but disabled. Enter OAuth2 settings separately, see below.
- Select **Create Asset from AAS Infrastructure** to register an AAS and its Submodels in one step.

Use **Push Asset** to receive data from partners through [Send Data](#send-data). The endpoint receives a `POST` with the partner’s request body (`method` is `POST` and `proxyBody` is `true`). The template sets `proxyMethod`, `proxyPath` and `proxyQueryParams` to `false` so partners cannot override the method, path or query parameters.

Check the asset preview. If the source requires OAuth2, open the settings next to **Asset ID**. Enter the **client ID**, **name of the client secret in the EDC vault**, **token endpoint** and **scope**. The asset stores the secret’s name. The secret stays in the vault.

#### Create Asset from AAS Infrastructure

![Eclipse Dataspace Connector - Create Asset from AAS Infrastructure](../images/modules/edc/edc_create_asset_from_aas_infrastructure.png)

The **Create Asset from AAS Infrastructure** and **Send Data** dialogs list infrastructures with the following endpoints.

| Template | Required endpoints |
| --- | --- |
| `full` | AAS Repository and Submodel Repository, even when creating only the AAS asset |
| `identifiable` | AAS Repository |
| `mono-repo`, `mono-all` | AAS Environment |

The `catena-x` infrastructure selects the EDC. Choose a separate source infrastructure for the AAS.

1. Select an **infrastructure**. For an infrastructure secured with OAuth2 you can sign in from the dialog.
2. Select an **AAS**. Initially no Submodels are selected. Choose the ones to offer or use **Select all submodels** to select all listed Submodels.
3. Check the preview. The upper pane shows the selected AAS or Submodel and the lower pane shows its EDC asset.
4. Select **Create AAS and Submodel Assets** to register both. To register only the AAS or only the selected Submodels, use **Create AAS Asset** or **Create Submodel Assets** (**Create Submodel Asset** for one selection).

The combined action creates one asset for the AAS and one for each selected Submodel. With no Submodels selected it creates only the AAS asset.

- The **asset ID** is the base64-encoded ID of the AAS or Submodel. A Submodel used by several AAS therefore gets a single asset.
- The `baseUrl` points to the AAS or Submodel. Consumers can read that endpoint and paths below it. The module sets `proxyPath` to `true` and `proxyBody`, `proxyMethod` and `proxyQueryParams` to `false`.
- The asset carries the `id`, `idShort`, `displayName`, `description`, `semanticId` and `supplementalSemanticId` of the AAS or Submodel as properties. Submodel assets are typed as `cx-taxo:Submodel` and carry the AAS specification version of their endpoint, as required by Catena-X (CX-0002).

By default, `baseUrl` uses the repository address your browser sees. Your EDC data plane may need a different address, such as a service name inside a cluster.

Open **Asset Settings** with the gear icon next to the preview tabs. Set **Repository URL in baseUrl** separately for the AAS and the Submodels. You can also configure OAuth2 for each here.

If the module cannot load the Submodels, you can still create the AAS asset.

#### Deleting an Asset

The delete dialog lists contracts whose `assetsSelector` explicitly names the asset ID with `=` or `in`. An empty selector covers all assets, including future ones. The module leaves that contract unchanged even when you delete the last asset.

The module deletes the **asset first**. If the EDC refuses deletion, for example because a partner has negotiated a contract agreement for the asset, the module leaves all contracts unchanged. After a successful deletion, it reloads the contracts and checks their current selectors.

- The module deletes the contract if it matches the asset by equality (`id = A`) or if no other ID is common to all the `in` criteria naming the asset.
- Otherwise it removes the deleted ID from the `in` criteria and keeps the contract. For example, deleting `A` changes `id in [A, B]` to `id in [B]`.

If the module cannot reload the contracts after deleting the asset, it warns you and skips contract changes. It also warns you if a contract update or deletion fails. Check the **Contracts** tab for references to the deleted asset.

#### Secrets in Assets

The BFF replaces values such as `authCode`, `oauth2:clientSecret`, `header:*` values and private properties named `apiKey`, `password` or `token` with `<redacted>`. Vault references such as `oauth2:clientSecretKey` and URLs stay visible.

To keep a stored secret, leave `<redacted>` in place and preserve the asset’s `@context` and data address. If you change the `baseUrl` or any other data address property, enter the secret again. See [Secrets in assets](../catena_x_edc_bff.md#secrets-in-assets).

### Policies

![Eclipse Dataspace Connector - Policies](../images/modules/edc/edc_policies.png)

The module classifies policies by the actions in their permissions. Use **Filter by Policy Type** to show only **Access** or **Usage** policies.

- An **access policy** determines who sees the asset in the catalog.
- A **usage policy** sets the conditions for negotiating a contract for the asset.

Select **Create Policy** and fill in the fields for **Access Policy** or **Usage Policy**. To start from a template, select **Create Policy from Template**.

| Template | Purpose |
| --- | --- |
| Access Policy | Basic policy allowing usage with unrestricted access |
| Usage Policy | Policy with permissions, prohibitions and obligations |
| Usage Policy for PCF Use Case (Catena-X) | Usage policy for the Catena-X PCF use case |
| Usage Policy for DPP/DBP Use Case (Catena-X) | Usage policy for the Catena-X DPP/DBP use case |
| Usage Policy for Digital Twin Registry (Catena-X) | Usage policy for a Digital Twin Registry asset |
| Usage Policy for Submodel Service (Catena-X) | Usage policy for a Submodel Service asset |
| Access BPN Policy | Access policy restricted to one Business Partner Number (BPN) |

![Eclipse Dataspace Connector - Create Policy from Template](../images/modules/edc/edc_create_policy_from_template.png)

Check the policy preview before saving. The Catena-X templates use policy context 2025/9 and include required constraints such as `UsagePurpose` and `FrameworkAgreement`.

### Contracts

![Eclipse Dataspace Connector - Contracts](../images/modules/edc/edc_contracts_filter.png)

A contract definition links an asset to its access and usage policies.

Use **Filter by Asset or Policy Type** to find contracts by asset type, access policy or usage policy. The asset types match the filters on the **Assets** tab.

![Eclipse Dataspace Connector - Create Contract](../images/modules/edc/edc_create_contract.png)

Select **Create Contract**, then choose the **Asset**, **Access Policy** and **Usage Policy** from your EDC. Check the contract preview and edit the **Contract ID** if needed. The default is `contract-<asset ID>-<access policy ID>-<usage policy ID>`.

---

## Catalog

Open **Catalog** to browse a business partner’s offers.

1. Choose a partner under **Select Business Partner**. The module preselects the infrastructure’s default partner and requests the catalog through your EDC.
2. Use **Filter by Asset Type** to narrow the list. The filters match those on the **Assets** tab.
3. Select a **Catalog Dataset** to view its JSON and the offered policy. The available actions appear below the dataset.

Both **Catalog** and **Assets** show the display name when available. Otherwise, the module tries the name, then the description and finally the ID.

### Fetch Data

![Eclipse Dataspace Connector - Fetch Data](../images/modules/edc/edc_catalog_fetch_data.png)

Select **Fetch Data** to retrieve data from the partner’s data plane. The result appears below the dataset. For an AAS or Submodel, the title identifies which one you received.

The BFF tries to reuse an Endpoint Data Reference (EDR) for that asset and partner. If the lookup fails or returns no usable EDR, the BFF negotiates a contract and waits for a new EDR. Each negotiation adds a contract agreement on both connectors.

To save a fetched Submodel, select **Import Submodel**. Choose an infrastructure with a Submodel Repository (`full`) or AAS Environment (`mono-repo` or `mono-all`). The dialog only lists infrastructures with the required endpoint. If the import fails, for example because the Submodel already exists, the dialog explains why.

Digital Twin Registries and Submodel Services have their own APIs, so **Fetch Data** is unavailable for these assets. For a dataset of type `cx-taxo:DigitalTwinRegistry`, select **Open in CatenaXplorer** to browse that registry of the partner in [CatenaXplorer](catenaxplorer.md#opening-a-partner-from-a-link). The button appears only if CatenaXplorer is installed and available for the selected infrastructure.

### Send Data

![Eclipse Dataspace Connector - Send Data](../images/modules/edc/edc_catalog_send_data.png)

**Send Data** appears for a push asset when its ID (`@id`, or `id` in a compacted catalog), `displayName` or `description` contains the word `push`. A match in `name` alone does not count. An asset of the Catena-X type `cx-taxo:DigitalTwinRegistry` is no push asset, even if its text mentions push. It shows **Open in CatenaXplorer** instead, see [Fetch Data](#fetch-data). The button opens a dialog for sending an AAS or Submodel to the partner. If you lack data push permission, the button is disabled and the tooltip explains why.

1. Select a [source infrastructure](#create-asset-from-aas-infrastructure) and an **AAS**. The dialog preselects all loaded Submodels. Keep at least one selected for **Send AAS**, or exactly one for **Send Submodel**.
2. Review the **AAS Environment** preview. If you select one Submodel, you can also preview it separately. A warning lists the first metamodel violations, such as an invalid `idShort`. You can still send the data, but the partner may reject it.
3. Select **Send AAS** to send the AAS Environment with the selected Submodels, or **Send Submodel** to send the single selected Submodel.

Before sending, the module removes runtime fields such as endpoints and empty lists that the AAS metamodel disallows (for example, `submodelElements: []`). The size limit is **16 MB**.

The module posts the data to the partner’s data plane. It reuses an existing EDR for the push asset or negotiates a new contract.

If the dialog reports a timeout, **check with the partner before sending again**. They may already have received the data.

---

## Error Messages

The module shows the error from the BFF or the EDC, including any validation messages. For a missing role, the administrator must look up the accepted roles in the BFF configuration.

| Error | Cause | Solution |
| --- | --- | --- |
| `403 EDC_MANAGEMENT_WRITES_DISABLED`, `403 EDC_DATA_PUSH_DISABLED` | Management writes or data push are not allowed for the EDC proxy | Allow them in the BFF, see [Writes](../catena_x_edc_bff.md#writes) |
| `403 EDC_PROXY_READ_ROLE_MISSING` | Unknown proxy ID or missing read role | Ask your administrator to verify `catenaX.edc.proxyId` and compare `readRoles` with the [roles in your token](../catena_x_edc_bff.md#authentication) |
| `403 EDC_MANAGEMENT_WRITE_ROLE_MISSING`, `403 EDC_DATA_PUSH_ROLE_MISSING` | Missing write or push role | Ask your administrator to compare the proxy’s `managementWriteRoles` or `dataPushRoles` with your token |
| `400 EDC_ID_NOT_ADDRESSABLE` | The ID contains a `/` | Use an ID without `/` |
| `400 EDC_REDACTED_SECRET` | `<redacted>` was left in a new asset or in a changed data address | Enter the secret again |
| `400 EDC_COUNTER_PARTY_ADDRESS_NOT_ALLOWED` | The DSP address of the partner is not in the allowlist of the BFF | Add its prefix to `CX_EDC_ALLOWED_COUNTER_PARTY_ADDRESSES` |
| `502 DATA_PLANE_ADDRESS_NOT_ALLOWED` | The data plane of the partner is not in the allowlist of the BFF | Add the origin named in the error to `CX_EDC_ALLOWED_DATA_PLANE_ADDRESSES` |
| `502 EDC_MANAGEMENT_API_UNAUTHORIZED` | The EDC rejected the BFF credentials | Check the EDC proxy’s API key and header in the BFF |
| `502 DATA_PLANE_REDIRECT_REFUSED` | The data plane of the partner answered with a redirect | Ask the partner for the final data plane address |

See [BFF error codes](../catena_x_edc_bff.md#error-codes) for transfer errors and other failures.
