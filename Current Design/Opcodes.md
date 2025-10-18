# Opcodes

*This is Version 2 of the CPU design.*

## Opcode format

### Addressing Mode - Bit 7

Immediate addressing mode is indicated with bit 7 set to 1. Other addressing modes have bit 7 set to 0.

```text
0 - Other addressing mode
1 - Immediate addressing mode
```

#### Bit Addressing Mode (`000 r v bbb`)

Bit Addressing modes has bits 7 - 5 set to `000`. Bits\ 4 (`r`) specifies the register (`AA` or `FL`). Bit 3 (`v`) specifies the operation (set or clear). Bits 2 - 0 specify the bit position or flag.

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
Bit Addressing Mode
                   Bit fields
Opcode  Mnemonic   000 r v bbb
------  --------   -----------
00      BCAA  0    000 0 0 000
01      BCAA  1    000 0 0 001
02      BCAA  2    000 0 0 010
03      BCAA  3    000 0 0 011
04      BCAA  4    000 0 0 100
05      BCAA  5    000 0 0 101
06      BCAA  6    000 0 0 110
07      BCAA  7    000 0 0 111
08      BSAA  0    000 0 1 000
09      BSAA  1    000 0 1 001
0A      BSAA  2    000 0 1 010
0B      BSAA  3    000 0 1 011
0C      BSAA  4    000 0 1 100
0D      BSAA  5    000 0 1 101
0E      BSAA  6    000 0 1 110
0F      BSAA  7    000 0 1 111
14      BCFL  4    000 1 0 100    ; or BCFL V
15      BCFL  5    000 1 0 101    ; or BCFL C
16      BCFL  6    000 1 0 110    ; or BCFL Z
17      BCFL  7    000 1 0 111    ; or BCFL S
1C      BSFL  4    000 1 1 100    ; or BSFL V
1D      BSFL  5    000 1 1 101    ; or BSFL C
1E      BSFL  6    000 1 1 110    ; or BSFL Z
1F      BSFL  7    000 1 1 111    ; or BSFL S

Indirect Addressing Mode
                   Bit fields
Opcode  Mnemonic   0010  iiii
------  ---------  ----------
20      LOAD (MR)  0010  0000
21      STOR (MR)  0010  0001
24      JUMP       0010  0100
28      JPVC       0010  1000
29      JPVS       0010  1001
2A      JPCC       0010  1010
2B      JPCS       0010  1011
2C      JPZC       0010  1100
2D      JPZS       0010  1101
2E      JPSC       0010  1110
2F      JPSS       0010  1111

Implicit Mode
                   Bit fields
Opcode  Mnemonic   0011 dddd
------  --------   ----------
30      PUSH AA    0011  0000
31      PUSH AB    0011  0001
32      PUSH FL    0011  0010
34      PUSH ML    0011  0100
35      PUSH MH    0011  0101
36      PUSH JL    0011  0110
37      PUSH JH    0011  0111
38      POPP AA    0011  1000
39      POPP AB    0011  1001
3A      POPP FL    0011  1010
3C      POPP ML    0011  1100
3D      POPP MH    0011  1101
3E      POPP JL    0011  1110
3F      POPP JH    0011  1111

Direct Mode (and NOOP, HALT)
                     Bit fields
Opcode  Mnemonic     01  000000
------  -----------  ----------
41      MOVE AB->AA  01  000001
42      MOVE SL->AA  01  000010
43      MOVE SH->AA  01  000011
44      MOVE ML->AA  01  000100
45      MOVE MH->AA  01  000101
46      MOVE JL->AA  01  000110
47      MOVE JH->AA  01  000111
49      MOVE AA->AB  01  001001
4A      MOVE AA->SL  01  001010
4B      MOVE AA->SH  01  001011
4C      MOVE AA->ML  01  001100
4D      MOVE AA->MH  01  001101
4E      MOVE AA->JL  01  001110
4F      MOVE AA->JH  01  001111
50      COMP         01  010000
51      SUBB         01  010001
52      ADDD         01  010010
53      ANDD         01  010011
54      ORRR         01  010100
55      XORR         01  010101
56      NAND         01  010110
57      NORR         01  010111
58      NOTT         01  011000
59      NEGG         01  011001
5A      SHRL         01  011010
5B      SHLL         01  011011
5C      SHRA         01  011100
5D      SRLC         01  011101
5E      SLLC         01  011110
60      INCA         01  100000
61      DECA         01  100001
62      INCB         01  100010
63      DECB         01  100011
64      INCM         01  100100
68      LDA0         01  101000
69      LDA1         01  101001
6B      LDAF         01  101011
6C      LDB0         01  101100
6D      LDB1         01  101101
6F      LDBF         01  101111
7E      NOOP         01  111110
7F      HALT         01  111111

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
```

## History

| Date        | Changes                    |
| ----------- | -------------------------- |
| 13-Oct-2025 | Created - Design Version 2 |
| 17-Oct-2025 | Opcode values re-arranged  |
| 18-Oct-2025 | Optimizing the instruction set, better addressing mode grouping |
