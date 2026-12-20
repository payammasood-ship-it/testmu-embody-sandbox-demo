# testmu-embody-sandbox-demo

Demo repo for TestMu Embody Episode 6, "Sandbox Environment: Set One Up for a Single Test Run".

- `npm run start` serves a small store on http://localhost:3000. It makes no outside calls.
- `npx vitest run` runs the unit tests in `unit/`.
- `npx playwright test --project=chromium` starts the app through the `webServer` block in `playwright.config.ts`, then runs the tests in `e2e/` against `baseURL` http://localhost:3000.
