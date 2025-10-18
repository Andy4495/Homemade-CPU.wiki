# Opcodes

*This is Version 2 of the CPU design.*

## Opcode format

### Addressing Mode - Bit 7

Immediate addressing mdoe is indicated with bit 7 set to 1. Other addressing modes have bit 7 set to 0.

Bit 7 will indicate if this instruction uses immediate addressing mode.

```text
0 - Other addressing mode
1 - Immediate addressing mode
```

#### Bit Addressing Mode (`000 r v bbb`)

Bit Addressing modes has bits 7 - 5 set to `000`. Bits 4 - 0 specify the register and operation.

##### Bit 4 `r`

Bit 4 indicates the register:

```text
0 - AA
1 - FL
```

#### Bit 3 `v`

Bit 3 indicates whether to set or clear the bit:

```text
0 - Clear bit
1 - Set bit
```

#### Bits 2 - 0 `bbb`

Bits 2 - 0 indicate the specific bit position:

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

#### Indirect Addressing Mode (`0010 iiii`)

Indirect addressing mode has bits 7 - 4 set to `0010`. Bits 3 - 0 specify the individual instruction.

#### Implicit Addressing Mode (`0011 iiii`)

Implicit addressing mode has bit 7 - 4 set to `0011`. Bits 3 - 0 specify the individual instruction.

#### Direct Addressing Mode (`01 iiiiii`)

Direct addressing mode (plus the `NOOP` and `HALT` instructions) has bits 7 - 6 set to `01`. Bits 5 - 0 specify the individual instruction.

#### Immediate Addressing Mode (`1 rrr dddd`)

Immediate addressing mode has bit 7 set to `1`. Bits 6 - 4 specify the register and nibble. Bits 3 - 0 contain the immediate value to be loaded.

## Opcode List

Opcodes which are not listed are reserved for future use. Functionality of unlisted opcodes should not be assumed to work the same in future iterations of the CPU.

```text
Immediate Mode
                  Bit fields
Opcode  Mnemonic  1 ooo dddd
------  --------  ----------
8x      LDAL #d   1 000 dddd
9x      LDAH #d   1 001 dddd
Ax      LDBL #d   1 010 dddd
Bx      LDBH #d   1 011 dddd
Cx      LJLL #d   1 100 dddd
Dx      LJLH #d   1 101 dddd
Ex      LJHL #d   1 110 dddd
Fx      LJHH #d   1 111 dddd

Bit Addressing Mode
                  Bit fields
Opcode  Mnemonic  000 ii bbb
------  --------  ----------
00      BCAA  0   000 00 000
01      BCAA  1   000 00 001
02      BCAA  2   000 00 010
03      BCAA  3   000 00 011
04      BCAA  4   000 00 100
05      BCAA  5   000 00 101
06      BCAA  6   000 00 110
07      BCAA  7   000 00 111
08      BSAA  0   000 01 000
09      BSAA  1   000 01 001
0A      BSAA  2   000 01 010
0B      BSAA  3   000 01 011
0C      BSAA  4   000 01 100
0D      BSAA  5   000 01 101
0E      BSAA  6   000 01 110
0F      BSAA  7   000 01 111
14      BCFL  4   000 10 100    ; or BCFL V
15      BCFL  5   000 10 101    ; or BCFL C
16      BCFL  6   000 10 110    ; or BCFL Z
17      BCFL  7   000 10 111    ; or BCFL S
1C      BSFL  4   000 11 100    ; or BSFL V
1D      BSFL  5   000 11 101    ; or BSFL C
1E      BSFL  6   000 11 110    ; or BSFL Z
1F      BSFL  7   000 11 111    ; or BSFL S

Constants Addressing Mode
                  Bit fields
Opcode  Mnemonic  001  iiiii
------  --------  ----------
20      LDA0      001  00000
21      LDA1      001  00001
23      LDAF      001  00011
24      LDB0      001  00100
25      LDB1      001  00101
27      LDBF      001  00111
28      LDSF      001  01000

Indirect Addressing Mode
                   Bit fields
Opcode  Mnemonic   01  iiiiii
------  ---------  ----------
40      LOAD (MR)  01  000000
41      LOAD AB    01  000001
42      LOAD SL    01  000010
43      LOAD SH    01  000011
44      LOAD ML    01  000100
45      LOAD MH    01  000101
46      LOAD JL    01  000110
47      LOAD JH    01  000111
48      STOR (MR)  01  001000
49      STOR AB    01  001001
4A      STOR SL    01  001010
4B      STOR SH    01  001011
4C      STOR ML    01  001100
4D      STOR MH    01  001101
4E      STOR JL    01  001110
4F      STOR JH    01  001111
50      PUSH AA    01  010000
51      PUSH AB    01  010001
52      PUSH FL    01  010010
54      PUSH ML    01  010100
55      PUSH MH    01  010101
56      PUSH JL    01  010110
57      PUSH JH    01  010111
58      POPP AA    01  011000
59      POPP AB    01  011001
5A      POPP FL    01  011010
5C      POPP ML    01  011100
5D      POPP MH    01  011101
5E      POPP JL    01  011110
5F      POPP JH    01  011111
60      COMP       01  100000
61      SUBB       01  100001
62      ADDD       01  100010
63      ANDD       01  100011
64      ORRR       01  100100
65      XORR       01  100101
66      NAND       01  100110
67      NORR       01  100111
68      NOTT       01  101000
69      NEGG       01  101001
6A      SHRL       01  101010
6B      SHLL       01  101011
6C      SHRA       01  101100
6D      SRLC       01  101101
6E      SLLC       01  101110
70      JPVC       01  110000
71      JPVS       01  110001
72      JPCC       01  110010
73      JPCS       01  110011
74      JPZC       01  110100
75      JPZS       01  110101
76      JPSC       01  110110
77      JPSS       01  110111
78      INCA       01  111000
79      DECA       01  111001
7A      INCB       01  111010
7B      DECB       01  111011
7C      INCM       01  111100
7D      JUMP       01  111101
7E      NOOP       01  111110
7F      HALT       01  111111
```

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 13-Oct-2025 | Created - Design Version 2 |
| 17-Oct-2025 | Opcode values re-arranged  |
| 18-Oct-2025 | Optimizing the instruction set, better addressing mode grouping |
