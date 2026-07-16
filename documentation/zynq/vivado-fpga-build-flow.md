# What Happens Inside the FPGA — The Vivado Build Flow

> This explains the sentence:
> *"You open Vivado, drop your VHDL or HLS C into a block design, connect it to the Zynq PS block,
> run synthesis and place-and-route. Vivado typically takes 20–60 minutes just to compile even a small
> design. You click Generate Bitstream and wait. This is just the nature of FPGA tools — it's
> compiling into silicon geometry."*

---

## The Big Picture First

When you write C++ or Python, a compiler turns your text into machine instructions
(MOV, ADD, JMP...) that a CPU executes one at a time, in sequence.

**An FPGA has no CPU and no instructions.** Instead it has millions of tiny physical
building blocks — Look-Up Tables (LUTs), Flip-Flops, DSP slices, Block RAMs — arranged
in a grid on the silicon die. They are all connected to each other by a programmable
wire-routing network.

When you click **Generate Bitstream**, Vivado figures out:

1. Which building blocks to use for your logic
2. Which physical wires to connect between them
3. How to encode that entire wiring diagram into a binary file (the `.bit` file)

When you load the `.bit` file onto the FPGA chip, it physically reconfigures
all those wire connections in about 400 milliseconds. That is why it is called
"Programmable Logic" — the logic gates themselves are reprogrammed.

---

## Step 1 — You Write VHDL (or HLS C)

You describe what you want the hardware to do in VHDL (or let Vitis HLS
convert your C code into VHDL automatically).

```vhdl
-- This is NOT a program. It is a description of physical wires and gates.
-- "When the clock rises, add these two signals together and put the result here."
signal acc_Ip : signed(23 downto 0);
acc_Ip <= acc_Ip + resize(bb_I * cpp, 24);
```

The VHDL describes *connections and behaviour*, not a sequence of steps.
Everything in VHDL conceptually happens **simultaneously**, not line by line.

---

## Step 2 — Vivado Block Design

You open the Vivado **Block Design** canvas.

This is a graphical view where you place IP blocks (pre-built logic modules)
and draw wire connections between them. For your GPS project the block design
contains:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Vivado Block Design                          │
│                                                                     │
│   ┌─────────────────┐    AXI bus    ┌──────────────────────────┐   │
│   │  ZYNQ7 PS Block  │◄────────────►│  gps_correlator (your    │   │
│   │  (ARM CPU core   │              │   VHDL / HLS-generated   │   │
│   │   + DDR + USB    │              │   IP block)              │   │
│   │   + Ethernet)    │              │                          │   │
│   └─────────────────┘              └──────────────────────────┘   │
│                                                                     │
│   You click "Run Connection Automation" and Vivado draws the AXI   │
│   bus wires automatically and assigns memory addresses.             │
└─────────────────────────────────────────────────────────────────────┘
```

The ZYNQ7 PS Block is special — it represents the ARM processor side of the
chip. Vivado knows this half is fixed silicon (not programmable). It only
generates configuration for the PL (Programmable Logic) side.

---

## Step 3 — Synthesis (10–20 minutes)

**What you asked to happen:** "I want an adder that adds two 8-bit numbers."

**What Synthesis does:** Translates your VHDL text into a **netlist** — a list
of primitive logic gates (AND, OR, NOT, XOR, MUX, Flip-Flop) and the
connections between them. No physical location is assigned yet. It is still
abstract.

```
Your VHDL:               After Synthesis (Netlist):
──────────────           ─────────────────────────────────────────
acc_Ip <=                LUT6 → CARRY4 → CARRY4 → CARRY4 →
  acc_Ip + bb_I * cpp    FDRE (Flip-Flop with clock enable) → ...
                         (repeated for each bit of the 24-bit adder)
