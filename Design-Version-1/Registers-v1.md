# Registers

*This is Version 1 of the CPU design, which is now out-of-date.*

## User Accessible

|      |                     |                                                                          |
| -----| ------------------- | ------------------------------------------------------------------------ |
| `AC` | Accumulator         |                                                                          |
| `FL` | Flags               | ZERO (`Z`), CARRY (`C`) , SIGN (`S`), OVERFLOW (`V`)                     |
| `SH` | Stack Pointer MSB   |                                                                          |
| `SL` | Stack Pointer LSB   |                                                                          |
| `MH` | Memory Pointer MSB  | MSB of memory location use by `LOAD` and `STOR` instructions             |
| `JH` | Jump Address MSB    | MSB of jump-to address for the for `JUMP` and `JPxx` instructions        |
| `JL` | Jump Address LSB    | LSB of jump-to address; only used by the register mode version of `JUMP` |
| `PC` | Program Counter     | This is a 16-bit value, indirectly accessible through jump instructions  |

`SH` and `SL` are the MSB and LSB of the 16-bit `SP` register.

## Internal, Non-User-Accessible

|      |                 |                                  |
| ---- | --------------- | -------------------------------- |
| `IR` | Instruction     | Last opcode fetched from memory  |
| `OR` | Operand         | Last operand fetched from memory |

The `OR` (Operand Register) can be thought of as the second accumulator input to the ALU.

## History

| Date        | Changes  |
| ----------- | -------- |
| 02-Oct-2025 | Created  |
