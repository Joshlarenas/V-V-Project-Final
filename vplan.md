# Verification plan — RV32I Core

**Author:** Caleb Allen, Josh Larenas **Spec version:** 1 **Date:** 12/10/2026

> A vplan is an argument that "done" is definable before you write tests. Every
> row here should be something you could defend in a signoff meeting. Rows you
> cannot defend are the honest content of the Risk section, not omissions.

## 1. Scope

**In scope:** This plan claims to verify that the core meets the 12 instruction contract in SPEC.md, the register model, the memory map, and reset.
**Out of scope:** Byte and halfword loads/stores and the rest of RV32I, which the spec says are out of scope.
**Assumptions about the environment:** Assumes the ISS (golden model) is correct and adheres to the spec.

## 2. Feature list

| ID | Feature | Req | Priority | How it is verified |
|----|---------|-----|----------|--------------------|
| F1 | add: rd = rs1 + rs2 | contract table | H | CRV |
| F2 | sub: rd = rs1 - rs2 | contract table | H | CRV |
| F3 | and: rd = rs1 & rs2 | contract table | H | CRV |
| F4 | or: rd = rs1 \| rs2 | contract table | H | CRV |
| F5 | xor: rd = rs1 ^ rs2 | contract table | H | CRV |
| F6 | addi: rd = rs1 + sext(imm) | contract table | H | CRV |
| F7 | andi: rd = rs1 & sext(imm) | contract table | H | CRV |
| F8 | ori: rd = rs1 \| sext(imm) | contract table | H | CRV |
| F9 | lw: rd = DMEM[rs1 + sext(imm)] | contract table | H | CRV |
| F10 | sw: DMEM[rs1 + sext(imm)] = rs2 | contract table | H | CRV |
| F11 | beq: if rs1 == rs2, pc += imm; else + 4 | contract table | H | CRV, directed |
| F12 | jal: rd = pc + 4, then pc += imm | contract table | H | CRV, directed |
| F13 | any other word is a no-op | "Everything else decodes to a NOP" | H | directed |
| F14 | x0 reads 0 and ignores writes | Register model | H | CRV |
| F15 | memory index = (addr >> 2) mod 64 | Memory map | M | CRV |
| F16 | reset returns pc to 0 | Reset | M | CRV |

## 3. Coverage model

| ID | Coverpoint | Bins | Why these bins |
|----|-----------|------|----------------|
| C1 | rv.kind | the 12 instructions | Tests every instruction in the contract. |
| C2 | rv.dest | x0, other | Tests writes to x0. |
| C3 | rv.beq_taken | taken, not taken | Tests both outcomes of beq. |
| C4 | rv.beq_dir | backward, forward | Tests both branch directions. |

**Crosses**

| ID | Cross | The interaction it is aimed at |
|----|-------|-------------------------------|
| X1 | kind_x_dest | Testing every instruction with and without x0 as the destination |
| X2 | beq_taken_x_dir | Testing taken and not taken branches in both directions |

**Illegal / ignore bins:** sw and beq are ignored in X1 because they have no rd (SPEC.md contract table, types S and B).

## 4. Test matrix

| Test | Features | Kind | Pass criterion |
|------|----------|------|----------------|
| test_smoke | F1-F12 | directed | every register matches the ISS |
| test_first_program | F1, F6, F9, F10 | directed | every register matches the ISS, each step |
| test_random_programs | F1-F12, F14-F16 | random | the same, for 30 programs from one seed |
| test_loop_backward | F11 | directed | the same, and the loop ends at the halt |
| test_jal_backward | F12 | directed | pc matches the ISS and the jump lands on the halt |
| test_outside_the_table | F13 | directed | registers and memory unchanged; pc moves by 4 |
| test_table_opcodes_outside_the_table | F13 | directed | counts the words that change state |

## 5. Risk and spec ambiguity

| # | Ambiguity or risk | Where in the spec | How I resolved it | Residual |
|---|-------------------|-------------------|-------------------|----------|
| 1 | The register file has no reset, so on Icarus an unwritten register reads X. | Reset | load() writes every register | N/A |
| 2 | While rst_n is low the core still runs the word at pc. | Reset | load() fills imem with no-ops during reset | N/A |
| 3 | The instruction memory wraps past word 63. | Memory map | random programs only jump forward | wrap is not tested |
| 4 | Words with a table opcode but an unlisted funct3/funct7. | "Everything else decodes to a NOP" | tested | the core runs them (see FINDINGS.md) |

## 6. Closure criteria

- Functional coverage target: **100%** of the model in section 3
- Mutation target: **18/20** on the hidden pool
- Assertions: none
- What I will report as **not verified**: This plan does not verify that the data memory or pc match the ISS after every random instruction, since the scoreboard only compares registers. It does not test the instruction memory wrapping past word 63, unaligned addresses, or what a real instruction does while reset is held low. It also does not test every possible operand value.
