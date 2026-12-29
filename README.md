# ARGYNE

ARGYNE compares software releases and shows the evidence behind every observation. You choose what to check. A squadron of six checkers, called OWLs, reads it and returns one report, a replay of how it was put together, and a digest you can check yourself.

**Website:** [argyne.dev](https://argyne.dev) · **Free checks:** [checks.argyne.dev](https://checks.argyne.dev)

## Six services

| Service | What it does | Status |
| --- | --- | --- |
| **AEGIS** | Reads what a smart contract release declares: functions, privileged roles, token policies and dependencies | Open |
| **RECON** | Reads where a source release says it comes from, what it depends on and what its notes leave out | Open |
| **TRACE** | Compares a release with what is said to be deployed, and lists matches, differences and claims that cannot be checked | Open |
| **PROVING GROUND** | Compares the expected and recorded outcomes of security scenarios | In development |
| **ORBIT** | Records a baseline, repeats the checks and reports what changed | In development |
| **FULL SPECTRUM** | Combines the checks above into one report and one replay | In development |

The open services include one free check a day. Sign in with a GitHub account or a wallet.

## What the checks are

- Every check is a fixed rule, not AI inference. No submitted code is run.
- Every finding points to its evidence.
- A check with missing input says "not assessed". That is never a pass.
- A matching digest shows that a file has not changed. It does not show that the software is safe or that the report is right.

## Repositories

| Repository | What is in it |
| --- | --- |
| [core](https://github.com/argynedev/core) | The formats for missions, reports and replays, report exports, and a command that checks a report against its digest |
| [replay](https://github.com/argynedev/replay) | The viewer that links each step of a mission to its findings and evidence |
| [contracts](https://github.com/argynedev/contracts) | A registry that records a commitment to a report. It runs locally and simulated. It has not been deployed or audited |

## Contact

Questions and security reports: [support@argyne.dev](mailto:support@argyne.dev)
