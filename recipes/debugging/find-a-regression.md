# Find a Regression

Locate the smallest change range that turned known-good behavior into known-bad behavior, then correct the behavioral change without reverting unrelated work.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when the same scenario worked in an identifiable earlier revision, release, artifact, or environment. If no good state can be established, use [Fix a Bug](fix-a-bug.md). This recipe assumes revision testing is safe and authorized; database migrations or destructive tests require an isolated copy.

## Goal

Define a stable good/bad oracle, narrow the regression interval efficiently, explain the exact behavioral change, and add protection against recurrence.

## Inputs

- scenario that distinguishes working from broken behavior;
- a known or suspected good revision and a known bad revision;
- repository history and build instructions;
- environment, data, flags, schema, and dependency context for both states.

If “good” and “bad” differ in environment as well as code, treat environment parity as a hypothesis to resolve before bisecting commits.

## Workflow

### 1. Define a binary behavior oracle

- **Do:** Create one repeatable command or procedure whose result is Good, Bad, or Skip/Unknown. Pin input data and expected output.
- **Avoid:** Using subjective visual impressions or a flaky broad suite as the only oracle.
- **Evidence:** Repeated results on the candidate good and bad endpoints, including runtime and failure signature.

### 2. Prove the endpoints are comparable

- **Do:** Record toolchain, dependencies, flags, schema, fixtures, and external service assumptions. Test the good code with the bad environment, or vice versa, when environment drift is plausible.
- **Avoid:** Attributing behavior to source history while silently changing data or configuration.
- **Evidence:** A comparison matrix identifying controlled variables and remaining confounders.

### 3. Inspect history for search hazards

- **Do:** Note merges, renames, generated files, build-breaking revisions, migrations, and dependency-lock changes. Choose first-parent or full-history traversal deliberately.
- **Avoid:** Reading commit messages as proof of causality or testing revisions that can damage shared state.
- **Evidence:** A safe search range and a documented classification rule for untestable revisions.

### 4. Narrow the range

- **Do:** Use binary search or equivalent revision sampling with the stable oracle. Record revision, result, environment, and evidence for every tested point. Re-test surprising transitions.
- **Avoid:** Guessing the culprit from author, file name, or commit title and stopping the search.
- **Evidence:** Adjacent or minimal known-good and known-bad boundaries, plus a log of skipped revisions.

### 5. Identify the behavioral change

- **Do:** Diff the boundary, trace the changed code path, and determine which semantic change alters the oracle. Separate causal hunks from changes merely shipped in the same commit.
- **Avoid:** Automatically reverting the entire culprit commit, especially when it contains valid behavior or migrations.
- **Evidence:** A causal explanation linking a particular change to the Good→Bad transition and an observation that exercises that link.

### 6. Choose forward fix or targeted revert

- **Do:** Preserve the intended purpose of the original change where possible. Assess API, data, configuration, and rollout compatibility.
- **Avoid:** Restoring the old output by breaking the feature that motivated the change.
- **Evidence:** A patch plan naming the intended behavior on both the regression scenario and the original change's scenario.

### 7. Lock the boundary with tests

- **Do:** Add a regression test for the lost behavior and retain or add coverage for the original change's valid intent. Run both on the corrected state.
- **Avoid:** Testing only the old scenario and silently undoing a legitimate new requirement.
- **Evidence:** Tests representing both sides of the compatibility decision.

### 8. Verify across the range's affected surface

- **Do:** Run focused checks, impacted module tests, and build/static checks appropriate to the boundary diff. Inspect the final patch independently of the culprit diff.
- **Avoid:** Treating a successful bisect as verification of the fix.
- **Evidence:** Recorded results and a final statement of environment variables held constant.

## Guardrails

- Never run unknown historical revisions against production or shared mutable data.
- Do not classify a build failure as Bad unless the regression oracle specifically concerns the build.
- Do not blame a commit from message or authorship; require Good/Bad boundary evidence.
- Preserve the legitimate intent of the causal change, or document why a targeted revert is necessary.
- Do not rewrite or force-push history as part of diagnosis.
- Record skipped revisions and environmental confounders; do not hide them to produce a neat boundary.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| The behavior regressed | Run the same oracle at controlled good and bad endpoints | Stable opposite outcomes |
| The interval is minimal enough | Search the range and retest boundary revisions | Adjacent boundary or explained skips |
| The identified hunk is causal | Exercise the changed semantic path or apply an isolated test patch | Oracle changes as predicted |
| The fix preserves intended new behavior | Run regression and original-intent tests | Both pass |
| Environment drift is not the hidden cause | Compare recorded toolchain, flags, schema, data, and dependencies | Controlled parity or a revised conclusion |

## Completion Criteria

- [ ] A repeatable Good/Bad/Skip oracle is recorded.
- [ ] Known-good and known-bad endpoints were verified under comparable conditions.
- [ ] The search log identifies tested and skipped revisions.
- [ ] A minimal useful boundary was found without unsafe historical execution.
- [ ] The causal code or configuration change is distinguished from neighboring hunks.
- [ ] The fix preserves both the lost behavior and valid intent of the original change.
- [ ] Regression and affected-surface checks pass with recorded results.
- [ ] No history rewrite or unrelated revert is included.

## Copyable Instructions

> Find and fix the regression described below. First build a repeatable Good/Bad/Skip oracle and verify known-good and known-bad endpoints under comparable environment, data, schema, dependency, and flag conditions. Inspect history hazards, then narrow the revision range systematically and record every result. Identify the exact semantic change that causes the transition; do not blame a commit from its message or revert unrelated hunks. Preserve the original change's valid intent, add tests for both the lost behavior and that intent, and run affected checks. Continue autonomously until verification is complete, then report the boundary, search log, causal explanation, patch, commands and results, skipped revisions, and remaining confounders.
>
> Regression: [scenario, good revision, bad revision, environment, and constraints]

## Example

**Synthetic but realistic example**

> CSV exports included zero-value rows in release 2.4 but omit them in 2.5. Build a stable fixture and output comparison, confirm dependency and flag parity, narrow the source range, and preserve the newer export ordering while restoring zero-value rows.
