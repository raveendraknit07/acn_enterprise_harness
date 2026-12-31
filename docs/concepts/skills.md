<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Skills

A skill is a structured Markdown workflow — a `SKILL.md` file with YAML frontmatter — that tells an AI coding agent exactly how to perform one engineering task. Skills are the core unit of the agent-skills project: 19 of them, each one encoding a process a senior engineer would follow.

## Why skills exist as their own subsystem

AI coding agents default to the shortest path. Given a feature request, they will happily skip the spec, skip the tests, skip security review, and produce something that looks finished but isn't. They rationalize these shortcuts in familiar ways: "this is simple enough", "I'll add tests later", "the user knows what they want".

Skills are a counter-pressure to that drift. Rather than trusting the agent to remember best practices, the workflow is written down as explicit steps, exit criteria, and — critically — a table of the excuses the agent is most likely to reach for, each one paired with a rebuttal. A skill does not describe what good engineering looks like; it prescribes what the agent must do and what evidence it must produce before claiming the work is done.

This is why skills live as a dedicated subsystem instead of being folded into a single system prompt. A monolithic prompt is easy to compress, paraphrase, or skip over. A skill is a discrete artifact the agent either follows or visibly violates.

## Anatomy of a skill

Every skill follows the same structure. See [skill-anatomy.md](../skill-anatomy.md) for the full format specification.

```markdown
---
name: spec-driven-development
description: Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet.
---

# Spec-Driven Development

## Overview
One or two sentences on what the skill does and why it matters.

## When to Use
- Triggering conditions
- When NOT to use

## Process (or The Workflow / Core Steps)
Numbered steps. Specific commands. Decision points.

## Common Rationalizations
| Rationalization | Reality |
|---|---|
| "I'll write the spec after I code it" | That's documentation, not specification. |

## Red Flags
- Observable signs the skill is being violated.

## Verification
- [ ] Checklist of exit criteria with evidence requirements
```

Each section has a job:

| Section | Purpose |
|---------|---------|
| Frontmatter | Discovery — agents match `description` against the current task |
| Overview | Elevator pitch; answers "why follow this?" |
| When to Use | Positive triggers and exclusions |
| Process | The step-by-step workflow — the heart of the skill |
| Common Rationalizations | Anti-rationalization table; the skill's immune system |
| Red Flags | Self-monitoring cues for the agent and reviewer |
| Verification | Exit criteria — every checkbox must be verifiable with evidence |

## Key design decisions

**Process over knowledge.** Skills are workflows, not reference docs. A good skill says "Run `npm test -- --coverage` and verify all tests pass". A bad skill says "Make sure the tests work". If removing a section wouldn't change the agent's behavior, the section doesn't belong.

**Anti-rationalization tables.** Every skip-worthy step gets a documented counter-argument. The `spec-driven-development` skill, for example, pre-empts "This is simple, I don't need a spec" with "Simple tasks don't need *long* specs, but they still need acceptance criteria. A two-line spec is fine." The agent can't reach for the excuse without also reading the rebuttal.

**Evidence-based verification.** "Seems right" is never sufficient. Verification checklists demand passing tests, build output, runtime data, screenshots, or other artifacts. This closes the loop on the most common failure mode: the agent declaring victory prematurely.

**Progressive disclosure.** `SKILL.md` is the entry point and stays focused. Supporting files (long checklists, code samples, reference tables) are loaded only when the workflow needs them. This keeps token usage minimal and prevents the agent from drowning in detail it doesn't need yet.

## How skills are discovered

Agents find skills through the `description` field in the frontmatter. In Claude Code, the plugin injects skill descriptions into the system prompt at session start so the agent can match the current task against the pool of available skills. The format is deliberate:

```yaml
description: Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when requirements are unclear, ambiguous, or only exist as a vague idea.
```

Two things are packed into that sentence: **what the skill does** (third person, present tense) and **when to activate it** (explicit trigger conditions). The description never summarizes the workflow itself — if it did, the agent might follow the summary and skip the full skill.

For agents that don't auto-discover (Cursor, Windsurf, Copilot), the same descriptions are used by humans and configuration files to pick the right skill manually.

## The 19 skills by phase

