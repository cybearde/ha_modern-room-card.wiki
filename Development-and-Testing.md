# Development and testing

## Requirements

- Node.js 20 or newer
- npm
- Docker Compose for the optional Home Assistant test instance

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

## Local Home Assistant

The reusable test environment is maintained in the sibling `ha_testing` project. From this repository:

```bash
npm run dev:up
npm run dev:deploy
npm run dev:logs
npm run dev:down
```

`npm run dev:deploy` builds `dist/modern-room-card.js`, updates the Home Assistant resource URL with a content-derived
cache key, and restarts the Home Assistant container. Reload the dashboard afterward. This avoids stale dashboard
assets masking source changes or showing old visual-editor values.

## Other commands

```bash
npm run typecheck
npm test
npm run build
npm run dev:watch
npm run e2e:ui
```

Only regenerate the tracked distribution bundle through `npm run build` or a command that invokes it.
