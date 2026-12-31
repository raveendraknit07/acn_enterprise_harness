<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Choose the right skill

This guide helps you pick the right skill — or combination of skills — for the task in front of you.

## Decision tree

Start at the top. Follow the first branch that matches your current situation.

| If the task is... | Use the skill |
|---|---|
| A vague idea that needs exploration | [idea-refine](../../skills/idea-refine/SKILL.md) |
| A new project, feature, or significant change without a spec | [spec-driven-development](../../skills/spec-driven-development/SKILL.md) |
| Breaking a validated spec into implementable tasks | [planning-and-task-breakdown](../../skills/planning-and-task-breakdown/SKILL.md) |
| Writing application code | [incremental-implementation](../../skills/incremental-implementation/SKILL.md) |
| Writing user-facing UI | [frontend-ui-engineering](../../skills/frontend-ui-engineering/SKILL.md) |
| Designing an API, module, or public interface | [api-and-interface-design](../../skills/api-and-interface-design/SKILL.md) |
| Output quality is dropping or context is stale | [context-engineering](../../skills/context-engineering/SKILL.md) |
| Implementing logic or fixing a bug | [test-driven-development](../../skills/test-driven-development/SKILL.md) |
| Verifying anything that runs in a browser | [browser-testing-with-devtools](../../skills/browser-testing-with-devtools/SKILL.md) |
| Something broke — tests, build, or runtime behavior | [debugging-and-error-recovery](../../skills/debugging-and-error-recovery/SKILL.md) |
| Preparing to merge a change | [code-review-and-quality](../../skills/code-review-and-quality/SKILL.md) |
| Code works but is harder to read than it should be | [code-simplification](../../skills/code-simplification/SKILL.md) |
| Touching auth, user input, secrets, or external data | [security-and-hardening](../../skills/security-and-hardening/SKILL.md) |
| Performance targets exist or regressions are suspected | [performance-optimization](../../skills/performance-optimization/SKILL.md) |
| Committing, branching, or shaping history | [git-workflow-and-versioning](../../skills/git-workflow-and-versioning/SKILL.md) |
| Setting up or modifying CI/CD pipelines | [ci-cd-and-automation](../../skills/ci-cd-and-automation/SKILL.md) |
| Removing old systems or migrating users | [deprecation-and-migration](../../skills/deprecation-and-migration/SKILL.md) |
| Documenting architectural decisions | [documentation-and-adrs](../../skills/documentation-and-adrs/SKILL.md) |
| Preparing a production deploy | [shipping-and-launch](../../skills/shipping-and-launch/SKILL.md) |

If more than one row matches, pick the earliest phase — define before plan, plan before build, build before verify, verify before review, review before ship.

## Phase-by-phase breakdown

### Define — clarify what to build

| Situation | Skill to use | Why |
|---|---|---|
| You have a rough concept that needs exploration | [idea-refine](../../skills/idea-refine/SKILL.md) | Divergent/convergent thinking surfaces options before committing |
| Requirements are ambiguous, incomplete, or missing | [spec-driven-development](../../skills/spec-driven-development/SKILL.md) | A spec is the shared source of truth — prevents wrong assumptions |
| You are about to make an architectural decision | [spec-driven-development](../../skills/spec-driven-development/SKILL.md) | Forces you to write the decision down before code locks it in |

### Plan — break it down

| Situation | Skill to use | Why |
|---|---|---|
| You have a validated spec and need implementable units | [planning-and-task-breakdown](../../skills/planning-and-task-breakdown/SKILL.md) | Converts "the spec" into verifiable tasks with acceptance criteria |
| Tasks keep expanding mid-implementation | [planning-and-task-breakdown](../../skills/planning-and-task-breakdown/SKILL.md) | Re-decompose into ~5-file units; trim scope |

### Build — write the code

| Situation | Skill to use | Why |
|---|---|---|
| Any change touching more than one file | [incremental-implementation](../../skills/incremental-implementation/SKILL.md) | Thin vertical slices: implement, test, verify, commit |
| Building or modifying user-facing UI | [frontend-ui-engineering](../../skills/frontend-ui-engineering/SKILL.md) | Design systems, state, responsive design, WCAG 2.1 AA |
| Designing an API or public interface | [api-and-interface-design](../../skills/api-and-interface-design/SKILL.md) | Contract-first design, Hyrum's Law, error semantics |
| Agent output quality dropping mid-session | [context-engineering](../../skills/context-engineering/SKILL.md) | Reload the right context rather than pushing through confusion |

### Verify — prove it works

| Situation | Skill to use | Why |
|---|---|---|
| Implementing logic or changing behavior | [test-driven-development](../../skills/test-driven-development/SKILL.md) | RED-GREEN-REFACTOR; tests are proof |
| Fixing a reported bug | [test-driven-development](../../skills/test-driven-development/SKILL.md) | Prove-It Pattern: reproduction test before the fix |
| Verifying something that runs in a browser | [browser-testing-with-devtools](../../skills/browser-testing-with-devtools/SKILL.md) | Runtime data from Chrome DevTools MCP beats static inspection |
| Tests fail, builds break, behavior is unexpected | [debugging-and-error-recovery](../../skills/debugging-and-error-recovery/SKILL.md) | Reproduce, localize, reduce, fix, guard |

