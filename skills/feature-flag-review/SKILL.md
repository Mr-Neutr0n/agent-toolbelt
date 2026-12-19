---
name: feature-flag-review
description: Review a feature flag or experiment change for safe defaults, off-path behavior, rollout observability, and cleanup. Use when adding, changing, or removing a feature flag, experiment gate, or kill switch.
---

# Feature flag review

## Steps

1. **Identify the flag.** Find the flag name/key, where it is defined, its default value, and who is eligible (all users, percent rollout, allowlist, tenant, region). Note the owner and the intended rollout plan if documented.
2. **Check the default and off path.** Confirm the default is safe for production (usually off for new behavior). Read the code path when the flag is disabled: it should preserve existing behavior, avoid null/partial initialization, and not require new config or data. Flag any "flag off but still runs new side effect" cases.
3. **Check both paths are tested.** Locate tests for flag on and flag off (and mixed/partial rollout if relevant). Verify tests assert behavior, not just that code runs. If the off path has no coverage, call it out as a regression risk.
4. **Review rollout safety.** Check for flag dependencies or conflicts (two flags gating the same path, ordering assumptions, stale cached values). Ensure the change can be rolled back by toggling the flag without deploy or data migration. If state/data is written only in the on path, confirm the off path can still read it.
5. **Check observability.** Confirm logs, metrics, or traces make it clear which path ran and how the rollout is performing (exposure/event counts, error rate, key success metric). Avoid logging sensitive user data or high-cardinality flag-evaluation spam.
6. **Check cleanup.** For a temporary flag, look for an expiration date, owner, tracking ticket, or removal note. If the change removes a flag, confirm dead branches, stale config, tests, and documentation are removed too.

## Output

Report:
- **Flag**: name, default, eligibility/targeting, owner/plan (or "not found").
- **Findings**: severity, `file:line`, issue, impact, and concrete fix. Cover default/off-path safety, test gaps, observability, dependencies/conflicts, and cleanup.
- **Verification**: tests or commands run, and which paths (on/off/rollback) remain unverified.
