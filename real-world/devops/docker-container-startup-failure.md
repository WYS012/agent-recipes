# Docker Container Exits Immediately on Startup

**Synthetic but realistic example**

This is a constructed container-debugging scenario, not a production postmortem or verified execution.

## Problem

A newly built application image starts and exits immediately with status 126 in the deployment environment.

## Context

The Dockerfile copies `docker-entrypoint.sh` from a Windows development checkout and sets it as the entrypoint. Image inspection shows the file exists. The runtime log is short and reports that the entrypoint cannot be executed. Status 126 indicates a command was found but could not execute; likely causes include permission, interpreter, format, or mount-policy problems.

## Task Given to Agent

> Determine why the container exits with status 126. Inspect the built image and runtime command, distinguish permission from line-ending/interpreter causes, make the smallest Dockerfile or script fix, and verify startup plus signal handling. Do not change the application command unless evidence requires it.

## Recipe Used

[Debug from Production Logs](../../recipes/debugging/debug-from-production-logs.md)

## Relevant Evidence

- Container creation succeeds and the configured file is present.
- The first runtime failure concerns executing the entrypoint; application logs never begin.
- Image metadata shows the expected entrypoint path.
- `ls -l` inside an inspection container shows the script lacks executable permission.
- Reading the first bytes and shebang can separately test CRLF or missing-interpreter hypotheses.

## Workflow

1. Establish image digest, runtime arguments, platform, and the first log/exit event.
2. Treat later restart-loop messages as a consequence, not the initiating failure.
3. Inspect entrypoint metadata, file permissions, shebang, line endings, and interpreter presence inside the built image.
4. Test competing hypotheses with direct observations instead of adding shell wrappers blindly.
5. If permission is the cause, set executable mode during the image build using the repository's supported Docker syntax or an explicit build step.
6. Rebuild without relying on an old layer, start the container with representative configuration, and send a termination signal to check `exec`-based handoff.

## Verification

| Check | Expected result |
|---|---|
| Image entrypoint metadata | Intended absolute path and arguments |
| File mode in rebuilt image | Executable by runtime user |
| Shebang/interpreter/line endings | Compatible with image platform |
| Container start | Application readiness is reached; no status 126 |
| Invalid required configuration | Fails with the intended actionable message |
| Termination signal | Reaches application process and exits cleanly |

## Result

The proposed fix changes image construction so the script has executable mode and preserves its `exec` handoff. It does not mask the issue by replacing the entrypoint with an unrelated shell command.

## Lessons Learned

- An immediate exit is not evidence that the application itself started.
- Container exit status, image metadata, and file bytes/mode form a fast hypothesis tree.
- Startup verification should include termination behavior because entrypoint wrappers can break signal propagation.
