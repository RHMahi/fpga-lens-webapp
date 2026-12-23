# FPGA Lens Manual

FPGA Lens হলো browser-এর ভেতরে একটা virtual **Basys 3** FPGA board। আপনি Verilog লিখবেন বা gate দিয়ে circuit আঁকবেন, **Run** চাপবেন, আর design-টা 3D board-এ চলবে। Board, cable, Vivado বা account কিছুই লাগে না।

এই manual-এ আছে কোন feature কী করে, কখন সেটা কাজে লাগে, আর আটকে গেলে কী দেখবেন।

**App:** [fpga-lens.vercel.app](https://fpga-lens.vercel.app/) (laptop বা desktop থেকে Chrome, Edge বা Firefox-এ খুলুন)

## সূচিপত্র

1. [প্রথম design: ১ মিনিটে শুরু](#start)
2. [Screen-এর কোথায় কী আছে](#screen)
3. [কখন কোনটা ব্যবহার করবেন](#when)
4. [Project আর file](#projects)
5. [Verilog লেখা আর Run](#run)
6. [3D board ব্যবহার](#board)
7. [Clock নিয়ন্ত্রণ](#clock)
8. [Constraint file (.xdc)](#xdc)
9. [Guided labs](#labs)
10. [Circuit editor](#circuit)
11. [Breadboard](#breadboard)
12. [I/O: serial terminal, VGA, keyboard, Pmod](#io)
13. [Waveform](#waveform)
14. [Pins আর Resources](#pins)
15. [Class-এর lab বাসায় practice](#class)
16. [কোনটার পর কোনটা শিখবেন](#path)
17. [সমস্যা হলে কী দেখবেন](#problems)
18. [Keyboard shortcuts](#shortcuts)
19. [যা FPGA Lens করে না](#limits)

<a id="start"></a>

## 1. প্রথম design: ১ মিনিটে শুরু

App খুললেই editor-এ একটা ছোট design থাকে:

```verilog
module top(
    input  wire [15:0] sw,
    output wire [15:0] led
);
    assign led = sw;
endmodule
```

1. সবুজ **Run** button চাপুন। প্রথমবার synthesis tool (Yosys, প্রায় 16 MB) download হয়, তাই একটু সময় লাগবে।
2. নিচের **Messages** tab-এ `Running 'top'` দেখালে design চালু হয়েছে।
3. 3D board-এর যেকোনো slide switch-এ click করুন। তার ঠিক উপরের LED জ্বলবে।
4. এবার `sw`-এর জায়গায় `~sw` লিখে আবার **Run** চাপুন। এখন switch নিচে থাকলে LED জ্বলবে।

Code বদলালে প্রতিবার **Run** চাপতে হবে। না চাপলে board-এ আগের design-ই চলতে থাকে, আর উপরে একটা হলুদ লেখা সেটা মনে করিয়ে দেয়।

<a id="screen"></a>

## 2. Screen-এর কোথায় কী আছে

![FPGA Lens-এর screen, ছয়টা অংশ নম্বর দিয়ে দেখানো](images/manual/overview.webp)

| নম্বর | অংশ | কী কাজে লাগে |
|---|---|---|
| 1 | Toolbar | Labs, Manual, project-এর কাজ আর **Run** |
| 2 | Code editor | Verilog, `.xdc` file বা circuit |
| 3 | Clock controls | Clock চালানো, থামানো, এক ধাপ করে চালানো |
| 4 | 3D board | Switch, button, LED আর seven-segment display |
| 5 | Board controls | একই switch আর button, checkbox আর button হিসেবে |
| 6 | Bottom panel | Messages, I/O, Breadboard, Pins, Resources, Waveform |

প্রায় প্রতিটা button-এর পাশে ছোট একটা **?** আছে। সেটায় click করলে এক লাইনে ওই feature-এর ব্যবহার দেখা যায়।

**Bottom panel** বড়-ছোট করতে তার উপরের ধারের bar-টা টানুন। **Hide panel** চাপলে panel ভাঁজ হয়ে যায়, board বড় দেখায়।

<a id="when"></a>

## 3. কখন কোনটা ব্যবহার করবেন

| আপনি যা করতে চান | যেখানে যাবেন |
|---|---|
| Verilog শুরু থেকে শিখতে | **Labs** > Beginner |
| Digital logic course-এর gate, adder, MUX, flip-flop practice করতে | **Labs** > Digital logic lab |
| Code ছাড়া gate টেনে circuit বানাতে | **New** > **Create circuit** |
| Class-এর `.v` আর `.xdc` file চালাতে | **Import** |
| Code কেন build হচ্ছে না জানতে | **Messages** |
| Build হয়, কিন্তু ফল ভুল আসছে, কারণ খুঁজতে | **Waveform**, সাথে clock-এর **Step** |
| কোন port কোন switch বা LED-তে গেছে দেখতে | **Pins** |
| Design কত LUT আর flip-flop নিচ্ছে জানতে | **Resources** |
| UART, VGA বা keyboard-এর project করতে | **I/O** |
| বাইরের LED, resistor, push button জুড়তে | **Breadboard** |
| বন্ধু বা teacher-কে design দেখাতে | **Share** |
| Assignment জমা দিতে বা backup রাখতে | **Export** |

<a id="projects"></a>

## 4. Project আর file

প্রতিটা project-এ এক বা একাধিক file থাকে। লেখা নিজে থেকেই এই browser-এ save হয়; toolbar-এ **Saved** দেখলে বুঝবেন হয়ে গেছে।

| Button | কাজ | কখন লাগে |
|---|---|---|
| **New** | নতুন project। **Create** দিলে Verilog, **Create circuit** দিলে আঁকার circuit | প্রতিটা assignment আলাদা রাখতে |
| **Rename** | Project-এর নাম বদলায় | |
| **Duplicate** | Project-এর copy বানায় | চালু design না ভেঙে নতুন কিছু চেষ্টা করতে |
| **Export** | পুরো project ZIP হিসেবে নামায় | Backup, assignment জমা |
| **Import** | ZIP, zipped Vivado project, বা `.v`/`.xdc` file খোলে | Class-এর code আনতে |
| **Share** | Project-সহ একটা link বানায় | কাউকে design দেখাতে; সে নিজের আলাদা copy পায় |
| **Delete** | Project মুছে দেয়, আগে একবার জিজ্ঞেস করে | |

**File যোগ করা:** editor-এর উপরে **+** চাপুন আর নাম দিন, যেমন `adder.v`। বড় design কয়েকটা file-এ ভাগ করলে পড়তে সুবিধা হয়।

> **মনে রাখুন:** project শুধু এই browser-এ থাকে। Browser-এর data clear করলে বা অন্য computer-এ গেলে পাবেন না। দরকারি কাজ **Export** করে রাখুন।

<a id="run"></a>

## 5. Verilog লেখা আর Run

**Run** চাপলে Yosys আপনার code-কে Basys 3-এর Artix-7 chip-এর জন্য **synthesize** করে। মানে code-টা আসল LUT, flip-flop আর carry chain-এ পরিণত হয়, তারপর virtual board-এ চলে।

**Top module কোনটা?** যে module-কে অন্য কোনো module ব্যবহার করে না, সেটাই top। একাধিক এমন module থাকলে আসলটার নাম `top` দিন।

**Testbench থাকলে?** যে module-এর কোনো port নেই, সেটাকে testbench ধরে বাদ দেওয়া হয়, আর বাকি design board-এ চলে। Testbench-টা চলে না। Signal দেখতে [Waveform](#waveform) ব্যবহার করুন।

### Error পড়া

![Semicolon বাদ পড়ায় Messages tab-এ syntax error](images/manual/error.webp)

**Messages** tab-এ error-এর file আর line number থাকে। Number-এ click করলে cursor সেই line-এ চলে যায়।

উপরের ছবিতে error দেখাচ্ছে line 6-এ (`endmodule`), কিন্তু ভুলটা line 5-এ: `assign led = sw`-এর শেষে semicolon নেই। `syntax error, unexpected ...` দেখলে তাই আগের line-টাও দেখুন।

Warning থাকলেও design চলে। তবু warning পড়ে নিন, কারণ port-এর নাম ভুল হলে বা `if`-এর `else` বাদ পড়ে **latch** তৈরি হলে এখানেই জানানো হয়।

<a id="board"></a>

## 6. 3D board ব্যবহার

| Board-এর অংশ | কীভাবে চালাবেন | Verilog-এ নাম |
|---|---|---|
| 16টা slide switch, SW0-SW15 | Click করলে উপরে-নিচে হয় | `sw[15:0]` |
| 16টা LED, LD0-LD15 | Output 1 হলে জ্বলে | `led[15:0]` |
| 5টা push button | চেপে ধরে রাখুন, ছাড়লে 0 | `btnC`, `btnU`, `btnL`, `btnR`, `btnD` |
| 4-digit seven-segment display | Design থেকে চালাতে হয় | `seg[6:0]`, `dp`, `an[3:0]` |
| 100 MHz clock | উপরের Clock controls | `clk` |
| SW16 power | Board on/off | |
| PROG | Design আবার load করে | |

**Camera:** board টানলে ঘোরে, scroll করলে zoom হয়। **Board**, **Top** আর **Inputs** button তিনটা তৈরি view দেয়।

**Clean view** বাড়তি control লুকিয়ে শুধু code আর board দেখায়, লেখাগুলোও বড় হয়। Presentation বা screen share-এর সময় কাজে লাগে।

### Seven-segment display-এর নিয়ম

- `seg`, `dp` আর `an` সবগুলো **active-low**: 0 দিলে জ্বলে, 1 দিলে নেভে।
- চারটা digit একই `seg` line ভাগ করে নেয়। আলাদা আলাদা সংখ্যা দেখাতে হলে একবারে একটা digit জ্বালিয়ে দ্রুত ঘুরতে হয়। একে বলে **multiplexing**।

সবচেয়ে ডানের digit-এ 0 থেকে 3 দেখানোর ছোট উদাহরণ:

```verilog
module top(
    input  wire [1:0] sw,
    output reg  [6:0] seg,
    output wire [3:0] an
);
    assign an = 4'b1110;          // শুধু ডানের digit চালু
    always @* begin
        case (sw)
            2'd0: seg = 7'b1000000;
            2'd1: seg = 7'b1111001;
            2'd2: seg = 7'b0100100;
            default: seg = 7'b0110000;
        endcase
    end
endmodule
```

<a id="clock"></a>

## 7. Clock নিয়ন্ত্রণ

Design-এ `clk` input থাকলে Run-এর পর clock নিজে থেকেই চলে। শুধু gate-এর (combinational) design-এ clock লাগে না।

| Control | কাজ | কখন লাগে |
|---|---|---|
| **Start / Pause** | Clock চালায় বা থামায় | কোনো মুহূর্তে থেমে দেখতে |
| **Step** | ঠিক এক clock cycle চালিয়ে থামে | FSM বা counter ধাপে ধাপে বুঝতে |
| **Reset** | Design-কে power-on অবস্থায় ফেরায় | শুরু থেকে আবার দেখতে |
| **Speed** | 1 Hz, 10 Hz, 1 kHz, 100 kHz বা As fast as possible | |

**Speed কীভাবে বাছবেন:**

- Counter, shift register বা FSM-এর প্রতিটা ধাপ LED-তে দেখতে: **1 Hz** বা **10 Hz**।
- Multiplexed display, UART, VGA, keyboard: **As fast as possible**।

> **আসল board-এর সাথে তফাত:** আসল clock সেকেন্ডে 100 million cycle চলে। এখানে সর্বোচ্চ মোটামুটি 1 million। তাই 1 সেকেন্ডের blink-এর জন্য লেখা divider এখানে দেড় মিনিটের মতো নেয়। Practice-এর সময় divider ছোট করুন।

```verilog
module top(
    input  wire clk,
    output wire [0:0] led
);
    reg [26:0] count = 0;
    always @(posedge clk) count <= count + 1;
    assign led[0] = count[19];    // এখানে প্রায় ১ সেকেন্ডে একবার; আসল board-এ count[26]
endmodule
```

<a id="xdc"></a>

## 8. Constraint file (.xdc)

আসল board-এ `.xdc` file বলে দেয় কোন port কোন FPGA pin-এ যাবে। FPGA Lens-এ এটা থাকা বাধ্যতামূলক নয়:

- **Port-এর নাম board-এর মতো হলে** (`sw`, `led`, `btnC`, `seg`, `an`, `clk` ইত্যাদি) `.xdc` ছাড়াই নিজে থেকে জুড়ে যায়।
- **নিজের নাম ব্যবহার করলে** (`A`, `B`, `F` ইত্যাদি) `.xdc` লাগবে, অথবা [Pins](#pins) tab থেকে pin বেছে দিন।

**যোগ করতে** editor-এর উপরে **+ Constraint file (Basys-3-Master.xdc)** চাপুন:

- **For my ports:** আপনার design-এর port-গুলোর line চালু অবস্থায় আসে।
- **All pins, commented out:** সব pin আসে, দরকারি line-এর সামনের `#` মুছে নিন।

`A` নামের port-কে SW0-তে (pin V17) জুড়তে:

```tcl
set_property -dict { PACKAGE_PIN V17 IOSTANDARD LVCMOS33 } [get_ports {A}]
```

Vivado-র জন্য লেখা class-এর `.xdc` file-ও এখানে চলে।

<a id="labs"></a>

## 9. Guided labs

Toolbar-এর **Labs**-এ মোট 47টা lab আছে।

- **18টা Verilog lab:** LED control থেকে শুরু করে adder, counter, seven-segment, FSM, UART transmitter পর্যন্ত। Beginner, Intermediate আর Advanced ভাগে সাজানো।
- **29টা digital logic lab:** 7টা experiment-এ ভাগ করা, circuit editor দিয়ে করতে হয়। Logic gate, Gray code, adder/subtractor, MUX/DEMUX, comparator, flip-flop আর synchronous counter।

![Half adder lab pass হওয়ার পর](images/manual/lab.webp)

**যেভাবে করবেন:**

1. একটা lab খুলুন। সেটা starter code-সহ আলাদা project হিসেবে খোলে।
2. **Lab** tab-এ কাজটা পড়ুন, তারপর design বানান।
3. **Run** চেপে board-এ নিজে পরীক্ষা করুন।
4. **Check my design** চাপুন। App নিজে input দিয়ে design পরীক্ষা করে। ভুল হলে কোন input-এ কী আসার কথা ছিল আর কী এসেছে, সেটা দেখায়।
5. আটকে গেলে **Show hint** চাপুন, একটা একটা করে hint আসে।
6. একেবারে না পারলে **Show the solution**। **Open the solution as a project** দিলে solution আলাদা project-এ খোলে, আপনার নিজের কাজ মোছে না।

Pass হলে lab-এর পাশে ✓ বসে। Solution project check করলে lab complete ধরা হয় না, নিজের attempt pass করতে হবে।

<a id="circuit"></a>

## 10. Circuit editor

Verilog না জেনেও এখানে circuit বানানো যায়। Digital logic course আর exam-এর gate-level প্রশ্ন practice-এর জন্য ভালো।

![4×1 multiplexer circuit editor-এ চলছে, 1 হওয়া wire সবুজ](images/manual/circuit.webp)

1. **New** চাপুন, নাম দিন, **Create circuit** চাপুন।
2. বাঁ দিকের **Parts** থেকে part টেনে canvas-এ আনুন, বা click করুন।
3. **Input** block-এ switch বা button বেছে নিন, **Output** block-এ LED।
4. এক pin থেকে আরেক pin-এ টেনে wire জুড়ুন। চাইলে এক pin-এ click করে অন্য pin-এ click করলেও হয়।
5. **Run** চাপুন। যে wire-এ এখন 1 আছে, সেটা সবুজ দেখায়।

| Part | কী কী আছে |
|---|---|
| Gates | AND, OR, NOT, NAND, NOR, XOR, XNOR, BUF। NOT আর BUF বাদে বাকিগুলো 2 থেকে 4 input নেয় |
| Blocks | MUX 2:1, MUX 4:1, DEMUX 1:4 |
| Flip-flops | D, T, JK, SR। সবগুলো **rising edge**-এ কাজ করে, `clr` = 1 দিলে সাথে সাথে Q = 0 |
| Board | Input, Output, constant 0 আর 1 |

**Verilog** view-তে আপনার আঁকা circuit-এর তৈরি code দেখা যায়। Gate আর Verilog-এর সম্পর্ক বোঝার জন্য দুটো পাশাপাশি মিলিয়ে দেখুন।

**Convert to Verilog** দিলে drawing বাদ যায়, শুধু code থাকে। আগে **Duplicate** করে নিলে drawing-টাও থেকে যাবে।

> **Flip-flop হাতে clock করতে:** `clk` pin-এ BTNC বসান। প্রতিবার button চাপলে একটা clock edge হয়, তাই truth table ধাপে ধাপে মেলানো যায়।

Gate-এর output ঘুরিয়ে নিজের input-এ দিলে (combinational loop) error দেখায়। Bit মনে রাখতে flip-flop ব্যবহার করুন।

<a id="breadboard"></a>

## 11. Breadboard

বাইরের LED, resistor, button জোড়া শেখার জায়গা। ভুল connection-এ কিছু পোড়ে না, শুধু warning আসে।

![Breadboard demo: তিনটা LED, একটা push button আর একটা slide switch Pmod pin-এ জোড়া](images/manual/breadboard.webp)

**শুরু করতে** **Breadboard** tab খুলে **Open demo project** চাপুন, তারপর **Run**। Wiring-এর পুরো ব্যাখ্যা code-এর উপরের comment-এ আছে।

**নিজে বানাতে:**

1. Verilog-এ Pmod port দিন, যেমন `output [7:0] JA` বা `input [1:0] JB`।
2. উপরের tool থেকে part বাছুন, তারপর দুইটা hole-এ click করুন।
3. LED-র বেলায় আগে লম্বা পা (**anode**, +), পরে ছোট পা (**cathode**, −)।
4. LED-র সাথে series-এ 220 Ω থেকে 1 kΩ resistor দিন।
5. Button বা switch input-এ **pull-down** বা **pull-up** resistor দিন (যেমন 10 kΩ), নাহলে input **floating** থাকে।

| Part | কাজের কথা |
|---|---|
| Wire, LED, Resistor | রং আর মান বেছে নেওয়া যায় |
| Push button, Slide switch | **Select** tool দিয়ে চাপুন বা click করুন |
| DC supply | বাইরের power supply, 24 V পর্যন্ত |
| AC source | Sine wave; amplitude, frequency আর offset ঠিক করা যায় |

**Check your circuit** অংশে short circuit, উল্টো LED, বেশি current আর 3.3 V-এর বেশি voltage-এর warning আসে। Basys 3-এর pin 0 থেকে 3.3 V-এ কাজ করে। এখানে warning দেখলে আসল board-এ ওই wiring কখনো দেবেন না।

<a id="io"></a>

## 12. I/O: serial terminal, VGA, keyboard, Pmod

**I/O** tab শুধু সেই device দেখায় যেগুলো আপনার design ব্যবহার করে। Port-এর নাম এই table-এর মতো দিন। এগুলোর বেলায় Speed **As fast as possible** রাখুন।

| Device | Port-এর নাম |
|---|---|
| Serial terminal (UART) | `input RsRx`, `output RsTx` |
| VGA monitor | `output Hsync, Vsync`, `output [3:0] vgaRed, vgaGreen, vgaBlue` |
| USB keyboard (PS/2) | `input PS2Clk, PS2Data` |
| Pmod headers | `JA`, `JB`, `JC`, `JXADC` (প্রতিটা 8 bit) |

### Serial terminal

![Serial terminal-এ UART echo design-এর output](images/manual/uart.webp)

Design যা `RsTx`-এ পাঠায় সেটা এখানে লেখা হয়ে আসে। নিচে কিছু লিখে Enter দিলে সেটা `RsRx`-এ যায়।

এলোমেলো অক্ষর এলে terminal-এর **Speed** আর design-এর **baud rate** মেলে কিনা দেখুন। Terminal শুরুতে 9600-এ থাকে। 100 MHz clock-এ প্রতি bit-এ লাগে `100,000,000 / baud` cycle, যেমন 115200 baud-এ 868।

### VGA monitor

![VGA monitor-এ আঁকা ছবি](images/manual/vga.webp)

640 × 480 ছবি দেখায়। একটা frame আঁকতে প্রায় 1.7 million clock cycle লাগে, তাই এখানে প্রতি frame-এ কয়েক সেকেন্ড লাগতে পারে। Moving game নয়, still ছবি, pattern আর timing শেখার জন্য ভালো।

### Keyboard আর Pmod

- **Keyboard:** box-এ click করে type করুন। প্রতিটা key-র **scan code** (set 2) design-এ যায়, key ছাড়লে `F0` আর code আসে।
- **Pmod:** input pin-এ click করলে 0 আর 1 বদলায়, output pin-এর মান live দেখা যায়।

<a id="waveform"></a>

## 13. Waveform

সময়ের সাথে signal কীভাবে বদলায় সেটা দেখায়, অনেকটা logic analyser-এর মতো। Design build হয় কিন্তু ফল ভুল আসে, তখন কারণ খোঁজার সবচেয়ে ভালো জায়গা এটা।

![Hex display design-এর waveform](images/manual/waveform.webp)

- **Signals:** কোন signal দেখবেন বাছুন। Module-এর ভেতরের register আর wire-ও পাওয়া যায়।
- **Zoom in / Zoom out / Fit all:** সময়ের মাপ বদলায়। Ctrl চেপে scroll করলেও zoom হয়।
- **Follow:** চালু থাকলে সবসময় সবচেয়ে নতুন cycle দেখায়।
- **Record:** বন্ধ করলে recording থামে, simulation একটু দ্রুত চলে।
- Waveform-এ click করলে সেখানে **cursor** বসে, বাঁ পাশে ওই cycle-এর মান দেখা যায়।
- Bus-এর মান **hex**, **bin** বা **dec**-এ দেখা যায়। ▸ চাপলে প্রতিটা bit আলাদা হয়।

**Debug করার সহজ নিয়ম:** clock **Pause** করুন, **Reset** দিন, তারপর **Step** চেপে এক cycle করে এগোন। যে cycle-এ মান প্রথম ভুল হয়, ভুলটা সেখানকার logic-এ।

<a id="pins"></a>

## 14. Pins আর Resources

**Pins** tab-এ প্রতিটা port কোন board part আর কোন FPGA pin-এ গেছে সেটা দেখা যায়। LED জ্বলছে না, অথচ code ঠিক মনে হচ্ছে, তখন আগে এখানে দেখুন **not connected** লেখা আছে কিনা। এখান থেকেই অন্য pin বেছে দেওয়া যায়; পরের **Run**-এ সেটা কাজ করবে।

![Pins tab](images/manual/pins.webp)

**Resources** tab-এ design কত **LUT**, **flip-flop**, **block RAM** আর **DSP** নিচ্ছে দেখা যায়। একই কাজ দুইভাবে লিখে কোনটা কম hardware নেয়, মিলিয়ে দেখতে পারেন। Vivado-র report-এর সংখ্যা এর থেকে সামান্য আলাদা হতে পারে।

<a id="class"></a>

## 15. Class-এর lab বাসায় practice

1. **Import** চেপে class-এর `.v` আর `.xdc` file একসাথে বেছে নিন। পুরো Vivado project folder ZIP করেও দেওয়া যায়।
2. File না থাকলে **New** দিয়ে project খুলে code paste করুন।
3. **Run** চাপুন, **Messages** পড়ুন, **Pins** দেখে মিলিয়ে নিন।
4. Truth table-এর প্রতিটা row switch দিয়ে নিজে পরীক্ষা করুন।
5. Clock divider থাকলে practice-এর জন্য ছোট করুন, lab-এ যাওয়ার আগে আবার আসল মানে ফেরান।
6. **Export** করে file-গুলো সাথে নিয়ে যান। Lab-এ Vivado দিয়ে আসল board-এ চালান।

<a id="path"></a>

## 16. কোনটার পর কোনটা শিখবেন

**Digital logic course-এর জন্য:** Experiment 1 থেকে 7 পর্যন্ত পরপর করুন। প্রতিটার আগে খাতায় truth table আর Boolean expression লিখুন, তারপর circuit বানিয়ে মেলান।

**Verilog শেখার জন্য:**

| ধাপ | Labs | যা শিখবেন |
|---|---|---|
| 1 | 1-6 | `assign`, gate, MUX, adder |
| 2 | 7-12 | `always @(posedge clk)`, counter, display, clock divider |
| 3 | 13-16 | Finite state machine |
| 4 | 17-18 | UART, একাধিক module |
| 5 | নিজের project | Breadboard, VGA, keyboard |

<a id="problems"></a>

## 17. সমস্যা হলে কী দেখবেন

| যা দেখছেন | কারণ আর সমাধান |
|---|---|
| Code বদলালাম, board-এ বদলাল না | আবার **Run** চাপুন |
| প্রথম Run-এ অনেক সময় লাগছে | Synthesis tool download হচ্ছে। একবারই হয়, internet লাগবে |
| `syntax error` | দেখানো line আর তার আগের line দেখুন; semicolon, `end` বা bracket বাদ পড়েছে কিনা |
| `Several possible top modules` | মূল module-এর নাম `top` দিন |
| LED জ্বলে না | **Pins**-এ port জোড়া আছে কিনা, **SW16 power** on কিনা দেখুন |
| Display অন্ধকার | `an` আর `seg` active-low; যে digit জ্বালাবেন তার `an` 0 হতে হবে |
| Counter এত দ্রুত যে সব LED একসাথে জ্বলা মনে হয় | Speed **10 Hz** করুন |
| Blink হয় না বা খুব ধীর | Speed **As fast as possible** করুন, divider ছোট করুন |
| Clock-এর button চাপা যায় না | Design-এ `clk` input নেই |
| Terminal-এ এলোমেলো অক্ষর | Baud rate মেলান |
| `Combinational loop` | Output ঘুরে নিজের input-এ আসছে; মাঝে flip-flop দিন |
| Latch-এর warning | `if`-এ `else` বা `case`-এ `default` যোগ করুন |
| `Signal has more than one driver` | একই signal-এ দুই জায়গা থেকে মান দিচ্ছেন; একটা রাখুন |
| 3D board আসে না | Browser-এর WebGL বন্ধ; নিচের switch আর button দিয়ে কাজ চলবে |

<a id="shortcuts"></a>

## 18. Keyboard shortcuts

| Key | কাজ |
|---|---|
| Ctrl+Z | Undo (code, circuit আর breadboard-এ) |
| Ctrl+Y বা Ctrl+Shift+Z | Redo |
| Delete | বেছে নেওয়া block, wire বা part মোছে |
| Esc | চলতি কাজ বা wire জোড়া বাতিল |
| ← → | Waveform-এ ডানে-বাঁয়ে সরা (আগে waveform-এ click করুন) |
| + আর − | Waveform zoom |
| Home / End | Waveform-এর শুরু / সবচেয়ে নতুন cycle |

<a id="limits"></a>

## 19. যা FPGA Lens করে না

- আসল board program করে না, bitstream বানায় না। এর জন্য Vivado লাগবে।
- **Timing** পরীক্ষা করে না (setup/hold, propagation delay)। এখানে চলা design আসল board-এ দেওয়ার আগে Vivado-র timing report দেখুন।
- VHDL আর SystemVerilog file নেয় না, শুধু Verilog (`.v`)।
- `inout` port চলে না।
- Phone-এর ছোট screen-এর জন্য বানানো নয়।

প্রথমবার app খোলা আর একবার **Run** করার পর internet ছাড়াও চলে।

## সমস্যা বা idea জানাতে

কিছু ভুল পেলে বা নতুন কিছু চাইলে [GitHub-এ issue খুলুন](https://github.com/RHMahi/fpga-lens-webapp/issues/new/choose)। কী করেছিলেন, কী হওয়ার কথা ছিল আর কী হলো, লিখুন। সম্ভব হলে project **Export** করে ZIP-টা দিন।

কাজে লাগলে [repository-তে star দিন](https://github.com/RHMahi/fpga-lens-webapp), অন্য student-রা সহজে খুঁজে পাবে।
