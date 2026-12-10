# Strategies: Track A, Group 4

## Strategy 1: A reference model, checked after every instruction

**What it is, and why here.** Every instruction runs on both the core and the ISS, and all 31 registers are compared after each one. It checks every instruction feature in our vplan (F1-F12, F14).

**What we did.** `env/core_env.py` (`run()` and `check()`), used by every test in `test_final.py`.

**What it showed.** It found all 8 released bugs and 1 of our 2 own bugs on its own.

```text
checked 1652 instructions against the ISS
==== found/total = 8/8  =  100.0%  (threshold 90%) ====
```

**What it cannot show.** It only compares registers, so a bad pc was not caught by it (that is why `test_jal_backward` checks pc itself). It also only fails when the core and the ISS disagree, so the off-table words both of them run are never flagged.

## Strategy 2: Constrained-random programs, shaped and probed

**What it is, and why here.** pyvsc builds random 63 instruction programs from the 12 instructions, with a small pool of registers so instructions use each other's results.

**What we did.** `env/stimulus.py`, `test_random_programs`, and `probe.py` to measure the stimulus without a simulator.

**What it showed.** 30 programs ran 1,652 instructions and closed kind_x_dest after 6 programs. The probe showed beq was taken 27 of 89 times.

```text
instructions run                      1100
beq                                     89
beq taken                               27
beq taken, two different registers      17
beq not taken                           62
```

**What it cannot show.** Random programs only jump forward, so beq_taken_x_dir stayed at 50% and `jal_backward_wrong` survived until we added two directed tests.

## What each one found that the other could not

The random programs reached far more cases than the smoke test (1,652 instructions vs about 20), but they only find a bug because the reference model checks every instruction. Neither one caught the off-table words. That took the directed sweep.
