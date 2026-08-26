# Review a Git Diff

Review only the proposed change set for evidence-backed correctness, regression, security, performance, compatibility, and test risks.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use for a commit, branch diff, patch, or pull request with a defined base. This is a review recipe: do not modify the change unless separately asked. It is not a general repository audit.

## Goal

Produce a short, severity-ordered set of actionable findings that are introduced by the diff and demonstrably affect users, systems, maintainers, or verification.

## Inputs

- exact base and head revisions or patch;
- task intent and acceptance criteria;
- repository guidance and test commands;
- relevant runtime or compatibility context.

## Workflow

### 1. Freeze the review boundary

- **Do:** Confirm base/head, list changed files, and note generated, vendored, lock, migration, test, and configuration files. Read the requested behavior.
- **Avoid:** Reviewing unrelated pre-existing code as if the author introduced it.
- **Evidence:** Exact diff command/range and a file-level change map.

### 2. Understand the intended behavior

- **Do:** Summarize what each logical group of hunks is meant to change and map it to acceptance criteria.
- **Avoid:** Inferring correctness from names or comments without tracing behavior.
- **Evidence:** Intent-to-hunk map and unexplained or unnecessary changes.

### 3. Trace affected execution paths

- **Do:** Inspect surrounding code and direct callers/consumers where needed. Follow changed data, state, errors, and side effects across the touched boundary.
- **Avoid:** Expanding into a broad style or architecture review not caused by the patch.
- **Evidence:** Specific path and conditions under which each suspected issue occurs.

### 4. Challenge the change by risk class

- **Do:** Check correctness and state transitions; regression and compatibility; trust boundaries and data exposure; query/loop/I/O growth; concurrency and resource lifecycle; unnecessary scope; migrations/config defaults; and error behavior.
- **Avoid:** Listing generic security or performance possibilities without a reachable scenario.
- **Evidence:** For each candidate, triggering input/state, observed or logically inevitable result, and affected contract.

### 5. Audit tests as change evidence

- **Do:** Determine which behavior tests would fail without the production change. Look for missing cases, weakened assertions, excessive mocking, skipped tests, and snapshots updated without explanation.
- **Avoid:** Treating added test count as proof of coverage.
- **Evidence:** Acceptance/risk-to-test mapping and suspicious test modifications.

### 6. Validate candidates

- **Do:** Reproduce with a focused test or command when feasible; otherwise cite the exact code path and explain why the outcome follows. Check whether surrounding guards already prevent it.
- **Avoid:** Reporting a concern that depends on an impossible state or ignoring code outside the diff that resolves it.
- **Evidence:** Reproduction or tightly reasoned proof, plus uncertainty level.

### 7. Write only actionable findings

- **Do:** Sort by severity. Give a precise location, triggering conditions, impact, and correction direction. Merge findings with the same root cause.
- **Avoid:** Praise, summaries, nitpicks, speculative redesign, or fabricated issues in the findings list.
- **Evidence:** Each item would help the author make a concrete correctness or risk decision.

### 8. Report a clean review honestly

- **Do:** If no qualifying findings remain, say so and mention material verification gaps.
- **Avoid:** Inventing a low-value finding to make the review appear thorough.
- **Evidence:** Concise scope and checks reviewed.

## Guardrails

- Review only issues introduced or exposed by the defined change set; do not report unrelated legacy defects.
- Do not modify files, commit, or push during a review-only task.
- Do not report style preferences unless they create a concrete defect or violate an enforced repository rule.
- Every finding needs reachable triggering conditions and material impact.
- Do not claim a test was run or a bug reproduced when reasoning only from code.
- Treat deliberate test deletion, assertion weakening, or unexplained snapshot changes as risk signals, not automatic defects.
- Zero findings is acceptable; never manufacture review theater.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Review covered the requested patch | Record base/head and changed-file map | No omitted non-generated change without reason |
| Finding is introduced by the diff | Compare base behavior with head path | Issue is absent at base or newly reachable due to patch |
| Finding is reachable | Reproduce or trace input/state through guards | Concrete trigger reaches the faulty behavior |
| Impact is material | Identify violated contract or operational consequence | Correct severity and affected user/system |
| Test concern is real | Inspect whether test fails when behavior is removed or altered | Missing/weak evidence tied to a named risk |

## Completion Criteria

- [ ] Base, head, intent, and changed-file scope are explicit.
- [ ] Every logical hunk is understood or flagged as unnecessary/unexplained.
- [ ] Correctness, regression, security, performance, compatibility, scope, and test evidence were considered where relevant.
- [ ] Candidate issues were checked against surrounding guards and base behavior.
- [ ] Findings contain location, trigger, impact, evidence, and correction direction.
- [ ] Findings are severity-ordered and duplicate causes are merged.
- [ ] No unrelated, stylistic, speculative, or invented issue is reported.
- [ ] If no findings remain, verification gaps are stated without filler.

## Copyable Instructions

> Review only the supplied Git change set; do not edit files. Confirm the exact base/head and intended behavior, map logical hunks to that intent, and trace affected execution paths and consumers. Challenge the diff for correctness, regressions, security, performance, compatibility, unnecessary scope, migration/config behavior, and suspicious test changes. Validate each candidate with a focused reproduction when feasible or a precise reachable code path, and check that surrounding guards do not resolve it. Report only actionable issues introduced by the change. Sort findings by severity and include file/location, trigger, impact, evidence, and correction direction. Do not include style nitpicks or manufacture findings. If none qualify, say so and list material verification gaps.
>
> Change set: [base, head/patch, intent, criteria, and context]

## Example

**Synthetic but realistic example**

> Review the diff from main to feature/batch-delete. The change adds bulk deletion for project owners. Check authorization per selected project, partial failure semantics, transaction scope, query growth, API compatibility, and whether tests would catch mixed-owner input.
