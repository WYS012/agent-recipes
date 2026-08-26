# 🍳 Agent Recipes

**Stop prompting from scratch.**

Reusable, verifiable workflows for Codex, Claude Code, and other coding agents.

Debug bugs. Build features. Refactor safely. Test thoroughly. Review changes.

[中文说明](README.zh-CN.md) · [Recipe specification](docs/recipe-spec.md) · [Contributing](CONTRIBUTING.md)

## Quick Start

1. Pick a recipe for the engineering task.
2. Copy its **Copyable Instructions**, or make the Markdown file available to your coding agent.
3. Add your concrete task, evidence, constraints, and acceptance criteria.
4. Let the agent execute the workflow—not just the final edit.
5. Inspect the recorded verification before accepting completion.

For example:

> Read `recipes/debugging/fix-a-bug.md`.
>
> Follow the workflow, guardrails, verification, and completion criteria for the bug below. Continue autonomously until verification is complete. If a check cannot run, state why and what remains unverified.
>
> Bug: [reproduction, expected/actual behavior, environment, and constraints]

No package, account, runtime, or repository clone is required to use the core content.

## Why Recipes?

“Fix this bug” tells an agent the destination but not the engineering method. It may edit before reproducing, hide a symptom, refactor unrelated code, weaken a test, or report success without running the decisive check.

A recipe makes the method reviewable:

**Goal + Workflow + Guardrails + Verification + Completion Criteria + Copyable Instructions + Example**

Recipes are not a prompt collection. Each one encodes decisions and evidence specific to its task: logs need timelines and correlation; regressions need Good/Bad boundaries; behavior-preserving refactors need invariants; diff reviews need reachable findings introduced by the change set.

## Popular Recipes

- [Fix a Bug](recipes/debugging/fix-a-bug.md) — reproduce, trace the causal chain, make a narrow fix, and prove it with a regression test.
- [Implement a Feature from Requirements](recipes/feature-development/implement-feature-from-requirements.md) — map requirements to architecture and acceptance evidence.
- [Refactor Without Behavior Change](recipes/refactoring/refactor-without-behavior-change.md) — establish invariants and verify each reversible transformation.
- [Add a Regression Test](recipes/testing/add-regression-test.md) — demonstrate red on the defect and green on the correction.
- [Review a Git Diff](recipes/review/review-git-diff.md) — report only reachable, material issues introduced by the change.

## All Recipes

All V0.1 recipes are **Draft**. The repository does not yet contain the execution records required for Verified status.

| Category | Recipe | Distinct method |
|---|---|---|
| Debugging | [Fix a Bug](recipes/debugging/fix-a-bug.md) | Reproduction → causal chain → minimal correction |
| Debugging | [Debug from Production Logs](recipes/debugging/debug-from-production-logs.md) | Evidence envelope → correlated timeline → first meaningful failure |
| Debugging | [Find a Regression](recipes/debugging/find-a-regression.md) | Stable oracle → Good/Bad range → semantic boundary |
| Feature development | [Implement a Feature from Requirements](recipes/feature-development/implement-feature-from-requirements.md) | Requirement model → architecture fit → acceptance matrix |
| Feature development | [Implement a Feature with Minimal Changes](recipes/feature-development/implement-feature-with-minimal-changes.md) | Change-boundary ledger → scope tripwires → diff audit |
| Refactoring | [Refactor Without Behavior Change](recipes/refactoring/refactor-without-behavior-change.md) | Invariant ledger → reversible steps → before/after comparison |
| Refactoring | [Simplify Over-engineered Code](recipes/refactoring/simplify-over-engineered-code.md) | Indirection map → abstraction value test → complete removal |
| Testing | [Add a Regression Test](recipes/testing/add-regression-test.md) | Regression contract → sensitive red/green test |
| Testing | [Find Missing Edge Cases](recipes/testing/find-missing-edge-cases.md) | Contract dimensions → coverage map → risk prioritization |
| Review | [Review a Git Diff](recipes/review/review-git-diff.md) | Frozen change set → reachable risk → severity-ordered findings |

