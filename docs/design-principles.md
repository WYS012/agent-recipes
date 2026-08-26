# Design Principles

## Workflow over prompt

The useful unit is a sequence of evidence-driven decisions. Copyable text is only an interface to that workflow.

## Verification over trust

An agent's completion message is a claim. Reproduction, tests, builds, runtime observations, and a scoped diff are evidence. Recipes make that distinction explicit.

## Root cause over symptom

Debugging stops at the earliest causal explanation that accounts for the observed behavior. A patch that hides an exception or retries blindly is not a diagnosis.

## Smallest coherent change

Small does not mean fewest characters. It means the narrowest change that completely satisfies the requirement while preserving local conventions and avoiding unrelated cleanup.

## Vendor-neutral core

Recipes describe engineering actions rather than product-specific buttons or APIs. Agent-specific guides explain how to provide the same Markdown workflow to different tools.

## Evidence without theater

Do not manufacture findings, tests, metrics, compatibility, or production history. Record limitations plainly. Draft is a useful truth, not an embarrassment.

## Distinct methods

Each recipe must earn its place. Log diagnosis follows timelines and correlation; regression hunting narrows a good/bad range; refactoring preserves invariants; review evaluates a change set. Shared principles do not justify copied workflows.
