# Add a Regression Test

Create a stable test that demonstrably fails for a specific defect and passes only when the faulty behavior is corrected.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when a known defect needs durable coverage, whether or not the production fix is part of the same task. Use [Find Missing Edge Cases](find-missing-edge-cases.md) when no specific defect is known.

## Goal

Encode the defect's observable contract at the lowest reliable boundary and prove the test's sensitivity with before-fix failure and after-fix success.

## Inputs

- defect description and expected/actual behavior;
- minimal reproduction and defective revision or implementation;
- test commands and local conventions;
- fix revision, if already available.

## Workflow

### 1. Extract the regression contract

- **Do:** Identify the exact input, precondition, action, and observable outcome that distinguishes defective from correct behavior.
- **Avoid:** Copying a bug report into a test name without isolating its assertion.
- **Evidence:** A one-sentence contract whose violation is visible to a caller or meaningful boundary.

### 2. Select the test boundary

- **Do:** Choose the lowest stable layer that includes the faulty interaction. Escalate to integration or end-to-end scope when serialization, transactions, framework wiring, timing, or multiple components are essential.
- **Avoid:** Unit-mocking away the mechanism that made the defect possible.
- **Evidence:** Boundary choice with the causal behavior it includes and irrelevant dependencies it excludes.

### 3. Make the fixture discriminate

- **Do:** Use the smallest data that triggers the defect and include a neighboring control case if it proves the trigger matters. Control clock, randomness, locale, and asynchronous completion where relevant.
- **Avoid:** Large fixtures whose unrelated values can make the test pass.
- **Evidence:** A fixture-to-trigger explanation.

### 4. Demonstrate red on the defective state

- **Do:** Run the new test against the defective implementation. Confirm the failure message and value correspond to the reported defect.
- **Avoid:** Counting compilation errors, missing fixtures, or unrelated exceptions as a valid red phase.
- **Evidence:** Command and focused failure output showing the regression contract is violated.

### 5. Demonstrate sensitivity

- **Do:** Check that a plausible incorrect implementation still fails, or temporarily reverse the relevant fix when safe. Ensure the assertion would not pass without executing the target behavior.
- **Avoid:** Tautological mocks, snapshots dominated by noise, and assertions such as merely “not null.”
- **Evidence:** A mutation or reasoning trace showing what defect the assertion detects.

### 6. Demonstrate green on the corrected state

- **Do:** Apply or restore the actual fix and run the identical test command. Repeat it when flakiness is plausible.
- **Avoid:** Changing both test input and assertion between red and green.
- **Evidence:** Passing result attributable to corrected behavior.

### 7. Fit the suite

- **Do:** Run neighboring tests, check isolation and cleanup, use clear naming, and verify useful failure output.
- **Avoid:** Introducing order dependence, real network access, shared persistent data, or avoidable delay.
- **Evidence:** Stable focused/affected suite runs and a diff containing only relevant test/support changes.

## Guardrails

- Before-fix failure must be the defect, not a broken test harness.
- Do not modify production behavior merely to make it easier to test unless the design change is independently justified.
- Do not assert private call sequences when the defect concerns an observable result.
- Do not replace a precise assertion with a broad snapshot that hides the causal field.
- Do not use sleeps to coordinate concurrency when deterministic primitives are available.
- Do not remove a control case if it is what proves the trigger is specific.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Test represents the defect | Run on defective state | Focused assertion fails with the reported mismatch |
| Test is not failing accidentally | Inspect setup and failure; run neighboring control | Harness works and only regression condition differs |
| Test detects the relevant fault | Mutate/reverse causal behavior when safe | Assertion fails for a plausible recurrence |
| Correct behavior passes | Run identical command on fixed state | Focused test passes |
| Test is suite-safe | Repeat when needed and run affected tests | No order, cleanup, timing, or external dependency issue |

## Completion Criteria

- [ ] The regression contract names input, precondition, action, and observable outcome.
- [ ] Test scope includes the causal interaction without irrelevant breadth.
- [ ] Fixture and assertion discriminate the defect from a control case where useful.
- [ ] The test failed for the defective behavior with the expected message.
- [ ] The unchanged test passes for the corrected behavior.
- [ ] Flakiness, isolation, cleanup, and failure diagnostics were checked.
- [ ] No production change or broad snapshot exists solely for test convenience.

## Copyable Instructions

> Add a regression test for the defect below. Extract the observable regression contract, choose the lowest stable boundary that still includes the causal interaction, and build a minimal discriminating fixture. Run the new test against the defective state and prove its failure is the reported behavior, not harness breakage. Demonstrate that the assertion is sensitive to a plausible recurrence, then run the identical test on the corrected state. Do not weaken assertions, mock away the defect, depend on sleeps or real services, or change production code solely for test convenience. Check suite isolation and report the boundary rationale, exact red/green commands and results, changed files, and any limitation preventing a true before-fix run.
>
> Defect: [reproduction, expected/actual behavior, defective/fixed revisions]

## Example

**Synthetic but realistic example**

> A money formatter rounds 1.005 down under one code path. Add a test that fails on the defective implementation and passes after the decimal rounding fix; include 1.004 as a control and avoid locale dependence.
