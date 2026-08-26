# Simplify Over-engineered Code

Remove indirection that has no present value while preserving abstractions that protect real variation, contracts, or ownership boundaries.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when wrappers, factories, interfaces, strategy layers, or premature extension points make a stable path harder to understand and change. Use [Refactor Without Behavior Change](refactor-without-behavior-change.md) for general structural work without a specific over-engineering hypothesis.

## Goal

Reduce cognitive and navigation cost with evidence that removed abstractions had no current responsibility that their replacement loses.

## Inputs

- target flow and reported maintenance cost;
- usages, implementations, configuration, plugins, and test doubles;
- ownership or module-boundary constraints;
- behavioral invariants.

## Workflow

### 1. Measure the indirection

- **Do:** Trace one representative change or request through wrappers, interfaces, factories, adapters, and registrations. Count hops and decisions that do not transform data or enforce policy.
- **Avoid:** Declaring all abstraction bad because a flow has multiple files.
- **Evidence:** A before map showing each layer and its concrete responsibility.

### 2. Test each abstraction's value

- **Do:** Ask whether it supports multiple real implementations, enforces a boundary, owns policy, isolates volatility, enables a required test seam, or provides lifecycle/resource management.
- **Avoid:** Treating one implementation as automatic proof an interface is useless, or “future flexibility” as automatic proof it is useful.
- **Evidence:** Keep/remove decision table with current callers, implementations, responsibilities, and likely change axes.

### 3. Search hidden and external consumers

- **Do:** Inspect dependency injection, reflection, serialization, service loading, configuration names, generated code, mocks, imports, and public packages.
- **Avoid:** Trusting textual call sites alone in frameworks with runtime wiring.
- **Evidence:** Consumer inventory and compatibility risk classification.

### 4. Design the flatter path

- **Do:** Place behavior in the lowest existing component that owns the relevant rule. Preserve meaningful module and ownership boundaries.
- **Avoid:** Collapsing everything into a god object or exposing internal dependencies to save a file.
- **Evidence:** After map with fewer valueless hops and no mixed responsibilities.

### 5. Preserve behavior and replace seams deliberately

- **Do:** Establish invariant checks, migrate callers in small batches, and replace tests that mocked valueless pass-throughs with tests at stable behavior boundaries.
- **Avoid:** Deleting tests merely because their mock target disappears.
- **Evidence:** Equivalent outputs/effects and tests that still locate failures usefully.

### 6. Remove the abstraction completely

- **Do:** Delete dead registrations, implementations, config keys, documentation, imports, and naming artifacts after consumers move.
- **Avoid:** Leaving deprecated parallel paths without a real compatibility need.
- **Evidence:** Searches show no unintended reference or runtime registration remains.

### 7. Re-evaluate simplicity

- **Do:** Compare navigation hops, concepts, branch ownership, and change steps for the representative task. Inspect whether the flattened component gained too many reasons to change.
- **Avoid:** Using line-count reduction as the only success metric.
- **Evidence:** Before/after decision summary and invariant results.

## Guardrails

- Keep abstractions that enforce security, transactions, resource lifetime, remote boundaries, or independently owned contracts unless those responsibilities are safely relocated.
- Do not collapse real runtime variability into conditionals merely to remove an interface.
- Do not expose implementation internals across a module boundary to reduce file count.
- Do not delete tests with removed mocks; re-anchor them to stable behavior.
- Search framework wiring and configuration before declaring a type unused.
- Reject both speculative extensibility and speculative simplification; require current evidence.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Removed layers lacked unique value | Review keep/remove table and representative flow | No lost policy, boundary, lifecycle, or real variation |
| Hidden consumers are addressed | Search code, wiring, config, serialization, generated references | All consumers migrated or explicitly preserved |
| Behavior remains stable | Run invariant and affected integration tests | Equivalent outputs and side effects |
| Code is actually simpler | Compare hops, concepts, and steps for a representative change | Fewer decisions without a new god component |
| Removal is complete | Search deleted names and run build/static checks | No stale registration, docs, import, or runtime lookup |

## Completion Criteria

- [ ] The original indirection and maintenance cost are concrete.
- [ ] Each abstraction has a documented keep/remove rationale.
- [ ] Runtime wiring, configuration, public use, and tests were searched.
- [ ] The flatter design preserves meaningful boundaries and responsibilities.
- [ ] Behavioral invariants and diagnostic value of tests remain intact.
- [ ] Removed concepts have no stale registrations or parallel paths.
- [ ] Simplicity is demonstrated by navigation and change cost, not line count alone.

## Copyable Instructions

> Simplify the over-engineered flow below using evidence, not a blanket preference against abstraction. Map every indirection and its responsibility, then evaluate whether it protects real variation, policy, ownership, lifecycle, volatility, or a necessary test seam. Search runtime wiring, configuration, serialization, generated code, and external consumers. Design a flatter path that preserves meaningful boundaries, establish behavior invariants, migrate incrementally, and re-anchor tests rather than deleting them. Remove stale registrations and concepts completely. Continue through verification, then report the before/after flow, keep/remove rationale, consumer search, invariant results, changed files, and any abstraction retained with reason.
>
> Target: [flow, maintenance problem, known consumers, and constraints]

## Example

**Synthetic but realistic example**

> A single email sender is reached through a factory, provider interface, default provider, adapter, and pass-through facade. Determine which layers enforce configuration or lifecycle, remove only valueless hops, and preserve the module boundary and test diagnostics.
