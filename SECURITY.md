# Security Policy

Agent Recipes is a documentation-first project. Security issues may still arise when a recipe recommends an unsafe workflow, exposes secrets in an example, or causes an agent to weaken a security control.

## Supported version

Security fixes are applied to the latest revision on the default branch. The project does not currently maintain release branches.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting feature if it is enabled. Otherwise, contact the repository owner privately. Do not include credentials, private source code, customer data, or an unredacted production log in a public issue.

Include:

- the affected file and section;
- the unsafe behavior and realistic impact;
- a minimal reproduction or scenario;
- a safer replacement workflow, if known.

Maintainers should acknowledge a report within seven days. This is a response target, not a service-level guarantee. We will coordinate disclosure after a fix is available.

## Using recipes safely

Review instructions before giving them to an agent. Use least-privilege credentials and isolated test environments. Treat generated commands and changes as untrusted until inspected. Never paste live secrets into a task, example, issue, or pull request.