```

Think of it like a compiler producing assembly code — but for logic gates,
not CPU instructions.

**What Vivado checks during synthesis:**
- Are all your signal widths consistent? (like type checking)
- Are there any combinational loops? (a wire that feeds back to itself with
  no clock — this would be an oscillator, not logic)
- Can all your logic fit inside one clock cycle?

Vivado prints a **synthesis report** at the end showing how many LUTs, Flip-Flops,
DSP slices and Block RAMs your design uses out of what the chip has available.

---

## Step 4 — Implementation: Placement (10–20 minutes)

Now Vivado has a netlist — a list of thousands of logic gates that need to
be physically placed somewhere on the silicon die.

The Zynq chip has a grid of resources. Vivado's **Place** step assigns each
logic gate in your netlist to a specific physical location on that grid.

```
┌────────────────────────────────────────────────────────┐
│  Zynq PL Silicon Die (simplified view)                 │
│                                                        │
│  [LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT]  │
│  [FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ]  │
│  [DSP][DSP]          [BRAM][BRAM]       [DSP][DSP]    │
│  [LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT][LUT]  │
│  [FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ][FF ]  │
│  ...                                                   │
│                                                        │
│  Placement assigns your GPS correlator's 400 LUTs      │
│  and 24 DSP multipliers to specific X,Y grid cells.    │
└────────────────────────────────────────────────────────┘
```

**Why it takes so long:** Placement is an optimization problem. Vivado tries
many arrangements to find one where logically connected gates are physically
close together (so the wires between them are short and fast). This is an
NP-hard combinatorial problem — like solving a very complex puzzle.

---

## Step 5 — Implementation: Routing (10–20 minutes)

Now that every gate has a physical location, Vivado needs to physically
connect them with wires through the programmable routing network.

The FPGA silicon has a grid of wire segments and programmable switch boxes
at each intersection. Routing configures which switches to close to form
each signal path.

```
┌──────────────────────────────────────────────┐
│   Routing Network (simplified)               │
│                                              │
│   [Gate A] ──wire─► [Switch]──wire──► [Gate B] │
│                        │                    │
│                       wire                  │
│                        │                    │
│                     [Gate C]                │
│                                              │
│  Vivado must find a non-overlapping path     │
│  for EVERY signal in your entire design.     │
│  For a small design: ~50,000 signals.        │
└──────────────────────────────────────────────┘
```

**Timing closure:** After routing, Vivado calculates the actual propagation
delay of every signal path (how many nanoseconds it takes for a signal to
travel from one gate through the wire to the next). If any path is too slow
to meet your clock speed (e.g., longer than 25ns for a 40MHz clock), Vivado
reports a **timing violation** and you must fix your design or lower your
clock speed.

This is why timing is the #1 challenge in digital hardware — a software
program doesn't care if an addition takes 1ns or 10ns, but hardware clocked
at 100MHz has exactly 10ns for every single operation.

---

## Step 6 — Generate Bitstream (2–5 minutes)

Vivado now knows:
- Which LUT/FF/DSP/BRAM each gate is placed at
- Which switch boxes to close to form each wire path

It encodes all of this into a **bitstream** — a binary file (`.bit`) that
is literally a map of every programmable switch inside the chip: open or
closed, for every one of the ~100 million switches in a Zynq 7010.

The `.bit` file for a small design is typically **2–4 MB**.

---

## Step 7 — Loading onto the Board

When you do:

```bash
cat gps_correlator.bit > /dev/xdevcfg
```

The Linux driver sends that `.bit` file to the FPGA's **Configuration Logic**
block. In about 400 milliseconds, every programmable switch in the PL is
physically set to match the bitstream. Your VHDL design is now
real, running hardware.

From this point on:
- Your GPS correlator is a physical circuit running at 40+ MHz
- It has no CPU, no operating system, no Python interpreter
- It simply processes electrical signals continuously in real time
- Your Python code on the ARM PS can write/read its AXI registers instantly

---

## Summary: Software vs FPGA Build Comparison

| Stage              | Software (GCC)            | FPGA (Vivado)                              |
|--------------------|---------------------------|--------------------------------------------|
| Your source code   | C / Python                | VHDL / HLS C                              |
| Step 1             | Parse & type-check        | Synthesis → logic gate netlist            |
| Step 2             | Optimize & generate ASM   | Placement → assign gates to physical cells |
| Step 3             | Link libraries            | Routing → connect gates with physical wires |
| Step 4             | Output `.exe`/`.elf`      | Generate `.bit` bitstream                  |
| "Run" the output   | OS loads into RAM, CPU executes | FPGA loads switches, circuit runs forever |
| Build time         | Seconds                   | 20–60 minutes                              |
| Debug cycle        | Edit → Compile → Run (fast) | Edit → Synthesise → Implement → Bitstream (slow) |
| Why so slow?       | Linear compilation        | NP-hard placement + routing optimization  |

---

## Practical Tips for Your GPS Project

- **Always run C-Simulation in Vitis HLS first** before synthesising. Catch
  math bugs in seconds, not after a 40-minute synthesis run.

- **Use Vivado's Incremental Compilation** once you have a working base design.
  Small changes only re-synthesise the changed modules, cutting build time
  by 50–70%.

- **Check the Utilization Report after Synthesis** (before routing). If you
  are using >80% of any resource (LUTs, DSPs, BRAM), you will have a hard
  time routing and will hit timing violations.

- **The Address Editor is critical.** After you finish your block design,
  check Edit → Address Editor in Vivado. The address shown there (e.g.,
  `0x43C00000`) is what you must put into `AXI_BASE_ADDR` in
  `ps_gps_controller.py`. If these don't match, Python writes to the wrong
  address and nothing works.
