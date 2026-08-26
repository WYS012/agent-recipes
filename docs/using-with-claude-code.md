# Using Agent Recipes with Claude Code

Agent Recipes uses vendor-neutral Markdown, so the basic workflow is the same: make a recipe available in the project context, provide the concrete task, and require the recipe's verification and completion criteria. No Claude-specific extension or configuration is required.

## Method 1: paste Copyable Instructions

Copy the selected recipe's **Copyable Instructions** and add task evidence:

> Review only the supplied Git change set; do not edit files. Follow the review workflow and report only evidence-backed findings in severity order.
>
> Change set: base `main`, head `feature/batch-delete`. Acceptance criteria: …

This is the most portable method and works well in an issue, terminal session, or chat where the recipe repository is not present.

## Method 2: reference the Markdown file

If the recipe file is inside the working project or otherwise available to the session, ask Claude Code to read it:

> Read `agent-recipes/recipes/testing/add-regression-test.md`.
>
> Apply its complete workflow, guardrails, verification, and completion criteria to the task below. Continue autonomously through the checks available in this repository. Do not claim checks you did not run.
>
> Task: [defect and reproduction]

Use a path that is valid from the project working directory. If you copied only one recipe, keep its links or also copy any referenced material you need.

## Method 3: keep project rules separate

Store long-lived repository expectations in the project-level instruction mechanism you have deliberately configured for Claude Code. Keep the recipe focused on the current task.

- Project rules answer: “What is always true in this codebase?”
- A recipe answers: “How should this kind of task be carried out and verified?”

Do not paste every recipe into a persistent instruction file. That creates conflicting task methods and makes the active workflow hard to identify. Instead, keep stable build commands, boundaries, and safety rules persistent, then select one recipe in the task message.

## A practical invocation

> Follow `agent-recipes/recipes/feature-development/implement-feature-with-minimal-changes.md`.
>
> Required behavior: add an optional `includeInactive` filter to the admin user list.
>
> Constraints: preserve the default response and API shape; do not change the shared filter library or schema. Run the focused endpoint tests and inspect the final diff. Continue until the recipe's completion criteria are met or a material product decision blocks progress.

## Evaluate the result

Require the final response to identify changed files, commands actually run, outcomes, unrun checks, assumptions, and residual risk. Inspect the diff and evidence yourself before merging.

Recipes do not authorize destructive commands, access to external systems, or exposure of private data. Keep secrets and unredacted production evidence out of instructions. Because this project has no Claude Code execution record in V0.1, recipes declare **Generic Coding Agents** rather than claiming product-specific verification.
