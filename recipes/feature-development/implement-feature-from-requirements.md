# Implement a Feature from Requirements

Convert requirements into acceptance-backed behavior that fits the existing architecture and conventions.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when a feature request describes user or system behavior but does not prescribe a complete implementation. Use [Implement a Feature with Minimal Changes](implement-feature-with-minimal-changes.md) when limiting file and integration surface is the dominant constraint.

## Goal

Deliver the requested behavior with traceability from requirement to code and verification, while resolving ambiguity explicitly and avoiding speculative scope.

## Inputs

- requirements or user story;
- acceptance criteria, examples, and out-of-scope statements;
- compatibility, security, performance, and rollout constraints;
- relevant product or domain vocabulary.

## Workflow

### 1. Normalize the requirements

- **Do:** Extract actors, triggers, inputs, outcomes, error behavior, permissions, and constraints. Separate explicit requirements from assumptions.
- **Avoid:** Filling material product gaps with an arbitrary implementation choice.
- **Evidence:** A requirement table with testable statements, open questions, and out-of-scope items.

### 2. Inspect the current product path

- **Do:** Trace the nearest existing flow from entry point through domain and persistence/UI boundaries. Read local conventions and tests.
- **Avoid:** Designing a parallel architecture before understanding the one already used.
- **Evidence:** A concise map of relevant components and where current behavior diverges from the request.

### 3. Find and evaluate analogous behavior

- **Do:** Locate one or two similar implementations and identify patterns worth reusing as well as differences that prevent copying.
- **Avoid:** Cargo-culting a neighboring feature with different authorization, lifecycle, or error semantics.
- **Evidence:** Chosen conventions and rejected analogies with reasons.

### 4. Turn requirements into acceptance cases

- **Do:** Define happy path, validation/error paths, authorization, boundaries, and lifecycle cases. Map every explicit requirement to at least one check.
- **Avoid:** Treating a list of implementation tasks as acceptance criteria.
- **Evidence:** A requirement-to-test matrix with observable outcomes.

### 5. Choose the integration design

- **Do:** Select the smallest design consistent with existing boundaries. Identify API/schema/config changes, compatibility impact, and rollout needs before coding.
- **Avoid:** Adding extension points for hypothetical future features.
- **Evidence:** Changed-file forecast, interface decisions, migration notes, and resolved blockers.

### 6. Implement in testable slices

- **Do:** Build the thinnest end-to-end behavior first, then add validation and edge cases. Test each slice at its stable boundary.
- **Avoid:** Completing every layer in isolation before proving they connect.
- **Evidence:** Incremental passing cases tied to the acceptance matrix.

### 7. Verify behavior and integration

- **Do:** Run focused tests, affected suites, build/static checks, and a realistic end-to-end or manual path when available. Inspect errors and permissions as carefully as the happy path.
- **Avoid:** Claiming acceptance from compilation alone.
- **Evidence:** Completed matrix, commands/results, and observable outputs.

### 8. Review scope and operational impact

- **Do:** Inspect the diff for unrelated cleanup, undocumented behavior, generated artifacts, configuration defaults, and rollback concerns.
- **Avoid:** Hiding unresolved requirements in TODO comments.
- **Evidence:** Final scope summary and explicit limitations or follow-up decisions.

## Guardrails

- Do not invent product behavior for a material ambiguity; surface the decision and proceed only with a low-risk, reversible assumption when appropriate.
- Do not copy a similar feature without comparing permissions, lifecycle, data ownership, and failure semantics.
- Do not add schema, API, or dependency surface unless a mapped requirement needs it.
- Preserve backward compatibility unless the requirements explicitly authorize a break and its impact is addressed.
- Never turn an unimplemented acceptance case into an undocumented TODO.
- Keep speculative extensibility outside the change.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Requirements are implemented | Execute each acceptance case | Requirement-to-test matrix has no unexplained gap |
| The feature fits existing paths | Exercise the real integration boundary | Expected data and control flow across components |
| Invalid and unauthorized use is handled | Run validation, permission, and failure cases | Specified errors with no unintended state change |
| Existing behavior remains compatible | Run affected suites and contract/schema checks | No unexplained regression or interface break |
| Scope stayed intentional | Compare final diff with file forecast | Deviations are necessary and explained |

## Completion Criteria

- [ ] Explicit requirements, assumptions, exclusions, and open decisions are recorded.
- [ ] Existing architecture and analogous behavior informed the design.
- [ ] Every requirement maps to observable acceptance evidence.
- [ ] Integration, error, authorization, and boundary behavior are covered as applicable.
- [ ] Compatibility and rollout implications are addressed.
- [ ] Focused, affected, and build checks have recorded results.
- [ ] The final diff contains no speculative or unrelated changes.

## Copyable Instructions

> Implement the feature below from its requirements. Normalize the request into testable behavior, explicit assumptions, exclusions, and open decisions. Inspect the existing architecture and similar features before designing; reuse conventions only where their semantics match. Build a requirement-to-acceptance matrix, choose the smallest compatible integration design, and implement in testable end-to-end slices. Cover errors, permissions, boundaries, and lifecycle behavior that apply. Do not invent material product decisions or speculative extension points. Continue autonomously through verification, then report requirement coverage, architecture decisions, changed files, commands/results, and unresolved limitations.
>
> Requirements: [story, criteria, constraints, and examples]

## Example

**Synthetic but realistic example**

> Add the ability for an account owner to revoke an active API token. Revocation must be idempotent, unavailable to viewers, visible in the audit history, and must not expose the token value.
