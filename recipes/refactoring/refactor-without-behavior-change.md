# Refactor Without Behavior Change

Improve internal structure while proving that observable contracts and important side effects remain invariant.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when the explicit goal is structural improvement with no intended functional change. Do not use this recipe to hide a feature, bug fix, API migration, or dependency upgrade inside a refactor.

## Goal

Reach a named structural outcome through reversible steps while preserving defined behavioral invariants.

## Inputs

- refactoring target and concrete structural motivation;
- affected public and internal contracts;
- existing tests and known behavior;
- performance, ordering, side-effect, compatibility, and serialization constraints.

## Workflow

### 1. Name the structural outcome

- **Do:** State what becomes simpler or safer to change, and how that will be visible in the structure.
- **Avoid:** Goals such as “clean up” or “make elegant” with no stopping condition.
- **Evidence:** A bounded target and explicit non-goals.

### 2. Inventory behavioral invariants

- **Do:** List return values, errors, side effects, ordering, timing-sensitive contracts, API shapes, persistence, logs/events relied upon, and resource use that must remain stable.
- **Avoid:** Equating “tests currently pass” with a complete behavioral contract.
- **Evidence:** An invariant ledger with a check or characterization method for each important item.

### 3. Establish the baseline

- **Do:** Run focused and affected tests, capture representative outputs/contracts, and add characterization tests only for behavior that must be preserved.
- **Avoid:** Freezing accidental implementation details without deciding they are part of the contract.
- **Evidence:** Baseline command results and snapshots/measurements where appropriate.

### 4. Plan reversible transformations

- **Do:** Split the work into moves that can pass verification independently: extract, rename, relocate, consolidate, or replace one seam at a time.
- **Avoid:** A flag-day rewrite that makes behavioral drift hard to localize.
- **Evidence:** An ordered transformation list with an invariant risk for each step.

### 5. Refactor incrementally

- **Do:** Apply one structural move, inspect its diff, and rerun the narrow checks most sensitive to it. Keep public seams stable or use temporary adapters when needed.
- **Avoid:** Adding new behavior or “fixing” surprising output during the refactor.
- **Evidence:** Passing checkpoints that identify the exact step if behavior changes.

### 6. Compare behavior, not just tests

- **Do:** Re-run contract, serialization, ordering, side-effect, and performance checks represented in the invariant ledger. Compare baseline with final observation.
- **Avoid:** Relying solely on line coverage or compilation.
- **Evidence:** Invariant-by-invariant before/after comparison and explained measurement tolerance.

### 7. Remove scaffolding and audit scope

- **Do:** Remove temporary adapters/tests that have no lasting value, inspect unused paths, and review the final diff for accidental feature changes.
- **Avoid:** Leaving dual implementations or toggles without a migration purpose.
- **Evidence:** Final structure matches the named outcome and every semantic-looking change is explained as invariant-preserving.

## Guardrails

- Do not introduce, fix, or redefine product behavior in the same change; open separate work if baseline behavior is wrong.
- Do not rewrite tests to match changed output unless that output was explicitly classified as non-contractual.
- Preserve public APIs, serialized shapes, error types, ordering, and side effects listed as invariants.
- Do not replace clear local code with an abstraction whose only consumer is hypothetical.
- Stop and re-baseline if a transformation reveals an undocumented but relied-upon behavior.
- Prefer reversible, reviewable steps over a one-shot rewrite.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Baseline is known | Run tests and capture invariant observations before editing | Recorded passing/failing baseline and representative outputs |
| Behavior is unchanged | Repeat every invariant check after each risky step and at end | Equivalent outcomes within stated tolerance |
| Structure improved as intended | Compare final code with the named structural outcome | Target seam is simpler without speculative surface |
| No feature slipped in | Review semantic diff and acceptance-facing outputs | No new branch, output, API, or side effect without explanation |
| Temporary migration code is gone | Search for adapters, toggles, duplicate paths, and unused symbols | Only intentional lasting structure remains |

## Completion Criteria

- [ ] The structural goal and non-goals have a clear stopping condition.
- [ ] Important behavioral invariants are listed beyond existing test names.
- [ ] A baseline was recorded before transformations.
- [ ] Refactoring proceeded through independently verified steps.
- [ ] Before/after comparison covers contracts, side effects, ordering, and relevant resource behavior.
- [ ] No product behavior, API, or test expectation changed silently.
- [ ] Temporary scaffolding and accidental scope were removed.

## Copyable Instructions

> Refactor the target below without changing behavior. First define a bounded structural outcome and inventory observable invariants, including outputs, errors, side effects, ordering, API/serialization contracts, and relevant performance constraints. Record a baseline and add characterization only where needed. Plan reversible transformations, apply one at a time, and rerun the checks most sensitive to each step. Do not add features, fix baseline behavior, or rewrite expectations to fit drift. Compare every invariant before and after, remove temporary scaffolding, and audit the semantic diff. Continue through verification, then report the structural result, invariant ledger, checkpoints, commands/results, and any behavior that could not be compared.
>
> Refactor target: [scope, motivation, contracts, and constraints]

## Example

**Synthetic but realistic example**

> Extract invoice total calculation from a controller into the existing domain service. Preserve response JSON, rounding, validation errors, emitted audit event, and query count. Do not add discount behavior.
