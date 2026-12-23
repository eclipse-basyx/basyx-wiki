# Developing Custom Modules

This section explains how to develop custom modules for the **BaSyx AAS Web UI**.

Modules are the right extension mechanism when you want to implement **larger, workflow-oriented features** that go beyond a single Submodel or SubmodelElement visualization. Typical examples include import/export workflows, cross-submodel analytics, dashboards, or domain-specific tools.

## Prerequisites and Related Docs

Before starting, it is strongly recommended to read:

* [Architecture Overview](architecture.md) – how modules fit into the application
* [Configuration & Environment](configuration.md) – feature flags, infrastructure setup
* [Design Guidelines](design_guidelines.md) – UI, code style, and Vue conventions
* [Testing & Quality Assurance](testing.md) – optional testing guidance
* [Creating Submodel Plugins](creating_submodel_plugins.md) – when a plugin might be a better fit

## What Is a Module?

A module is a self-contained application feature that:

* Has its own route under `<web-ui-url>/modules/...`
* Appears as an entry in the Modules tab of the main menu
* Runs inside the standard application shell (app bar, footer)
* Has full control over its internal layout and navigation

Modules are typically used when:

* Multiple submodels or submodel elements are involved
* Business logic spans more than a single visualization panel
* Dedicated workflows, forms, or dashboards are required

## Where Modules Live

All modules are located in:

```
src/pages/modules/
```

### Simple modules

A single Vue file placed directly in this directory automatically becomes a module:

```
src/pages/modules/MyModule.vue
```

This creates:

* Route: `/modules/mymodule`
* Menu entry: MyModule (or a custom title)

### Larger modules

For larger modules, use a dedicated directory with an `index.vue` entry file (recommended):

```
src/pages/modules/PcfProcess/
  ├── index.vue
  ├── routes.ts          ← optional nested route manifest
  ├── components/
  ├── composables/
  ├── stores/
  └── utils/
```

A top-level entry can also have a directory for its components. Place the optional route manifest next to the entry file.

```
src/pages/modules/
  ├── MyModule.vue
  ├── MyModule.routes.ts
  └── MyModule/
      └── components/
```

Use one entry per module. Prefer `MyModule/index.vue` for new modules with multiple files.

## Automatic Route Generation

At build time, Vite finds the entries listed in `src/utils/ModuleFiles.ts` with these patterns.

```ts
const moduleFileRecords = import.meta.glob('@/pages/modules/*.vue');
const moduleFolderIndexFileRecords = import.meta.glob('@/pages/modules/*/index.vue');
```

At startup, the router loads each entry to read its `defineOptions` metadata. It uses the file or directory name as the route name and lowercases it for the URL. If a route manifest exists, the router registers its child routes too.

Example generated route:

```
/modules/pcfprocess
```

```{hint}
No manual router configuration is required — this includes nested routes defined via a route manifest.
```

## Module Options

Modules declare metadata using `defineOptions`:

```ts
defineOptions({
  inheritAttrs: false,
  moduleTitle: 'Title of the Module',
  isDesktopModule: true,
  isMobileModule: true,
  isVisibleModule: true,
  isOnlyVisibleWithSelectedAas: false,
  isOnlyVisibleWithSelectedNode: false,
  visibleOnRoutes: ['AASEditor', 'SMEditor'],
  supportedInfrastructureTemplates: ['full', 'mono-repo'],
  supportedCatenaXAccessModes: [],
  needsInfrastructureEndpoints: ['AASRepo', 'SubmodelRepo'],
  needsEnvVariables: ['SINGLE_AAS_REDIRECT', 'SINGLE_SM_REDIRECT'],
  needsModules: ['CompanyLookup'],
  needsAuthentication: false,
  preserveRouteQuery: false,
});
```

### Option reference

