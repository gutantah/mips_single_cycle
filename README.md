# MIPS32 Single-Cycle Processor (VHDL)

A 32-bit single-cycle MIPS processor implemented in VHDL and verified on a **Digilent Nexys A7** FPGA board.

## Overview

Each instruction is fetched, decoded, executed, accesses memory, and writes back to the register file within a single clock cycle. The design includes a mono-pulse generator (`mpg`) for manual clock stepping and a 7-segment display controller (`ssd`) for inspecting internal processor signals on the FPGA.

## Architecture & Source Files (`src/`)

| File | Entity | Description |
| :--- | :--- | :--- |
| `test_env.vhd` | `test_env` | Top-level module connecting all processor stages, FPGA I/O, LEDs, and display MUX |
| `instruction_fetch.vhd` | `InstructionFetch` | Program Counter (PC), next-PC logic (`PC+4`, branch, jump), and 64×32-bit Instruction ROM |
| `InstrDecoder.vhd` | `InstrDecoder` | 32×32-bit Register File, register destination MUX, and immediate sign/zero extension |
| `UnitateControl.vhd` | `ControlUnit` | Main Control Unit decoding the 6-bit opcode into datapath control signals |
| `instruction_execute.vhd` | `InstructionExecute` | ALU Control, 32-bit ALU, `Zero` flag, and branch target address adder |
| `mem.vhd` | `MEM` | Memory stage wrapper around Data RAM |
| `ram.vhd` | `Ram` | 64×32-bit Data RAM (synchronous write, asynchronous read) |
| `mpg.vhd` | `mpg` | Button debouncer / mono-pulse generator for manual clock stepping |
| `ssd.vhd` | `ssd` | 8-digit hexadecimal 7-segment display driver |

## Supported Instructions

| Type | Instructions |
| :--- | :--- |
| **R-Type** | `add`, `sub`, `and`, `or`, `xor`, `sll`, `srl`, `slt` |
| **I-Type** | `addi`, `andi`, `lw`, `sw`, `beq`, `bne` |
| **J-Type** | `j` |

## Built-in Test Program

The Instruction ROM (`instruction_fetch.vhd`) and Data RAM (`ram.vhd`) are preloaded with a test program:

1. Reads `Min` (`10`), `Max` (`20`), and array length `N` (`3`) from RAM byte addresses `0`, `4`, and `8`.
2. Iterates over the array starting at byte address `20` (`[5, 14, 16]`) and computes separate sums for even and odd elements within `[Min, Max]`.
3. Writes the larger sum to byte address `12` (expected: `14 + 16 = 30` / `0x0000001E`).
4. Reverses all 32 bits of the maximum sum and writes the result to byte address `16` (expected: `0x78000000`).

## FPGA Controls (Nexys A7)

- **`btn(0)`**: Single-step clock pulse (via `mpg`)
- **`btn(1)`**: Reset Program Counter to `0`
- **`sw(7 downto 5)`**: Selects the 32-bit value shown on the 7-segment display:
  - `000`: Current Instruction
  - `001`: `PC + 4`
  - `010`: Register File `RD1`
  - `011`: Register File `RD2`
  - `100`: Extended Immediate (`ext_imm`)
  - `101`: ALU Result
  - `110`: Data RAM Read Data
  - `111`: Write-Back Data (`WD`)
- **`led(11 downto 0)`**: Displays active control signals:
  - `led(11 downto 9)`: `ALUOp`
  - `led(8)`: `RegDst`
  - `led(7)`: `ExtOp`
  - `led(6)`: `ALUSrc`
  - `led(5)`: `Branch` (`beq`)
  - `led(4)`: `BNE`
  - `led(3)`: `Jump`
  - `led(2)`: `MemWrite`
  - `led(1)`: `MemToReg`
  - `led(0)`: `RegWrite`

## Additional Files

- `schematic.pdf` — Synthesized RTL schematic
