# Development and testing

## Requirements

- Node.js 20 or newer
- npm
- A development Home Assistant installation for optional live integration tests

## Install and verify

```bash
npm ci
npm run check
npm run e2e -- tests/e2e/runtime.spec.ts
```

`npm run check` runs TypeScript type checking, unit tests, and the production Webpack build. The runtime browser suite
serves the current local bundle and verifies responsive behavior without requiring Home Assistant authentication.

For the authenticated live matrix:

```bash
HA_STORAGE_STATE=/absolute/path/to/ha-auth.json npm run e2e -- tests/e2e/card.spec.ts
```

Keep the Playwright storage-state file outside Git. Live tests intentionally fail with setup guidance when the state
file is missing, so a skipped run cannot be mistaken for verified integration coverage.

## Live Home Assistant testing

Build the distribution bundle and make it available to a development Home Assistant installation as a JavaScript
module resource. When updating the bundle, change the resource URL query string or clear the browser cache before
reloading the dashboard. This prevents stale assets from masking source changes or showing old visual-editor values.

Capture an authenticated Playwright storage state outside the repository and pass its absolute path through
`HA_STORAGE_STATE`. The configured `HA_URL` defaults to `http://localhost:8123` and can be overridden.

## Other commands

```bash
npm run typecheck
npm test
npm run build
npm run dev:watch
npm run e2e:ui
```

Only regenerate the tracked distribution bundle through `npm run build` or a command that invokes it.
