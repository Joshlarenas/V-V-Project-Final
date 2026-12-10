# FINDINGS — Final Project Track A · Joshua Larenas & Caleb Allen & Samuel Platzer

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
| jal_backward_wrong | a jal calculates the wrong target when the offset is negative | no | yes | Reachability: random programs only jump forward, meaning it never executed a negative offset|

## What I changed, and what it bought

| Change | Score before | Score after | Which survivors it caught |
|--------|-------------:|------------:|---------------------------|
| Added `test_jal_backward` | 1/2 | 2/2 | jal_backward_wrong |

## Security question

According to the spec, anything outside the 12 supported instructions should act as a NOP (no operation. In test_outside_the_table, we tested one encoding for each of the 122 unused opcodes, and 0 of 122 changed state. In test_table_opcodes_outside_the_table, we tested encodings that used a supported opcode with an unsupported funct3 or funct7 combination, and 101 of 131 changed state. The ISS and the core agreed on all but one encoding, 0xc0340633. For this, the core ran sub and the ISS ran add. This shows that encodings outside the 12 supported instructions can change the core’s state.

## Residual risk

1. **Data memory and pc (observability):** the scoreboard only checks registers, so a bad store or jump is only caught once it reaches a register.
2. **Bugs shared with the ISS (observability):** the scoreboard only fails when the core and the ISS dont match each other, and the security sweep shows they can both behave the same and still be incorrect for the spec..
3. **Backward jumps in random programs (reachability):** random programs only jump forward, so backward branches and jumps are only tested by two directed tests.

**If I had another day:** If we had another day, we would update the scoreboard to check the program counter and data memory after each instruction. We would also add a check based directly on the spec to make sure unsupported encodings act as NOPs, since the core and ISS can make the same mistake. Finally, we would add backward branches and jumps to the random tests and limit how long each program can run so it can’t loop forever.

