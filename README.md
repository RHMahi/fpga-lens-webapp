# FPGA Lens: a virtual Basys 3 FPGA board in your browser

Write Verilog, press Run, and use your design on a 3D Basys 3 board: flip the switches, press the buttons, and watch
the LEDs and the seven-segment display respond. FPGA Lens is an online Basys 3 simulator for students who want to
practise Verilog and digital logic without the hardware or a Vivado install.

### [▶ Open FPGA Lens](https://fpga-lens.vercel.app/)

Free, no account, nothing to install. Use a desktop browser such as Chrome, Edge or Firefox.

[How the simulator works](https://fpga-lens.vercel.app/fpga-simulator.html) · [All 47 labs](https://fpga-lens.vercel.app/labs.html) · [Manual (বাংলা)](https://fpga-lens.vercel.app/manual.html)

> ⭐ **If FPGA Lens helps you, please star this repository** (the button at the top right). It is free and helps other
> students find it.

![Demo: running Verilog on the virtual Basys 3 board, first switches driving LEDs, then hex digits on the seven-segment display](images/fpga-lens-demo.gif)

## Features

- **Real synthesis.** Your Verilog is built by Yosys for the Artix-7 chip on the Basys 3, inside your browser.
  Errors point to the file and line.
- **Your class code runs unchanged.** Keep your own module and port names and bring your `.xdc` constraint file.
- **The whole board.** 16 switches, 16 LEDs, 5 buttons, the 4-digit display, and a clock you can start, pause, step
  and slow down. There is also a serial terminal, a VGA monitor, a PS/2 keyboard and the Pmod headers.
- **A breadboard.** Wire the board's pins to LEDs, resistors, buttons and switches, with a DC supply and an AC source.
  Short circuits and unsafe voltages are reported.
- **A drag-and-drop circuit editor.** Build a circuit from gates, multiplexers and flip-flops. FPGA Lens writes the
  Verilog and runs it on the board.
- **47 guided labs with automatic checks.** 18 Verilog labs, from LED control to a UART transmitter, and 29 digital
  logic labs, from basic gates to synchronous counters. Every lab has hints and a solution.
- **Tools to understand a design.** A waveform viewer, the pin table and the FPGA resources your design uses.
- **Your projects stay with you.** They are saved in your browser. Export them as a ZIP or send a share link.
- **Works offline** after the first visit and your first Run.
- **Help everywhere.** Click the small **?** beside a feature to see how to use it.

| Circuit editor | Breadboard |
|---|---|
| ![Circuit editor](images/circuit-editor.png) | ![Breadboard wired to the 3D board](images/breadboard-demo.png) |

<details>
<summary><b>All 47 labs</b></summary>

**Verilog labs**

1. LED control
2. AND, OR, NOT gates
3. XOR logic
4. Two-input multiplexer
5. Half adder
6. Full adder
7. Four-bit binary counter
8. Up/down counter
9. Seven-segment decoder
10. Shift register
11. Clock divider
12. Simple comparator
13. Finite state machine: turnstile
14. Traffic light controller
15. Sequence detector
16. Digital lock
17. UART transmitter
18. Multi-module digital system

**Digital logic labs, built in the circuit editor**

| Experiment | Labs | What you build |
|---|---|---|
| 1. Fundamentals of logic gates | 7 | Truth tables, then NAND, NOR, OR, AND and XOR from other gates |
| 2. Binary and Gray code | 4 | Converters in both directions with XOR, NAND and NOR gates |
| 3. Adder and subtractor | 3 | Full adder, full subtractor, 4-bit adder |
| 4. Multiplexer and demultiplexer | 4 | 4×1 MUX, 1×4 DEMUX, the two joined, a function with a MUX |
| 5. Magnitude comparator | 2 | 2-bit and 4-bit comparators |
| 6. Flip-flops | 7 | SR, D, JK and T truth tables, then conversions between them |
| 7. Synchronous counters | 2 | 3-bit up counter and BCD (MOD 10) counter with JK flip-flops |

</details>

## Quick start

1. [Open FPGA Lens](https://fpga-lens.vercel.app/). The editor starts with a small design: `assign led = sw;`.
2. Press **Run**. The first Run downloads the synthesis tool (about 16 MB), so give it a moment.
3. Click a switch on the 3D board. The LED above it lights up.
4. Open **Labs** for guided exercises, or **New** to start your own project.

FPGA Lens is for practising at home. It does not program a real board, and its clock runs slower than the real
100 MHz one, so use a smaller divider when you want to see a slow blink.

## Questions

**Do I need a Basys 3 board or Vivado?** No. Everything runs in your browser. To program a real board you still need
Vivado.

**Will my design work on a real Basys 3?** FPGA Lens builds it for the same chip and can use the same `.xdc` pin names,
but it does not check timing. Build it in Vivado before you rely on it.

**Can I use VHDL or SystemVerilog?** Not now. FPGA Lens takes Verilog (`.v`) files.

**Is my code uploaded?** No. It is built and simulated on your own computer. A share link holds the project itself, so
anyone you give the link to can open it.

**Does the site count visits?** Yes, with Vercel Web Analytics: which page, the site you came from, country, browser and
device type. It uses no cookies, and your code is never part of it.

**Does it work on a phone?** The page opens, but the layout is made for a laptop or desktop screen.

**Can I use it in a class?** Yes. Send students the link; they need no accounts and no installation.

## Found a problem?

Please tell us: [report a problem](https://github.com/RHMahi/fpga-lens-webapp/issues/new?template=bug_report.yml).
Say what you did, what you expected and what happened. If you can, attach your project (**Export** in the app saves it
as a ZIP).

## How you can help

- **Star** this repository and share FPGA Lens with your classmates.
- **[Suggest an idea](https://github.com/RHMahi/fpga-lens-webapp/issues/new?template=suggestion.yml)**: a feature, a lab
  you would like, or something that confused you.
- **[Report problems](https://github.com/RHMahi/fpga-lens-webapp/issues/new?template=bug_report.yml)** you run into.

## Contact

For questions, suggestions or working together, [open an issue](https://github.com/RHMahi/fpga-lens-webapp/issues/new/choose)
or reach the author on GitHub: [@RHMahi](https://github.com/RHMahi).

## Manual

**[📘 FPGA Lens Manual (বাংলা + English)](MANUAL.md)** explains every feature: what it does, when to use it, and what to
check when something goes wrong. It is also in the app, behind **Manual** in the toolbar.

## About this repository

This is the public page of FPGA Lens: its features, news and feedback. The source code is not published here.
FPGA Lens includes third-party software; see the [third-party notices](https://fpga-lens.vercel.app/third-party-notices.txt).

© 2026 RHMahi. Not affiliated with or endorsed by Digilent or AMD.
