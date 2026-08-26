# Project Agent Rules

Use this template for stable repository-wide constraints. Keep task-specific procedures in a recipe.

## Scope

- Make the smallest coherent change that satisfies the task.
- Do not modify unrelated files or public APIs without explicit justification.
- Preserve established naming, formatting, and architecture conventions.

## Safety

- Never expose or commit secrets, tokens, personal data, or production records.
- Do not delete, skip, or weaken a failing test merely to obtain a passing run.
- Do not add a dependency unless the task requires it and the tradeoff is documented.

## Verification

- Run the narrowest relevant checks first, then broader checks when reasonable.
- Inspect the final diff for accidental changes.
- Report commands actually run and their results; distinguish unrun checks from failures.

## Task workflow

For each task, select an applicable recipe from the Agent Recipes repository and follow its workflow and completion criteria.
