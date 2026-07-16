# Customization Guide

Replace generic commands with your stack's real commands.

## Examples

For a monorepo:

```bash
pnpm -r test
pnpm -r typecheck
pnpm -r lint
```

For a mobile app:

```bash
npm run test
npm run build:android
npm run build:ios
```

For backend services:

```bash
npm run test:api
npm run migrate:check
```

Keep deployment commands out of the readiness gate. Put them in a separate release skill or script.