## What a Recipe Contains

Every recipe follows the [Recipe Specification](docs/recipe-spec.md):

- **Status** and **Works With** make evidence limits visible.
- **When to Use**, **Goal**, and **Inputs** define the task boundary.
- **Workflow** names task-specific phases, prohibited shortcuts, and evidence gates.
- **Guardrails** constrain characteristic failure modes.
- **Verification** maps claims to commands or observations.
- **Completion Criteria** makes “done” inspectable.
- **Copyable Instructions** provides a concise agent-facing invocation.
- **Example** demonstrates use without pretending synthetic content is production history.

## Example

Suppose a paginated table shows rows 1–10 on page two. A generic request might lead an agent to change API pagination. [Fix a Bug](recipes/debugging/fix-a-bug.md) instead requires it to separate display from fetching, reproduce the expected/actual mismatch, trace local versus global indexes, change the narrow presentation boundary, and test multiple page origins and sizes.

See the complete [Frontend Pagination Display Index Bug](real-world/frontend/pagination-index-bug.md) walkthrough.

## Real-world Examples

V0.1 includes five **synthetic but realistic examples**. They are teaching scenarios, not production incidents and not verification records.

- Spring Boot: [Transaction Self-invocation](real-world/spring-boot/transaction-self-invocation.md)
- Spring Boot: [N+1 Query in Order Listing](real-world/spring-boot/n-plus-one-query.md)
- Frontend: [Pagination Display Index Bug](real-world/frontend/pagination-index-bug.md)
- DevOps: [Docker Container Startup Failure](real-world/devops/docker-container-startup-failure.md)
- DevOps: [CI Build Environment Mismatch](real-world/devops/ci-build-environment-mismatch.md)

Each example identifies its problem, context, task, evidence, selected recipe, workflow, verification, result, and lessons learned.

## Use with Codex

You can paste a recipe's Copyable Instructions, point Codex at a recipe file, or combine a task recipe with stable project rules in `AGENTS.md`.

`AGENTS.md` is for persistent project constraints. A recipe is the task-specific workflow. Keep those roles separate. See [Using Agent Recipes with Codex](docs/using-with-codex.md).

## Use with Claude Code

Paste the Copyable Instructions or reference a readable Markdown recipe from the working project. The workflow does not depend on proprietary syntax. Keep permanent project instructions separate and require a final report of commands, results, unrun checks, and remaining risk.

See [Using Agent Recipes with Claude Code](docs/using-with-claude-code.md).

## Verification Philosophy

Agent output is a claim; a reproduced failure, focused test, build, runtime observation, or scoped diff is evidence. A recipe may be useful while its status remains Draft.

Verified status requires a reviewed, reproducible record naming the recipe revision, scenario, environment, commands, before/after evidence, and limitations. One successful run proves only that scenario—never a universal success rate or compatibility claim.

Read the [design principles](docs/design-principles.md) for the project's quality boundaries.

## Contributing

Contributions are welcome when they solve a real engineering problem with a distinct method and explicit evidence. Generic prompts, renamed duplicates, bulk unreviewed generation, SEO content, and unverifiable marketing claims are out of scope.

Start with [CONTRIBUTING.md](CONTRIBUTING.md), use the [recipe template](templates/recipe-template.md), and follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report unsafe guidance privately as described in [SECURITY.md](SECURITY.md).

## Roadmap

- **V0.1 — current:** 10 core recipes, five realistic examples, specification, and Codex/Claude Code usage guides.
- **V0.2 — planned:** more execution-backed examples and carefully reviewed community recipes.
- **V0.3 — exploratory:** a lightweight CLI for copying recipes into a project.
- **V0.4 — exploratory:** agent-native installation mechanisms.
- **V0.5 — exploratory:** community registry and discovery.

The roadmap is directional. V0.1 intentionally includes no CLI, website, backend, marketplace, orchestration, or automatic model invocation.

## License

[MIT](LICENSE)
