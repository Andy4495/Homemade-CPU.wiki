# Opcodes

*This is Version 2 of the CPU design.*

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
Opcode  Mnemonic  100 ii bbb
------  --------  ----------
80      BCAA  0   100 00 000
81      BCAA  1   100 00 001
82      BCAA  2   100 00 010
83      BCAA  3   100 00 011
84      BCAA  4   100 00 100
85      BCAA  5   100 00 101
86      BCAA  6   100 00 110
87      BCAA  7   100 00 111
88      BSAA  0   100 01 000
89      BSAA  1   100 01 001
8A      BSAA  2   100 01 010
8B      BSAA  3   100 01 011
8C      BSAA  4   100 01 100
8D      BSAA  5   100 01 101
8E      BSAA  6   100 01 110
8F      BSAA  7   100 01 111
90      BCFL  0   100 10 000
91      BCFL  1   100 10 001
92      BCFL  2   100 10 010
93      BCFL  3   100 10 011
94      BCFL  4   100 10 100
95      BCFL  5   100 10 101
96      BCFL  6   100 10 110
97      BCFL  7   100 10 111
98      BSFL  0   100 11 000
99      BSFL  1   100 11 001
9A      BSFL  2   100 11 010
9B      BSFL  3   100 11 011
9C      BSFL  4   100 11 100
9D      BSFL  5   100 11 101
9E      BSFL  6   100 11 110
9F      BSFL  7   100 11 111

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
