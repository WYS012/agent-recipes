# CI Build Fails While Local Build Passes

**Synthetic but realistic example**

This scenario is designed to illustrate environment-drift diagnosis. It is not a real repository history or CI benchmark.

## Problem

The main build succeeds on a developer machine but fails in CI during a frontend case-sensitive import resolution step.

## Context

Development commonly occurs on a case-insensitive filesystem. A source file is named `UserCard.vue`, but one import uses `./userCard.vue`. The CI runner uses a case-sensitive filesystem and a clean checkout, so the path cannot be resolved. Cached local artifacts may further hide the mismatch.

## Task Given to Agent

> Explain and fix the local/CI build difference. Reproduce under CI-equivalent clean conditions, identify the first meaningful failure, correct the smallest source mismatch, and add a check that prevents case-invalid imports where the toolchain supports it. Do not weaken the CI step.

## Recipe Used

[Find a Regression](../../recipes/debugging/find-a-regression.md) if the failing build has good/bad revisions; otherwise [Fix a Bug](../../recipes/debugging/fix-a-bug.md). The example uses the latter workflow because no revision range is assumed.

## Relevant Evidence

- CI logs identify the first unresolved import and show later bundler errors as cascades.
- Repository tree casing differs from the import statement.
- Local incremental build passes on a case-insensitive filesystem.
- A clean build in a case-sensitive container reproduces the CI failure.
- Toolchain, lockfile, runtime version, and install command otherwise match CI.

## Workflow

1. Record the runner OS/filesystem behavior, runtime version, package-manager command, lockfile, environment variables, and cache use.
2. Reproduce using a clean checkout or case-sensitive container, not the developer's existing build output.
3. Follow the first import-resolution error and compare its exact path with the tracked filename.
4. Rule out missing generation and dependency drift by inspecting the repository tree and deterministic install output.
5. Correct the import to match canonical file casing. Use a two-step rename only if the tracked filename itself must change on a case-insensitive workstation.
6. Run the exact CI build in clean conditions and the focused local checks. Add a supported lint/typecheck option if it specifically detects inconsistent casing without widening scope.

## Verification

| Check | Expected result |
|---|---|
| CI-equivalent build before fix | Reproduces unresolved path |
| Tracked tree versus import | Demonstrates exact casing mismatch |
| Deterministic clean install | No unrelated dependency discrepancy |
| CI-equivalent build after fix | Passes import resolution and build |
| Repository search | No remaining imports with wrong casing |
| Existing frontend tests/typecheck | Pass |

## Result

The proposed source-only correction aligns the import with the tracked filename and retains the CI guard. It avoids changing resolver settings to accept ambiguous paths.

## Lessons Learned

- “Works locally” is evidence about one environment, not a contradiction of CI.
- Clean checkouts and filesystem semantics are part of build reproducibility.
- Fixing the source mismatch preserves portability; weakening the resolver hides it.
