# Instructions

*This is Version 1 of the CPU design, which is now out-of-date.*

## Core Instructions

These instructions are implemented in the CPU hardware directly.

Four-character fixed-length mnemonics are used to simplify the assembler implementation.

The Flags column indicates how flags are affected by the operation:

  `-`: Flag is not affected  
  `0`: Flag is cleared  
  `1`: Flag is set  
  `Z`, `C`, `S`, `V`: Flag value depends on result of operation  

| Mnemonic | Description                              | Mode          | `ZCSV` (Flags) | Notes |
| -------- | ---------------------------------------- | ------------- | -------------- | ----- |
| `LOAD`   | Immediate, memory, or register into `AC` | IMM, DIR, REG | `----`         |       |
| `STOR`   | `AC` into memory or register             | DIR, REG      | `----`         |       |
| `PUSH`   | Push register onto the stack             | REG, IMM      | `----`         |       |
| `POPP`   | Pop stack into register                  | REG           | `----`         |       |
| `COMP`   | Subtract from `AC`, result discarded     | IMM           | `ZCSV`         |       |
| `SUBB`   | Subtract from `AC`                       | IMM           | `ZCSV`         |       |
| `ADDD`   | Add to `AC`                              | IMM           | `ZCSV`         |       |
| `ANDD`   | Bitwise AND with `AC`                    | IMM           | `Z000`         |       |
| `ORRR`   | Bitwise OR with `AC`                     | IMM           | `Z000`         |       |
| `XORR`   | Bitwise XOR with `AC`                    | IMM           | `Z000`         |       |
| `NAND`   | Bitwise NAND with `AC`                   | IMM           | `Z000`         |       |
| `NORR`   | Bitwise NOR with `AC`                    | IMM           | `Z000`         |       |
| `NOTT`   | Bitwise NOT on `AC`                      | IND           | `Z000`         | 1's complement     |
| `SHRL`   | Shift right logical on `AC`              | IND           | `ZC00`         | Bit 0 is shifted into Carry flag; bit 7 is set to 0 |
| `SHLL`   | Shift left logical on `AC`               | IND           | `ZC00`         | Bit 7 is shifted into Carry flag; bit 0 is set to 0 |
| `SHRA`   | Shift right arithmetic on `AC`           | IND           | `ZCS0`         | Bit 7 is shifted into itself and bit 6; bit 0 is shifted into Carry flag |
| `ROTR`   | Rotate right  on `AC`                    | IND           | `ZCS0`         | Bit 0 is shifed into Carry flag |
| `RRTC`   | Rotate right through carry  on `AC`      | IND           | `ZCS0`         | Carry flag shifted into bit 7; bit 0 shifted into Carry flag |
| `ROTL`   | Rotate left  on `AC`                     | IND           | `ZCS0`         | Bit 7 is shifted into Carry flag |
| `RLTC`   | Rotate left through carry  on `AC`       | IND           | `ZCS0`         | Carry flag shifted into bit 0; but 7 shifted into Carry flag |
| `BITC`   | Clear a bit in `AC`                      | BIT           | `----`         |       |
| `BITS`   | Set a bit in `AC`                        | BIT           | `----`         |       |
| `CLRV`   | Clear Overflow flag bit                  | BIT           | `---0`         |       |
| `CLRS`   | Clear Sign flag bit                      | BIT           | `--0-`         |       |
| `CLRC`   | Clear Carry flag bit                     | BIT           | `-0--`         |       |
| `CLRZ`   | Clear Zero flag bit                      | BIT           | `0---`         |       |
| `SETV`   | Set Overflow flag bit                    | BIT           | `---1`         |       |
| `SETS`   | Set Sign flag bit                        | BIT           | `--1-`         |       |
| `SETC`   | Set Carry flag bit                       | BIT           | `-1--`         |       |
| `SETZ`   | Set Zero flag bit                        | BIT           | `1---`         |       |
| `JPVC`   | Jump if Overflow flag is clear           | IMM           | `----`         |       |
| `JPSC`   | Jump if Sign flag is clear               | IMM           | `----`         |       |
| `JPCC`   | Jump if Carry flag is clear              | IMM           | `----`         |       |
| `JPZC`   | Jump if Zero flag is clear               | IMM           | `----`         |       |
| `JPVS`   | Jump if Overflow flag is set             | IMM           | `----`         |       |
| `JPSS`   | Jump if Sign flag is set                 | IMM           | `----`         |       |
| `JPCS`   | Jump if Carry flag is set                | IMM           | `----`         |       |
| `JPZS`   | Jump if Zero flag is set                 | IMM           | `----`         |       |
| `JUMP`   | Unconditional jump                       | IMM, REG      | `----`         | Only the `JL` register is supported in Register mode. |
| `NOOP`   | No operation                             | N/A           | `----`         |       |
| `HALT`   | Stop fetching new instructions           | N/A           | `----`         |       |

