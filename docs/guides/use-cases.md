<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# End-to-end use cases

Three complete walkthroughs showing how skills chain together across a real development lifecycle. Each use case starts from a common real-world scenario and maps every phase to the skills the agent invokes.

---

## Use case 1: Building a new feature from scratch

**Scenario:** A product manager asks you to add a CSV export button to a data dashboard. No spec exists yet.

### Phase 1 — Define

```
/spec
```

The `spec-driven-development` skill activates. The agent surfaces assumptions before writing anything:

```
ASSUMPTIONS I'M MAKING:
1. CSV export covers the currently filtered dataset, not all rows
2. Export is client-side (no server roundtrip)
3. File named dashboard-export-{date}.csv
→ Correct me now or I'll proceed with these.
```

After you confirm, the agent produces `SPEC.md` covering objective, commands, project structure, code style, testing strategy, and boundaries (Always/Ask First/Never).

### Phase 2 — Plan

```
/plan
```

The `planning-and-task-breakdown` skill decomposes the spec into atomic tasks, each with acceptance criteria and a verification command:

```
- [ ] Task: Add exportToCSV() utility
  - Acceptance: Converts any array of objects to RFC 4180 CSV string
  - Verify: npm test -- --testPathPattern=exportToCSV
  - Files: src/lib/csv.ts, src/lib/__tests__/csv.test.ts

- [ ] Task: Wire export button to dashboard toolbar
  - Acceptance: Button triggers download with correct filename
  - Verify: Playwright test clicks button, verifies download
  - Files: src/components/DashboardToolbar.tsx
```

### Phase 3 — Build

```
/build
```

The `incremental-implementation` + `test-driven-development` skills activate. The agent works one slice at a time:

1. Writes a failing test for `exportToCSV()`
2. Implements the function until the test passes
3. Commits: `feat: add exportToCSV utility`
4. Moves to the next slice

The `api-and-interface-design` skill fires automatically when the agent designs the function signature — it checks for Hyrum's Law risks (don't expose internal details in the public interface) and writes an explicit contract comment.

### Phase 4 — Verify

```
/test
```

The `test-driven-development` + `browser-testing-with-devtools` skills run. The agent:

- Verifies the test pyramid: unit test for `exportToCSV()`, integration test for the button wiring, one Playwright E2E for the full flow
- Uses Chrome DevTools MCP to confirm the download fires and the file is valid CSV
- Checks for WCAG 2.1 AA: the button has an accessible label and is keyboard-reachable

### Phase 5 — Review

```
/review
```

The `code-review-and-quality` + `security-and-hardening` skills run a five-axis review:

- **Correctness:** Does `exportToCSV()` handle empty arrays, special characters, and Unicode?
- **Security:** Is the CSV content sanitized against CSV injection (values starting with `=`, `+`, `-`, `@`)?
- **Readability:** Are variable names clear? Is the ~100-line change size-appropriate?
- **Test coverage:** Is there a test for the injection case?
- **Performance:** Does the export block the main thread for large datasets?

Any finding labeled `[Required]` blocks merge; `[Nit]` is optional.

### Phase 6 — Ship

```
/ship
```

The `git-workflow-and-versioning` + `shipping-and-launch` skills run the pre-launch checklist:

- All tests green on CI
- No secrets in diff
- Feature flag wrapping the button (so rollback is `flag off`, not a revert)
- Monitoring alert configured for export error rate
- Rollback procedure documented

