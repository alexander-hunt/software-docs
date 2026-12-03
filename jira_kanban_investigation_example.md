# Issue Key: MOFFAT-102

*Simulated investigation based on [ADR 0002](./0002-cross-platform-tooling.md); the issue key and comments are illustrative.*

**Issue type:** Investigation

**Summary**

Decide how contributors run setup and validation on Windows, macOS, and Linux

**Outcome and value**  
Contributors on macOS and Linux need to run the same validation checks as their Windows teammates. A shared workflow would let everyone run the checks before opening a pull request and remove the need for a Windows CI runner just to execute a PowerShell script.

**Scope**  
Compare keeping PowerShell as a prerequisite, maintaining separate scripts by platform, and using the team's existing Python 3.12 prerequisite. Cover virtual environment creation, development dependency installation, and creating `.env` from `.env.example` when needed, plus running Ruff lint, Ruff format checks, and pytest in order and stopping at the first failure. Record the recommendation and CI trade-offs in ADR 0002; implementing the scripts and changing CI are follow-up work.

**Done when**  
- The comparison records what contributors would need to install or maintain under each option and how each would support setup and the required validation checks.
- [ADR 0002](./0002-cross-platform-tooling.md) records the accepted approach for local development and CI, including what platform coverage CI would lose.

## Example comments

**Comment**  
The current validation gate assumes PowerShell, and CI uses a Windows runner just to launch it. I'll compare asking everyone to install PowerShell, keeping separate scripts, and using Python 3.12, which contributors already need.

**Comment**  
Standard-library Python avoids adding a shell prerequisite or maintaining separate copies of the validation steps. I'll recommend it in ADR 0002 and document that moving CI to Linux means it will no longer check Windows-only behavior.

**Completion update**  
[ADR 0002](./0002-cross-platform-tooling.md) records the accepted choice: standard-library Python for setup and validation, with the Tests workflow on `ubuntu-latest`. Script and CI changes are follow-up work; this investigation did not verify cross-platform execution or measure CI savings.
