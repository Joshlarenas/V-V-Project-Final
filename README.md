# V&V Final Project — Sign Off a Design You Did Not Write

**Course:** EEE 4701 / EEE 5703 · Fall 2026  
**Team:** Joshua Larenas & Caleb Allen  
**Track:** ASK CALEB THEN INSERT HERE

## Overview

This project verifies a course-provided RTL design against its specification. The goal is to make a sign-off decision supported by simulation, functional coverage, mutation testing, and lint results. The final report also addresses the selected track's security question and documents remaining risks.

## Run the Verification Suite

With Python, cocotb, Icarus Verilog, and the selected track's Python dependencies installed, run this command from the directory containing the track Makefile:

```bash
make SIM=icarus
```

The testbench uses a fixed default seed. To reproduce a run with a different seed, append `SEED=<integer>`. The Makefile's `MODULE` list defines the tests included in the run.

## Verification Environment

- **Driver:** Applies directed tests and seeded constrained-random stimulus to the DUT.
- **Monitor:** Captures DUT signals and transactions for checking and coverage.
- **Scoreboard:** Compares observed behavior with the track's golden reference.
- **Functional coverage:** Tracks specification requirements and crosses. The closure report records coverage over successive runs and explains any remaining gaps.
- **Mutation testing:** Measures how many released and hidden mutants the suite detects. The findings document analyzes survivors for reachability and observability.
- **Lint:** Checks the track's RTL with Verilator and documents any warning waivers.

## Project Files

| File | Contents |
| --- | --- |
| `SPEC.md` | Provided design specification |
| `Makefile`, `test_*.py` | Simulation setup and cocotb tests |
| `vplan.md` | Requirements, risks, and traceability to tests and coverage |
| `closure.md` | Coverage convergence, bin rationale, and limitations |
| `FINDINGS.md` | Released mutation results and survivor analysis |
| `strategies.md` | Two verification strategies, their measured results, and their limits |
| `REPORT.pdf` | Sign-off verdict, results dashboard, security verdict, and residual risks |
| `CONTRIBUTIONS.md` | Team contributions and attestation |

## Sign-Off Results

| Measure | Result |
| --- | --- |
| Functional coverage | Pending |
| Released mutants detected | Pending |
| Hidden mutants detected | Pending |
| Verilator lint | Pending |
| Track security verdict | Pending |
| Overall sign-off | Pending |
