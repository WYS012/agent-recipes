# Using Agent Recipes with Codex

Recipes are ordinary Markdown workflows. They do not require installation, a plugin, or agent-specific syntax. Start Codex in the repository that contains the code to change and make the chosen recipe available in that workspace or paste its instructions.

## Method 1: copy the instructions

Open a recipe, copy its **Copyable Instructions**, and append your concrete task and evidence.

> Fix the bug described below by following the supplied workflow. Continue autonomously until the available verification is complete. Report the root cause, changed files, commands and results, and any check that could not run.
>
> Bug: POST /invoices returns 500 when discountCode is omitted. Expected an invoice with no discount. Reproduction: …

This works well when you want the recipe to travel with an issue or one-off task. Include real acceptance criteria and reproduction data; the recipe does not replace them.

## Method 2: point Codex to a recipe file

When this repository or a copied recipe is available to Codex, use a short instruction:

> Read `recipes/debugging/fix-a-bug.md`.
>
> Follow its workflow, guardrails, verification, and completion criteria for the task below. Continue autonomously until verification is complete. If a check cannot run, state why and what remains unverified.
>
> Task: [bug report and evidence]

Referencing the file keeps the task message concise and makes later recipe improvements reusable. Confirm the path is readable from the working directory.

## Method 3: combine a recipe with AGENTS.md

Use `AGENTS.md` for stable project rules such as build commands, architectural boundaries, dependency policy, and safety constraints. Use a recipe for the method specific to the current task.

| AGENTS.md | Recipe |
|---|---|
| Persistent repository guidance | Selected per task |
| Project conventions and commands | Investigation or implementation workflow |
| Rules that should apply repeatedly | Task-specific evidence and completion criteria |
| Maintained with the codebase | Referenced or pasted for the task |

Copy and adapt [the AGENTS.md template](../templates/AGENTS.md) at the root of your project. Then invoke a recipe normally:

> Follow `agent-recipes/recipes/review/review-git-diff.md` for the current diff. Apply all active AGENTS.md rules. Review only; do not modify files.

Codex supports layered `AGENTS.md` guidance from project root toward the working directory, with nearer guidance taking precedence. Keep the stable rules concise and put specialized overrides near the code they govern. See the [official Codex AGENTS.md documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md) for current discovery and precedence behavior.

## Provide useful task context

Whichever method you use, include:

- the observable task and expected behavior;
- reproduction, logs, diff, or requirements;
- relevant commands and environment constraints;
- explicit out-of-scope areas;
- permissions or operations that require your approval.

Do not paste secrets or unredacted production data. A recipe guides reasoning and verification; it does not grant access or override repository permissions.

## Read the final report as evidence

Ask Codex to distinguish:

- checks actually run and their results;
- checks that failed;
- checks not run and why;
- assumptions and residual risk;
- final changed-file scope.

The recipe remains **Draft** unless this repository contains a reviewed verification record. A successful run in your project is useful local evidence but does not automatically verify the recipe for every environment.
