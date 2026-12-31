<!-- Generated: added by agent team, 2026-04-08. Not part of the original repository. -->

# Write a skill

This guide walks you through authoring a new agent-skill from an empty directory to a validated `SKILL.md` an agent can follow.

## Prerequisites

- Git and a text editor
- A local clone of the [agent-skills](https://github.com/addyosmani/agent-skills) repository
- A clear understanding of the workflow you are encoding — you cannot write a skill for a process you have not performed yourself
- Familiarity with the [skill anatomy specification](../skill-anatomy.md)

## Steps

### 1. Create the skill directory

Skill names are lowercase and hyphen-separated. The directory name must match the `name` field in the frontmatter exactly.

```bash
cd agent-skills
mkdir skills/my-skill-name
```

### 2. Create SKILL.md with frontmatter

Create `skills/my-skill-name/SKILL.md` and start with the required YAML frontmatter. Copy this template:

```markdown
---
name: my-skill-name
description: [Third-person verb phrase describing what the skill does]. Use when [specific trigger conditions]. Use when [additional triggers].
---

# My Skill Name

## Overview

[One or two sentences explaining what the skill does and why it matters.]

## When to Use

- [Trigger condition 1]
- [Trigger condition 2]
- [Trigger condition 3]

**When NOT to use:** [Exclusions — tasks this skill does not apply to]

## Process

[Numbered steps — see step 5 below]

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| [Excuse] | [Counter-argument] |

## Red Flags

- [Warning sign 1]
- [Warning sign 2]

## Verification

- [ ] [Exit criterion 1]
- [ ] [Exit criterion 2]
```

Frontmatter rules:

- `name` must be lowercase-hyphen-separated and match the directory name
- `description` starts with what the skill does in third person, then trigger conditions
- `description` must be under 1024 characters
- Do not summarize the process in the description — agents may follow the summary instead of reading the skill

### 3. Write the Overview section

Two sentences maximum. Answer: what does this skill do, and why should the agent follow it?

Good example from `spec-driven-development/SKILL.md`:

> Write a structured specification before writing any code. The spec is the shared source of truth between you and the human engineer — it defines what we're building, why, and how we'll know it's done. Code without a spec is guessing.

Bad example:

> This skill is about specs. Specs are important for software development and help teams align on requirements.

The good version states the action, the artifact, and the consequence of skipping it. The bad version is filler.

### 4. Write When to Use with triggers and exclusions

List concrete, observable triggers. Include a **When NOT to use** clause so the agent knows when to ignore the skill.

Good example from `spec-driven-development/SKILL.md`:

```markdown
## When to Use

- Starting a new project or feature
- Requirements are ambiguous or incomplete
- The change touches multiple files or modules
- You're about to make an architectural decision
- The task would take more than 30 minutes to implement

**When NOT to use:** Single-line fixes, typo corrections, or changes where requirements are unambiguous and self-contained.
```

Each bullet names a condition the agent can detect from the task description. "When requirements are unclear" is a trigger; "when writing good code" is not.

### 5. Write the Process

The process is the heart of the skill. Every step must be specific and actionable. The rule from [skill-anatomy.md](../skill-anatomy.md):

- **Good:** "Run `npm test` and verify all tests pass"
- **Bad:** "Make sure the tests work"

Structure the process as numbered phases or steps. Include exact commands, code snippets, and decision points. For workflows with branches, include an ASCII flowchart.

Example from `test-driven-development/SKILL.md`:

```
    RED                GREEN              REFACTOR
 Write a test    Write minimal code    Clean up the
 that fails  ──→  to make it pass  ──→  implementation  ──→  (repeat)
      │                  │                    │
      ▼                  ▼                    ▼
   Test FAILS        Test PASSES         Tests still PASS
```

If a step depends on another skill, reference it by name rather than duplicating content:

```markdown
Execute tasks one at a time following `incremental-implementation` and `test-driven-development` skills.
```

### 6. Write the Common Rationalizations table

List at least three excuses an agent might use to skip steps, each paired with a factual rebuttal. This is the most distinctive feature of a well-crafted skill — it pre-empts the rationalizations that cause agents to cut corners.

Real example from `test-driven-development/SKILL.md`:

```markdown
| Rationalization | Reality |
|---|---|
| "I'll write tests after the code works" | You won't. And tests written after the fact test implementation, not behavior. |
| "This is too simple to test" | Simple code gets complicated. The test documents the expected behavior. |
| "Tests slow me down" | Tests slow you down now. They speed you up every time you change the code later. |
| "I tested it manually" | Manual testing doesn't persist. Tomorrow's change might break it with no way to know. |
```

Write rationalizations in the agent's voice (first person). Write rebuttals as short factual statements, not lectures.

### 7. Write Red Flags bullets

Observable signs that the skill is being violated. These are used during self-monitoring and code review.

Real example from `spec-driven-development/SKILL.md`:

```markdown
## Red Flags

- Starting to write code without any written requirements
- Asking "should I just start building?" before clarifying what "done" means
- Implementing features not mentioned in any spec or task list
- Making architectural decisions without documenting them
- Skipping the spec because "it's obvious what to build"
```

Each bullet describes behavior, not feelings. "Code looks messy" is vague; "functions exceed 50 lines" is observable.

### 8. Write the Verification checklist

The exit criteria. Every checkbox must be verifiable with evidence — test output, build result, file committed, screenshot.

Real example from `spec-driven-development/SKILL.md`:

```markdown
## Verification

- [ ] The spec covers all six core areas
- [ ] The human has reviewed and approved the spec
- [ ] Success criteria are specific and testable
- [ ] Boundaries (Always/Ask First/Never) are defined
- [ ] The spec is saved to a file in the repository
```

If a checkbox cannot be answered with a yes/no based on evidence, rewrite it.

### 9. Add supporting files only if content exceeds 100 lines

Keep `SKILL.md` focused. Create supporting files only when:

- Reference material exceeds 100 lines
- Code tools or scripts are needed
- Checklists are long enough to justify a separate file

Supporting files live in the skill directory as `lowercase-hyphen-separated.md`. Cross-project references (testing patterns, accessibility checklists) go in `references/` at the repository root, not inside the skill directory.

### 10. Validate the skill

Before opening a PR, verify:

```bash
# Frontmatter name matches directory name
grep "^name:" skills/my-skill-name/SKILL.md
# Should print: name: my-skill-name

# Validate the plugin structure (CI runs this too)
claude plugin validate .
```

Check manually:

- YAML frontmatter parses (no stray colons, quotes balanced)
- `name` matches the directory name character-for-character
- `description` is under 1024 characters and starts with a verb phrase followed by "Use when..."
- All six standard sections are present
- No content is duplicated from another skill — reference instead

## Verification: complete vs. incomplete

A complete skill has:

| Criterion | Complete | Incomplete |
|---|---|---|
| Frontmatter | Valid YAML, name matches directory, description under 1024 chars | Missing fields, name mismatch, description is a paragraph |
| Overview | 1-2 sentences, action + consequence | Vague preamble or missing |
| When to Use | Concrete triggers + NOT-to-use clause | "When writing good code" |
| Process | Numbered, specific commands, decision points | Bullet list of advice |
| Rationalizations | At least 3 rows in agent voice + rebuttals | Missing or generic |
| Red Flags | Observable behaviors | Feelings or opinions |
| Verification | Checkboxes with evidence requirements | "Make sure it works" |

## Troubleshooting

### Frontmatter is rejected or skill is not discovered

**Cause:** Invalid YAML — usually a stray colon in the description, unquoted special characters, or the `name` field not matching the directory.

**Fix:** Wrap descriptions containing colons in double quotes:

```yaml
description: "Runs the review: covers security, performance, and style. Use when..."
```

Rename the directory or the `name` field so they match exactly. Run `claude plugin validate .` to confirm.

### Process steps are vague

**Symptom:** During review, reviewers ask "what command?" or "what file?" on multiple steps.

**Cause:** The skill is giving advice instead of a workflow. Skills are workflows, not reference docs.

**Fix:** For every step, ask "could an agent run this without making a judgment call?" If not, add the specific command, file path, or decision criterion. Replace "test it" with `npm test -- --coverage`. Replace "check the logs" with the exact log path or command.

### Verification checklist has no evidence requirements

**Symptom:** A checkbox reads "Code is clean" or "Tests are good".

**Cause:** The criterion cannot be verified — "seems right" is never sufficient per the project's core operating behaviors.

**Fix:** Rewrite each checkbox so it can be answered yes/no from evidence. Replace "Tests are good" with "All tests pass: `npm test` exits 0". Replace "Code is clean" with "`npm run lint` reports zero errors".

### Skill duplicates another skill's content

**Symptom:** A reviewer notes that the new skill repeats workflow steps from an existing skill.

**Cause:** The skill should reference the other, not duplicate it.

**Fix:** Replace the duplicated section with a pointer:

```markdown
For writing the reproduction test, follow the `test-driven-development` skill.
```

## Related

- [Skill anatomy specification](../skill-anatomy.md)
- [Choose the right skill](choose-the-right-skill.md)
- [Contributing guidelines](../../CONTRIBUTING.md)
