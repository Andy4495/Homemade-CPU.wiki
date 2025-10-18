# Boot and Reset Conditions

The state of the processor at reset:

- All registers cleared (all bits set to zero)
- This implies that the first instruction fetched will be at address 0x0000
- Because there is a fetch operation before executing an instruction, the first instruction executed will be from the contents of `IR` before the first fetch.
  - IR will contain the value 0x00 after reset: `BCAA 0`
  - `BCAA 0` clears bit 0 of `AA` which will already have a value of zero out of reset
  - `BCAA 0` does not affect the flags
  - Therefore, although a "phantom" instruction is executed before the fist actual instruction is fetched, is has no impact on the processor state after reset

| Date        | Changes                    |
| ----------- | -------------------------- |
| 18-Oct-2025 | Created - Design Version 2 |
