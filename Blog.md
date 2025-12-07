# Progress Blog

## 2025-Dec-06: Instruction Set Updates

I made some updates to the instruction set and hardware design:

- Moved the `EXCH` instruction from the core CPU implementation to the assembler
  - That instruction in particular required too many connections to and from `AB` and `AA`
- Removed the hardcoded load instructions (`LDA1`, `LDAF`, `LDB1`, `LDBF`)
  - These provided minimal benefit (1 clock cycle) compared to the additonal hardware needed
- Moved the bit set and clear instructions for `AA` (`BCAA`, `BSAA`) to be implemented by the assembler
- Created another register (`AC`) which can be used as a counter register for loops and for temporary storage. It is not connected to the ALU or `AB`, so minimal additional hardware is needed.
  - Relevant instructions were added to support the new register

The [emulator][7] has been updated with these changes.

### Design changes

#### New Register `AC`

I have added another register: `AC`. This register has limited functionality, and is easy to implement. It is not connected to the ALU and cannot be used for arithmetic operations. It is supported by the `MOVE` instructions and can be used for temporary storage. It can also be used as a counter for loop operations with the `INCC` instruction (`INCC` sets the `Z` flag if the result is zero).

#### Assembler Instructions Moved From Core CPU to Assembler Implementation

| Mnemonic | Previous Opcode | Clocks | Side Effects              | Assembler Implementation             |
| -------- | --------------- | ------ | ------------------------- | ------------------------------------ |
| `BCAA`   | 0x10 - 0x17     |      3 | `AB` modified             | Load `AB` with bit mask, then `ANDD` |
| `BSAA`   | 0x18 - 0x1F     |      3 | `AB` modified             | Load `AB` with bit mask, then `ORRR` |
| `EXCH`   | 0x40            |      6 | Uses stack, `AC` modified | `PUSH AA`, `AB->AA`, `AA->AC`, `POP AA`, `AA->AB`, `AC->AA` |

#### New Core CPU Instructions

| Mnemonic      | Opcode | Previous opcode mnemonic |
| ------------- | ------ | ------------------------ |
| `MOVE AC->AA` | 0x41   | `MOVE AB->AA`            |
| `MOVE AA->AC` | 0x49   | `MOVE AA->AB`            |
| `XNOR`        | 0x5A   | `SHRL`                   |
| `INCC`        | 0x63   | `DECB`                   |
| `LDC0`        | 0x6A   | N/A                      |

#### Modified Instructions

| Mnemonic      | New opcode | Old opcode        |
| ------------- | ---------- | ----------------- |
| `MOVE AB->AA` | 0x40       | 0x41              |
| `MOVE AA->AB` | 0x48       | 0x49              |
| `LDB0`        | 0x69       | 0x6c              |
| `PUSH FL`     | 0x31       | 0x32              |
| `POPP AA`     | 0x34       | 0x38              |
| `POPP FL`     | 0x35       | 0x39              |

Also, all shift instruction opcodes are increased by 1 (i.e., 0x5A - 0x5E are now 0x5B - 0x5F).

#### Removed Instructions

| Mnemonic      | Opcode | Reason                                                    |
| ------------- | ------ | --------------------------------------------------------- |
| `DECB`        | 0x63   | Limited usefulness; user register `AC` for loops          |
| `LDA1`        | 0x69   | Limited usefulness; only saves one clock cycle            |
| `LDAF`        | 0x6B   | Limited usefulness; only saves one clock cycle            |
| `LDB1`        | 0x6D   | Limited usefulness; only saves one clock cycle            |
| `LDBF`        | 0x6F   | Limited usefulness; only saves one clock cycle            |

#### Other Instruction Notes