### Review — quality gates before merge

| Situation | Skill to use | Why |
|---|---|---|
| Any change about to be merged | [code-review-and-quality](../../skills/code-review-and-quality/SKILL.md) | Five-axis review, severity labels, splitting strategies |
| Touching auth, user input, secrets, or external data | [security-and-hardening](../../skills/security-and-hardening/SKILL.md) | OWASP Top 10 prevention, boundary validation |
| Performance-sensitive code path | [performance-optimization](../../skills/performance-optimization/SKILL.md) | Measure first; Core Web Vitals targets |
| Code works but is hard to read | [code-simplification](../../skills/code-simplification/SKILL.md) | Chesterton's Fence, Rule of 500, preserve behavior |

### Ship — deploy with confidence

| Situation | Skill to use | Why |
|---|---|---|
| Committing any code change | [git-workflow-and-versioning](../../skills/git-workflow-and-versioning/SKILL.md) | Atomic commits, trunk-based, ~100-line change sizing |
| Setting up or modifying build/deploy pipelines | [ci-cd-and-automation](../../skills/ci-cd-and-automation/SKILL.md) | Shift Left, feature flags, quality gates |
| Removing a system or migrating users | [deprecation-and-migration](../../skills/deprecation-and-migration/SKILL.md) | Compulsory vs advisory deprecation, zombie code removal |
| Making an architectural decision worth preserving | [documentation-and-adrs](../../skills/documentation-and-adrs/SKILL.md) | Document the *why*, not just the *what* |
| Preparing to deploy to production | [shipping-and-launch](../../skills/shipping-and-launch/SKILL.md) | Pre-launch checklist, staged rollout, rollback plan |

## Using multiple skills in sequence

Most real work involves a sequence of skills. Common combinations:

### Starting a feature

```
idea-refine → spec-driven-development → planning-and-task-breakdown
      │                │                          │
   Concept        Written spec              Task list with
                  + approval              acceptance criteria
```

Use when the work is non-trivial and there is no spec yet. Skip `idea-refine` if the concept is already concrete.

### Fixing a bug

```
debugging-and-error-recovery → test-driven-development → code-review-and-quality
             │                          │                          │
       Reproduce +              Prove-It reproduction        Five-axis review
       localize                 test → fix → regression      before merge
                                guard
```

The reproduction test is non-negotiable. `test-driven-development` covers the Prove-It pattern for bug fixes.

### Changing UI

```
frontend-ui-engineering → browser-testing-with-devtools → code-review-and-quality
          │                           │                            │
     Build with               Verify in a real              Five-axis review
     accessibility            browser — DOM,                including a11y
     and design               console, network,
     system                   screenshots
```

For UI work, static tests alone are insufficient. Runtime verification in a browser is part of "done".

### Deploying

```
git-workflow-and-versioning → ci-cd-and-automation → shipping-and-launch
            │                         │                        │
       Atomic commits,          Quality gates,           Pre-launch checklist,
       clean history            feature flags,           staged rollout,
                                failure feedback         rollback plan
```

All three skills apply to any production deploy. `ci-cd-and-automation` sets up the pipeline; `shipping-and-launch` runs the release.

### Full feature lifecycle

For a complete non-trivial feature, the typical sequence is:

1. `idea-refine` — if the concept is vague
2. `spec-driven-development` — write and validate the spec
3. `planning-and-task-breakdown` — decompose into ~5-file tasks
4. `context-engineering` — load the right context per task
5. `incremental-implementation` — build slice by slice
6. `test-driven-development` — prove each slice
7. `code-review-and-quality` — review before merge
8. `git-workflow-and-versioning` — clean commit history
9. `documentation-and-adrs` — capture architectural decisions
10. `shipping-and-launch` — deploy safely

Not every task needs every skill. Bug fixes skip most of the "define" phase. UI tweaks skip most of the "ship" phase.

## When NOT to load a skill

Skills have a context cost. Loading all 19 at once wastes tokens and dilutes attention. Skip loading when:

- **The change is trivial.** A typo fix, a one-line config change, or a rename does not need a spec or a TDD cycle. Use judgment — the skills themselves say so in their "When NOT to use" clauses.
- **Context budget is tight.** On small-context models or late in a long session, load 2-3 skills maximum. Prefer the ones matching the current phase.
- **The skill has already run for this task.** Once the spec exists and is approved, `spec-driven-development` is done — move on to planning. Re-loading it burns context.
- **A more specific skill covers the case.** If you already loaded `frontend-ui-engineering`, you do not also need `incremental-implementation` for the same change — frontend work inherits the incremental approach.
- **The task is pure documentation or configuration.** TDD does not apply to Markdown edits or prose changes. Skip behavioural skills when there is no behaviour.

Rule of thumb: load the skill for the current phase plus one skill for the specific domain (UI, API, security, performance). Swap skills as the task moves between phases rather than stacking them.

## Related

- [Using agent-skills meta-skill](../../skills/using-agent-skills/SKILL.md)
- [Write a skill](write-a-skill.md)
- [Getting started](../getting-started.md)