| Option | Description |
| ------ | ----------- |
| `moduleTitle` | Display name in the Modules menu. This option is given as a string (default: file name of the module) |
| `isDesktopModule` | Visible in desktop layout (default: `true`) |
| `isMobileModule` | Visible in mobile layout (default: `false`) |
| `isVisibleModule` | Controls menu visibility (route still accessible; default: `true`) |
| `isOnlyVisibleWithSelectedAas` | Only visible when an AAS is selected (default: `false`) |
| `isOnlyVisibleWithSelectedNode` | Only visible when a Submodel or SME is selected (default: `false`) |
| `visibleOnRoutes` | Only visible when coming from specific  routes. This option is given as a string array and acts as a whitelist. `['AASEditor', 'SMEditor']` means that the module is visible only from the "AAS Editor" or "SM Editor" view. `[]` means that the module is visible from all routes. (default: `[]`) |
| `supportedInfrastructureTemplates` | Only visible for a selected infrastructure whose template is included in this string array. Supported values are `full`, `identifiable`, `mono-repo`, `mono-all`, and `catena-x`. `[]` makes the module visible for all infrastructure templates. (default: `[]`) |
| `supportedCatenaXAccessModes` | For a `catena-x` infrastructure, only visible if its access mode (`catenaX.accessMode`) is included in this string array. Supported values are `direct` and `edc`. It does not affect other infrastructure templates. `[]` makes the module visible for both access modes. (default: `[]`) |
| `needsInfrastructureEndpoints` | Only visible if every specified endpoint is configured and active for the selected infrastructure. Supported values are `AASDiscovery`, `AASRegistry`, `SubmodelRegistry`, `AASRepo`, `SubmodelRepo`, `ConceptDescriptionRepo`, and `CompanyLookup`. `[]` makes the module visible regardless of which endpoints are configured. (default: `[]`) |
| `needsEnvVariables` | Only visible if every specified, supported environment value is considered set. Use names without the `VITE_` prefix. String values must be non-empty and must not contain an unresolved placeholder; boolean flags count as set regardless of whether their value is `true` or `false`. Unknown names make the module invisible. `[]` makes the module visible regardless of environment values. (default: `[]`) |
| `needsModules` | All listed module routes must exist. Use case-sensitive names such as `CompanyLookup`. The current visibility and availability of those routes do not affect this check. Defaults to `[]`. |
| `needsAuthentication` | Only visible and accessible by route when authentication credentials are available for the selected infrastructure (default: `false`) |
| `preserveRouteQuery` | Preserve `aas`/`path` query parameters in the route (default: `false`) |

```{note}
If `isOnlyVisibleWithSelectedAas` or `isOnlyVisibleWithSelectedNode` is set, `preserveRouteQuery` is enabled automatically.

Child routes inherit `supportedCatenaXAccessModes`. The router checks it only on navigation. A module that must close when the user switches to an infrastructure with another access mode watches the selected infrastructure itself, as the Eclipse Dataspace Connector module does.

Child routes inherit `needsModules`. When a required module is missing, the dependent module disappears from the menu. Opening its URL or selecting it as the start page falls back to the AAS Viewer.

`needsAuthentication` checks whether requests can use credentials for the selected infrastructure's active authentication mode. Basic Authentication requires configured credentials, Bearer Token requires a non-empty static token, and OAuth2 requires an access token that has not been invalidated. If credentials are unavailable, direct navigation and a configured start route fall back to the AAS Viewer.

This is a client-side UI guard and does not replace authentication or authorization enforcement by the backend.
```

### Hotkeys

Modules can also define their own hotkeys. Hotkeys are a way to provide keyboard shortcuts for actions within the module.

The shortcut loader looks for a top-level `MyModule.vue` entry. In that file, create a second `<script>` block (without `setup`) in the module's main Vue file. This block should import and use the type `PageShortcutDefinitions` from the `useRouteShortcuts` composable.

The following example showcases how to define a hotkey that clears an asset ID input field when the user presses `Cmd+Shift+Backspace`:

```html
<script lang="ts">
    import type { PageShortcutDefinitions } from '@/composables/Shortcuts/useRouteShortcuts';

    // Module shortcuts definition - available when this module is active
    export const shortcuts: PageShortcutDefinitions = () => [
        {
            id: 'my-module-clear-asset-id',
            title: 'Clear Asset ID',
            description: 'Clear the asset ID input field',
            prependIcon: 'mdi-eraser',
            category: 'My Module Shortcuts',
            keys: 'cmd+shift+backspace',
            handler: (event: KeyboardEvent) => {
                event.preventDefault();
                event.stopPropagation();
                const assetIdInput = document.querySelector('#asset-id-input input') as HTMLInputElement;
                if (assetIdInput) {
                    assetIdInput.value = '';
                    assetIdInput.dispatchEvent(new Event('input', { bubbles: true }));
                }
            },
        },
    ];
</script>
```

