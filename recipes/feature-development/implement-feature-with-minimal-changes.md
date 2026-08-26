# Implement a Feature with Minimal Changes

Deliver required behavior while actively constraining the changed-file set, integration surface, and regression risk.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use for a narrowly defined feature in a mature, sensitive, or noisy codebase where agent over-editing is a primary risk. This recipe is not permission to use a brittle shortcut; “minimal” means the smallest coherent change, not the fewest lines.

## Goal

Satisfy explicit acceptance criteria through the narrowest complete patch, with every changed file and interface justified.

## Inputs

- bounded feature request and acceptance criteria;
- known compatibility constraints;
- repository guidance and relevant tests;
- areas that are frozen, risky, generated, or owned by another team.

## Workflow

### 1. Draw the change boundary

- **Do:** State required behavior and name likely entry points. Create three lists: required files, potentially affected files, and files that should not change.
- **Avoid:** Beginning edits while the expected surface is unknown.
- **Evidence:** A change-boundary ledger with a reason for every candidate file.

### 2. Trace the shortest existing path

- **Do:** Follow how the nearest existing behavior enters, validates, executes, persists/renders, and is tested. Identify the first existing extension point that can express the requirement cleanly.
- **Avoid:** Introducing a new layer when a local convention already provides the needed boundary.
- **Evidence:** A path diagram or concise call/data-flow note and selected insertion point.

### 3. Establish scope tripwires

- **Do:** Record API, schema, dependency, configuration, formatting, generated-file, and public-type changes as “none expected” or specifically authorized.
- **Avoid:** Letting incidental tooling or auto-formatting widen the diff silently.
- **Evidence:** A pre-edit scope budget that can be compared with the final diff.

### 4. Prove acceptance with the least test surface

- **Do:** Add or identify focused tests that express the new observable behavior at the stable boundary. Include one relevant rejection or boundary case.
- **Avoid:** Mocking away the exact integration that the feature changes.
- **Evidence:** Tests that fail only because the requested behavior is absent, when a test-first demonstration is feasible.

### 5. Implement one coherent slice

- **Do:** Modify only the selected path. Reuse local types and error handling. Pause when a new file or interface becomes necessary and update the ledger with justification.
- **Avoid:** Renaming, reorganizing, modernizing, or deduplicating adjacent code as part of the feature.
- **Evidence:** A small diff whose hunks each map to acceptance criteria or required verification.

### 6. Test blast-radius assumptions

- **Do:** Run focused tests and checks for direct callers/consumers. Search for contracts, serialization, selectors, or configuration keys touched by the patch.
- **Avoid:** Assuming a private-looking symbol has no external or reflective use.
- **Evidence:** Consumer search results and affected tests.

### 7. Perform a line-by-line diff audit

- **Do:** Classify every changed file as behavior, test, documentation, or necessary support. Revert accidental whitespace, generated, lockfile, and formatting changes unless required.
- **Avoid:** Keeping harmless-looking cleanup because the file is already open.
- **Evidence:** Final ledger matches repository status; every deviation from the pre-edit budget is explained.

## Guardrails

- Files on the “should not change” list require an explicit blocking reason before modification.
- No new dependency, public abstraction, schema migration, or configuration key without direct acceptance-criteria need.
- Do not combine feature work with renaming, style normalization, dead-code removal, or framework upgrades.
- Do not use duplication that creates inconsistent business rules merely to reduce line count.
- Do not leave debug output or manually edited generated files.
- If a coherent implementation genuinely needs wider scope, explain the new boundary rather than hiding it.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Requested behavior exists | Run acceptance-focused tests or path | Exact expected output/state transition |
| Patch is coherent, not merely tiny | Exercise validation and direct integration | No bypassed rule or duplicate source of truth |
| Consumers remain intact | Search usages/contracts and run affected checks | No unexplained break at touched interfaces |
| No collateral edits remain | Inspect repository status and diff by file/hunk | Every change maps to requirement, test, or necessary support |
| Scope exceptions are justified | Compare pre-edit and final ledgers | Written reason for every added file or surface |

## Completion Criteria

- [ ] Required, potentially affected, and should-not-change file lists were made before editing.
- [ ] The implementation uses the shortest appropriate existing path.
- [ ] Scope tripwires identify expected API, schema, dependency, config, and generated-file effects.
- [ ] Acceptance and a relevant boundary/rejection case are verified.
- [ ] Direct consumers and contracts touched by the change were checked.
- [ ] Every final diff hunk has a requirement or verification purpose.
- [ ] No unrelated cleanup, formatting churn, or unexplained lock/generated change remains.

## Copyable Instructions

> Implement the bounded feature below with the smallest coherent change. Before editing, list required files, potentially affected files, and files that should not change; also state expected API, schema, dependency, configuration, and generated-file impact. Trace the shortest existing implementation path and use its conventions. Add focused acceptance evidence, implement one coherent slice, and pause to justify any expansion beyond the initial boundary. Do not refactor or clean up adjacent code. Run direct-consumer checks, then audit every diff hunk and remove collateral changes. Continue through verification and report the before/after scope ledger, changed files, acceptance evidence, commands/results, and remaining risk.
>
> Feature: [bounded requirement, criteria, frozen areas, and constraints]

## Example

**Synthetic but realistic example**

> Add an optional includeInactive query parameter to the existing admin user list. Default behavior and response shape must remain unchanged. Do not modify the shared public filter library or database schema.
