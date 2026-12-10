# FINDINGS — Final Project Track A · Joshua Larenas & Caleb Allen

The mutation score represents how many faulty versions of the core our testbench was able to detect out of the total tested. Functional coverage measures how many of our testing scenarios were exercised. Neither guarantees that every possible fault can be detected.

## Score

| Pool | found | total | % |
|------|------:|------:|--:|
| released (practice) | 8 | 8 | 100% |
| our own bugs (`mutants_mine.yaml`) | 2 | 2 | 100% |
| hidden (reported at grading) | | | |

**Command run:**

```bash
python -m craft_mutate.mutate --tb capstone/riscv --sim icarus \
    --pool capstone/riscv/mutants_released.yaml --dut-dir capstone/riscv
```

**Command Output:**
```bash
clean RTL: 7 tests passed.

  [found  ] add_becomes_sub      (test-failed)  -- ALU ADD subtracts (breaks add/addi and all address arithmetic)
  [found  ] and_becomes_or       (test-failed)  -- ALU AND behaves like OR (and/andi wrong)
  [found  ] or_becomes_and       (test-failed)  -- ALU OR behaves like AND (or/ori wrong)
  [found  ] xor_becomes_and      (test-failed)  -- ALU XOR behaves like AND
  [found  ] beq_polarity         (test-failed)  -- BEQ branches on not-equal instead of equal
  [found  ] jal_link_wrong       (test-failed)  -- JAL writes the ALU result instead of the return address (pc+4)
  [found  ] pc_increment_2       (test-failed)  -- PC advances by 2 instead of 4 (instruction stream misaligns)
  [found  ] load_writeback_addr  (test-failed)  -- LW writes back the effective address instead of the loaded word

==== found/total = 8/8  =  100.0%  (threshold 90%) ====
```

## Survivors

**NOTE:** No mutants survived in our final suite. One of our own bugs survived before we added `test_jal_backward`.

| Mutant | What it changes | Reachable by my stimulus? | Observable by my checks? | Why it survived |
|--------|-----------------|---------------------------|--------------------------|-----------------|
| jal_backward_wrong | a jal with a negative offset uses the wrong immediate | no | yes | Reachability: random programs only jump forward |

## What I changed, and what it bought

| Change | Score before | Score after | Which survivors it caught |
|--------|-------------:|------------:|---------------------------|
| Added `test_jal_backward` | 1/2 | 2/2 | jal_backward_wrong |

## Security question

The spec says every word outside the 12 instructions is a no-op. `test_outside_the_table` tried one word for each of the 122 opcodes no instruction uses, and **0 of 122** changed state. `test_table_opcodes_outside_the_table` tried words that use one of the table's opcodes with a funct3/funct7 that is not in the table (sll, slt, bne, lb, sb, ...), and **101 of 131** changed state. The ISS does the same thing as the core for all but one of them (`0xc0340633`, where the core runs sub and the ISS runs add). So yes, encodings outside the contract can change state.

## Residual risk

1. **Data memory and pc (observability):** the scoreboard only compares registers, so a bad store or jump is only caught once it reaches a register.
2. **Bugs shared with the ISS (observability):** the scoreboard only fails when the core and the ISS disagree, and the security sweep shows they can be wrong the same way.
3. **Backward jumps in random programs (reachability):** random programs only jump forward, so backward branches and jumps are only tested by two directed tests.

**If I had another day:** I would add data memory and pc to the scoreboard check.
