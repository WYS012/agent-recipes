# Spring Boot Transaction Self-invocation

**Synthetic but realistic example**

This scenario is constructed from a common framework failure mode. It is not presented as a production incident or verification evidence for the recipe.

## Problem

An import endpoint reports that an invalid row caused the batch to fail, but rows written before the invalid row remain committed.

## Context

A Spring service exposes `importBatch`. It loops over input groups and calls another method on the same instance. That inner method is annotated `@Transactional` and throws on invalid data. The project uses Spring's usual proxy-based transaction interception; direct self-invocation does not pass through that proxy. The desired contract is one transaction for the complete batch.

## Task Given to Agent

> Reproduce the partial commit, determine why rollback does not cover the batch, fix the transaction boundary with minimal structural change, and add a regression test. Preserve the endpoint schema and validation error.

## Recipe Used

[Fix a Bug](../../recipes/debugging/fix-a-bug.md)

## Relevant Evidence

- Integration test inserts three rows where the third is invalid.
- The endpoint returns the expected validation failure.
- A database query after the request finds two committed rows instead of zero.
- Transaction debug output shows no transaction around the internal method call.
- Calling the annotated method from the same object is the key path difference from a working service-to-service call.

## Workflow

1. Define the mismatch as “failed batch leaves two records; expected zero,” rather than “annotation does not work.”
2. Reproduce with a real test database and assert both the error and post-request row count.
3. Trace the call from controller to public service method, then to the same-instance annotated method. Compare with a neighboring transactional service invoked through its bean.
4. Identify the violated invariant: the complete batch must share one rollback boundary.
5. Move the transaction annotation to the public batch entry method. No new interface, proxy lookup, or self-injection is introduced.
6. Run the test against the defective state to confirm it fails on row count, then against the fix.
7. Test a valid batch and a failure on the first row to challenge boundary assumptions.

## Verification

| Check | Expected result |
|---|---|
| Invalid third row on defective implementation | Request fails; two rows remain |
| Same test with transaction at batch entry | Request fails; zero rows remain |
| Valid three-row batch | Three rows commit |
| Invalid first row | Request fails; zero rows remain |
| Affected service integration suite | No new failure |

The example describes expected evidence; this repository has not executed it against a fixture application.

## Result

The proposed change places the transaction at the externally invoked batch boundary, matching the business invariant. It avoids the misleading alternatives of catching the exception, invoking the proxy through application context, or splitting the service solely to trigger interception.

## Lessons Learned

- A correct error response does not prove rollback occurred; persisted state must be checked.
- Framework annotations have invocation semantics, not just visual presence.
- The business transaction boundary should align with the unit that must succeed or fail together.
