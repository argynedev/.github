<p align="center"><a href="https://argyne.dev"><img src="https://raw.githubusercontent.com/argynedev/argynedev/main/assets/banner.jpg" alt="ARGYNE: AI-powered reviews for code and smart contracts. Every observation comes with evidence." width="100%"></a></p>

<p align="center">
<a href="https://checks.argyne.dev"><img alt="free checks: three a day" src="https://img.shields.io/badge/free%20checks-three%20a%20day-2f9e75?style=flat-square"></a>
<img alt="network: Robinhood Chain" src="https://img.shields.io/badge/network-Robinhood%20Chain-2f9e75?style=flat-square">
<img alt="licence: MIT" src="https://img.shields.io/badge/licence-MIT-2f9e75?style=flat-square">
</p>

# ARGYNE

ARGYNE reviews code and smart contracts and shows the evidence behind every observation. You choose what to check. A squadron of six checkers, called OWLs, reads it and returns one report, a replay of how it was put together, and a digest you can check yourself.

Fixed rules find the issues, and AI explains them in plain words. Your files are never run. PROVING GROUND runs a copy of a published contract in a sealed place.

**All six services are open**, with three free checks a day. A check with missing input says "not assessed". That is never a pass.

## Use it

- **Run a check:** go to [checks.argyne.dev](https://checks.argyne.dev) and sign in with a GitHub account or a wallet. A GitHub account has to be at least 30 days old.
- **Look first:** the [demo](https://argyne.dev/demo/) shows a demonstration report, without signing in.

## Services

| Service | What it does |
| --- | --- |
| **AEGIS** | Reads what a smart contract release declares: functions, privileged roles, token policies and dependencies. With a contract address, it reads what the owner can do |
| **RECON** | Reads where a source release says it comes from, what it depends on and what its notes leave out |
| **TRACE** | Compares a release with what is said to be deployed, and lists matches, differences and claims that cannot be checked |
| **PROVING GROUND** | Tries buying and selling on a fresh copy of a contract, and whether its owner can stop a sale |
| **ORBIT** | Watches a public repository or a contract, looks about once a day and shows what changed |
| **FULL SPECTRUM** | Checks a repository and its contract with all six OWLs, in one report |

## Open source

| Repository | What |
| --- | --- |
| [**core**](https://github.com/argynedev/core) | The formats for missions, reports and replays, report exports, and a command that checks a report against its digest (MIT) |
| [**replay**](https://github.com/argynedev/replay) | The viewer that links each step of a mission to its findings and evidence (MIT) |

## Check our work

- [Evidence](https://argyne.dev/demo/): every finding points to the evidence it rests on.
- [Digest](https://github.com/argynedev/core#verify-a-report-offline): check on your own computer that a report has not changed. A match does not show that the software is safe or that the report is right.
- [Replay](https://github.com/argynedev/replay): follow how a report was put together, step by step.

<p align="center"><sub><a href="https://argyne.dev">Website</a> · <a href="https://argyne.dev/docs/">Docs</a> · <a href="https://checks.argyne.dev">Free checks</a> · questions and security reports: <a href="mailto:support@argyne.dev">support@argyne.dev</a></sub></p>
