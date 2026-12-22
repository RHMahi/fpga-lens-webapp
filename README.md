# FPGA Lens

**A virtual Basys 3 FPGA board in your browser.** Write Verilog, press Run, and use your design on a 3D board: flip
the switches, press the buttons, and watch the LEDs and the seven-segment display respond.

### [▶ Open FPGA Lens](https://fpga-lens.vercel.app/)

Free, no account, nothing to install. Use a desktop browser such as Chrome, Edge or Firefox.

> ⭐ **If FPGA Lens helps you, please star this repository** (the button at the top right). It is free and helps other
> students find it.

![A design running on the 3D Basys 3 board](images/fpga-lens.png)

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

## Quick start

1. [Open FPGA Lens](https://fpga-lens.vercel.app/). The editor starts with a small design: `assign led = sw;`.
2. Press **Run**. The first Run downloads the synthesis tool (about 16 MB), so give it a moment.
3. Click a switch on the 3D board. The LED above it lights up.
4. Open **Labs** for guided exercises, or **New** to start your own project.

FPGA Lens is for practising at home. It does not program a real board, and its clock runs slower than the real
100 MHz one, so use a smaller divider when you want to see a slow blink.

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

## About this repository

This is the public page of FPGA Lens: its features, news and feedback. The source code is not published here.
FPGA Lens includes third-party software; see the [third-party notices](https://fpga-lens.vercel.app/third-party-notices.txt).

© 2026 RHMahi. Not affiliated with or endorsed by Digilent or AMD.
