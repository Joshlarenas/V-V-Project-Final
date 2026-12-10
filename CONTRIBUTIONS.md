# Contributions — Final Project Group 4 · Joshua Larenas & Caleb Allen & Sam Platzer


**Members:** Joshua Larenas & Caleb Allen & Sam Platzer  
**Repo:** https://github.com/Joshlarenas/V-V-Project-Final


**Track:** Track A (RV32I Core)  
**Last updated:**  December 10, 2026  
**Project duration:** One week


---


## How to read this file

This document outlines each group member's contributions throughout the Final Project, including the files and commits that provide evidence of their work. Since our group completed the project within one week, all contributions are documented together rather than separated into milestones.

---


## Project Contributions — Week 1


| Member | What they owned | Evidence (commits / files / PRs) | Approx. share |
|---|---|---|---|
| Joshua Larenas | Helped develop the RV32I testbench, wrote FINDINGS.md and CONTRIBUTIONS.md, and contributed to the final report. | test_final.py, CONTRIBUTIONS.md, FINDINGS.md, REPORT.pdf   | TBD |
| Caleb Allen | Led development of the RV32I testbench, wrote vplan.md and strategies.md, and contributed to the final report. | test_final.py, vplan.md, strategies.md, REPORT.pdf | TBD |
| Sam Platzer             | Helped develop the RV32I testbench, wrote closure.md, and wrote additional sections of the final report. | test_final.py, closure.md, REPORT.pdf                                                               | TBD    |


**Shared or paired work:**


All members contributed to the Track A RV32I project. We met in person to plan the testbench and wrote cocotb tests that ran directed and constrained-random programs on the RV32I core and compared the register values with the reference model. Following the provided guide, we structured our overall environment off of this to complete track A. We also worked together to run the tests, review the results, and complete the project documentation.

**What slipped, and who picked it up:**

No specific missed responsibilities occured. All members contributed equally as well as conducted strong communication throughout to keep the project as in sync as possible.


---


## Whole-project summary


| Member | Principal contributions | Overall share |
|---|---|---|
| Joshua Larenas | Helped develop the RV32I testbench, analyzed mutation results, wrote FINDINGS.md and CONTRIBUTIONS.md, and contributed to the final report. | TBD |
| Caleb Allen | 	Led development of the RV32I testbench and environment through guide, wrote the verification plan and strategies, and contributed to the final report. | TBD |
| Sam Platzer              | Helped develop the RV32I testbench, wrote closure.md to explain the coverage results and improvements, and wrote sections of the final report.                                                                                       | TBD    |


**NOTE:** Even though each member had their own primary responsibilities and separate commits, all members contributed to each other's work to some degree through constant communication such as video calls and in person meetings.


**The three things this team did that we would each defend in an interview:**


1. Evaluated the RV32I testbench using functional coverage and mutation testing.
2. Expanded functional coverage to track the 12 supported instructions and added a directed test for backward branches.
3. Met in person to plan the testbench, discuss testing approaches, and review the results as a team.

## Non-code contributions


| Member | Contribution | Where it shows |
|---|---|---|
| Joshua Larenas | Documented testing results, coverage improvements, mutation findings, and AI verification |  `FINDINGS.md`, `CONTRIBUTIONS.md`, `REPORT.pdf`   |
| Caleb Allen | Wrote the verification plan and documented the RV32I test scenarios and verification strategies | `vplan.md`,`strategies.md`, `REPORT.pdf`  |
| Sam Platzer | Documented the coverage results and improvements in closure.md and wrote sections of the final report. | `closure.md`,`REPORT.pdf` |


## AI assistance


| Where | Used for | Verified by | Where the verification shows |
|---|---|---|---|
| Functional coverage model | Helped write coverage code to track which of the 12 RV32I instructions ran and whether forward and backward branches were taken or fell through. | Caleb Allen, Joshua Larenas, Sam Platzer | functional coverage output |
| Coverage debugging | 	Helped identify missing branch cases and suggested a directed test to cover backward branches. | Joshua Larenas, Sam Platzer  | test results |


---


## Attestation


- [x] Every claim above can be traced to the repository history or project documentation.
- [x] All members have reviewed their listed contributions.
- [x] The contribution percentages accurately represent the work completed.
- [x] Both members agree that this document accurately represents their contributions.
- [x] Each member has separately completed any required confidential peer evaluation.


*Confidential peer evaluations, if required, are submitted separately and are not included in this repository.*



