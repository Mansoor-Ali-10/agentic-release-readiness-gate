---
name: release-readiness-gate
description: Run a scoped or full pre-deploy readiness gate and report a concise go/no-go result. Verifies readiness only; it does not push code, apply production migrations, deploy services, or change external dashboards.
---

# Release Readiness Gate

Run a pre-deploy sanity gate and report a brief go/no-go result.

## Non-Negotiables

- Report only.
- Do not push code.
- Do not deploy services.
- Do not apply production migrations.
- Do not change dashboard, billing, auth, or environment settings.
- Do not run destructive database commands.
- Stop and report red if a required gate fails.

## Modes

### Scoped Mode

Default. Inspect the current diff and run checks relevant to changed surfaces.

### Full Mode

Use for release candidates, internal testing builds, production launch checks, or explicit final go/no-go requests.

Full mode runs all feasible automated checks and clearly lists manual/device/dashboard checks that remain.

## Step 1: Preflight

Run:

```bash
git status --short
git diff --name-only HEAD
git diff --check
```

Classify changed files:

- Client application
- Backend services
- Shared contracts
- Database migrations
- Background jobs
- Authentication or authorization
- Billing or entitlement logic
- AI workflows or prompts
- Documentation and environment files
- Release/build configuration
- Agent instructions or automation

## Step 2: Always-On Gates

Always run:

```bash
git diff --check
```

Also verify:

- No secrets are committed.
- No destructive migration or reset command is about to run.
- No production action is being performed by this readiness gate.
- Required documentation is not obviously stale for changed release surfaces.

## Step 3: Surface-Specific Gates

Run focused checks based on changed files.

Examples:

### Client

```bash
npm test
npm run typecheck
npm run lint
```

### Shared Contracts

```bash
npm test -- contracts
npm run typecheck
```

### Backend

```bash
npm test -- services
npm run typecheck
```

### Database

- Verify migration ordering.
- Check for destructive operations.
- Verify validation contracts and generated types are synchronized.
- Verify access-control policies for new user- or tenant-owned tables.
- Do not run a destructive reset against any database containing data.

### AI Workflows

- Verify prompt/provider/model changes go through the central registry or approved owner.
- Verify structured-output schemas and evals are updated.
- Verify no raw private content is logged.
- Run the narrow eval set for changed workflows when available.

### Billing or Entitlements

- Verify server-side enforcement.
- Verify webhook idempotency and stale-event handling.
- Verify client UI does not become the source of truth for access control.
- Verify product IDs, feature keys, and tests are synchronized.

### Release Configuration

- Verify build versioning.
- Verify required environment variable names are documented.
- Verify deployment target and branch behavior are understood.

## Step 4: Full Release Mode

In full mode, account for every launch checklist item:

- Test suites
- Type safety and static analysis
- Database schema and migrations
- Access-control verification
- API contract validation
- AI workflow structural validation
- Configuration and environment
- Build and artifact verification
- Security and privacy audit
- Manual device, dashboard, or store checks

Classify each:

- `pass`: verified directly
- `fail`: verified broken
- `manual-blocked`: requires device, dashboard, credentials, or human sign-off
- `not-run`: feasible but skipped, with reason

## Step 5: Report

Use this shape:

```text
Release readiness: GREEN | YELLOW | RED

Blockers:
- ...

Ran:
- ...

Skipped / manual:
- ...

Next safe action:
- ...
```

Definitions:

- **GREEN**: required gates passed and no release blockers remain.
- **YELLOW**: automated gates passed, but manual checks or non-critical evidence remain.
- **RED**: a required check failed, a required check could not run, or a release action would be unsafe.

Keep detailed command output available, but do not dump it unless asked.

## Handoff

If the result is green and the user asks to release, run the project's separate release workflow. Do not silently convert this readiness gate into a deployment action.

