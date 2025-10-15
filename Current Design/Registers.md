# Registers

*This is Version 2 of the CPU design.*

## User Accessible

|      |                     |                                                                          |
| -----| ------------------- | ------------------------------------------------------------------------ |
| `AA` | Accumulator A       |                                                                          |
| `AA` | Accumulator B       |                                                                          |
| `FL` | Flags               | ZERO (`Z`), CARRY (`C`) , SIGN (`S`), OVERFLOW (`V`)                     |
| `SH` | Stack Pointer MSB   |                                                                          |
| `SL` | Stack Pointer LSB   |                                                                          |
| `MH` | Memory Pointer MSB  | MSB of memory location use by `LOAD` and `STOR` instructions             |
| `ML` | Memory Pointer LSB  | LSB of memory location use by `LOAD` and `STOR` instructions             |
| `JH` | Jump Address MSB    | MSB of jump-to address for the for `JUMP` and `JPxx` instructions        |
| `JL` | Jump Address LSB    | LSB of jump-to address; only used by the register mode version of `JUMP` |
| `PC` | Program Counter     | This is a 16-bit value, indirectly accessible through jump instructions  |

`SH` and `SL` are the MSB and LSB of the 16-bit `SP` register.  
`MH` and `ML` are the MSB and LSB of the 16-bit `MR` register.  
`JH` and `JL` are the MSB and LSB of the 16-bit `JR` register.  

## Internal, Non-User-Accessible

|      |                 |                                  |
| ---- | --------------- | -------------------------------- |
| `IR` | Instruction     | Last opcode fetched from memory  |

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 15-Oct-2025 | Created - Design Version 2 |
