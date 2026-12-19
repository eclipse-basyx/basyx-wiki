# Testing & Quality Assurance

Run the following commands from `aas-web-ui/`. Vitest covers utilities, composables, stores and Vue components. Playwright exercises browser workflows against a local build or a Docker container.

## Tooling

The project uses:

* **Vitest** as the unit test framework
* **@vue/test-utils** for Vue-related test utilities (as needed)
* **@vitest/ui** for interactive test runs
* **@vitest/coverage-istanbul** for coverage reports
* **Playwright** for browser tests, configured in `playwright.config.ts`

The Vitest configuration is defined in `vitest.config.mts` and reuses the Vite configuration.

Key settings:

* `environment: 'jsdom'`
* `globals: true`
* Coverage provider: Istanbul
* Reporters: `text`, `json`, `html`

Coverage output directory:

* `./coverage`

## Test Location and Naming

Most tests live in `tests/`, next to `src/`. Unit tests use the `.test.ts` suffix. For example, `tests/utils/EncodeDecodeUtils.test.ts` tests `src/utils/EncodeDecodeUtils.ts`. Vitest also discovers colocated tests, such as those in `src/pages/modules/ABAC/`.

Keep shared browser tests in `tests/integration/`. Put module-specific unit and browser tests in `tests/pages/modules/<ModuleName>/` so they disappear with the module when you [remove it](developing_custom_modules.md#removing-a-module). Playwright discovers `*.pw.ts` files under `tests/`.

## Running Tests

From the `aas-web-ui/` directory:

### Run unit tests

```bash
pnpm test
```

### Run unit tests once (non-interactive)

```bash
pnpm test:run
```

This runs `vitest run` once and exits.

### Run tests in watch mode

```bash
pnpm test:watch
```

### Run tests with UI

```bash
pnpm test:ui
```

### Run coverage

```bash
pnpm test:coverage
```

This generates coverage reports in:

* `coverage/` (HTML, JSON, and text)

### Run browser tests

Install Chromium once, then run the core Playwright suite.

```bash
pnpm exec playwright install chromium
pnpm test:integration
```

By default, the suite builds the UI and starts a Vite preview server. To run a single file, append its name, for example `pnpm test:integration runtime-config.pw.ts`.

## CI and Build Integration

`pnpm build` runs `pnpm lint:check`, `pnpm test:run` and `pnpm type-check` before building the UI. CI runs Playwright separately against the preview server, the Docker image and the TimeSeries and feature control examples.

## Writing Tests

### Utilities (Required)

Utility functions should be tested with deterministic, focused unit tests.

A typical pattern in the repository is:

* Prepare input data sets
* Execute the function under test
* Assert predictable outputs and invariants

Example patterns include property-based style iterations (e.g., generating multiple IDs and validating a regex), as used in existing test files.

### Composables (Recommended)

Composable tests are recommended when:

* The composable contains meaningful data transformation logic
* The composable implements non-trivial fallback behavior
* The composable performs validation or mapping between AAS types

When a composable depends on Pinia, initialize Pinia explicitly:

```ts
import { createPinia, setActivePinia } from 'pinia';

const pinia = createPinia();
setActivePinia(pinia);
```

### Mocking and External Calls

Unit tests must not depend on:

* Real backend services
* External infrastructures
* Live authentication flows

## Common Pitfalls

### Alias Imports

The project uses `@/` alias imports. If a test fails due to module resolution issues, ensure:

* The test is executed via the standard scripts (`pnpm test`, `pnpm test:watch`, etc.)
* The Vite/Vitest configuration is used (do not run Vitest with custom flags that bypass config)
