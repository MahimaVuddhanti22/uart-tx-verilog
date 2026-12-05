# uart-tx-verilog
## Description
A UART transmitter written in Verilog using a 4-state FSM (IDLE, START, DATA, STOP). It sends one byte serially in 8N1 format: 1 start bit, 8 data bits (LSB first), no parity and 1 stop bit. The baud rate is set by CLKS_PER_BIT = clock frequency / baud rate (50 MHz / 115200 = 434).

## Tools Used
Verilog HDL, Xilinx Vivado 2024.1

## Ports
| Port | Direction | Description |
|---|---|---|
| clk | input | 50 MHz clock |
| rst | input | Synchronous reset |
| tx_start | input | Pulse to start sending |
| tx_data | input | 8-bit data to send |
| tx | output | Serial output line |
| busy | output | High while transmitting |
| done | output | One-clock pulse when finished |
