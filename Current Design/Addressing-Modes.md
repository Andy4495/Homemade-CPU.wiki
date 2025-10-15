# Addressing Modes

*This is Version 2 of the CPU design.*

## Supported Modes

See the [Instructions][1] wiki page to see which addressing modes are supported by each CPU instruction.

| Mode      | Abbreviation | Description                                                           |
| --------- | ------------ | --------------------------------------------------------------------- |
| Register  | REG          | Operand is a CPU register encoded in the opcode.                      |
| Immediate | IMM          | Operand is a literal value included as second byte of the instruction; denoted with `#`   |
| Indirect  | IND          | Operand is implicit in the instruction                                |
| Bit       | BIT          | Manipulate a specific bit within a register                           |
| Constants | CON          | Instruction loads a constant into a register, both specified implicitly |

## Unsupported Modes

Register Indirect and/or Indexed addressing modes may be supported at a future time, either by the Assembler or the CPU directly.

Direct mode is not supported due to the lack of available bits in the opcode.

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 15-Oct-2025 | Created - Design Version 2 |

[1]: https://github.com/Andy4495/Homemade-CPU/wiki/New-Instructions
