# Debug from Production Logs

Reconstruct a production failure from incomplete, interleaved logs without mistaking the loudest message for the first cause.

## Status

Draft

## Works With

- Generic Coding Agents

## When to Use

Use when logs, traces, events, or metrics are the primary evidence and the failure spans time or components. Use [Fix a Bug](fix-a-bug.md) once a local reproduction exists. This recipe is not an incident-response policy and does not authorize access to systems or data outside the task.

## Goal

Build an evidence-backed timeline, identify the first meaningful deviation, verify a causal hypothesis against code and configuration, then produce a safe fix or a precise investigation handoff.

## Inputs

- sanitized log excerpts with timestamps and time zone;
- incident window and observed user or system impact;
- request, trace, job, host, pod, or correlation identifiers;
- relevant deployment, configuration, and version changes;
- code revision corresponding to the running system, when available.

Ask for narrowed, sanitized evidence when essential fields are missing. Never request live credentials or broad data exports.

## Workflow

### 1. Establish the evidence envelope

- **Do:** Record the time range, clock/time-zone assumptions, sources, versions, and known gaps. Separate direct observations from reporter interpretation.
- **Avoid:** Combining logs from different deployments as if they came from one execution.
- **Evidence:** An inventory of sources and explicit reliability limits such as sampling, truncation, clock skew, or missing correlation IDs.

### 2. Build a per-request timeline

- **Do:** Normalize timestamps, group events by stable identifiers, and order each component's events before merging them. Mark retries and duplicate delivery.
- **Avoid:** Sorting all lines by timestamp and assuming proximity implies causation.
- **Evidence:** A compact table of time, component, identifier, event, and outcome for affected and, when possible, healthy requests.

### 3. Find the first meaningful failure

- **Do:** Walk backward from impact to the earliest event that violates an expected transition. Distinguish initiating errors from cleanup noise and downstream cascades.
- **Avoid:** Selecting the highest-severity or final exception solely because it is visually prominent.
- **Evidence:** The first divergent event and the downstream messages it explains.

### 4. Correlate across boundaries

- **Do:** Follow identifiers and state through gateways, queues, services, databases, and external dependencies. Compare affected traffic with healthy traffic in the same window.
- **Avoid:** Inventing a cross-service link when identifiers do not match; state uncertainty instead.
- **Evidence:** Confirmed correlations, rejected correlations, and gaps that prevent linkage.

### 5. Form competing hypotheses

- **Do:** Propose a small set of explanations that predict distinct log, code, config, or metric observations. Rank them by explanatory power, not convenience.
- **Avoid:** Editing code after the first plausible story.
- **Evidence:** A hypothesis table with prediction, confirming evidence, contradicting evidence, and next check.

### 6. Verify against the deployed code and configuration

- **Do:** Inspect the actual revision, runtime flags, manifests, schemas, and timeout/retry behavior that produced the evidence. Recreate the decisive condition locally or in an authorized isolated environment if feasible.
- **Avoid:** Reading current main-branch code as proof of old production behavior.
- **Evidence:** A code/config path that accounts for the first divergence, or a documented inconclusive boundary.

### 7. Correct and instrument

- **Do:** Make the smallest causal fix. Add a targeted test and, only when evidence was insufficient, minimal structured observability that avoids sensitive data.
- **Avoid:** Logging entire payloads, tokens, personal data, or blanket debug output.
- **Evidence:** Reproduction or simulation results and a clear statement of how future occurrences become distinguishable.

### 8. Validate the incident hypothesis

- **Do:** Replay or simulate the relevant sequence, test retry/duplicate/timing cases implicated by the timeline, and review deployment impact.
- **Avoid:** Claiming the historical incident is proven resolved when only a unit path was tested.
- **Evidence:** Checks mapped to the observed cascade and a list of production-only assumptions that remain.

## Guardrails

- Redact secrets, tokens, personal data, customer payloads, and internal identifiers before storing evidence.
- Do not alter timestamps, discard inconvenient lines, or merge unmatched correlation IDs to fit a hypothesis.
- Do not equate the last exception with the initiating failure.
- Inspect the deployed revision and configuration; do not assume the default branch represents the incident.
- Do not increase log volume or capture sensitive payloads without a specific diagnostic need and retention review.
- Do not claim historical certainty when sampling, clock skew, or missing telemetry leaves alternatives open.

## Verification

| Claim | Check | Expected evidence |
|---|---|---|
| Events belong to the same execution | Match trace/request/job identifiers and account for clock sources | Defensible correlation or an explicit gap |
| A message is causal rather than cascading | Place it before downstream failures and compare a healthy sequence | It is the first meaningful divergence |
| The hypothesis matches reality | Inspect deployed code/config and test its unique prediction | Confirming observation without material contradiction |
| The change covers the incident mechanism | Replay or simulate the ordered failure conditions | The initiating deviation no longer occurs |
| Diagnostics are safe | Review new fields and sample output | No secret or personal payload exposure |

## Completion Criteria

- [ ] The evidence envelope records versions, time assumptions, sources, and gaps.
- [ ] A correlated timeline distinguishes initiating, retry, cascade, and cleanup events.
- [ ] The first meaningful failure is supported by affected-versus-healthy evidence where available.
- [ ] Competing hypotheses were tested rather than silently discarded.
- [ ] The selected explanation matches the deployed code and configuration.
- [ ] The fix or handoff is scoped to what the evidence supports.
- [ ] Verification recreates the relevant sequence and records production-only uncertainty.
- [ ] Stored logs and new diagnostics contain no sensitive data.

## Copyable Instructions

> Investigate the production failure below from the provided sanitized evidence. Establish source, version, timestamp, and sampling limits; build a correlation-aware timeline; and identify the first meaningful divergence rather than the loudest downstream error. Compare affected and healthy sequences, form competing hypotheses, and test their predictions against the deployed code and configuration before changing anything. If justified, make the smallest causal fix with a targeted test and safe observability. Continue until the available verification is complete. Report the timeline, evidence for and against each hypothesis, checks run, data gaps, and remaining production-only risk. Do not expose sensitive data or invent missing correlations.
>
> Incident evidence: [impact, window, sanitized logs, identifiers, revision, and changes]

## Example

**Synthetic but realistic example**

> Checkout requests time out, followed by queue redelivery warnings and database rollback errors. Correlate trace and message IDs to determine which event begins the cascade, compare successful requests, and verify the explanation against the deployed timeout and retry configuration.
