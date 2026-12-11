# 5-Stage Pipelined MIPS32 Processor (Verilog)

A 5-stage pipelined processor in Verilog implementing a subset of the MIPS32 instruction set. The pipeline runs IF, ID, EX, MEM and WB on a two-phase clock.

## What the design contains

- 32 x 32-bit register file, R0 hardwired to zero
- 32-bit program counter
- 1024 x 32-bit word-addressable memory
- Two non-overlapping clock phases, `clk1` and `clk2`
- Pipeline registers between stages: IF/ID, ID/EX, EX/MEM, MEM/WB
- Branches resolved in EX; the instruction fetched behind a taken branch is dropped
- `HLT` stops the pipeline in WB

## Instructions supported

| Group | Instructions |
| --- | --- |
| Register to register | ADD, SUB, AND, OR, SLT, MUL |
| Immediate | ADDI, SUBI, SLTI |
| Memory | LW, SW |
| Branch | BEQZ, BNEQZ |
| Control | HLT |

Every instruction is decoded into a type (RR_ALU, RM_ALU, LOAD, STORE, BRANCH, HALT) that decides what the remaining stages do with it.

## Files

- `mips_top.v` - the processor. One module, `pipe_MIPS32`, holding the pipeline registers, the decode table, the ALU, the register file and the memory interface.
- `mips_tb.v` - the testbench. Drives the two clock phases, preloads a short machine-code program into memory, runs 20 cycles, prints R0 to R5 and writes `mips.vcd`.

## Running it

With Icarus Verilog:

```sh
iverilog -o mips mips_top.v mips_tb.v
vvp mips
```

The testbench prints:

```
R0 -  0
R1 - 10
R2 - 20
R3 - 25
R4 - 30
R5 - 55
```

The program adds 10 and 20 into R4, then 30 and 25 into R5, then halts.

For the waveforms: `gtkwave mips.vcd`. It also runs on EDA Playground with Icarus Verilog as the simulator.

## Author

Mohamed Galal, Computer Engineering student.
[GitHub](https://github.com/galal241359) | [LinkedIn](https://www.linkedin.com/in/mohamed-galal-2133662a8) | [Google Scholar](https://scholar.google.com/citations?user=1NoDvhIAAAAJ)
