# Fix a Bug

Turn a reproducible defect into a root-cause fix with a regression test and scoped evidence.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use for a concrete behavior that is wrong and can be observed in a development or test environment. If the only evidence is distributed production telemetry, start with [Debug from Production Logs](debug-from-production-logs.md). If behavior changed after a known-good revision, use [Find a Regression](find-a-regression.md).

## Goal

Explain why the defect occurs, correct the cause with the smallest coherent change, and leave an automated check that fails for the original behavior.

## Inputs

- bug report and expected behavior;
- reproduction steps, failing test, error, or sample input;
- relevant environment and version information;
- acceptance constraints, especially compatibility requirements.

If no reproduction exists, make creating the smallest reliable reproduction the first deliverable. Do not edit production code merely to “see if it helps.”

## Workflow

### 1. Define the failure precisely

- **Do:** Translate the report into expected versus actual behavior. Record the exact input, state, environment, and observation.
- **Avoid:** Broad labels such as “login is broken” or assumptions that the reporter's suspected cause is correct.
- **Evidence:** A falsifiable failure statement and a list of unknowns that could change the diagnosis.

### 2. Reproduce before changing behavior

- **Do:** Run the narrowest existing test or manual path that exposes the defect. Reduce noisy inputs while preserving the failure.
- **Avoid:** Treating a stack trace alone as proof that the reported scenario was reproduced.
- **Evidence:** A command or procedure with the failing output. If reproduction is blocked, document the blocker and use an isolated characterization test only when it represents the reported path.

### 3. Trace from symptom to cause

- **Do:** Follow data and control flow backward from the first incorrect observable value. Compare the failing path with a working neighboring path. Test competing explanations.
- **Avoid:** Stopping at the line that throws when an earlier invalid state caused it; adding catches, defaults, or retries without explaining that state.
- **Evidence:** A causal chain connecting input or state to the symptom, plus at least one observation that rules out a plausible alternative.

### 4. Design the narrow fix

- **Do:** Identify the invariant that was violated and the smallest boundary where it should be restored. List files expected to change before editing.
- **Avoid:** Opportunistic cleanup, public API changes, dependency additions, or broad defensive code unrelated to the reproduced path.
- **Evidence:** A short fix rationale that predicts how the reproduction result will change.

### 5. Capture the defect in a regression test

- **Do:** Add or tighten a test at the lowest stable level that exercises the causal behavior. Demonstrate that it fails against the defective implementation when feasible.
- **Avoid:** Asserting implementation details that make harmless refactoring fail, or weakening an existing assertion.
- **Evidence:** Before-fix failure and the reason it corresponds to the bug. If the old state cannot safely be run, explain the limitation.

### 6. Implement and challenge the fix

- **Do:** Apply the narrow change, rerun the reproduction, and probe adjacent inputs that share the changed branch.
- **Avoid:** Expanding the patch when an adjacent issue is merely discovered; report it separately unless it blocks correctness.
- **Evidence:** Passing regression test, corrected original observation, and results for relevant neighbor cases.

### 7. Inspect the final change

- **Do:** Review the diff for unrelated edits, accidental formatting, debug output, test weakening, and mismatch between the causal explanation and code.
- **Avoid:** Declaring success based only on a broad suite that may not exercise the defect.
- **Evidence:** Focused tests, reasonable broader checks, and a final changed-file list.

## Guardrails

- Do not patch the symptom when the invalid state can be corrected at its source.
- Do not delete, skip, loosen, or rewrite a failing test merely to make it pass.
- Do not change an API contract unless the defect is in that contract and the impact is explicit.
- Do not introduce speculative null checks, retries, or exception swallowing without a reproduced need.
- Keep newly discovered, unrelated defects out of the patch and report them separately.
- Never claim reproduction or a passing check that was not actually observed.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| The original defect existed | Run the minimal reproduction on the defective state | Expected/actual mismatch or specific failure |
| The explanation is causal | Observe or instrument the proposed causal boundary; challenge an alternative | Evidence changes as the hypothesis predicts |
| The fix corrects the report | Repeat the identical reproduction | Expected behavior with no original failure |
| The defect stays fixed | Run the new regression test | Test passes after having failed for the defective behavior |
| Nearby behavior remains intact | Run affected module tests and selected boundary cases | No new failures |
| Scope is coherent | Inspect the final diff and status | Only explained source, test, and necessary support files changed |

## Completion Criteria

- [ ] Expected and actual behavior are stated precisely.
- [ ] The original defect is reproduced, or the reproduction limitation is explicit.
- [ ] A causal chain explains the failure and is supported by observations.
- [ ] The patch addresses that cause without unrelated work.
- [ ] A regression test represents the original failure and passes after the fix.
- [ ] Focused and reasonable broader checks have recorded results.
- [ ] The final diff contains no debug artifacts, weakened tests, or unexplained files.

## Copyable Instructions

> Fix the bug described below by following this recipe. First define and reproduce the exact expected/actual mismatch. Trace the first incorrect state to its root cause and test competing explanations before editing. Make the smallest coherent fix, add a regression test that demonstrates the defective behavior when feasible, and run focused plus reasonable broader checks. Do not modify unrelated code or weaken tests. Continue autonomously until verification is complete, then report the causal explanation, changed files, commands and results, and anything that could not be verified.
>
> Bug: [report, reproduction, expected behavior, and constraints]

## Example

**Synthetic but realistic example**

> The invoice endpoint returns 500 when an optional discount code is absent. Expected: an invoice with no discount. Reproduce with the supplied request, identify where absence becomes invalid state, fix the cause without changing the response schema, and add a regression test.