### Notes on Specific Instructions

#### `LOAD` and `STOR`

`LOAD` instructions load the operand into register `AC`. `STOR` instructions store the contents of register `AC` into the location specified by the operand (either a register or a memory location). This means that the `LOAD AC` and `STOR AC` instructions essentially act like no-ops, since they don't change the state of the CPU besides taking a clock cycle to execute.

#### `ADDD` and `SUBB`

The Carry bit is included in the sum or difference. Be sure to clear the Carry flag (`CLRC`) before executing `ADDD` or `SUBB` if you don't want it included in the calculation.

In other words, `ADDD #dd` is implemented as `AC` = `AC` + `dd` + `C` and `SUBB #dd` is implemented as `AC` = `AC` - `dd` - `C`.

#### `RRTC` and `RLTC`

The "rotate through carry" instructions are included in order to simplify multi-byte shift operations. For example, if you wanted to divide a signed 16-bit value by 2, you could use the following:

```text
    LOAD A,(MSB)
    SHRA A      ; Previous bit 0 of MSB is now in Carry flag
    STOR A,(MSB)
    LOAD A,(LSB)
    RRTC A      ; Bit 0 from MSB is shifted into bit 7 of LSB through Carry flag
    STOR A,(LSB)
```

#### `BITC` and `BITS`

The bit operations (`BITC` and `BITS`) are included at this level because they do not impact the flags. Simulating these operations with AND or OR would have the side effect of changing the flag bits.

However, an alternate implementation could have these instructions implemented as OR (set bit) or AND (clear bit) with the appropriate bit mask, but with flag changes inhibited. Instead of having 8 different opcodes (one for each bit) postion for each instruction, the instruction operand (second byte) would indicate the bit mask to use. This could even go as far as having the assembler implement the mnemonic `BITS 7` to `BITS #0b10000000`, so that the assembly code looks the same regardless of how it is implemented.

#### `SETx` and `CLRx`

The set and clear instructions for the flags (`SETx` and `CLRx`) are included in the core CPU instructions because it is cumbersome to perform this operation without any other side effects.

#### `HALT`

TBD: Should the `HALT` instruction set an externally accessible hardware line to signal that the CPU is halted?

## Instructions Implemented by the Assembler

In addition to core instructions listed above, several additional instructions will be supported by the assembler.  These can easily be implemented by stringing together several basic CPU opcodes.

| Mnemonic | Description                              | Flags (ZCSV)   | Notes |
| -------- | ---------------------------------------- | -------------- | ----- |
| `AD16`   | Add two 16 bit values                    | `ZCSV`         |       |
| `SU16`   | Subtract two 16 bit values               | `ZCSV`         |       |
| `CM08`   | 2's complement 8 bit value               | `Z0S0`         |       |
| `CM16`   | 2's complement 16 bit value              | `Z0S0`         |       |
| `XNOR`   | Bitwise XNOR on `AC`                     | `Z000`         | `XORR` then `NOTT` |
| `LJMP`   | Long jump                                | ----           | Combines `LOAD JH,#MSB` and `JUMP #LSB` into an easier-to-read single instruction |
| `CALL`   | Call subroutine                          | ----           | Push `PC`, `FL`, `AC`, `MH`, `JH` to stack and jump to location |
| `RETU`   | Return from subroutine                   | ----           | Pop `PC`, `FL`, `AC`, `MH`, `JH` from stack and continue at PC  |
| `CAZS`   | Call subroutine if Zero flag set         | ----           |       |
| `CAZC`   | Call subroutine if Zero flag clear       | ----           |       |
| `CACS`   | Call subroutine if Carry flag set        | ----           |       |
| `CACC`   | Call subroutine if Carry flag clear      | ----           |       |
| `CASS`   | Call subroutine if Sign flag set         | ----           |       |
| `CASC`   | Call subroutine if Sign flag clear       | ----           |       |
| `CAVS`   | Call subroutine if Overflow  flag set    | ----           |       |
| `CAVC`   | Call subroutine if Overflow  flag clear  | ----           |       |

The `CALL` instruction needs to calculate the "future" PC value at the end of the call sequence (probably 16 bytes later than current PC), and then use the immediate mode of `PUSH` to store the return address to the stack.

The `RETU` instruction needs pop the return address to `JH` and `JL` and then use the register mode version of the `JUMP` command.

Index mode instructions may be added later. These aren't strictly necessary, but make using arrays a lot easier.

## History

| Date        | Changes  |
| ----------- | -------- |
| 02-Oct-2025 | Created  |
| 09-Oct-2025 | Instruction cleanup |