- `SUBB` and `NEGA` (2's complement) can be implemeted in a single clock cycle with a [multiplexer][12]-adder based [ALU][13] (74HC153 MUX, 74HC283 adder)
- `INCA` can be implemented with a hardcoded 0x01 on ALU
- `DECA` can be implemented with a hardcoded 0xFF on ALU
- `INCB`and `INCC` can be implemented using counter functionality of the register; `INCB` does not affect flags
- `LDA0`, `LDB0`, `LDC0` can be implemented using the CLR/RST control line on the register chip

## 2025-Nov-17: Fetch Logic - Transferred to Protoboard

I transferred my PC and IR circuit from a solderless breadboard to a soldered breadboard. I needed breadboard space for my next circuit block implementation, and the PC/IR circuit is stable and fairly complete.

Protoboard:

![Protoboard](https://raw.githubusercontent.com/Andy4495/Homemade-CPU/refs/heads/main/pics/PC-IR-Fetch-Proto.JPG)

Compared to the original breadboard:

![Breadboard](https://raw.githubusercontent.com/Andy4495/Homemade-CPU/refs/heads/main/pics/PC-IR-Fetch.JPG)

## 2025-Nov-07: Fetch Logic - Program Counter and Instruction Register Hardware

I have implemented the `PC` and Fetch logic in hardware: the clock increments the `PC` and fetches an instruction into `IR` with each clock cycle. `PC` is incremented on the rising edge of the clock, and `IR` latches the instruction from memory on the falling edge.

![Breadboard](https://raw.githubusercontent.com/Andy4495/Homemade-CPU/refs/heads/main/pics/PC-IR-Fetch.JPG)

There is some additional logic to ensure that the first clock edge after coming out of reset is falling, so that the first instruction is read from memory location 0x0000:

- The external /EXT_RST signal is fed into the D and /CLR inputs of a 74HC74 DFF
- The external EXT_CLK signal is fed into the CLK inputs of the DFF
- The Q (non-inverted) output of the DFF is used as the /RST signal internal to the CPU
- The internal /RST will only go inactive after a rising edge of EXT_CLK (since it is latched by DFF)
- The /Q (inverted) output of the DFF is fed to an OR gate on a 74HC32 along with the external CLK signal, producing a CLK signal used internally by the CPU
- This CLK signal is only active when /RST is inactive (high)
- The internal CLK signal is at a constant high level when /RST is active
- By latching the reset signal and forcing CLK high during reset, then the first clock transition after reset is a falling edge
- The falling edge of CLK latches in data into `IR` from the address of the current `PC`, which is cleared to 0x0000 by reset
- The rising edge of CLK then increments `PC` to address 0x0001

Schematics:

- [`PC` and Reset Logic][10]
- [`IR` and Memory][11]

Note that the Memory (EPROM in this case) is not part of the CPU, but is a necessary component of the overall system. I have it drawn on the same schematic sheet with `IR` for now as a convenience, but it will be split into a separate sheet in a future iteration.

### Instruction Set Update

I have also made a slight change to the instruction set. I re-arranged the Bit Addressing Mode opcodes so that I could free up opcode 0x00 for the `NOOP` instruction. It just makes the overall design simpler if 0x00 is `NOOP`. The [emulator][7] has been updated accordingly.

## 2025-Oct-28: Instruction Set Update

As I was working on the overall block diagram and data connections between the various components, I realized that implementing the `PUSH` and `POPP` stack operations for every register makes the internal CPU connections much more complicated than I wanted, for instructions that likely won't be used very often. The only registers now supported by `PUSH` and `POPP` are `AA` and `FL`.

I also realized that a much more useful operation would be to have a way to store `AA` without having to write it to memory. Since `AB` is not used as the result of any operations, it could be useful as a "scratch" register if you need to temporarily store the value of `AA`. So I added the `EXCH` instruction, which swaps the values in registers `AA` and `AB`. This can also be useful when pushing items to the stack: temporarily store the value of `AA` in `AB`, use `AA` to push/pop whatever registers you need to save, then `EXCH` register `AA` back. [Opcode list][9] and the [emulator][7] have been updated. The implementation of the `EXCH` instruction won't actually move the bits between the two registers, but will update the control signals so that they point to the other register.

## 2025-Oct-24: Starting on the Hardware

Now that I have a pretty good idea on the design of the CPU, it's time to get started on the hardware. The first step is generating a clock signal. While the clock is not technically a part of the CPU itself, it is a key input into the system and is necessary for any testing of the hardware.

### Clock Generator

Once this design is fully realized and implemented on a PCB, it should be able to run at a clock rate of several MHz. However, until then, I will want to run it at a much lower speed for testing and debugging. I have three different clock generator circuits.

#### Manual Clock

The manual clock generator makes it easy to test and verify the functionality of the circuits as I build them and can also be used for debugging where single-stepping the clock will be useful.

The manual clock circuit is just two push buttons debounced with an [SR-latch][4] implemented with two NAND gates from a [74HC00][5] chip and a couple pull-up resistors.

![Manual Clock Schematic][3]

This circuit lets me manually toggle clock transitions from low-to-high and high-to-low as needed to check the circuit operation.

#### Selectable Clock Rates (Slow)

This setup uses an Arduino UNO and a [simple sketch][6] that lets me select a desired clock rate (from 31 Hz to 65535 Hz). This is useful for running tests that would be too cumbersome to manually toggle the clock (e.g., testing that the PC counter chips correctly cascade the output of the 4-bit counters to the next counter block). It also gives me an indication that the circuit is robust enough to move on to MHz range testing.

#### Megahertz Clock

For clock rates in the MHz range, I plan to use a TTL Clock Oscillator. These parts integrate the resonator and oscillator components along with a buffer circuit into a single package, rather than having to deal with multiple discrete parts to create the clock signal.

## 2025-Oct-15: Design Version 2

Once I started working on the hardware for my original design, I quickly realized that two-byte opcodes were not going to work (or were at least going to make the hardware much more complicated than I envisioned). I needed to move to a single-byte instruction length. See the [wiki][8] pages under the "Current Design" heading for the updated design. The old design is available under the "Previous Design" heading. I have updated the [emulator/disassembler][7] to the Version 2 design.

## 2025-Oct-10: Emulator and Disassembler

I have completed the implementation and limited testing of an [emulator and disassembler][7] for my CPU design.

## 2025-Oct-03: Initial Design

I have created and documented an initial design including register list, addressing modes, supported instructions, opcode structure and opcode list. See the [wiki][8] for details.

## 2025-Sep-11: Start My Homemade CPU Project

Starting on my homemade CPU. Created this repo and associated wiki. Getting started on the design.

## References

- Online logic-gate schematic generator [tool][1]
- EasyEda PCB design software, [pro version][2]
- Clock circuit schematics: [manual][3]

[1]: https://www.circuit-diagram.org/editor/
[2]: https://easyeda.com/page/download
[3]: https://raw.githubusercontent.com/Andy4495/Homemade-CPU/refs/heads/main/hardware/SCH-manual_clock.svg "Created with https://www.circuit-diagram.org/editor/"
[4]: https://en.wikipedia.org/wiki/Flip-flop_(electronics)#SR_NAND_latch
[5]: https://www.ti.com/lit/ds/symlink/sn74hc00.pdf
[6]: https://raw.githubusercontent.com/Andy4495/Homemade-CPU/refs/heads/main/src/variable_clock_generator/variable_clock_generator.ino
[7]: https://github.com/Andy4495/emulator-8-bit
[8]: https://github.com/Andy4495/Homemade-CPU/wiki
[9]: https://github.com/Andy4495/Homemade-CPU/wiki/Opcodes
[10]: https://github.com/Andy4495/Homemade-CPU/blob/main/schematic/PC_and_RST-251107.pdf
[11]: https://github.com/Andy4495/Homemade-CPU/blob/main/schematic/IR_and_Memory-251107.pdf
[12]: http://6502.org/users/dieter/a1/a1_4.htm
[13]: http://6502.org/users/dieter/a1/a1_6.htm
