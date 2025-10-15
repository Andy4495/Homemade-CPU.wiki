# Opcodes

*This is Version 2 of the CPU design.*

After working through the CPU design to support the two byte opcodes list, I realized that I need to use 8-bit instructions, not 16-bit. Most of the instructions don't use the second byte, wasting memory space and clock cycles. Also, since 2 clock cycles were needed to fetch the instruction, then the execution phase also needed to take 2 clock cycles.

Other RISC CPUs use the memory data path size as the instruction length, so that the entire instruction can be read in one memory access. This works well for 16, 32 and 64-bit CPUs, because even after encoding the instructions, there are still many bits left over to encode an immediate value.

So what I really need to do is fit my instructions into 8-bit opcodes. Other alternatives would be to switch to a Harvard architecture with a 16-bit wide ROM for instructions, and a separate 8-bit RAM for data. That is how Gigatron does it, but this feels like breaking a key design goal to make an 8-bit processor (8-bit data bus, 16-bit address bus).

In order to fit all instructions into 8 bits, then only 4 bits are available for an operand. So it will take 2 instructions load an 8 bit immediate value, or 4 instructions to load a 16 bit immediate (e.g., for a jump). This can be masked from the user by having the assembler support full 8-bit or 16-bit immediates.

So, this new design and instruction set makes the following changes to version 1 of the design:

- All opcodes are 8-bits, supporting a 4-bit immediate operand for a small set of instructions
- Rename `AC` to `AA` (accumulator A) and create new `AB` (accumulator B) -- `AB` replaces `OR`, plus it is slightly more usable as a general-purpose register
- Create a new register `ML`, which combined with `MH` create a 16-bit register, `MR`, used as the memory location for `LOAD (MR)` and `STOR (MR)` instructions
- The rotate instructions `RRTC` and `RLTC` don't quite work for the purpose I was considering (multi-byte multiply and divide). They will be replaced by:
  - `SRAC` (shift right arithmetic through `C`), for signed integers
  - `SRLC` (shift right logical through `C`), for unsigned integers
  - `SLLC` (shift left logical through `C`), for either signed or unsigned
  - The other rotate instructions are removed
- Add instructions `INCA`, `INCB`, `DECA`, `DECB`, `DECM`
- Flag bits are in the upper nibble of `FL` so that `S` flag is bit 7 (same as the sign bit in a byte)
- Some other opcode mnemonics are renamed for clarity

## Opcode format

### Immediate Addressing Mode (`0 ooo dddd`)

Bit 7 will indicate if this instruction uses immediate addressing mode.

```text
0 - Immediate addressing mode
1 - Other addressing mode
```

#### `ooo` and `dddd`

For immediate mode opcodes, bits 6 to 4 specify the instruction, and bits 3 - 0 are the 4-bit immediate value.

### Bit and Constants Addressing Modes (`10 ------`)

Bit addressing mode and constants instructions will have bits 7 to 5 set to `100`.

#### Bit Addressing Mode (`100 ii bbb`)

##### `iii`

Bits 4 to 3 specify the instruction type:

```text
00 - BCAA bbb    ; Clear bit bbb in AA
01 - BSAA bbb    ; Set bit bbb in AA
10 - BCFL bbb    ; CLear bit bbb in FL
11 - BSFL bbb    ; Set bit bbb in FL
```

##### `bbb`

Bits 2 to 0 specify the bit position:

```text
000 - Bit 0
001 - Bit 1
010 - Bit 2
011 - Bit 3
100 - Bit 4 - V Flag
101 - Bit 5 - C Flag
110 - Bit 6 - Z Flag
111 - Bit 7 - S Flag
```

#### Constants Addressing Mode (`101 iiiii`)

Constant addressing mode has bits 7 to 5 set to `101`. The remaining bits specify the instruction.

### Indirect Addressing Mode (`11 iiiiii`)

Bits 7 and 6 set to `11` specify indirect addressing mode. The registers used are implicit in the instruction, as follows:

- Two operand ALU instructions (`COMP`, `SUBB`, `ADDD`, `ANDD`, `ORRR`, `XORR`) use registers `AA` and `AB`
- Single operand ALU instructions (`NOTT`, `NEGG`, shift) use register `AA`
- For `LOAD` instructions, `AA` is the destination
- For `STOR` instructions, `AA` is the source
- `JR` is the jump-to location for all conditional and unconditional jumps
- `INCM` increments the 16-bit `MR` register
- `INCA` increments `AA` (`AA` += 1); updates `Z` flag, other flags cleared
- `DECA` decrements `AA` (`AA` -= 1); updates `Z` flag, other flags cleared
- `INCB` increments `AB` ; updates `Z` flag, other flags cleared
- `DECB` decrements `AB` ; updates `Z` flag, other flags cleared

