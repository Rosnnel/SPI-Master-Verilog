# Generic SPI master in Verilog

When an eight-bit word is transferred from one digital circuit to another, the eight bits can be presented simultaneously on eight data lines. If a single data line is used, the bits have to be transmitted one after another. The receiving circuit must then determine when to read each bit. This is particularly important when two consecutive bits have the same value, since there is no transition on the data line to indicate that a new bit is available.

In the **Serial Peripheral Interface** (SPI), a clock signal is used to establish the instants at which the data are transferred. The circuit that selects the peripheral and generates this clock is referred to as the master. During each clock period, one edge is used to sample a bit and the other can be used to place the next bit on the line.

The [SPI master described in Verilog](Modules/Generic_MasterSPI.v) receives a complete word from the circuit that requests the transfer. As shown in the figure, a shift register presents the bits of this word in sequence. A second register collects the bits received from the peripheral. By counting the sampling events, the controller determines when a complete word has been transferred.

<img width="829" height="820" alt="SPI master and data paths" src="https://github.com/user-attachments/assets/0bde17d7-e988-49d4-a559-d53642d856ec" />

## Transmission and reception

If a separate data line is available in each direction, a bit can be transmitted and another one received during the same clock period. In this full duplex configuration, the master drives the master output line (MOSI) and samples the master input line (MISO). When a single line is shared, the master must stop driving it before the peripheral can place its data on the line. In this half duplex configuration, the bidirectional line used in the design is MOSI.

A request on `SPIGo` starts the transfer. The controller selects full duplex operation for `SPIMode = 0` and half duplex operation for `SPIMode = 1`. The [transmit register](Modules/PISOZReg.v) presents the most significant bit first for `BitOrder = 0` and the least significant bit first for `BitOrder = 1`.

The polarity of the clock determines whether the first transition is a rising or a falling edge. The [clock generator](Modules/SCLKGenerator.v) holds the clock at the level specified by `CPOL` while it is idle. The phase selection determines which of the two edges is used for sampling. For example, when `CPOL = 0`, the first edge is a rising edge. With `CPHA = 0`, the first bit must already be available at that edge. With `CPHA = 1`, it is sampled on the following falling edge.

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

The following synthesis and implementation reports show the resources used by the reference design and the timing results obtained for that configuration. Changing the clock, word length or device requires evaluating the new implementation separately.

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
