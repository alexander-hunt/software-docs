# Jira Kanban investigation example

*Simulated investigation ticket based on [ADR 0002](./0002-cross-platform-tooling.md); the issue key and comments are illustrative.*

## Issue key: MOFFAT-102

### Summary

Decide how contributors run setup and validation on Windows, macOS, and Linux

### Outcome and value

Contributors on macOS and Linux need to run the same checks as their Windows teammates before opening a pull request. A shared workflow could also remove the need for a Windows CI runner just to launch the validation script.

### Scope

Compare requiring PowerShell, maintaining separate scripts by platform, and using the existing Python 3.12 prerequisite. Compare setup (virtual environment, dependencies, and `.env`) and validation (Ruff lint, Ruff format checks, and pytest in order, stopping at the first failure). Script implementation and CI changes are follow-up work.

### Done when

- The comparison records what each option requires contributors to install or maintain and how it supports setup and validation.
- [ADR 0002](./0002-cross-platform-tooling.md) records the accepted approach for local development and CI, including any loss of platform coverage.

## Updates

### Progress comment

Confirmed that local validation assumes PowerShell and that CI uses a Windows runner to launch it. Next, I'll compare what each option requires contributors to install and maintain.

### Progress comment

The comparison found that standard-library Python avoids both a new shell prerequisite and separate scripts per platform. I'll recommend it in ADR 0002 and document that moving CI to Linux removes Windows-only coverage.

### Completion update

[ADR 0002](./0002-cross-platform-tooling.md) records the accepted choice: standard-library Python for setup and validation, with the Tests workflow on `ubuntu-latest`. Script and CI changes are follow-up work; this investigation did not verify cross-platform execution or measure CI savings.
