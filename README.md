# Generic Master SPI · Configurable SPI controller in Verilog

Generic Master SPI is a configurable Serial Peripheral Interface (SPI) controller that transfers data between a digital system and a peripheral using full or half duplex communication. The [master](Modules/Generic_MasterSPI.v) generates the serial clock, selects the peripheral and converts a parallel word into a sequence of bits. The received bits are assembled into a word that can be read by the digital system.

The system clock frequency, serial clock frequency and word length are parameters of the Verilog description. Clock polarity, phase, bit order and transfer mode are selected through the inputs of the controller. The diagram shows how the clock generator and the state machine control the two shift registers.

<img width="829" height="820" alt="SPI master and data paths" src="https://github.com/user-attachments/assets/0bde17d7-e988-49d4-a559-d53642d856ec" />

## Transmission and reception

In full duplex mode, the master transmits a bit on MOSI and samples a bit on MISO during the same clock period. In half duplex mode the two devices share the MOSI line. The master releases this line when the direction of the transfer changes, allowing the peripheral to drive the bits of the reply.

The controller starts a transfer in response to `SPIGo`. It selects full duplex operation when `SPIMode = 0` and half duplex operation when `SPIMode = 1`. The [transmit register](Modules/PISOZReg.v) places the most significant bit on the line first for `BitOrder = 0` and the least significant bit first for `BitOrder = 1`.

## Clock polarity and phase

The [clock generator](Modules/SCLKGenerator.v) uses `CPOL` to establish the idle level of the clock. When this level is low, the first transition is a rising edge. When the idle level is high, the first transition is a falling edge.

For `CPHA = 0`, the receiver samples the data on the first edge of each period. The first bit must therefore be available before the first transition of the serial clock. For `CPHA = 1`, the receiver samples the bit on the second edge. Counting these sampling events allows the controller to determine when the complete word has been received.

The [state machine](Modules/SPIMasterFSM.v) determines when the transmit register is loaded and when the received word is transferred to the output register. The state diagram and output table can be used to identify the states in which the master drives or releases the shared line. The third figure shows the resulting hardware.

<img width="705" height="717" alt="Control sequence for full and half duplex transfers" src="https://github.com/user-attachments/assets/5e4d3c6c-2e34-4576-8d1f-2c0065742ec9" />
<img width="1115" height="624" alt="Output signals for each state" src="https://github.com/user-attachments/assets/3e3b3613-48ac-48d1-92cf-fbb3cef668c5" />
<img width="1555" height="668" alt="RTL elaboration of the master and its submodules" src="https://github.com/user-attachments/assets/b46bb3ed-d689-4eb0-866e-57e582a6b5cc" />

## Simulation

The [testbench](Modules/Generic_MasterSPI_TB.v) is configured for eight-bit transfers, a 100 MHz system clock and a 10 MHz serial clock. Each half period of the serial clock takes five system clock cycles. The eight clock periods required to transfer one word take 800 ns.

The following command checks elaboration with Icarus Verilog. The module name in the command retains the spelling used in the testbench.

```sh
iverilog -g2012 -tnull -s Generic_MatserSPI_TB Modules/*.v
```

The supplied stimulus selects full duplex mode and changes the value applied to MISO. A simulation interval of 10 µs allows several transfers to be observed. The first waveform shows the separate transmit and receive lines. The next two captures illustrate half duplex operation with the shared line released and with an external device driving it.

<img width="1515" height="383" alt="Full duplex simulation" src="https://github.com/user-attachments/assets/077d9b66-58eb-4a9d-9f78-9fa5674245e9" />
<img width="1545" height="382" alt="Half duplex transfer with the shared line released" src="https://github.com/user-attachments/assets/37232e1f-9f9b-4700-8959-8362fd34c1ed" />
<img width="1547" height="422" alt="Half duplex transfer with an external driver" src="https://github.com/user-attachments/assets/cccdab2e-a308-4181-9535-e712cfe87938" />

## FPGA implementation and loopback test

The following reports correspond to the device and configuration used in the original implementation. The resources required and the timing results depend on the word length, clock configuration and target FPGA.

<img width="388" height="56" alt="Implementation report for the reference design" src="https://github.com/user-attachments/assets/362180fd-5809-4b74-abf1-236d3eb5dbb4" />
<img width="1016" height="200" alt="Reference synthesis result" src="https://github.com/user-attachments/assets/93dcf45d-75f8-4f6a-bbc7-6d0672e248b2" />
<img width="412" height="271" alt="Reference implementation result" src="https://github.com/user-attachments/assets/e65c7106-7a5e-4ef4-aee5-eb6ff68e10b8" />
<img width="667" height="282" alt="Reference timing and resource report" src="https://github.com/user-attachments/assets/0004706d-1e5b-4573-8ea4-3846c8acfc70" />

For the hardware test, MOSI was connected to MISO. Each bit transmitted by the master was thus applied to the input of its own receive register. At the end of the transfer, the received byte could be compared directly with the word loaded into the transmit register.

<img width="4032" height="3024" alt="Clock and data signals during the physical loopback test" src="https://github.com/user-attachments/assets/0be85022-5074-4039-9427-8419b87dd291" />
<img width="3024" height="4032" alt="Byte received during the loopback test" src="https://github.com/user-attachments/assets/45830218-7e34-41a7-991e-318257149089" />

## Hardware licence

Copyright © 2025 Rosnnel Moncada. This design is available under the [CERN Open Hardware Licence v2 — Strongly Reciprocal](LICENCE). The complete standard text matches the SPDX identifier in the HDL sources. Preserve the notices and follow the licence when distributing source or products.

The [earlier licence text](https://github.com/Rosnnel/SPI-Master-Verilog/blob/dcbe00a75d822bf3140b19448260e53a0c7feb80/LICENCE) remains in the project history. This clarification does not withdraw existing permissions. Separate terms on other projects do not change this repository’s licence.
