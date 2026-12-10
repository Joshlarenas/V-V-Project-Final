# Coverage closure — RV32I Core · Caleb Allen & Joshua Larenas

## 1. The number

| | |
|---|---|
| Coverpoints closed | 4 / 4 |
| Cross `rv.kind_x_dest` closed | 20 / 20 bins |
| Cross `rv.beq_taken_x_dir` closed | 4 / 4 bins |
| Target declared in my vplan | 100% |
| Reached | 100% (42 / 42 bins) |
| Vectors to closure | 1,652 random instructions + 6 directed |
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

**Shape of the curve:** kind_x_dest climbed quickly and closed after 6 programs. beq_taken_x_dir stayed flat at 50% for all 30 programs.

**The last bins to close, and what it took:**

| Bin | Why it was rare | What I changed to hit it |
|-----|-----------------|--------------------------|
| (taken, backward), (not taken, backward) | The constraints only allow forward jumps, so random can never reach them | Directed test `test_loop_backward` |

**Why I stopped where I stopped:** Every bin was hit. We kept the full 30 programs so that bugs still have time to show up after the bins close.

## 3. Bin justification

| Bin | illegal / ignore | The claim | Authority (spec line, or the argument) |
|-----|------------------|-----------|----------------------------------------|
| (sw, x0), (sw, other) | ignore | sw has no rd | SPEC.md contract table, type S |
| (beq, x0), (beq, other) | ignore | beq has no rd | SPEC.md contract table, type B |

## 4. What the cross is aimed at

**The bug `rv.kind_x_dest` is aimed at:** an instruction that writes x0, or one that does not write its rd.

**A bug it would *not* see, even fully closed:** a wrong result for certain operand values, since the cross does not look at values.

## 5. Coverage vs. correctness — the blind spots

My model is closed and my suite is green. That still establishes nothing about:

1. **Operand values and immediates** — the model never bins them, so a bug that only shows up for a negative immediate or a certain value is not shown as reached.
2. **Data memory and pc** — the scoreboard only compares registers after each instruction, so a bad store or a bad jump target is only caught once it changes a register.
3. **Words outside the table** — the model only bins the 12 instructions. These are covered by the two sweep tests instead.

**Transients in particular:** registers are checked after every instruction, so a wrong value that gets overwritten later is still caught.

## 6. Correlation with mutation

| | found / total |
|---|---|
| Before closing holes (`mutants_mine.yaml`) | 1 / 2 |
| After closing holes | 2 / 2 |

**Did closing holes raise the score?** Yes. `jal_backward_wrong` survived until we added a backward jump (`test_jal_backward`). It was a reachability problem, since random programs only jump forward.
