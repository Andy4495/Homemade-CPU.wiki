# Addressing Modes

## Supported Modes

Not all instructions support all of these modes.

| Mode      | Abbreviation | Description                                                           |
| --------- | ------------ | --------------------------------------------------------------------- |
| Register  | REG          | Operand is a CPU register selected by the instruction                 |
| Immediate | IMM          | Operand is included in instruction itself; denoted with `#`           |
| Direct    | DIR          | Instruction contains the address of operand; denoted with `(` and `)` |
| Indirect  | IND          | Operand is implicit in the instruction                                |
| Bit       | BIT          | Manipulate a specific bit within a register                           |

## Unsupported Modes

Register Indirect and/or Indexed addressing modes may be supported at a future time, either by the Assembler or the CPU directly.

## History

| Date        | Changes  |
| ----------- | -------- |
| 02-Oct-2025 | Created  |
