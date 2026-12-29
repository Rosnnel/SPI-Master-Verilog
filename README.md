# Generic SPI master in Verilog

In an SPI transaction, the master generates the serial clock and determines when each bit is placed on the data line and when it is sampled. Since different peripherals use different clock polarities and phases, the same word may have to be transmitted using different edges of the serial clock. The [master](Modules/Generic_MasterSPI.v) allows this selection through `CPOL` and `CPHA`.

The following diagram shows the relationship between the serial clock generator, the shift registers and the controller. The counter advances on the sampling event so that the end of a word is determined by the number of bits transferred.

<img width="829" height="820" alt="SPI master and data paths" src="https://github.com/user-attachments/assets/0bde17d7-e988-49d4-a559-d53642d856ec" />

## Transmission and reception

When `SPIGo` is asserted, the controller selects the transfer sequence according to `SPIMode`. In full duplex mode, with `SPIMode = 0`, the master drives MOSI and samples MISO during the same word. In half duplex mode, with `SPIMode = 1`, the master releases the bidirectional MOSI line during reception. The external device must then drive that line.

The [clock generator](Modules/SCLKGenerator.v) uses `CPOL` to establish the idle level. For `CPHA = 0`, the first edge samples the bit. For `CPHA = 1`, the second edge samples it. The [transmit register](Modules/PISOZReg.v) selects the most significant bit first when `BitOrder = 0` and the least significant bit first when it is set to one.

The [state machine](Modules/SPIMasterFSM.v) controls when the word is loaded and when the received bits are transferred to the output register. In the following figures, the output table can be used to relate each state to the direction of the data line.

<img width="705" height="717" alt="Control sequence for full and half duplex transfers" src="https://github.com/user-attachments/assets/5e4d3c6c-2e34-4576-8d1f-2c0065742ec9" />
<img width="1115" height="624" alt="Output signals for each state" src="https://github.com/user-attachments/assets/3e3b3613-48ac-48d1-92cf-fbb3cef668c5" />
<img width="1555" height="668" alt="RTL elaboration of the master and its submodules" src="https://github.com/user-attachments/assets/b46bb3ed-d689-4eb0-866e-57e582a6b5cc" />

## Simulation

The [testbench](Modules/Generic_MasterSPI_TB.v) uses an eight-bit word and a 100 MHz clock. To obtain a 10 MHz serial clock, the divider uses five system clock cycles per half period. Eight serial clock periods therefore take 800 ns. The testbench module retains its original spelling in the command.

```sh
iverilog -g2012 -tnull -s Generic_MatserSPI_TB Modules/*.v
```

This command checks elaboration. For waveform inspection, simulate 10 µs. The supplied stimulus selects full duplex and varies MISO. In the recorded half duplex examples, compare the interval during which the master releases MOSI with the interval in which an external device drives it.

<img width="1515" height="383" alt="Full duplex simulation" src="https://github.com/user-attachments/assets/077d9b66-58eb-4a9d-9f78-9fa5674245e9" />
<img width="1545" height="382" alt="Half duplex transfer with the shared line released" src="https://github.com/user-attachments/assets/37232e1f-9f9b-4700-8959-8362fd34c1ed" />
<img width="1547" height="422" alt="Half duplex transfer with an external driver" src="https://github.com/user-attachments/assets/cccdab2e-a308-4181-9535-e712cfe87938" />

## FPGA implementation

The following reports correspond to the implementation used for the original experiment. Changing the clock, word length or device requires evaluating the new implementation separately.

<img width="388" height="56" alt="Implementation report for the reference design" src="https://github.com/user-attachments/assets/362180fd-5809-4b74-abf1-236d3eb5dbb4" />
<img width="1016" height="200" alt="Reference synthesis result" src="https://github.com/user-attachments/assets/93dcf45d-75f8-4f6a-bbc7-6d0672e248b2" />
<img width="412" height="271" alt="Reference implementation result" src="https://github.com/user-attachments/assets/e65c7106-7a5e-4ef4-aee5-eb6ff68e10b8" />
<img width="667" height="282" alt="Reference timing and resource report" src="https://github.com/user-attachments/assets/0004706d-1e5b-4573-8ea4-3846c8acfc70" />

For the hardware test, MOSI was connected to MISO. In this way, each bit transmitted by the master was also sampled by the receiver, allowing the received byte to be compared with the original word.

<img width="4032" height="3024" alt="Clock and data signals during the physical loopback test" src="https://github.com/user-attachments/assets/0be85022-5074-4039-9427-8419b87dd291" />
<img width="3024" height="4032" alt="Byte received during the loopback test" src="https://github.com/user-attachments/assets/45830218-7e34-41a7-991e-318257149089" />

## Hardware licence

Copyright © 2025 Rosnnel Moncada. This design is available under the [CERN Open Hardware Licence v2 — Strongly Reciprocal](LICENCE). The complete standard text matches the SPDX identifier in the HDL sources. Preserve the notices and follow the licence when distributing source or products.

The [earlier licence text](https://github.com/Rosnnel/SPI-Master-Verilog/blob/dcbe00a75d822bf3140b19448260e53a0c7feb80/LICENCE) remains in the project history. This clarification does not withdraw existing permissions. Separate terms on other projects do not change this repository’s licence.
