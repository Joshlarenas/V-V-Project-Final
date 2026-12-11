# Coverage closure — RV32I Core · Caleb Allen, Joshua Larenas & Sam Platzer

## 1. The number

| | |
|---|---|
| Coverpoints closed | 4 / 4 |
| Cross `rv.kind_x_dest` closed | 20 / 20 bins |
| Cross `rv.beq_taken_x_dir` closed | 4 / 4 bins |
| Target declared in my vplan | 100% |
| Reached | 100% (42 / 42 bins) |
| Vectors to closure | 1,652 random instructions + 6 directed steps (5 sampled non-halt instructions) |
| Vectors soaked past closure | 1,327 instructions after kind_x_dest closed |

**How the report was produced:**

```bash
make
# test_loop_backward runs coverage_db.report_coverage and exports coverage.yml
# test_random_programs writes curve.csv
```

## 2. The convergence argument

| Programs | Instructions | kind_x_dest | beq_taken_x_dir |
|---:|---:|---:|---:|
| 1 | 52 | 55.0% | 50.0% |
| 2 | 106 | 65.0% | 50.0% |
| 6 | 325 | 100.0% | 50.0% |
| 30 | 1,652 | 100.0% | 50.0% |
| after test_loop_backward | | 100.0% | 100.0% |

**Shape of the curve:** Instruction/destination coverage reached 100% after six programs. Branch coverage stayed at 50% because random branches were forward-only.

```text
Coverage convergence (%)

100 |             A-----------A-----------X
 75 |        /                            /
 65 |    A  /                            /
 55 | A /                               /
 50 | B--B--------B-----------B--------/
  0 +--------------------------------------
      1  2        6          30       Directed
                Random programs         test

A = Instruction/destination coverage
B = Branch outcome/direction coverage
X = Both crosses at 100%
```

Full results are in `curve.csv`. The horizontal spacing is schematic.

**The last bins to close, and what it took:**

| Bin | Why it was rare | What I changed to hit it |
|-----|-----------------|--------------------------|
| (taken, backward), (not taken, backward) | The constraints only allow forward jumps, so random can never reach them | Directed test `test_loop_backward` |

**Why I stopped where I stopped:** We ran all 30 random programs and used a directed test to close the remaining bins.

## 3. Bin justification

| Bin | illegal / ignore | The claim | Authority (spec line, or the argument) |
|-----|------------------|-----------|----------------------------------------|
| (sw, x0), (sw, other) | ignore | sw has no rd | SPEC.md contract table, type S |
| (beq, x0), (beq, other) | ignore | beq has no rd | SPEC.md contract table, type B |

## 4. What the cross is aimed at

**The bug `rv.kind_x_dest` is aimed at:** Incorrect writes to x0 or the intended destination register.

The branch cross samples expected ISS outcomes, not actual DUT outcomes. Coverage measures stimulus, not correctness. `rv.dest` also samples bits 11:7 for SW and BEQ, which are excluded only from the cross.

**A bug it would *not* see, even fully closed:** Faults that depend on specific operand values.

## 5. Coverage vs. correctness — the blind spots

Reaching 100% coverage does not mean every design requirement was verified.

1. **Operand values and immediates** — We do not track specific operand or immediate values.
2. **Data memory and pc** — The ordinary scoreboard checks registers only. The backward JAL test checks PC separately, and security sweeps compare architectural state.
3. **Words outside the table** — Security sweeps found state changes in 101 of 131 tested off-table encodings with supported opcodes. The second sweep logs violations without failing, so a passing regression does not establish security.

**Transients in particular:** We check x1–x31 after each ordinary scoreboard step, but not within-cycle changes or direct corruption of x0.

## 6. Correlation with mutation

| | found / total |
|---|---|
| Before closing holes (`mutants_mine.yaml`) | 1 / 2 |
| After closing holes | 2 / 2 |

**Did closing holes raise the score?** Yes. Adding `test_jal_backward` exposed `jal_backward_wrong`, which forward-only random stimulus could not reach.

Hidden mutation results and detection speed were unavailable, and recorded results were not independently rerun. Alignment, reset behavior, and memory wrapping remain limitations.
