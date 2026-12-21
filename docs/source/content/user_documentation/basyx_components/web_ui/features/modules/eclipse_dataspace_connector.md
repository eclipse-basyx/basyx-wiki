# Eclipse Dataspace Connector

> **As a** data provider or consumer in a Catena-X dataspace  
> **I want to** manage my Eclipse Dataspace Connector (EDC) and browse the catalogs of my business partners in the BaSyx AAS Web UI  
> **so that** I can offer my AAS and Submodels and fetch or send data without using the EDC Management API directly.

The **Eclipse Dataspace Connector** module manages a [Tractus-X EDC](https://github.com/eclipse-tractusx/tractusx-edc) (0.12.x and 0.13.x) from the BaSyx AAS Web UI. It provides four tabs:

| Tab | Purpose |
| --- | --- |
| **Assets** | List, create, edit and delete the assets of your EDC, also directly from an AAS and its Submodels |
| **Policies** | List, create, edit and delete access and usage policies |
| **Contracts** | List, create, edit and delete contract definitions that combine an asset with an access and a usage policy |
| **Catalog** | Browse the catalog of a business partner, fetch data from its assets, send an AAS or Submodel to it and import fetched Submodels |

The module never talks to the EDC directly. All requests go through the [Catena-X EDC BFF](../catena_x_edc_bff.md), which keeps the EDC Management API URL and API key on the server.

---

## Requirements

The **Modules** menu shows the module when both conditions apply.

- The Web UI runs on a **desktop** device. The module is not available on mobile devices.
- The selected infrastructure uses the **`catena-x`** infrastructure template.

To use the module, the [Catena-X EDC BFF](../catena_x_edc_bff.md) must be reachable under `/api/catena-x/edc/` of the Web UI. The menu does not check connectivity. Set `catenaX.edc.proxyId` in the selected infrastructure, including `proxyId: default` when using the default proxy with configured partners. Without this field, the YAML parser drops the **Catalog** partner list. See [Infrastructure configuration](../catena_x_edc_bff.md#infrastructure-configuration).

```{important}
Two kinds of writes are off by default and have to be allowed for the EDC proxy in the BFF, see [Writes](../catena_x_edc_bff.md#writes):

- **Management writes** for creating, editing and deleting assets, policies and contracts (`allowManagementWrites`, or `CX_EDC_DEFAULT_ALLOW_MANAGEMENT_WRITES=true` for the `default` proxy). Without them, the module only lists the resources: a lock icon replaces the create menu, and its tooltip names what the BFF needs.
- **Data push** for [Send Data](#send-data) (`allowDataPush`, or `CX_EDC_DEFAULT_ALLOW_DATA_PUSH=true`). Without it, **Send Data** is disabled, with the reason as tooltip.

With sign-in (`CX_EDC_BFF_AUTH_MODE=jwt`), the user also needs one of the proxy's roles for the write, and, if the proxy sets `readRoles`, one of them to use the module at all.
```

```{note}
Partner connectors need to support the Dataspace Protocol (DSP) `2025-1`, i.e. Tractus-X EDC 0.11 or later. Partners that only support DSP 0.8 can't be reached. See [Supported Tractus-X EDC versions](../catena_x_edc_bff.md#supported-tractus-x-edc-versions).
```

---

## Accessing the Module

1. Select an infrastructure with the `catena-x` template.
2. Open the **Modules** menu in the navigation bar.
3. Select **Eclipse Dataspace Connector**.

The module opens with the **Assets** tab. Each tab has its own URL (`…/modules/eclipsedataspaceconnector/assets`, `…/policies`, `…/contracts`, `…/catalog`), and an open create dialog is kept in the URL as well, so the dialog is shown again after a login, for example.

---

## Working with Assets, Policies and Contracts

The **Assets**, **Policies** and **Contracts** tabs share the same layout:

- The **list** on the left shows the resources of your EDC with their name and ID. It loads further pages while scrolling.
- **Search for …** filters the list by a part of the ID, ignoring case; a **filter** below narrows it down by type.
- The reload button next to the search field loads the list again.
- Selecting a resource shows its **JSON** on the right, where it can be searched, copied and downloaded.
- The three-dot menu next to the search field opens the **create** dialogs.
- The three-dot menu of a list item offers **Edit** and **Delete**.

**Edit** opens the JSON of the resource in an editor. The ID of a resource can't be changed: an update whose `@id` differs from the ID of the resource is refused.

```{note}
IDs that contain a `/` are refused when a resource is created. The EDC can't address such a resource in a request path, so it could not be updated or deleted later.
```

### Assets

![Eclipse Dataspace Connector - Assets](../images/modules/edc/edc_assets.png)

**Filter by Asset Type** narrows the list down to:

| Filter | Assets shown |
| --- | --- |
| **All** | All assets |
| **Digital Twin Registry** | Assets with the Catena-X type `cx-taxo:DigitalTwinRegistry` |
| **Submodel Service** | Assets with the Catena-X type `cx-taxo:SubmodelBundle` |
| **Push Asset** | Assets whose `@id`, `displayName` or `description` contains the word `push` |
| **Digital Product Passport** | Assets whose `@id`, `displayName` or `description` contains `DPP` or `Digital Product Passport` |
| **Asset Administration Shell** | `@id`, `displayName` or `description` contains `AAS` or `Asset Administration Shell`. The filter excludes matches classified as Submodels or services. |
| **Submodel** | Assets typed as `cx-taxo:Submodel` or matching `Submodel` or the whole word `SM` in the same fields. The filter excludes services. |

The EDC evaluates the Digital Twin Registry and Submodel Service filters. The browser applies the remaining filters page by page. Text matches ignore case. An AAS asset labelled only `Motor` with no `AAS` or `Asset Administration Shell` in its ID, display name or description will not match the AAS filter.

For browser filters, the module requests up to 10 pages of 500 entries at a time. After three consecutive batches without a match (up to 15,000 entries), it pauses and offers **Load more**. This limits how much of a partner’s catalog is queried automatically.

![Eclipse Dataspace Connector - Create Menu](../images/modules/edc/edc_assets_create_menu.png)

The create menu offers three ways to create an asset:

- **Create Asset**: fills in the default asset template. Enter at least the **Asset ID** and the **Asset Endpoint** (the `baseUrl` of the data address).
- **Create Asset from Template**: choose a template first: **Default Asset**, **Digital Twin Registry**, **Submodel Service** or **Push Asset**. The Digital Twin Registry and Submodel Service templates set the matching Catena-X asset type. The **Push Asset** template creates an asset that receives the data partners send with [Send Data](#send-data): its endpoint gets a `POST` with the body of the partner's request, but neither its method, path nor query parameters (`method` is `POST`; `proxyBody` is `true`; `proxyMethod`, `proxyPath` and `proxyQueryParams` are `false`), so a partner can't read or delete anything else on the endpoint's server.
- **Create Asset from AAS Infrastructure**: creates the assets of an AAS and its Submodels in one step, see below.

The form shows a preview of the resulting asset. If the data source requires OAuth2, open the settings next to the **Asset ID** field and enter the **client ID**, the **name of the client secret in the EDC vault**, the **token endpoint** and the **scope**. The asset then refers to the secret by its name; the secret itself stays in the vault of the EDC.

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
- The `baseUrl` is the endpoint of the AAS or Submodel. Consumers can only read it and paths below it (`proxyPath` is `true`; `proxyBody`, `proxyMethod` and `proxyQueryParams` are `false`).
- The asset carries the `id`, `idShort`, `displayName`, `description`, `semanticId` and `supplementalSemanticId` of the AAS or Submodel as properties. Submodel assets are typed as `cx-taxo:Submodel` and carry the AAS specification version of their endpoint, as required by Catena-X (CX-0002).

By default the `baseUrl` starts with the address the browser uses for the repository. If the data plane of your EDC reaches the repository under another address, e.g. a service name inside a cluster, open the **Asset Settings** (gear icon next to the preview tabs) and set the **Repository URL in baseUrl**, separately for the AAS asset and for the Submodel assets. The Asset Settings also take the OAuth2 settings for both.

If the Submodels of the AAS can't be loaded, only the asset of the AAS can be created.

#### Deleting an Asset

The delete dialog lists contracts whose `assetsSelector` explicitly names the asset ID with `=` or `in`. An empty selector covers all assets, including future ones. The module leaves that contract unchanged even when you delete the last asset.

The module deletes the **asset first**. If the EDC refuses deletion, for example because a partner has negotiated a contract agreement for the asset, the module leaves all contracts unchanged. After a successful deletion, it reloads the contracts and checks their current selectors.

- The module deletes the contract if it matches the asset by equality (`id = A`) or if no other ID is common to all the `in` criteria naming the asset.
- Otherwise it removes the deleted ID from the `in` criteria and keeps the contract. For example, deleting `A` changes `id in [A, B]` to `id in [B]`.

If the module cannot reload the contracts after deleting the asset, it warns you and skips contract changes. It also warns you if a contract update or deletion fails. Check the **Contracts** tab for references to the deleted asset.

#### Secrets in Assets

The module never shows the secrets of an asset. The BFF replaces them with `<redacted>`, e.g. `authCode`, `oauth2:clientSecret`, the values of `header:*` properties and secret-like private properties such as `apiKey`, `password` or `token`. Names of vault secrets (e.g. `oauth2:clientSecretKey`) and URLs stay visible.

When you edit an asset and leave `<redacted>` in place, the BFF keeps the stored secret, as long as the rest of the data address and the `@context` of the asset are unchanged. If you change the `baseUrl` or any other property of the data address, enter the secret again. See [Secrets in assets](../catena_x_edc_bff.md#secrets-in-assets).

### Policies

![Eclipse Dataspace Connector - Policies](../images/modules/edc/edc_policies.png)

The list shows whether a policy is an **Access** or a **Usage** policy, derived from the actions of its permissions. **Filter by Policy Type** shows only one of them.

- An **access policy** determines whether a consumer is offered an asset in the catalog at all.
- A **usage policy** determines the conditions under which a consumer can negotiate a contract for an asset.

The create menu offers:

- **Create Policy**: choose **Access Policy** or **Usage Policy** and fill in the fields of the template.
- **Create Policy from Template**: choose one of the following templates.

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

The templates use the Catena-X policy context 2025/9 and contain the constraints Catena-X requires, e.g. `UsagePurpose` and `FrameworkAgreement`. The dialog shows a preview of the resulting policy.

### Contracts

![Eclipse Dataspace Connector - Contracts](../images/modules/edc/edc_contracts_filter.png)

A contract definition offers an asset to the consumers that fulfill its access policy, under the conditions of its usage policy.

**Filter by Asset or Policy Type** shows only the contracts

- whose asset matches one of the asset type filters of the **Assets** tab, or
- that use a particular **access policy** or **usage policy**.

![Eclipse Dataspace Connector - Create Contract](../images/modules/edc/edc_create_contract.png)

**Create Contract** opens a dialog where you select the **Asset**, the **Access Policy** and the **Usage Policy** from the resources of your EDC. The **Contract ID** is generated as `contract-<asset ID>-<access policy ID>-<usage policy ID>` and can be changed. The dialog shows a preview of the resulting contract definition.

---

## Catalog

The **Catalog** tab shows what a business partner offers you.

1. **Select Business Partner**: choose one of the partners configured for the selected infrastructure; the default partner is preselected. The module requests the catalog of the partner through your EDC.
2. Optionally narrow the datasets down with **Filter by Asset Type** (the same filters as in the **Assets** tab).
3. Select a **Catalog Dataset** to see its JSON, including the offered policy. The list names a dataset by its display name, else its name, else its description, as the **Assets** tab does; a dataset without any of them is listed by its ID.

Depending on the kind of dataset, the module offers an action below it.

### Fetch Data

![Eclipse Dataspace Connector - Fetch Data](../images/modules/edc/edc_catalog_fetch_data.png)

For a dataset that provides data, **Fetch Data** gets the data from the partner’s data plane. It reuses an Endpoint Data Reference (EDR) for that asset and partner when possible. If the lookup fails or no usable EDR is available, the BFF negotiates a contract and waits for a new EDR. Each negotiation adds a contract agreement on both connectors. The fetched data appears below the dataset. The title identifies an AAS or Submodel.

For a fetched **Submodel**, **Import Submodel** posts it to a Submodel Repository (`full`) or AAS Environment (`mono-repo` or `mono-all`). The dialog only lists infrastructures with the corresponding endpoint. If the import fails, for example because the Submodel already exists, the dialog explains why.

Digital Twin Registries and Submodel Services give access to many AAS or Submodels and are queried through their own API, so they have no **Fetch Data** action. Use the [CatenaXplorer](catenaxplorer.md) to browse the Digital Twin Registry of a partner.

### Send Data

![Eclipse Dataspace Connector - Send Data](../images/modules/edc/edc_catalog_send_data.png)

**Send Data** appears for a push asset when `@id`, `displayName` or `description` contains the word `push`. A match in `name` alone does not count. The button opens a dialog for sending an AAS or Submodel to the partner. If you lack data push permission, the button is disabled and the tooltip explains why.

1. Select a [source infrastructure](#create-asset-from-aas-infrastructure) and an **AAS**. The dialog preselects all loaded Submodels. Keep at least one selected for **Send AAS**, or exactly one for **Send Submodel**.
2. Check the preview of the **AAS Environment** to send. If a single Submodel is selected, it is shown on its own as well. If the AAS Environment doesn't conform to the AAS metamodel, e.g. because of an invalid `idShort`, a warning below the preview names the first issues. You can still send it, but the partner may refuse it.
3. Select **Send AAS** to send the AAS Environment with the selected Submodels, or **Send Submodel** to send the single selected Submodel.

The module posts the data to the data plane of the partner, reusing an EDR your EDC already holds for the push asset or negotiating a contract for it. Runtime fields of the Web UI, such as endpoints, and empty lists, which the AAS metamodel doesn't allow, e.g. `submodelElements: []`, are removed before sending. The data may be at most **16 MB**.

If sending gets no answer in time, the dialog says so: the data may still have reached the partner, so check with them before sending it again.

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
| `502 EDC_MANAGEMENT_API_UNAUTHORIZED` | Your EDC refuses the BFF, e.g. for a wrong API key | Check the API key of the EDC proxy in the BFF |
| `502 DATA_PLANE_REDIRECT_REFUSED` | The data plane of the partner answered with a redirect | Ask the partner for the final data plane address |

See [BFF error codes](../catena_x_edc_bff.md#error-codes) for transfer errors and other failures.
