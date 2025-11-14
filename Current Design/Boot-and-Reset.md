# Boot and Reset Conditions

*This is Version 2 of the CPU design.*

The state of the processor at reset:

- The external reset signal is fed through a DFF and OR'd with the clock to ensure that the first clock edge after a reset is a rising edge, which performs an instruction fetch from address 0x0000
- All registers cleared (all bits set to zero)

| Date        | Changes                    |
| ----------- | -------------------------- |
| 18-Oct-2025 | Created - Design Version 2 |
| 06-Nov-2025 | Clarified post-reset state with improved internal reset logic |
