# Find Missing Edge Cases

Derive high-value missing cases from contracts, boundaries, state transitions, and failure models instead of generating random test inputs.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use to improve coverage around an existing behavior or change when the unknown is which cases matter. This is not a request to maximize test count or line coverage.

## Goal

Identify and prioritize distinct cases that can reveal realistic faults, then add a minimal set of tests with clear oracles.

## Inputs

- target API, component, workflow, or diff;
- stated and inferred contracts;
- existing tests and known incidents;
- data constraints, state model, permissions, concurrency, and external boundaries.

## Workflow

### 1. Model the contract surface

- **Do:** Enumerate inputs, outputs, preconditions, postconditions, invariants, side effects, and external dependencies. Distinguish documented behavior from implementation accidents.
- **Avoid:** Starting from unexecuted lines and inventing inputs solely to cover them.
- **Evidence:** A compact contract model and ambiguous behaviors needing a decision.

### 2. Build an edge-case matrix

- **Do:** Examine relevant dimensions: numeric/size/time boundaries; empty, missing, null, and duplicate values; valid and invalid state transitions; malformed or partial input; error and timeout paths; permissions and ownership; concurrency, retries, and idempotency; encoding, locale, and serialization.
- **Avoid:** Applying every dimension mechanically where it has no causal connection.
- **Evidence:** Candidate cases with the boundary or failure mechanism each targets.

### 3. Compare with existing coverage

- **Do:** Map current tests to the matrix by behavior, not method name. Identify equivalence classes and cases already covered indirectly.
- **Avoid:** Counting test files or coverage percentage as proof that a boundary is tested.
- **Evidence:** Coverage map with genuinely missing cells and redundant candidates removed.

### 4. Rank by fault value

- **Do:** Score candidates using impact, likelihood, change exposure, detectability elsewhere, and test determinism/cost. Favor boundaries adjacent to recent code changes or irreversible side effects.
- **Avoid:** Treating all combinations as equally valuable or producing a combinatorial suite.
- **Evidence:** Prioritized shortlist and reasons lower-value cases are deferred.

### 5. Define an oracle before the test

- **Do:** State exact output, state transition, side effect, error, authorization result, or invariant for each selected case.
- **Avoid:** Adding cases whose expected behavior is unknown and silently choosing whatever the code currently does.
- **Evidence:** Reviewable case table: setup, action, oracle, failure prevented.

### 6. Implement minimally distinct tests

- **Do:** Reuse fixtures carefully, use parameterization only when cases share setup and oracle shape, and keep a separate test when failure meaning differs.
- **Avoid:** One giant parameter table whose rows obscure state or permission semantics.
- **Evidence:** Each test maps to a unique risk or equivalence-class boundary.

### 7. Challenge and run the suite

- **Do:** Verify selected tests fail under a plausible fault when practical, run focused and affected suites, and check determinism/cleanup for timing or concurrency cases.
- **Avoid:** Keeping tests that cannot fail under a meaningful implementation error.
- **Evidence:** Results plus a residual-risk list of important but impractical cases.

## Guardrails

- Do not generate a Cartesian product of inputs without a risk model.
- Do not infer desired behavior from current output when the contract is ambiguous; surface the decision.
- Do not chase line coverage at the expense of stable behavioral oracles.
- Do not add concurrency tests based on uncontrolled sleeps or permission tests that bypass the real authorization boundary.
- Keep malformed-input cases safe: no live service abuse or unbounded resource use.
- Consolidate equivalent cases, but do not merge cases with different failure meaning merely to reduce file count.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Analysis is systematic | Review contract and applicable matrix dimensions | No relevant boundary category omitted without reason |
| Cases are truly missing | Map existing behavior tests to candidates | Selected case has no equivalent oracle already present |
| Tests have fault value | Introduce/reason about plausible faults | Each selected test detects a named failure mechanism |
| Oracles are legitimate | Trace to requirement, invariant, or explicit decision | Expected result is not copied blindly from implementation |
| Added suite remains maintainable | Run focused/affected tests and inspect parametrization | Deterministic, isolated results with readable failure identity |

## Completion Criteria

- [ ] The contract model includes inputs, states, effects, failures, and relevant external boundaries.
- [ ] Applicable dimensions were considered across boundary, nullability, transitions, errors, permissions, concurrency, and malformed input.
- [ ] Existing coverage was mapped by behavior and equivalent candidates removed.
- [ ] Selected cases are prioritized by concrete risk rather than quantity.
- [ ] Every test has an independent oracle and named fault it can detect.
- [ ] Focused and affected suites pass with isolation and determinism checked.
- [ ] Deferred high-value cases and ambiguous contracts are reported explicitly.

## Copyable Instructions

> Find high-value missing edge cases for the target below. Model its contracts, inputs, outputs, states, side effects, failures, permissions, and external boundaries. Systematically consider applicable boundaries, missing/null/duplicate values, state transitions, malformed input, error paths, concurrency/retries/idempotency, authorization, encoding, and serialization. Map existing tests by behavior, remove equivalent candidates, and rank the remainder by impact, likelihood, change exposure, detectability, and test cost. Define a legitimate oracle before writing each selected test. Avoid random generation, coverage theater, combinatorial explosion, and uncontrolled sleeps. Run focused and affected checks, then report the matrix, priorities, tests/results, ambiguous contracts, and deferred residual risks.
>
> Target: [component or diff, contracts, known risks, and constraints]

## Example

**Synthetic but realistic example**

> Review edge coverage for an invitation acceptance flow. Consider expiry at the exact boundary, already-used tokens, owner versus invited user, duplicate requests, malformed tokens, transaction failure, and two concurrent accepts; prioritize rather than testing every combination.
