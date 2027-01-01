# UART Protocol Implementation

`UART` · `VERILOG` · `SYSTEMVERILOG`

125 MHz UART design with a randomized serial loopback test.

## How it works

The baud generator defaults to 115200 baud. The bench uses an 8 ns clock and 8680 time units per bit, then compares sent and received bytes with case inequality.

**Baud generator → UART logic → Serial pins**

[Start with the source](baud_gen.v) · [Related implementation](tb_uart_top.sv)

## Reproduction notes

Compile baud_gen.v, uart_tx.v, uart_rx.v and uart_top.v with tb_uart_top.sv using a simulator supporting class randomization. Check every comparison and enforce a simulation timeout.

## Suggested validation

Send 00, FF and 55 hex back to back. Sweep baud mismatch and check the stop bit separately.

## Review note

Fixed delays couple the bench to one baud rate. Derive sampling from an explicit time unit and independent baud parameter. Add a start timeout.

---

[Gagandeep L S](https://github.com/Gagandeep-25) · [Project files](https://github.com/Gagandeep-25/UART_protocol)

---

<details>
<summary>Original project notes and supporting material</summary>

## Overview

This repository contains **Verilog implementations** of the UART (Universal Asynchronous Receiver/Transmitter) protocol. It includes both transmitter and receiver modules with complete functional verification.

## Features

- **Configurable Baud Rates:** Support for various serial communication speeds
- **Full-Duplex Communication:** Simultaneous transmit and receive
- **Standard UART Format:** Start bit, 8-bit data, stop bit, parity option
- **Error Detection:** Frame error detection
- **Synchronous Design:** Compatible with modern FPGA/ASIC flows
- **Testbenches:** Comprehensive verification suite

## UART Protocol Basics

- **Data Width:** 8 bits
- **Start Bit:** 1 bit (active low)
- **Stop Bit:** 1 bit (active high)
- **Parity:** Optional (even/odd)
- **Baud Rate:** Configurable (9600, 19200, 115200 bps, etc.)

## Implementation

### Transmitter
- Parallel-to-serial conversion
- Baud rate generator
- Start/stop bit insertion
- Status signals (busy, ready)

### Receiver
- Serial-to-parallel conversion
- Oversampling for clock recovery
- Frame error detection
- Data ready signal

## Modules

- `uart_tx`: Transmitter module
- `uart_rx`: Receiver module
- `uart_top`: Top-level module
- Testbenches for verification

## Getting Started

### Prerequisites
- Verilog simulator
- FPGA development board (optional)
- Understanding of UART protocol

### Simulation

```bash
vlog *.v
vsim work.uart_tb
run -all
```

## Verification

- Transmit/receive cycles
- Different baud rates
- Error conditions
- Edge cases

## Applications

- Serial communication
- Debug interfaces
- FPGA programming
- Embedded systems

## References

- UART Protocol Specifications
- Verilog HDL
- Microcontroller Datasheets

## License

MIT License

## Author

Gagandeep-25

</details>
