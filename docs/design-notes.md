# Design Notes

Release checks should reduce risk without causing side effects.

The skill separates:

- Readiness: inspect, test, classify, report
- Release: push, migrate, deploy, verify live state

That separation makes it safe to run frequently and easy to automate in AI-assisted workflows.