| Phase | Skill | One-line purpose |
|-------|-------|------------------|
| Define | [idea-refine](../../skills/idea-refine/SKILL.md) | Turn vague ideas into concrete proposals via divergent/convergent thinking |
| Define | [spec-driven-development](../../skills/spec-driven-development/SKILL.md) | Write a PRD covering objectives, commands, structure, style, testing, boundaries |
| Plan | [planning-and-task-breakdown](../../skills/planning-and-task-breakdown/SKILL.md) | Decompose specs into small, verifiable tasks with acceptance criteria |
| Build | [incremental-implementation](../../skills/incremental-implementation/SKILL.md) | Thin vertical slices — implement, test, verify, commit |
| Build | [test-driven-development](../../skills/test-driven-development/SKILL.md) | Red-Green-Refactor with the test pyramid and Beyonce Rule |
| Build | [context-engineering](../../skills/context-engineering/SKILL.md) | Load the right context at the right time for the agent |
| Build | [frontend-ui-engineering](../../skills/frontend-ui-engineering/SKILL.md) | Component architecture, design systems, WCAG 2.1 AA accessibility |
| Build | [api-and-interface-design](../../skills/api-and-interface-design/SKILL.md) | Contract-first design, Hyrum's Law, One-Version Rule, error semantics |
| Verify | [browser-testing-with-devtools](../../skills/browser-testing-with-devtools/SKILL.md) | Chrome DevTools MCP for live runtime data and performance traces |
| Verify | [debugging-and-error-recovery](../../skills/debugging-and-error-recovery/SKILL.md) | Reproduce → localize → reduce → fix → guard |
| Review | [code-review-and-quality](../../skills/code-review-and-quality/SKILL.md) | Five-axis review, ~100-line change sizing, severity labels |
| Review | [code-simplification](../../skills/code-simplification/SKILL.md) | Chesterton's Fence, Rule of 500, reduce without changing behavior |
| Review | [security-and-hardening](../../skills/security-and-hardening/SKILL.md) | OWASP Top 10 prevention, auth patterns, secrets management |
| Review | [performance-optimization](../../skills/performance-optimization/SKILL.md) | Measure first; Core Web Vitals, profiling, bundle analysis |
| Ship | [git-workflow-and-versioning](../../skills/git-workflow-and-versioning/SKILL.md) | Trunk-based development, atomic commits, commit-as-save-point |
| Ship | [ci-cd-and-automation](../../skills/ci-cd-and-automation/SKILL.md) | Shift Left, feature flags, quality gate pipelines |
| Ship | [deprecation-and-migration](../../skills/deprecation-and-migration/SKILL.md) | Code-as-liability, compulsory vs advisory deprecation |
| Ship | [documentation-and-adrs](../../skills/documentation-and-adrs/SKILL.md) | ADRs, API docs, inline documentation — document the *why* |
| Ship | [shipping-and-launch](../../skills/shipping-and-launch/SKILL.md) | Pre-launch checklists, staged rollouts, rollback procedures |

A 20th skill, [using-agent-skills](../../skills/using-agent-skills/SKILL.md), is a meta-skill loaded at session start by the hook. It contains the discovery flowchart and the non-negotiable operating behaviors (surface assumptions, manage confusion, push back, verify before completing).

## Supporting files

Most skills are a single `SKILL.md`. Supporting files should only be created when:

- Reference material exceeds 100 lines and would crowd out the main workflow
- Code tools or helper scripts are needed
- Checklists are long enough to justify separate files

Keep patterns and principles inline when they're under 50 lines.

Project-wide reference material lives in [`references/`](../../references/), not inside skill directories. The four existing reference files — `testing-patterns.md`, `security-checklist.md`, `performance-checklist.md`, `accessibility-checklist.md` — are pulled in by skills on demand rather than duplicated across them.

## Common gotchas

**Putting reference material inside skill directories.** Long tables, language-specific examples, and checklists belong in `references/` and should be linked from the skill. Skills that bloat with reference content stop being workflows and become encyclopedias the agent won't finish reading.

**Vague steps.** "Review the code for quality" is not a step. "Run the `code-review-and-quality` five-axis review and produce categorized findings (Critical / Important / Suggestion)" is a step. If the agent could plausibly say "done" without doing anything measurable, the step needs to be tightened.

**No verification.** A skill without a verification checklist lets the agent declare victory whenever it feels finished. Every skill must end with exit criteria tied to evidence — passing tests, build output, a runtime trace, a screenshot.

**Summarizing the workflow in the description.** The `description` field is for discovery, not instruction. If it contains process steps, the agent may read the summary in the system prompt and skip opening the full skill.

**Duplicating content between skills.** Cross-reference instead. If `spec-driven-development` needs to point at implementation guidance, it should link to `incremental-implementation`, not copy it.
