# Agentic Release Readiness Gate

A reusable pre-deploy sanity gate for AI coding agents.

This skill verifies readiness and reports a go/no-go result. It does not push code, deploy services, apply migrations, or change dashboards unless a separate release command is explicitly requested.

## What It Checks

- Git state and whitespace issues
- Relevant tests and type checks
- API, schema, and migration risk
- Security and privacy basics
- AI workflow drift, when applicable
- Build and bundle readiness
- Environment and deployment blockers
- Manual checks that cannot be automated

## Files

- `SKILL.md` - the reusable release gate
- `examples/example-invocation.md` - how to run the gate
- `examples/example-report.md` - sample go/no-go output
- `docs/customization-guide.md` - how to adapt checks to another stack
- `docs/design-notes.md` - release-safety rationale

## Principle

Readiness checks and release actions are separate. A good gate can say "green" without also pressing the production button.

