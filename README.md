# ARGYNE

ARGYNE compares software releases and shows the evidence behind every observation. You supply two releases. A squadron of six checkers, called OWLs, reads them and returns one report, a replay of how it was put together, and a digest you can check yourself.

**Status: in development.** Everything described here runs only on a developer's own computer, with made-up examples. There is no public service yet.

## Six services

| Service | What it is planned to do |
| --- | --- |
| **AEGIS** | Assess what a smart contract release declares: functions, privileged roles, token policies and dependencies |
| **RECON** | Assess a source release: stated origin, dependency inventory and gaps in its documentation |
| **TRACE** | Compare a release with what is said to be deployed, and list matches, differences and claims that cannot be checked |
| **PROVING GROUND** | Compare the expected and actual outcomes of predetermined security scenarios |
| **ORBIT** | Record a baseline, repeat the checks on a schedule and report what changed |
| **FULL SPECTRUM** | Combine the checks above into one report and one replay |

## What works today, locally

- Fixed rules for all six services, applied to files and labels supplied by hand. They are not AI and not a professional audit.
- A report format with a SHA-256 digest, and a command that checks a report file against its digest.
- A replay that links each step to the findings and evidence in the report.
- A simulated registry that records a commitment to a report and rejects an altered copy. Nothing has been recorded on a real network.

## Still planned

- Reading releases directly from repositories
- Checking what is actually deployed, beyond comparing the labels supplied
- Running scenarios in an isolated environment, beyond comparing recorded outcomes
- Scheduled monitoring of real projects
- Recording report commitments on a public network
- A public web application

## How to read a report

- Every finding points to its evidence.
- A check with missing input says "not assessed". That is never a pass.
- A matching digest shows that a file has not changed. It does not show that the software is safe or that the report is right.

## Links

These are placeholders. None of them exists yet.

| Link | Address |
| --- | --- |
| Website | `PLACEHOLDER: website address` |
| Report format and checker | `PLACEHOLDER: core repository` |
| Replay viewer | `PLACEHOLDER: replay repository` |
| Registry contract | `PLACEHOLDER: contracts repository` |
| Contact and security reports | `PLACEHOLDER: contact address` |
