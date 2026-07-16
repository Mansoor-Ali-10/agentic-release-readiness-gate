# Example Report

```text
Release readiness: YELLOW

Blockers:
- None.

Ran:
- git diff --check
- npm test -- contracts
- npm run typecheck
- migration ordering check

Skipped / manual:
- Device smoke test remains manual-blocked.
- Store dashboard price verification remains manual-blocked.

Next safe action:
- Run the manual device smoke test, then use the separate release workflow.
```

