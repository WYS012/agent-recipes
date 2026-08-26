# 🍳 Agent Recipes

**Stop prompting from scratch.**

Reusable, verifiable workflows for **Codex, Claude Code, and other coding agents**.

Instead of telling your agent:

> "Fix this bug."

give it a workflow that tells it how to investigate, implement, verify, and know when the task is actually done.

[简体中文](./README.zh-CN.md)

---

## Why Agent Recipes?

Coding agents are getting better at writing code, but good software engineering is more than generating code.

A vague instruction like:

```text
Fix this bug.
```

can easily turn into:

```text
Guess
→ Change code
→ Tests look okay
→ "Done"
```

A recipe provides a repeatable engineering workflow:

```text
Understand
→ Reproduce
→ Diagnose
→ Find root cause
→ Make the smallest safe change
→ Add regression coverage
→ Verify
→ Review the diff
```

The goal is simple:

> **Give coding agents better ways to work, not longer prompts.**

---

## Quick Start

### 1. Pick a recipe

For example:

[`Fix a Bug`](./recipes/debugging/fix-a-bug.md)

### 2. Give it to your coding agent

With Codex:

```text
Read recipes/debugging/fix-a-bug.md.

Follow the workflow and guardrails for this task:

<describe your bug here>

Continue until the verification and completion criteria are satisfied.
```

The same recipes are designed to remain useful across coding agents rather than being tied to one model or vendor.

### 3. Let the agent verify its work

A recipe does not consider:

```text
"I implemented the fix."
```

to be sufficient evidence.

Depending on the task, completion may require:

- reproducing the original issue
- identifying the root cause
- adding a regression test
- running relevant tests
- running the build
- checking compatibility
- reviewing the final Git diff

---

## Recipes

### 🐛 Debugging

| Recipe | What it helps with |
|---|---|
| [Fix a Bug](./recipes/debugging/fix-a-bug.md) | Diagnose and fix a bug without patching symptoms |
| [Debug from Production Logs](./recipes/debugging/debug-production-logs.md) | Trace failures from logs to code or configuration |
| [Find a Regression](./recipes/debugging/find-a-regression.md) | Identify which change introduced broken behavior |

### 🚀 Feature Development

| Recipe | What it helps with |
|---|---|
| [Implement Feature from Requirements](./recipes/feature-development/implement-from-requirements.md) | Turn requirements into a minimal, verified implementation |
| [Implement with Minimal Changes](./recipes/feature-development/minimal-change.md) | Prevent unnecessary refactoring and scope expansion |

### ♻️ Refactoring

| Recipe | What it helps with |
|---|---|
| [Refactor Without Behavior Change](./recipes/refactoring/behavior-preserving-refactor.md) | Improve structure while protecting existing behavior |
| [Simplify Over-engineered Code](./recipes/refactoring/simplify-overengineering.md) | Remove unnecessary abstractions without destroying useful ones |

### 🧪 Testing

| Recipe | What it helps with |
|---|---|
| [Add a Regression Test](./recipes/testing/add-regression-test.md) | Prove a bug exists before the fix and stays fixed afterward |
| [Find Missing Edge Cases](./recipes/testing/find-edge-cases.md) | Systematically discover important untested behavior |

### 🔍 Review

| Recipe | What it helps with |
|---|---|
| [Review Git Diff](./recipes/review/review-git-diff.md) | Review only the actual change set for correctness and risk |

---

## What Is a Recipe?

A recipe is more than a prompt.

Each recipe defines:

```text
Goal
  ↓
Inputs
  ↓
Workflow
  ↓
Guardrails
  ↓
Verification
  ↓
Completion Criteria
```

### Workflow

Defines **how the agent should approach the task**.

### Guardrails

Defines what the agent should avoid, such as:

- unrelated refactoring
- weakening tests to make them pass
- unnecessary dependencies
- breaking public APIs
- speculative abstractions

### Verification

Defines how the agent should prove the result works.

### Completion Criteria

Defines when the task is actually finished.

---

## Example: Fix a Bug

Instead of:

```text
Fix the order creation bug.
```

use a structured workflow:

```text
1. Understand the reported behavior.
2. Reproduce the failure when possible.
3. Trace the failing execution path.
4. Identify the root cause before modifying code.
5. Implement the smallest coherent fix.
6. Add regression coverage.
7. Run relevant tests and build checks.
8. Review the final diff for unrelated changes.
9. Do not report completion until verification passes.
```

The difference is not a clever prompt.

The difference is **process**.

---

## Real-World Examples

Recipes are accompanied by small engineering scenarios showing how the workflow can be applied.

Examples include:

- Spring Boot transaction bugs
- N+1 database queries
- frontend pagination mistakes
- Docker startup failures
- CI build failures

Examples that are not taken from an actual public project are explicitly marked:

> **Synthetic but realistic example**

No fabricated production claims or benchmark results.

---

## Works With

Agent Recipes is designed to be vendor-neutral.

Initial documentation focuses on:

- **OpenAI Codex**
- **Claude Code**

The workflows may also work with other coding agents, but compatibility is not claimed until it has been tested.

See:

- [Using with Codex](./docs/using-with-codex.md)
- [Using with Claude Code](./docs/using-with-claude-code.md)

---

## AGENTS.md vs Recipes

They solve different problems.

**AGENTS.md**

```text
Persistent project-level instructions
```

Examples:

- use Java 17
- preserve Vue 2
- do not introduce TypeScript
- follow existing architecture

**Recipe**

```text
Task-specific engineering workflow
```

Examples:

- fix a production bug
- safely refactor a module
- investigate a regression
- review a Git diff

They work well together:

```text
Project Rules (AGENTS.md)
          +
Task Workflow (Recipe)
          ↓
      Coding Agent
```

---

## Recipe Status

We prefer evidence over claims.

Recipes that have not yet been validated against documented coding tasks are marked:

```text
Draft
```

A recipe should only be marked:

```text
Verified
```

when there is clear evidence showing:

- the task
- the agent used
- the workflow applied
- the verification performed
- the result

A recipe looking reasonable is **not** enough to call it verified.

---

## Design Principles

Agent Recipes follows a few simple principles:

**Quality over quantity.**

Ten useful workflows are better than hundreds of generic prompts.

**Verification over trust.**

An agent saying "done" is not evidence.

**Root cause over symptom patching.**

Especially for debugging.

**Minimal coherent changes over unnecessary rewrites.**

Especially in existing codebases.

**Real engineering workflows over prompt tricks.**

The goal is not better prompt wording. The goal is better engineering behavior.

---

## Contributing

Contributions are welcome.

A good recipe should:

- solve a real engineering problem
- be meaningfully different from existing recipes
- define a clear workflow
- include task-specific guardrails
- include explicit verification
- define completion criteria
- include evidence or a realistic example

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a recipe.

Generic prompt collections, duplicated recipes, affiliate content, and unreviewed bulk AI-generated submissions are not accepted.

---

## Roadmap

### v0.1

- Core recipe library
- Real-world examples
- Codex documentation
- Claude Code documentation

### v0.2

- More verified real-world examples
- Community-contributed recipes

### Future

Possible directions include:

```bash
npx agent-recipes add fix-a-bug
```

and agent-native recipe installation.

These are intentionally outside the initial scope.

---

## Philosophy

Coding agents will keep getting better.

That does not eliminate the need for good engineering workflows.

If anything, the faster agents can change code, the more important it becomes to define:

> **how the work should be done and how the result should be verified.**

---

## License

MIT
