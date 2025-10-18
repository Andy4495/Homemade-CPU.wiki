# Addressing Modes

*This is Version 2 of the CPU design.*

[Addressing modes][2] define how instructions identify the operand(s) of each instruction.

## Supported Modes

See the [Instructions][1] wiki page to see which addressing modes are supported by each CPU instruction.

| Mode              | Abbrev   | Description                                                                |
| ----------------- | -------- | -------------------------------------------------------------------------- |
| Immediate         | IMM      | Operand is a literal value, either a 4-bit value preceded by `#`, or a constant implied by the opcode   |
| Register Indirect | IND      | Register contains the address of the operand                               |
| Register Direct   | DIR      | Operands are CPU registers, result is placed in register, no memory access |
| Implicit          | IMP      | Stack operations implicity use and update SP.                              |
| Bit               | BIT      | Manipulate a specific bit within a register                                |
| Other             | N/A      | Instructions that don't have operands or an addressing mode                |

## Unsupported Modes

Register Indirect and/or Indexed addressing modes may be supported at a future time, either by the Assembler or the CPU directly.

Direct mode is not supported due to the lack of available bits in the opcode.

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 15-Oct-2025 | Created - Design Version 2 |
| 18-Oct-2025 | Optimizing the instruction set, better addressing mode grouping |

[1]: https://github.com/Andy4495/Homemade-CPU/wiki/New-Instructions
[2]: https://en.wikipedia.org/wiki/Addressing_mode
