# Contributing

Contributions should make engineering work more reliable, not merely add more prompts. Start with a recipe proposal for substantial additions so scope and overlap can be discussed before writing.

## What we accept

- workflows for real engineering problems;
- methods meaningfully distinct from existing recipes;
- task-specific phases and guardrails;
- explicit verification and completion criteria;
- sanitized evidence or a clearly labeled realistic example;
- focused improvements to clarity, safety, or correctness.

## What we reject

- generic prompts or prompt collections;
- duplicate recipes with renamed phases;
- bulk AI-generated submissions without careful human review;
- affiliate content, SEO filler, or marketing claims;
- invented benchmarks, compatibility, users, incidents, or success rates;
- instructions that pass by deleting, skipping, or weakening tests.

## Proposing a recipe

1. Search existing recipes and issues.
2. Open a Recipe proposal explaining the problem and methodological gap.
3. Use [the recipe template](templates/recipe-template.md) and [specification](docs/recipe-spec.md).
4. Submit one recipe or one tightly related example per pull request.
5. Describe review performed and execution evidence separately.

## Recipe contribution checklist

- [ ] The title names a recognizable task.
- [ ] When to Use defines both fit and exclusions.
- [ ] Inputs are obtainable and missing-input behavior is clear.
- [ ] Workflow phases contain actions, constraints, and evidence.
- [ ] Guardrails address this task's characteristic risks.
- [ ] Verification maps claims to checks.
- [ ] Completion criteria are observable.
- [ ] Copyable Instructions work without proprietary syntax.
- [ ] The example is small and its provenance is labeled.
- [ ] Status and Works With contain no unsupported claim.
- [ ] Links and Markdown were checked.

## Status changes

Draft is the expected status for unexecuted work. A change to Verified requires the verification record described in the specification and maintainer review. One successful scenario does not prove universal compatibility.

## Style

Use direct language and concrete verbs. Prefer an exact observation over adjectives such as robust or comprehensive. Keep shared principles in documentation, but do not copy generic guardrails into every recipe.

By participating, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Report security-sensitive problems according to [SECURITY.md](SECURITY.md).