```{hint}
For more details on defining hotkeys, refer to the [Defining Hotkeys](hotkeys.md) section.
```

## Modules in the Main Menu

The main menu contains three tabs:

* **AAS** - AAS related pages
* **Submodels** - Submodel and SME related pages
* **Modules** - Custom modules

All registered modules that meet their visibility requirements appear in the Modules tab.

```{figure} ../../user_documentation/basyx_components/web_ui/features/images/modules/module_menu.png
---
name: module_menu
---
Modules tab in the main menu.
```

Modules are sorted alphabetically by name and their visibility depends on:

* mobile/desktop mode (`isDesktopModule`, `isMobileModule`)
* AAS / node selection (`isOnlyVisibleWithSelectedAas`, `isOnlyVisibleWithSelectedNode`)
* active route (`visibleOnRoutes`)
* selected infrastructure template (`supportedInfrastructureTemplates`)
* access mode of a Catena-X infrastructure (`supportedCatenaXAccessModes`)
* configured infrastructure endpoints (`needsInfrastructureEndpoints`)
* configured ENV variables (`needsEnvVariables`)
* existing modules it relies on (`needsModules`)
* available authentication credentials (`needsAuthentication`)

## Mobile vs Desktop Modules

The application distinguishes between mobile and desktop layouts using responsive breakpoints.

Use `isDesktopModule` and `isMobileModule` to control where a module appears.

Typical patterns:

* Complex workflows: desktop-only
* Viewer-style dashboards: desktop + mobile

## Accessing Context and State

### Selected AAS and Node

Modules should access the current selection via the AAS Store:

```ts
import { useAASStore } from '@/store/AASDataStore';

const aasStore = useAASStore();

const selectedAas = aasStore.getSelectedAAS;
const selectedNode = aasStore.getSelectedNode;
```

If `preserveRouteQuery` is enabled, the following are also available via the router:

* `aas` query parameter
* `path` query parameter

This allows reloading the page without losing context.

### Loading and Modifying AAS Data

Modules should reuse the same composables as core pages and plugins:

* `useAASHandling`
* `useSMHandling`
* Client composables for repositories and registries

```{warning}
Direct API calls to AAS backend services are discouraged.
```

## Routing Inside Modules

Each module has a base route:

```
/modules/<module-name>
```

### Nested Routes via Route Manifest

Modules can define **nested child routes** through a dedicated route manifest file. This is the recommended approach for modules that require their own internal navigation (e.g. multi-step workflows, tabbed interfaces, or detail views).

Depending on the module layout, the manifest is placed as follows:

| Module layout | Entry file | Route manifest |
| ------------- | ---------- | -------------- |
| Directory with `index.vue` (recommended) | `src/pages/modules/MyModule/index.vue` | `src/pages/modules/MyModule/routes.ts` |
| Flat file (legacy) | `src/pages/modules/MyModule.vue` | `src/pages/modules/MyModule.routes.ts` |

A route manifest exports a default object with a `children` array:

```ts
// src/pages/modules/MyModule/routes.ts
export default {
    children: [
        {
            path: 'technical-data',
            name: 'TechnicalData',
            component: () => import('@/pages/modules/MyModule/TechnicalData.vue'),
        },
    ],
};
```

The example above produces the route `/modules/mymodule/technical-data`.

#### Rules for nested routes

* Child paths **must be relative** (no leading `/`) and stay inside `/modules/<module-name>/**`.
* Child route names are **automatically prefixed** with `<ModuleName>__` to avoid collisions (e.g. `MyModule__TechnicalData`).
* Child routes **inherit** module visibility, platform, and query metadata by default.
* Existing modules **without** a route manifest continue to work unchanged.

```{hint}
The module entry component (`index.vue` / `MyModule.vue`) must include a `<router-view />` element for child routes to render.
```

### Alternative approaches

For simpler internal navigation that does not require distinct URLs, modules can also use:

* Internal tabs or step components
* Navigation drawers
* Conditional rendering

Deep linking via nested routes is encouraged but not required.

## Layout Guidelines

Modules are rendered inside the standard application shell:

* App bar and menus are provided by the host application
* The module controls the main content area