**Skills used in sequence:** `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `api-and-interface-design` → `browser-testing-with-devtools` → `code-review-and-quality` → `security-and-hardening` → `git-workflow-and-versioning` → `shipping-and-launch`

---

## Use case 2: Debugging a production regression

**Scenario:** After a deploy, the login success rate drops from 99.8% to 94%. An alert fires at 2 am.

### Reproduce

The `debugging-and-error-recovery` skill activates. Its first rule: reproduce before touching code.

```
/test
```

The agent runs the existing login E2E suite and identifies one failing case: login succeeds locally but fails for users with SSO-linked accounts. The minimal reproduction is: SSO account + password reset in the last 30 days.

### Localize

The agent reads the recent diff using `git log --since="24 hours ago" -p` and finds one change: session token refresh logic was updated. The `debugging-and-error-recovery` skill's localization step narrows the blast radius — the bug is in `refreshSessionToken()`, not the SSO provider.

### Fix

```
/build
```

The `test-driven-development` skill fires: write a failing test for the exact regression first.

```typescript
it('refreshes token for SSO accounts with recent password reset', async () => {
  const user = await createSSOUser({ passwordResetDaysAgo: 15 });
  const result = await refreshSessionToken(user.sessionId);
  expect(result.status).toBe('refreshed');
});
```

The agent implements the fix — a missing `ssoProvider` check in the token refresh path — and the test passes.

### Guard

The `test-driven-development` skill enforces the Beyonce Rule: if you liked it, you should have put a test on it. The agent adds the regression test permanently to the suite so this class of bug is caught in CI forever.

### Review and ship

```
/review
/ship
```

The `code-review-and-quality` skill checks that the fix is minimal (it is — 8 lines changed). The `shipping-and-launch` skill confirms the deploy is safe: the change is a targeted guard clause with no API surface changes, so no feature flag is required.

**Skills used in sequence:** `debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality` → `shipping-and-launch`

---

## Use case 3: Migrating a deprecated dependency

**Scenario:** The team's session library `legacy-sessions` is EOL. You need to migrate to `modern-sessions` without downtime.

### Understand the scope

The `deprecation-and-migration` skill activates. Its first step: treat existing code as a liability, not an asset. The agent audits all usages:

```bash
grep -r "legacy-sessions" src/ --include="*.ts" | wc -l
# 47 call sites across 12 files
```

### Spec the migration

```
/spec
```

The `spec-driven-development` skill produces a migration spec with boundaries:

```
Always:   Maintain a compatibility shim during migration (never cut over all at once)
Ask first: Changes to session token format (downstream consumers may depend on it)
Never:    Delete legacy-sessions until all call sites are migrated and verified
```

### Implement in slices

```
/plan
/build
```

The `planning-and-task-breakdown` skill creates one task per file group. The `incremental-implementation` skill enforces thin vertical slices — migrate one module, run tests, commit, then move to the next. The compatibility shim keeps the old API working while the new one is being wired:

```typescript
// shim: remove after all call sites migrated (tracked in #4521)
export const getSession = (id: string) =>
  modernSessions.get(id) ?? legacySessions.get(id);
```

### Verify at each step

The `test-driven-development` + `browser-testing-with-devtools` skills run after each module migration. The agent uses Chrome DevTools MCP to verify session cookies are set correctly in the actual browser — not just in unit tests.

### Clean up

Once all 47 call sites are migrated, the `deprecation-and-migration` skill triggers zombie code removal: delete the shim, remove the `legacy-sessions` dependency, update `package.json`. The `code-simplification` skill (Chesterton's Fence check) confirms each deletion is safe before removing it.

### Ship with staged rollout

```
/ship
```

The `shipping-and-launch` skill enforces a staged rollout: 1% of traffic → 10% → 50% → 100%, with a session error rate alert at each stage. If the error rate rises above baseline at any stage, the feature flag rolls back to `legacy-sessions` instantly.

**Skills used in sequence:** `deprecation-and-migration` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `browser-testing-with-devtools` → `code-simplification` → `git-workflow-and-versioning` → `shipping-and-launch`

---

## Skill combinations at a glance

| Scenario | Skills (in order) |
|----------|-------------------|
| New feature, greenfield | `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `shipping-and-launch` |
| Bug fix / regression | `debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality` → `shipping-and-launch` |
| Dependency migration | `deprecation-and-migration` → `spec-driven-development` → `incremental-implementation` → `test-driven-development` → `code-simplification` → `shipping-and-launch` |
| UI feature | `frontend-ui-engineering` → `browser-testing-with-devtools` → `code-review-and-quality` → `shipping-and-launch` |
| API redesign | `api-and-interface-design` → `spec-driven-development` → `incremental-implementation` → `test-driven-development` → `documentation-and-adrs` |
| Security hardening | `security-and-hardening` → `code-review-and-quality` → `test-driven-development` → `shipping-and-launch` |
| Performance work | `performance-optimization` → `browser-testing-with-devtools` → `code-review-and-quality` → `shipping-and-launch` |

For the decision flowchart mapping any task to the right starting skill, see [Choose the right skill](choose-the-right-skill.md).
