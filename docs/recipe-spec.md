# Recipe Specification

Version: 0.1

A recipe is a reusable engineering workflow, not a role prompt or a promise that an agent will succeed. It tells an agent what evidence to collect, which decisions to make, what it must not change, and how completion will be demonstrated.

## Required structure

Every recipe uses these sections in this order.

### Title and summary

Use an action-oriented name and one sentence naming the engineering problem. A reader should be able to distinguish the recipe from adjacent recipes without reading its workflow.

### Status

- **Draft**: reviewed as documentation, but the repository contains no sufficient execution evidence.
- **Verified**: supported by reproducible evidence stored or linked in the repository and reviewed by a maintainer.

V0.1 recipes default to Draft. A passing example written on paper is not verification. Status changes must identify the agent or environment, repository revision, task, commands, and observable results.

### Works With

State only demonstrated compatibility. Use **Generic Coding Agents** when no agent-specific execution evidence exists. Do not infer compatibility from similar syntax or marketing documentation.

### When to Use

Name positive use cases and important exclusions. If another recipe is a better fit, link to it.

### Goal

Describe the observable engineering outcome, not an activity such as “analyze the code.”

### Inputs

List the minimum useful task material. Mark optional inputs. The workflow must still say what to do when an input is missing.

### Workflow

Divide the method into phases specific to the task. Each phase states:

1. actions the agent takes;
2. constraints on those actions;
3. evidence produced before advancing.

A workflow must contain decision points where evidence can change the next action. Renaming a generic analyze–edit–test sequence does not create a distinct recipe.

### Guardrails

Write task-specific limits. Explain risky exceptions, such as when an API change or broad test run is justified. Guardrails must be enforceable through a diff, command, observation, or explicit user decision.

### Verification

Separate claims and checks. Name the command or observation that tests each important claim, including the original failure when applicable. If a check cannot run, record why and what remains unverified; do not silently substitute confidence.

### Completion Criteria

Use a checklist of observable conditions. “Code looks good” and “tests pass” are insufficient without scope and evidence.

### Copyable Instructions

Provide a concise, vendor-neutral block that references the workflow, asks the agent to continue autonomously, and requires a final evidence report. Avoid role-play, flattery, hidden reasoning requests, or undocumented tool syntax.

### Example

Show a small invocation, not a second full tutorial. Clearly label synthetic scenarios.

## Quality checks

A contribution is rejected when it duplicates an existing method, weakens tests, lacks task-specific evidence, makes unverifiable claims, or changes only vocabulary. Examples must be sanitized and labeled **Real example** or **Synthetic but realistic example**.

## Verification record

A future Verified change must add a record containing:

- recipe path and commit;
- scenario and source classification;
- agent and version, if known;
- repository/runtime constraints;
- before evidence;
- commands or observations;
- after evidence;
- reviewer and date.

The record proves only the documented scenario. It does not establish a universal success rate.