Recommended layout pattern:

```html
<v-container fluid>
  <!-- module content -->
</v-container>
```

```{figure} images/module_layout.png
---
name: module_layout
---
Typical module layout inside the application shell.
```

## Feature Flags and Security

Modules must respect global feature flags:

* `ALLOW_EDITING`
* `ALLOW_UPLOADING`
* related environment flags

These flags are available via the Environment Store.

```{warning}
Accessing the Infrastructure Store directly from modules should be avoided unless absolutely necessary.

Some modules (e.g. import/export workflows) may intentionally interact with multiple infrastructures, but this should be done explicitly and with care.
```

## Removing a Module

For a module named `MyModule`, delete the following files and directories if present.

1. Remove `src/pages/modules/MyModule/` and `tests/pages/modules/MyModule/`.
2. For a top-level entry, also remove `src/pages/modules/MyModule.vue`, its sibling `MyModule.routes.ts` and the matching test `tests/pages/modules/MyModule.test.ts`.
3. Run `pnpm build` and `pnpm test:integration` from `aas-web-ui/`. The rebuilt UI omits the module's routes and menu entry.

The ESLint rule `basyx/no-cross-module-imports` checks relative paths and `@/` aliases in imports, re-exports and dynamic imports with static paths. Only the module and its tests may import the module's code. Put shared code in `src/components/` or `src/composables/`.

### Linking to another module

If a module requires another module, list it in `needsModules`. For example, `CompanyDescriptorViewer` requires `CompanyLookup` for its redirect. Removing `CompanyLookup` also hides the **Company Data** menu entry.

For an optional link, use `useModuleHandling()`. Pass the module's file or folder name, or `<ModuleName>__<ChildName>` for a [nested route](#nested-routes-via-route-manifest).

| Function | Returns |
| -------- | ------- |
| `isModuleAvailable(moduleName)` | `true` if the module exists and meets all its requirements in the current state: device, infrastructure template, Catena-X access mode, selected AAS or node, environment variables, required modules, infrastructure endpoints, resource access and authentication. Hidden modules (`isVisibleModule: false`) and modules restricted by `visibleOnRoutes` count as available, because their route can be opened. |
| `isModuleVisible(moduleName)` | `true` if the route is available and passes the visibility checks for the current route. Child routes inherit their module's visibility settings but have no separate menu entry. |
| `getModuleRouteLocation(moduleName)` | The route location for a link to the module, or `undefined` if the module is not available. For a module with `preserveRouteQuery`, it keeps the current URL query, as the Modules menu does. |

Wrap the calls in `computed` to keep them up to date:

```ts
const { getModuleRouteLocation } = useModuleHandling();
const catenaXplorerLink = computed(() => getModuleRouteLocation('CatenaXplorer'));
```

```html
<v-btn v-if="catenaXplorerLink" :to="catenaXplorerLink">Open CatenaXplorer</v-btn>
```

The router does not enforce all requirements, so users may still reach a module that is not available by its URL. The **Module Check** module lists the availability and visibility of all `Test*` modules and their child routes.

For a redirect that only requires the route to exist, check `router.hasRoute('CompanyLookup')` and navigate by route name.

## Testing Modules

Keep module-specific unit tests (`*.test.ts`) and Playwright tests (`*.pw.ts`) in `tests/pages/modules/<ModuleName>/`. This lets you remove them together. A flat test such as `tests/pages/modules/ModuleCheck.test.ts` may import the matching top-level entry or manifest.

Put tests for shared code outside the module test directory. See [Testing & Quality Assurance](testing.md) for the test commands.

## Existing Modules as Reference

The following modules demonstrate common patterns:

* **Test** – minimal module structure
* **PcfProcess** – dedicated module directory, AAS & SM handling
* **AasImporter** – infrastructure access and data transfer
* **QueryLanguage** – client composables usage
* **TestPreserveUrlQuery** – route query preservation

```{hint}
Studying existing modules is often the fastest way to understand best practices.
```

## Summary

Modules provide a powerful extension mechanism for the BaSyx AAS Web UI:

* Automatic routing and menu integration
* Full-screen application features
* Access to shared state, composables, and infrastructure
* Clear separation from submodel-level plugins

When a feature grows beyond a single semantic visualization, a **module** is usually the right architectural choice.