#### `iiiiii`

Bits 5 to 0 specify the instruction.

## Opcode List

Opcodes which are not listed are reserved for future use. Functionality of unlisted opcodes should not be assumed to work the same in future iterations of the CPU.

```text
Immediate Mode
                  Bit fields
Opcode  Mnemonic  0 ooo dddd
------  --------  ----------
0x      LDAL #dd  0 000 dddd
1x      LDAH #dd  0 001 dddd
2x      LDBL #dd  0 010 dddd
3x      LDBH #dd  0 011 dddd
4x      LJLL #dd  0 100 dddd
5x      LJLH #dd  0 101 dddd
6x      LJHL #dd  0 110 dddd
7x      LJHH #dd  0 111 dddd

Bit Addressing Mode
                  Bit fields
Opcode  Mnemonic  10 iii bbb
------  --------  ----------
80      BCAA  0   10 000 000
81      BCAA  1   10 000 001
82      BCAA  2   10 000 010
83      BCAA  3   10 000 011
84      BCAA  4   10 000 100
85      BCAA  5   10 000 101
86      BCAA  6   10 000 110
87      BCAA  7   10 000 111
88      BSAA  0   10 001 000
89      BSAA  1   10 001 001
8A      BSAA  2   10 001 010
8B      BSAA  3   10 001 011
8C      BSAA  4   10 001 100
8D      BSAA  5   10 001 101
8E      BSAA  6   10 001 110
8F      BSAA  7   10 001 111
90      BCFL  0   10 010 000
91      BCFL  1   10 010 001
92      BCFL  2   10 010 010
93      BCFL  3   10 010 011
94      BCFL  4   10 010 100
95      BCFL  5   10 010 101
96      BCFL  6   10 010 110
97      BCFL  7   10 010 111
98      BSFL  0   10 011 000
99      BSFL  1   10 011 001
9A      BSFL  2   10 011 010
9B      BSFL  3   10 011 011
9C      BSFL  4   10 011 100
9D      BSFL  5   10 011 101
9E      BSFL  6   10 011 110
9F      BSFL  7   10 011 111

Constants Addressing Mode
                  Bit fields
Opcode  Mnemonic  101  iiiii
------  --------  ----------
A0      LDA0      101  00000
A1      LDA1      101  00001
A3      LDAF      101  00011
A4      LDB0      101  00100
A5      LDB1      101  00101
A7      LDBF      101  00111
A8      LDSF      101  01000

Indirect Addressing Mode
                   Bit fields
Opcode  Mnemonic   11  iiiiii
------  ---------  ----------
C0      LOAD (MR)  11  000000
C1      LOAD AB    11  000001
C2      LOAD SL    11  000010
C3      LOAD SH    11  000011
C4      LOAD ML    11  000100
C5      LOAD MH    11  000101
C6      LOAD JL    11  000110
C7      LOAD JH    11  000111
C8      STOR (MR)  11  001000
C9      STOR AB    11  001001
CA      STOR SL    11  001010
CB      STOR SH    11  001011
CC      STOR ML    11  001100
CD      STOR MH    11  001101
CE      STOR JH    11  001110
CF      STOR JL    11  001111
D0      PUSH AA    11  010000
D1      PUSH AB    11  010001
D2      PUSH SL    11  010010
D3      PUSH SH    11  010011
D4      PUSH ML    11  010100
D5      PUSH MH    11  010101
D6      PUSH JH    11  010110
D7      PUSH JL    11  010111
D8      POPP AA    11  011000
D9      POPP AB    11  011001
DA      POPP SL    11  011010
DB      POPP SH    11  011011
DC      POPP ML    11  011100
DD      POPP MH    11  011101
DE      POPP JH    11  011110
DF      POPP JL    11  011111
E0      COMP       11  100000
E1      SUBB       11  100001
E2      ADDD       11  100010
E3      ANDD       11  100011
E4      ORRR       11  100100
E5      XORR       11  100101
E6      NAND       11  100110
E7      NORR       11  100111
E8      NOTT       11  101000
E9      NEGG       11  101001
EA      SHRL       11  101010
EB      SHLL       11  101011
EC      SHRA       11  101100
ED      SRLC       11  101101
EE      SLLC       11  101110
F0      JPVC       11  110000
F1      JPSC       11  110001
F2      JPCC       11  110010
F3      JPZC       11  110011
F4      JPVC       11  110100
F5      JPSC       11  110101
F6      JPCC       11  110110
F7      JPZC       11  110111
F8      INCA       11  111000
F9      DECA       11  111001
FA      INCB       11  111010
FB      DECB       11  111011
FC      INCM       11  111100
FD      JUMP       11  111101
FE      NOOP       11  111110
FF      HALT       11  111111
```

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 13-Oct-2025 | Created - Design Version 2 |
