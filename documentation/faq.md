# System Architecture & Hardware FAQ

This document serves as a living repository for frequently asked questions regarding hardware buses, protocols, and digital design concepts.

---

### Q1: What is a "bus" really? Is it just traces of copper wire?

**Answer:** 
Physically, yes! At the lowest hardware level—whether on a Printed Circuit Board (PCB) or etched into the silicon of an integrated circuit (IC)—a bus is quite literally a collection of conductive physical wires (copper traces on a board, or metal layers inside a chip). 

However, conceptually, a bus is much more than just the metal itself. If you just connect a bunch of chips together with copper wire, they won't understand each other and will probably short-circuit when two chips try to talk at the same time. 

A bus is defined by the **protocol**—the strict set of rules, electrical voltage levels, and timing requirements that govern exactly *how* and *when* electrical signals are sent across those copper traces.

### Q2: What is special about grouping them together into a "bus"?

**Answer:**
What makes a bus special is **standardization** and **structure**. Instead of just being a random bundle of wires, the wires in a bus are grouped into specific functional categories, allowing complex systems to scale efficiently.

Here is why that grouping is special:

1. **Functional Division**: The wires are divided into clear roles:
   * **Data Lines**: Carry the actual payload (e.g., 32 parallel wires carrying a 32-bit number).
   * **Address Lines**: Act like house numbers, telling the system exactly which memory location or peripheral the data is meant for.
   * **Control Lines**: Act as the traffic lights. These include the Clock signal (to synchronize timing), Read/Write flags, and handshake signals (like "I have data" and "I am ready to receive data").

2. **Interoperability (Plug-and-Play)**: Because the grouping and the rules are standardized (like USB, PCIe, or ARM's AMBA/AXI), an engineer can buy a memory chip from Samsung, a processor from AMD, and a network controller from Intel, and wire them together. Because they all agree on what the group of wires means and how to take turns talking, they work together seamlessly.

3. **Reduced Complexity**: Imagine a motherboard with 10 chips. If every chip needed a dedicated, custom set of wires directly to every other chip, the wiring would be an impossible, chaotic mess. A traditional shared bus acts like a single highway that runs through the whole town—every chip just builds an on-ramp to that single highway, drastically reducing the total number of wires needed.

---

### Q3: Why are the digital systems written about in old textbooks (like M. Morris Mano's) still in use? Have no new things been built?

**Answer:**
It is a common misconception that because computer science moves so fast, the foundational hardware must be entirely different now. In reality, the concepts in Morris Mano's "Digital Design" (multiplexers, decoders, flip-flops, Boolean algebra) are the fundamental **atomic building blocks** of all computing. 

Here is why they are still strictly in use:

1. **You Cannot Invent a "New" Boolean Logic**: Digital logic relies on Boolean algebra (developed in the 1840s). The fundamental operations—AND, OR, NOT, NAND, NOR—are mathematical absolutes. You cannot invent a "new" basic logic gate, just as a modern architect cannot invent a "new" primary color.
2. **Modern Abstraction (How we use them changed)**: New things *are* being built constantly (AI accelerators, massive GPUs, complex SoCs). However, these are built *on top* of Mano's concepts. A modern Apple or Nvidia chip with 50 billion transistors is still constructed entirely out of billions of microscopic multiplexers, adders, and flip-flops. What has changed is the **design methodology**. In Mano's era, engineers minimized logic by hand using Karnaugh Maps and wired chips on breadboards. Today, we write code (Verilog/VHDL) and synthesis software (like Vivado) automatically translates that code into billions of gates.
3. **Multiplexers Are the Core of FPGAs**: Multiplexers aren't just a legacy concept; they are the physical foundation of modern Programmable Logic. An FPGA (like the Zynq-7000 used in this project) gets its programmability from Look-Up Tables (LUTs). A standard 6-input LUT is, at the silicon level, literally a 64-to-1 multiplexer connected to 64 SRAM memory cells.
4. **Physical Limits vs. Paradigms**: While the basic synchronous CMOS logic remains the standard because it is cheap, reliable, and scalable, "new" paradigms do exist. Researchers are building non-Von Neumann architectures, quantum computers, neuromorphic (brain-like) chips, and asynchronous (clockless) logic. But for 99.9% of everyday digital computation, the "old" concepts remain the undisputed foundation.

---

### Q4: How are multiplexers and decoders actually used in a bus?

**Answer:**
In modern digital design (like the AMBA AXI or AHB protocols), a bus is not just a shared copper wire. It is an active network often called an **Interconnect** or **Crossbar**, and it is built almost entirely out of **decoders** and **multiplexers (MUXes)**.

Here is exactly how they work together:

1. **Decoders Route the Requests (Master to Slave)**:
   When a Master (like an ARM CPU) wants to talk to a Slave (like your GPS Tracking IP), it outputs a 32-bit address. The system uses an **Address Decoder**. The decoder looks at the top bits of the address (e.g., `0x43C0_xxxx`) and outputs a single "Select" signal (like `PSEL` or `CS`). 
   * **Analogy**: The decoder acts like a mail sorter reading the zip code and placing the request into the correct slave's mailbox.

2. **Multiplexers Route the Responses (Slave to Master)**:
   When multiple Slaves want to send read data back to the Master, they cannot all drive their electrical signals onto the exact same data wires—that would cause a short circuit. Instead, the output data lines of all Slaves are fed into a giant **Multiplexer**. The "Select" signal that the Decoder generated in step 1 is used as the control pin for this MUX. 
   * **Result**: The MUX acts as a gatekeeper, ensuring that *only* the data from the addressed Slave is allowed to pass through and reach the Master.

3. **Multiplexers for Arbitration (Multiple Masters)**:
   If you have multiple Masters (e.g., the CPU and a DMA Controller) trying to write data to the same memory at the exact same time, an **Arbiter** decides who goes first. The Arbiter controls another set of Multiplexers on the address and write-data lines. If the DMA wins arbitration, the MUX connects the DMA's write lines to the Slave and blocks the CPU's lines.

**Summary**: 
In a bus, **Decoders** translate addresses into enable signals to wake up the right component, while **Multiplexers** act as railway switches to safely funnel the correct data back and forth without collisions.

---

### Q5: Is a `.jq` file text or binary?

**Answer:**
A `.jq` file is a **plain text** file. 

It contains human-readable source code written in the `jq` programming language, which is a lightweight and flexible command-line JSON processor. You can safely open, view, and edit a `.jq` file using any standard text editor (like VS Code, Notepad, or Vim). It is used to store complex `jq` filters and scripts so you don't have to type them out in the terminal every time.

---

### Q6: <q i=6>read home.md. from now on we will put your answers into faq file. we will build index foquestions like a menu on the left showing all questions .we do that later, just be ready for that. wrap my questions in <q i=> and </q i=1> s othat later we can put them in db easily. same for anser <a .</q i=6>

**Answer:**
<a i=6>
Understood. I have read [home.md](file:///d:/GPS_M1/FPGA%20Strategy/zynq/action-project-delivery/home.md) and will use the new tagging workflow going forward:
* All questions will be wrapped in `<q i=N>...</q i=N>` tags.
* All answers will be wrapped in `<a i=N>...</a i=N>` tags.
* The content will be appended to [faq.md](file:///d:/GPS_M1/FPGA%20Strategy/faq.md) to facilitate building the index menu and database later.
</a i=6>

---

### Q7: <q i=7>i can ssh into my zynq now . let's upload the .bin file and tell me what i do . ok? follow home.md</q i=7>

**Answer:**
<a i=7>
To upload and load files (like a data `.bin` file or an FPGA configuration `.bin` file) to your Zynq board, follow these steps:

### Step 1: Find the Zynq Board's IP Address
Inside your active SSH session (or UART terminal) on the Zynq board, run:
```bash
ip addr show eth0
```
Look for the `inet` address (e.g., `192.168.1.105`).

### Step 2: Upload the File from Windows using SCP
Open a PowerShell terminal on your Windows host machine and run the `scp` command.

* **For raw signal data files** (like `L1_20211202_084700_4MHz_IQ.bin`):
  ```powershell
  scp "D:\GPS_M1\client_data\L1_20211202_084700_4MHz_IQ.bin" root@<zynq_ip_address>:/root/
  ```

* **For FPGA bitstream configuration files** (the compiled `.bin`):
  ```powershell
  scp "D:\path\to\your_fpga_bitstream.bin" root@<zynq_ip_address>:/tmp/
  ```
  *(When prompted, enter the password: `root`)*

### Step 3: Load the FPGA Bitstream (If programming the PL)
If you uploaded an FPGA configuration `.bin` file, run the following command **on the Zynq board** via SSH to program the PL:
```bash
cat /tmp/your_fpga_bitstream.bin > /dev/xdevcfg
```
*Note: Make sure it is a `.bin` file generated by Vivado (headerless), not the default `.bit` file.*
</a>

---

### Q8: <q i=8>confirm this is the file -D:\GPS_M1\client_data\L1_20211202_084700_4MHz_IQ.bin</q i=8>

**Answer:**
<a i=8>
Yes, **[L1_20211202_084700_4MHz_IQ.bin](file:///D:/GPS_M1/client_data/L1_20211202_084700_4MHz_IQ.bin)** is the correct file. It is the target dataset being processed for Milestone 1, with the following properties:
* **Format:** Interleaved I/Q int8 samples (2-bit quantized values: `{-3, -1, +1, +3}`).
* **Sample Rate ($Fs$):** 4.000 MHz.
* **IF Frequency ($F_{IF}$):** 0 Hz (zero-IF / baseband).
* **Signal Type:** Complex conjugate ($I - j \cdot Q$).
* **Samples per Epoch ($N_{1MS}$):** 4,000 samples.
* **Total Size:** 4,000,000 bytes (500 ms duration, i.e., 2,000,000 complex samples).
</a>

---

### Q9: <q i=9>in home.md create a clickable checkbox list of tasks. elt's do it</q i=9>

**Answer:**
<a i=9>
I have updated [home.md](file:///d:/GPS_M1/FPGA%20Strategy/zynq/action-project-delivery/home.md) to replace the previous table with a clickable Markdown task checklist. The first task (getting Ethernet/SSH working on the board) is marked as completed:
- [x] Get Ethernet/SSH working on your board
- [ ] Open Vivado, create block design, add Zynq PS
- [ ] Feed the HLS C file into Vitis HLS, run C-Simulation
- [ ] Run Vivado Synthesis to see if design is valid
- [ ] Get a bitstream that loads onto the board
- [ ] Full end-to-end tracking loop working
</a>

---

### Q10: <q i=10>/root/Desktop/ has got the .bin file now . now i am making my first ever vivado program. it will run directly on fpga OR how ?</q i=10>

**Answer:**
<a i=10>
On the Zynq-7000 chip, your "Vivado program" does not run like a normal software program. The Zynq is a hybrid chip split into two main sections:

1. **Processing System (PS) - The CPU:**
   * This is a hard ARM CPU core. It runs Linux (Debian) and executes instructions sequentially (e.g., your Python controller scripts).
   
2. **Programmable Logic (PL) - The FPGA:**
   * This is the FPGA fabric. When you compile your design in Vivado, it generates a hardware bitstream (the `.bin` file).
   * When you load this `.bin` file via `/dev/xdevcfg`, you are **physically rewiring the hardware** of the PL.
   * Your VHDL or HLS logic doesn't run "code"—it runs as a real physical circuit in silicon at hardware speed.

### How they work together:
* **The FPGA (PL)** runs your custom GPS Correlator block as a continuous physical circuit.
* **The CPU (PS)** runs your Python control code (`ps_gps_controller.py`) in Linux. 
* The Python code talks to the FPGA circuit over the **AXI bus** by reading and writing to specific memory addresses (registers) mapped to the FPGA.
</a>

---

### Q11: <q i=11>i see menus simulation, rtl analyzis , synthesis , imp.. program and debug. teach me all in brief . and the process of doing sometiing. let's do this . in python we write def sum(a,b)  that fpga hls computes and returns to python</q i=11>

**Answer:**
<a i=11>
Here is a brief breakdown of the Vivado flow menus and an explanation of how a simple HLS addition block works between Python and the FPGA.

### 1. Vivado Flow Menus Explained Briefly

* **Simulation:** Run a software testbench on your PC to test the logical behavior of your VHDL code before compilation. You inspect output wave diagrams (clocks, data signals) to confirm math correctness.
* **RTL Analysis:** Vivado parses your code, checks syntax, and shows a graphical schematic diagram of your design as a logical circuit.
* **Synthesis:** Translates your text code (VHDL/Verilog) into logical gate-level representations (LUTs, Flip-Flops, Multiplexers).
* **Implementation:**
  * *Placement:* Places the synthesized logic components onto the physical silicon grid coordinate structure of the chip.
  * *Routing:* Connects those components by configuring the physical wire segments on the chip.
* **Program and Debug:** Generates the raw bitstream (`.bit`/`.bin`) and loads it onto the FPGA, enabling hardware debugging (e.g., using an Integrated Logic Analyzer to capture signals).

---

### 2. How `sum(a, b)` Works (Python CPU <-> HLS FPGA)

To calculate a sum on the FPGA and return it to Python, the system uses a **memory-mapped interface**.

#### Step A: Write the HLS C++ Code (Vitis HLS)
In C++, you write a function and add pragmas telling HLS to expose the ports via an AXI-Lite bus register interface:
```cpp
void my_adder(int a, int b, int *result) {
    #pragma HLS INTERFACE s_axilite port=a
    #pragma HLS INTERFACE s_axilite port=b
    #pragma HLS INTERFACE s_axilite port=result
    #pragma HLS INTERFACE s_axilite port=return
    
    *result = a + b;
}
```
Vitis HLS compiles this into VHDL and generates a driver map showing the register offsets, for example:
* Control register (`ap_start`): `0x00`
* Input `a`: `0x10`
* Input `b`: `0x18`
* Output `result`: `0x20`

#### Step B: Integrate in Vivado Block Design
1. Import the generated IP block into Vivado.
2. Connect it to the **Zynq PS** (ARM processor) block.
3. Vivado automatically assigns it an **AXI Base Address** (e.g., `0x43C0_0000`).

#### Step C: The Python Code (on Zynq CPU)
Inside Debian Linux on the Zynq ARM CPU, your Python script writes directly to physical memory offsets using `mmap`:

```python
import os
import mmap

# Map the AXI register range
BASE_ADDR = 0x43C00000
fd = os.open("/dev/mem", os.O_RDWR | os.O_SYNC)
mem = mmap.mmap(fd, 4096, mmap.MAP_SHARED, mmap.PROT_READ | mmap.PROT_WRITE, offset=BASE_ADDR)

def fpga_sum(a, b):
    # 1. Write inputs to mapped registers
    mem[0x10:0x14] = int(a).to_bytes(4, byteorder='little')
    mem[0x18:0x1C] = int(b).to_bytes(4, byteorder='little')
    
    # 2. Trigger the FPGA to start computation (write 1 to control register)
    mem[0x00:0x04] = int(1).to_bytes(4, byteorder='little')
    
    # 3. Read the output result register
    result_bytes = mem[0x20:0x24]
    return int.from_bytes(result_bytes, byteorder='little')

print(fpga_sum(5, 7)) # Output: 12
```
</a>

---

### Q12: <q i=12>ran rtl analysis i don't ss visual diagram. it said running linter .. completed then</q i=12>

**Answer:**
<a i=12>
When you run RTL Analysis in Vivado, the tool first runs syntax checks and lints your VHDL/Verilog files. To actually view the physical/logical schematic diagram, you need to open the elaborated design:

1. **Expand the RTL Analysis menu:**
   In the **Flow Navigator** panel on the far left of the Vivado window, locate the **RTL Analysis** section.

2. **Open Elaborated Design:**
   Click on **"Open Elaborated Design"** (usually has a green triangle icon next to it). If a dialog pops up, click **OK** to run elaboration.

3. **Open the Schematic View:**
   * Once the Elaborated Design is loaded, Vivado should automatically display the logical block diagram.
   * If it doesn't open automatically (or if you closed it), look at the top toolbar and click the **Schematic** icon (it looks like a small gate diagram with blue connections).
   * Alternatively, go to the top menu bar and select **Tools > Schematic** or press `F4` on your keyboard.
</a>

---

### Q13: <q i=13>how do i burn in into real hardware and do i need to do that ?</q i=13>

**Answer:**
<a i=13>
**Short Answer:** No, during development you do **not** need (and should not try) to permanently "burn" or flash the bitstream.

### 1. Volatile vs. Non-Volatile (Why we load temporarily)
FPGAs are based on SRAM cells. When the board loses power, the FPGA loses its configuration.
* **Temporary Loading (Development Method):**
  Using the command `cat design.bin > /dev/xdevcfg` writes the design directly into the FPGA's SRAM. This takes under half a second. If you make a mistake or get a bus deadlock, a simple power cycle resets the board to a clean state.
* **Permanent Flashing (Production Method):**
  Only done when your project is completely finished and you want the design to load automatically every time the board powers up.

### 2. How to Make It Permanent (If Needed Later)
On Zynq boards, the boot process is governed by files on the SD card:
1. **The SD Card Boot Partition:** Zynq chips boot from a FAT32 partition on the SD card (mounted as `/boot` inside Zynq Linux).
2. **`BOOT.BIN`:** Inside `/boot`, there is a file named `BOOT.BIN`. This file is compiled using Xilinx Vitis (or SDK) and wraps three files together:
   * **FSBL** (First Stage Bootloader)
   * **FPGA Bitstream** (`.bit` file)
   * **U-Boot** / Operating System Bootloader
3. **Flashing:** To make your design permanent, you generate a new `BOOT.BIN` containing your new bitstream and copy it to the SD card's boot partition, overwriting the old `BOOT.BIN`. The Zynq chip will then load your FPGA design automatically at power-up before starting Linux.
</a>

---

### Q14: <q i=14>what do you mean -o permanently "burn" or flash the bitstream. . if my zynq development baord i flash once i can never use it ?</q i=14>

**Answer:**
<a i=14>
No! You can reprogram your Zynq board **unlimited times**. It is not a one-time-use chip and will never lock up.

In hardware design, terms like "burning" or "flashing" are just historical and conceptual terms:

* **"Permanent" (Non-Volatile) Storage:**
  This just means the configuration files are saved on a storage medium (like the SD card or QSPI Flash memory chip on the board) that **does not lose data when the power is turned off**.
  * Think of it like saving a file to a Hard Drive or USB flash drive. You can delete, overwrite, or update `BOOT.BIN` on the SD card as many times as you want.

* **"Temporary" (Volatile) Storage:**
  This means writing directly to the FPGA's SRAM.
  * Think of it like loading a program into computer RAM. It is instant and easy to test, but it is wiped clean the second you turn off the computer.

**Summary:** You can rewrite and re-flash both the temporary SRAM and the permanent SD card/QSPI Flash **millions of times**. You will never wear out or lock the board by flashing it.
</a>

---

### Q15: <q i=15>how do we debug ? i connected teh uart port of microphase board</q i=15>

**Answer:**
<a i=15>
Since the Zynq chip is a hybrid device (CPU + FPGA), you debug the software and hardware halves using two different paths:

### 1. Software Debugging (PS Side - via UART / SSH)
The UART connection (e.g., COM9) connects you directly to the ARM CPU's serial terminal. 
* **What it is used for:** Checking boot messages, running shell commands, starting your Python scripts, and viewing software print outputs.
* **How to debug here:**
  * Use standard software print statements (`print()`) in Python to log state values to the terminal.
  * Check the Linux kernel messages (using the command `dmesg`) to see if hardware drivers (like network or custom memory maps) throw errors.
  * Use standard software debuggers (like Python's `pdb` or C's `gdb`) on the board.

### 2. Hardware Debugging (PL Side - via JTAG / Vivado)
You cannot debug real-time FPGA logic signals (like clock-cycle level changes or PRN code alignment) using the UART port. For that, you need a JTAG debugger (like a Xilinx USB Cable) connected to the JTAG header on your board.
* **How to debug here:**
* **ILA (Integrated Logic Analyzer):** In Vivado, you can add an **ILA IP block** and connect it to internal signals you want to probe. When you load the bitstream and connect the JTAG programmer to your PC, Vivado's **Hardware Manager** will let you capture and view live wave diagrams directly inside the FPGA in real time.
</a>

---

### Q16: <q i=16>look at the python for the code. youwrote a new code also .</q i=16>

**Answer:**
<a i=16>
Let's break down the structure of the updated Python tracking code, **[02_track.py](file:///D:/GPS_M1/m1_python/02_track.py)**, which has been configured with the correct client dataset parameters:

### 1. Key Parameters Configured (`02_track.py` lines 22-28)
* **Sample Rate ($Fs$):** `4.000e6` (Exactly 4MHz, matching the filename).
* **Code Rate:** `1.023e6` chips/sec.
* **Chips per Sample (CPS):** `1.023e6 / 4.000e6 = 0.25575`.
* **Samples per 1ms Epoch ($N_{1MS}$):** `4000` samples.

### 2. Complex Sample Loading (`02_track.py` lines 56-58)
The function reads interleaved int8 I and Q values and converts them to a complex signal using the conjugate convention:
```python
def load_samples(path):
    raw = np.fromfile(path, dtype=np.int8)
    return (raw[0::2].astype(np.float32) - 1j * raw[1::2].astype(np.float32)).astype(np.complex64)
```

### 3. Loop Execution Flow (`02_track.py` lines 257-312)
1. **Loads the acquisition seeds** from `acquisition_results.json` (PRN 26, 31, 29, 16).
2. **Refines the seeds** (`fine_seeds()`) using a 50Hz search grid to find precise starting values.
3. **Instantiates a `Channel` object** for each satellite to track carrier phase and code delay.
4. **Iterates epoch-by-epoch** (1ms blocks of 4000 samples) through the 500ms dataset.
5. **Generates tracking plots** saved to `tracking_plots.png` and serializes stats into `tracking_results.json`.

### 4. Inside the `Channel.step()` Method (`02_track.py` lines 121-209)
Every 1ms epoch, each channel performs:
* **Carrier Wipeoff:** Multiplies the incoming signal block by the generated local carrier replica (using cosine and sine based on the carrier frequency `fc` and carrier phase `phi`).
* **Correlation:** Multiplies the baseband signal with three code replicas (Early, Prompt, Late) and sums them over the 4000 samples to compute `Ie, Qe`, `Ip, Qp`, and `Il, Ql`.
* **Discriminators & Loop Filters:**
  * **Carrier:** Runs a Frequency Lock Loop (FLL) via cross-dot discriminator for the first 50 epochs, then transitions to a Costas Phase Lock Loop (PLL) to track carrier phase.
  * **Code:** Runs a Delay Lock Loop (DLL) via an Early-Minus-Late envelope discriminator to adjust code phase.
* **CN0 Estimation:** Runs a Beaulieu estimator to calculate signal-to-noise ratio.
</a>

---

### Q17: <q i=17>show me what we are doing on the PL,</q i=17>

**Answer:**
<a i=17>
For this GPS L1 C/A tracking project, the FPGA's **Programmable Logic (PL)** will perform the heavy, high-speed mathematical operations that are too slow to run in Python. 

Specifically, the PL will run the **GPS Correlator Engine** as a physical hardware circuit. It consists of the following components:

### 1. Carrier Wipeoff Block
* **What it does:** Mixes the incoming high-speed digital IQ samples with local sine/cosine signals.
* **Hardware implementation:** A **Numerically Controlled Oscillator (NCO)** using a Look-Up Table (ROM) or CORDIC algorithm, combined with hardware multipliers to downconvert the signal to baseband.

### 2. Code Replica Generator
* **What it does:** Generates the specific 1023-chip Gold code sequence (PRN) for the target satellite in real time.
* **Hardware implementation:** Linear Feedback Shift Registers (LFSRs) configured for G1 and G2 code states.

### 3. Early, Prompt, and Late Correlators
* **What it does:** Multiplies the baseband signal with three code replicas offset in time by half a chip.
* **Hardware implementation:** Three parallel channels of multipliers and high-width accumulators. They accumulate the multiplication products over exactly 1ms (e.g., 4000 samples at 4MHz) to generate $I_e, Q_e$, $I_p, Q_p$, and $I_l, Q_l$.

### 4. AXI-Lite Register Interface
* **What it does:** Connects the hardware correlator blocks to the AXI bus so they appear as memory addresses to the ARM CPU (PS).
* **Memory Map Registers:**
  * **Control Writes (PS -> PL):** Target PRN number, Carrier Doppler Frequency (NCO step size), Code Phase Offset (starting delay).
  * **Status Reads (PL -> PS):** The computed correlation values ($I_e, Q_e, I_p, Q_p, I_l, Q_l$) at the end of each 1ms epoch.
</a>

---

### Q18: <q i=18>and we can do this very fast in PL ? only the time critical part we do in the PL ?</q i=18>

**Answer:**
<a i=18>
Yes, exactly! This is the core design philosophy of a **Hardware/Software Co-design (PS-PL Partitioning)** on SoC chips like the Zynq.

### 1. Why it runs so fast in the PL
In a CPU, operations are sequential (one after another). In Python, calculating correlation for a 1ms block means running loops over 4,000 samples, calculating NCO sines/cosines, performing multiplications, and summing them up. 

In the PL, **everything happens in parallel**:
* The multiplying and summing occur at the exact same clock cycle as the digital samples arrive (real-time stream).
* The hardware has dedicated multiplier blocks (DSP slices) and logic cells that process the samples instantly with **zero software overhead or latency**.

### 2. Why we only put the time-critical part in the PL
We divide the tasks based on **Data Rates**:

| Characteristic | PL (FPGA Fabric) | PS (ARM CPU) |
|---|---|---|
| **Task Role** | Time-critical, Sample-rate processing | Control logic, Loop filters |
| **Data Rate** | **High:** 4,000,000 samples/sec (4 MHz) | **Low:** 1,000 updates/sec (1 kHz) |
| **Complexity** | Simple, repetitive math (multiply & accumulate) | Complex filter math (arctan, PLL, FLL, DLL logic) |
| **Why partitioned here?** | FPGA handles the massive data flow and compresses 4,000 samples down to **1** set of $I/Q$ correlation sums every 1ms. | CPU reads the single set of $I/Q$ values every 1ms, runs the tracking loops, and updates the step size registers. |

By offloading *only* the high-speed sample processing (correlations) to the PL, we free up the CPU to easily run the complex loop filter math in Python or C without missing a single sample.
</a>

---

### Q19: <q i=19>I am packaging the custom IP in Vivado, and it wants to create a project named 'edit_ip_project' at D:/fpga-gps-base/second/project_2/project_2.tmp. Is this OK?</q i=19>

**Answer:**
<a i=19>
Yes, this is 100% correct! 

When you package a custom directory as an IP in Vivado, Vivado needs to create a temporary workspace (called `edit_ip_project` under your `.tmp` directory) to configure the IP's metadata, bus interfaces, and file associations.

**What to do next:**
1. Click **Next** and then **Finish**.
2. Vivado will open a new temporary window specifically for the **IP Packager**.
3. In the **Package IP** panel on the left/center:
   * Review each category (Identification, Compatibility, Ports and Interfaces, etc.). They should all have green checkmarks.
   * Go to the **Review and Package** tab at the bottom.
   * Click the **Package IP** button.
4. Once packaged, Vivado will close this temporary project, and your new `simple_adder` IP will be added to the IP catalog of your main project, ready to be added to the Block Design.
</a>

---

### Q20: <q i=20>I opened the IP Packager. Most categories have green checkmarks, but 'Ports and Interfaces' has a yellow exclamation mark. What do I do?</q i=20>

**Answer:**
<a i=20>
The yellow exclamation mark in **Ports and Interfaces** is a common warning in Vivado when packaging custom RTL. It usually means one of two things:
1. **Clock association missing:** The AXI bus interface `S_AXI` is not explicitly associated with the clock signal `S_AXI_ACLK`.
2. **Reset polarity unspecified:** The reset signal `S_AXI_ARESETN` does not have its active polarity metadata declared (though Vivado will default to active-low because of the `N` at the end).

To view and resolve this warning:
1. Click on the **Ports and Interfaces** tab under *Packaging Steps*.
2. Right-click the warning message or the `S_AXI` interface and select **Associate Clocks...**.
3. Choose `S_AXI_ACLK` to link them together.
4. If there is a warning about reset polarity:
   - Expand **Ports and Interfaces**.
   - Right-click `S_AXI_ARESETN` and choose **Edit Port...**.
   - In the parameters tab, check if there is a `POLARITY` parameter. Ensure it is set to `ACTIVE_LOW`.
5. Once resolved, click the **Review and Package** tab, then click **Package IP**. Even if you don't resolve the warnings, clicking **Package IP** will still work, but resolving them prevents warnings during compilation.
</a>

---

### Q21: <q i=21>I did the clock association, but the Ports and Interfaces warning is still there. What should I do?</q i=21>

**Answer:**
<a i=21>
Do not worry! A yellow warning in the IP Packager is purely advisory and **will not prevent you from successfully generating the bitstream or running the hardware**.

Usually, the remaining warning is about the reset signal (`S_AXI_ARESETN`) lacking an explicit clock association or a declared active-low polarity metadata parameter. Vivado automatically defaults to active-low reset because of the `N` suffix, so the hardware will work perfectly.

**How to proceed:**
1. Click **OK** on the clock association dialog.
2. Go directly to the **Review and Package** tab.
3. Click the **Package IP** button.
4. If a warning dialog pops up during packaging, you can safely ignore it and click **OK** to proceed.
</a>

---

### Q22: <q i=22>How do I create the Block Design and connect the Zynq Processing System to my simple_adder IP?</q i=22>

**Answer:**
<a i=22>
Follow these steps to create your block design and let Vivado automate the connections:

1. **Create Block Design:**
   * In the **Flow Navigator** (left-hand sidebar), under **IP Integrator**, click **Create Block Design**.
   * Leave the design name as `design_1` and click **OK**.
2. **Add Zynq PS:**
   * In the empty diagram editor, click the **+** icon (or press `Ctrl+I`).
   * Search for `zynq` and double-click **ZYNQ7 Processing System** to add it.
3. **Run Block Automation:**
   * You will see a green banner at the top saying **"Run Block Automation"**. Click it.
   * Make sure **All Automation** is checked and click **OK**. This configures the processor's DDR memory and MIO pin interfaces to match your development board.
4. **Add Custom simple_adder IP:**
   * Click the **+** icon again.
   * Search for `simple_adder`.
   * Double-click `simple_adder` (or whatever display name you gave it) to add it to the block design.
5. **Run Connection Automation:**
   * A new green banner will appear saying **"Run Connection Automation"**. Click it.
   * Check **All Automation** and click **OK**. Vivado will automatically:
     * Add an **AXI Interconnect** block.
     * Add a **Processor System Reset** block.
     * Connect the Master AXI port of the Zynq PS to the Slave AXI port of your custom IP.
     * Connect all clocks and resets.
6. **Verify Address Mapping:**
   * Click the **Address Editor** tab (usually at the top of the diagram view area).
   * Confirm that the **Offset Address** for `simple_adder_0` is `0x43C0_0000`. If it isn't, double-click and set it manually.
7. **Create HDL Wrapper:**
   * Go back to the **Sources** window (usually top-left).
   * Expand **Design Sources**, right-click `design_1` (the block design), and select **Create HDL Wrapper...**.
   * Choose **Let Vivado manage wrapper and auto-update** and click **OK**.
</a>

---

### Q23: <q i=23>Vivado Address Editor assigned the offset address 0x4000_0000 instead of 0x43C0_0000. Is this OK, and how do I fix it?</q i=23>

**Answer:**
<a i=23>
Yes, this is completely normal! Vivado randomly or sequentially assigns addresses within the Zynq General Purpose (GP) AXI memory space (`0x4000_0000` to `0x7FFF_FFFF`). 

However, because our Python verification script ([test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py)) is hardcoded to look at `0x43C0_0000`, they must match. You have two easy ways to resolve this:

#### Option A: Change the address in Vivado (Recommended)
1. In the **Address Editor** tab, double-click directly on the value `0x4000_0000` in the **Offset Address** column for `simple_adder_0`.
2. Type `0x43C0_0000` and press **Enter**.
3. Press `Ctrl+S` to save the block design.

#### Option B: Change the address in the Python script
If you prefer to keep Vivado's default address (`0x4000_0000`), you must modify the script:
1. Open [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) in your text editor.
2. Edit line 8:
   ```python
   AXI_BASE_ADDR = 0x40000000
   ```
3. Save the script and upload it to the Zynq board.
</a>

---

### Q24: <q i=24>I checked the '-bin_file' option in Settings and clicked OK, but nothing happened. How do I start generating the bitstream?</q i=24>

**Answer:**
<a i=24>
Clicking **OK** in the **Settings** dialog only saves your project preferences (telling Vivado to generate a `.bin` file when the time comes) and closes the settings window. It does not start the compilation process.

To actually start generating the bitstream:
1. Look at the **Flow Navigator** panel on the far-left side of the Vivado main window.
2. Scroll down to the very bottom to the **Program and Debug** section.
3. Click on **Generate Bitstream** (it has a green arrow icon).
4. If Vivado prompts you that there are no implementation results and asks if it should run Synthesis and Implementation first, click **Yes** or **OK**.
5. Once clicked, you will see a progress bar in the top-right corner of the Vivado window showing that it is running Synthesis, then Implementation, and finally writing the bitstream. This compilation process usually takes 5-10 minutes.
</a>

---

### Q25: <q i=25>Bitstream generation completed. How do I load it on the Zynq board without flashing it permanently and losing my Debian Linux system?</q i=25>

**Answer:**
<a i=25>
You do **not** need to flash the board's permanent memory (SD card or QSPI flash) to load your bitstream. We will load it into the FPGA's volatile SRAM memory temporarily. 

This process is 100% safe. It does not touch your Debian Linux system or bootloader. If you reboot or power cycle the board, this temporary hardware design is completely wiped from SRAM, and the board resets back to its default clean boot state.

Here is what to do step-by-step:

#### 1. Close the Dialog in Vivado
Click **Cancel** on the "Bitstream Generation Completed" popup dialog (we don't need to open the implemented design or hardware manager).

#### 2. Locate your generated `.bin` file on Windows
Because your block design was named `design_2`, your generated raw binary file is located here:
`D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_2_wrapper.bin`

#### 3. Match the AXI Base Address
* If you changed the **Offset Address** in Vivado's Address Editor to `0x43C0_0000`, the Python script is ready to go as-is.
* If you left the address as `0x4000_0000` in Vivado, open [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) on your Windows PC and modify line 8:
  ```python
  AXI_BASE_ADDR = 0x40000000
  ```

#### 4. Upload the files to Zynq
Open PowerShell on your Windows PC and copy the `.bin` file and the Python test script to the Zynq board:
```powershell
# Copy the bitstream bin file to the board's /tmp folder
scp "D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_2_wrapper.bin" root@<zynq_ip>:/tmp/simple_adder.bin

# Copy the Python test script to the board's root directory
scp "D:\GPS_M1\july26\fpga-specs\learning-by-test\test_adder.py" root@<zynq_ip>:/root/test_adder.py
```

#### 5. Program the PL temporarily and Run the Test
In your Zynq SSH terminal, run:
```bash
# Program the FPGA logic (takes less than a second)
cat /tmp/simple_adder.bin > /dev/xdevcfg

# Run the python script as root
python3 /root/test_adder.py
```

You should see:
```text
--- Zynq PS-PL AXI Adder Test ---
Writing A = 42 (to offset 0x00)...
Writing B = 58 (to offset 0x04)...
Read SUM from PL (offset 0x08): 100
SUCCESS: Hardware successfully added the numbers!
```
</a>

---

### Q26: <q i=26>I ran 'Generate Bitstream' and it completed, but I can't find the .bin file (or everything search only shows design_2_wrapper.v). Where is it?</q i=26>

**Answer:**
<a i=26>
Vivado places compilation output files in a subfolder named `runs` under your project directory. 

Because `Everything` searches real-time and sometimes excludes deep temporary folders like `.runs` or doesn't update its database instantly, you should look for them manually.

#### 1. Navigate to the Output Directory
Go to your project's runs directory in Windows File Explorer:
`D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\`

You should see:
* `design_2_wrapper.bit` (the standard bitstream)
* `design_2_wrapper.bin` (the headerless binary stream, if you enabled the `-bin_file` setting before running the compilation)

#### 2. What to do if the `.bin` file is missing (only `.bit` exists)
If the settings checkmark for `-bin_file` was applied after the build started, Vivado will only have generated the `.bit` file. You do **not** need to re-run the 10-minute compilation. You can convert the `.bit` to `.bin` in 5 seconds:

* **Method A (GUI):**
  1. Open the Vivado Tcl Console (at the bottom of the main Vivado window).
  2. Run the following command:
     ```tcl
     write_cfgmem -format bin -interface SMAPx32 -disablebitswap -loadbit "up 0 D:/fpga-gps-base/second/project_2/project_2.runs/impl_1/design_2_wrapper.bit" D:/fpga-gps-base/second/project_2/project_2.runs/impl_1/design_2_wrapper.bin
     ```
* **Method B (PowerShell on Windows):**
  If you have `bootgen` in your path, you can run:
  ```powershell
  bootgen -image D:\GPS_M1\july26\fpga-specs\learning-by-test\boot.bif -w -o D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_2_wrapper.bin
  ```
</a>

---

### Q27: <q i=27>I started with an existing project where the block design is named design_1 (not design_2). Where is my .bin file, and how do I copy and load it?</q i=27>

**Answer:**
<a i=27>
Since your project uses `design_1`, Vivado generated **`design_1_wrapper.bin`** (instead of `design_2_wrapper.bin`). 

Your log file shows it compiled successfully:
`Writing bitstream ./design_1_wrapper.bin...`

The file is located at:
`D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_1_wrapper.bin`

**How to copy and run it now:**

#### 1. Match the AXI Base Address
Ensure that the AXI base address matches. If you set it to `0x4000_0000` in the Address Editor, verify that your Python script [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) line 8 has:
`AXI_BASE_ADDR = 0x40000000`

#### 2. Copy the files to Zynq
Open PowerShell on your Windows PC and copy the correct `design_1` files:
```powershell
# Copy the design_1 bitstream bin to Zynq /tmp
scp "D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_1_wrapper.bin" root@<zynq_ip>:/tmp/simple_adder.bin

# Copy the Python test script to /root
scp "D:\GPS_M1\july26\fpga-specs\learning-by-test\test_adder.py" root@<zynq_ip>:/root/test_adder.py
```

#### 3. Program the PL temporarily and Run the Test
In your Zynq SSH terminal:
```bash
# Program the FPGA logic temporarily
cat /tmp/simple_adder.bin > /dev/xdevcfg

# Run the python script
python3 /root/test_adder.py
```
</a>

---

### Q28: <q i=28>I deleted design_1 from the project, so only design_2 remains. Which file should I upload, and how do I load and run it using my SFTP client and terminal?</q i=28>

**Answer:**
<a i=28>
Since `design_1` was removed and only `design_2` remains, the correct file to upload is **`design_2_wrapper.bin`**.

Here is how to transfer and run it:

#### 1. Locate the file on Windows
`D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\design_2_wrapper.bin`

*(If `design_2_wrapper.bin` is not in that folder but `design_2_wrapper.bit` is, open the Tcl Console in Vivado and run:)*
```tcl
write_cfgmem -format bin -interface SMAPx32 -disablebitswap -loadbit "up 0 D:/fpga-gps-base/second/project_2/project_2.runs/impl_1/design_2_wrapper.bit" D:/fpga-gps-base/second/project_2/project_2.runs/impl_1/design_2_wrapper.bin
```

#### 2. Upload via SFTP Client
Using your SFTP client (as seen in your screenshot):
* In the left panel (Local), browse to: `D:\fpga-gps-base\second\project_2\project_2.runs\impl_1\`
* In the right panel (Zynq), browse to: `/root/project/`
* Drag and drop **`design_2_wrapper.bin`** from Local to Zynq.

#### 3. Program the PL and Run the Script
Open your SSH terminal on the Zynq board, navigate to `/root/project/`, and execute:
```bash
# 1. Program the FPGA logic temporarily
cat design_2_wrapper.bin > /dev/xdevcfg

# 2. Run the python script
python3 test_adder.py
```
</a>

---

### Q29: <q i=29>When I run 'python3 test_adder.py', I get 'SyntaxError: invalid syntax' on the print f-string. Why?</q i=29>

**Answer:**
<a i=29>
Your Zynq board runs Debian 8 (Jessie), which comes with **Python 3.4** by default. Python 3.4 does **not** support f-strings (like `f"..."`), which were introduced in Python 3.6.

To resolve this, we need to rewrite the print statements in `test_adder.py` to use Python 3.4-compatible formatting via `.format()`.

I have updated the host script [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) with this change:
- E.g., `print(f"Failed to open /dev/mem: {e}")` became `print("Failed to open /dev/mem: {}".format(e))`

**What to do next:**
1. Re-upload [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) from your Windows PC to your Zynq board (replacing the old one).
2. Run `python3 test_adder.py` on the Zynq terminal again.
</a>

---

### Q30: <q i=30>I ran the test but it printed 'Read SUM from PL: 0' and 'FAILED: Expected 100, got 0'. What is wrong?</q i=30>

**Answer:**
<a i=30>
This happens when there is an address mapping mismatch between your FPGA hardware bitstream and your Python script. 

When Python attempts to write/read from an unmapped address space (like reading `0x43C00008` when the FPGA hardware is mapped at `0x40000000`), the Zynq AXI bus defaults to returning `0` and silently ignores the writes.

**How to fix it:**
1. Open [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) in your text editor on Windows.
2. Verify if the AXI base address matches what was shown in the Vivado Address Editor. In your `design_2` Address Editor screenshot, the offset address was **`0x40000000`**.
3. I have updated [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) in your workspace to use:
   `AXI_BASE_ADDR = 0x40000000`
4. Upload the updated [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to your Zynq board (overwriting the old one) via SFTP.
5. Re-run `python3 test_adder.py` in the Zynq terminal.
</a>

---

### Q31: <q i=31>I ran the script and got a 'Bus error'. What does it mean, and how do I fix it?</q i=31>

**Answer:**
<a i=31>
On the Zynq ARM CPU, a **"Bus error"** (SIGBUS) when accessing mapped memory indicates that the CPU attempted to read/write a physical address that is not mapped or active in the FPGA. The AXI Interconnect did not find any slave to acknowledge the transfer and returned a DECERR (Decode Error) response, causing a kernel data abort.

This happens for two main reasons:
1. **Clock / FPGA not running:** The FPGA is not programmed (or the FCLK clock signal from the Processing System is not enabled/running).
2. **Address Mismatch:** The address used by Python (`AXI_BASE_ADDR`) does not match the actual address compiled into the active bitstream.
   * If you changed the address in Vivado to `0x43C0_0000`, but uploaded my latest Python file where `AXI_BASE_ADDR` was set to `0x40000000`, Python will access `0x40000000` which is now unmapped, causing a Bus Error.

**How to fix it:**
1. Check the **active** offset address in Vivado's Address Editor.
2. In [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) on your Windows PC, make sure the address matches:
   * For Vivado address `0x43C0_0000` -> `AXI_BASE_ADDR = 0x43C00000`
   * For Vivado address `0x4000_0000` -> `AXI_BASE_ADDR = 0x40000000`
3. If you changed the address in Vivado, you **must re-generate the bitstream** (Generate Bitstream), copy the new `.bin` file to the Zynq board, and program it again using `cat design_2_wrapper.bin > /dev/xdevcfg`.
4. Upload the matched [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) and re-run.
</a>

---

### Q32: <q i=32>I aligned the address to 0x43C00000, and it no longer crashes with a 'Bus error', but it still returns 'Read SUM from PL: 0'. Why?</q i=32>

**Answer:**
<a i=32>
If the address is correct (no more Bus Error) but it reads `0`, it means we are talking to the correct address range, but either the write operations are not actually registering in the hardware (e.g. logic held in reset), or the registers themselves are not retaining the written values.

To diagnose this, I have updated the script [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to read back the values of `REG_A` (offset `0x00`) and `REG_B` (offset `0x04`) right after writing them, before reading the sum `REG_SUM` (offset `0x08`).

**What to do next:**
1. Re-upload the latest [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to the Zynq board `/root/project/`.
2. Run `python3 test_adder.py` on the Zynq.
3. Observe the output:
   * **Case A: REG_A and REG_B read back as 42 and 58, but SUM is 0:** This means AXI writes and reads are working perfectly, but the adder circuit logic in the PL is not compiling, or the sum is in reset.
   * **Case B: REG_A and REG_B read back as 0:** This means the FPGA is holding all registers in a reset state (active low reset is stuck), or the write transactions are not succeeding.
</a>

---

### Q33: <q i=33>I ran the diagnostic test: REG_A reads back correctly as 42, but REG_B reads back as 78336 (and SUM is 0). What does this mean?</q i=33>

**Answer:**
<a i=33>
This is an interesting clue! Let's analyze the findings:
1. **AXI Write/Read to REG_A is fully working:** `REG_A` read back exactly `42`. This proves AXI clock, AXI handshakes, reset, and memory mapping are working perfectly.
2. **REG_B is returning an unexpected value (78336 = 0x13200):** This is non-zero, but it is not the `58` we wrote.
3. **SUM is 0:** Even though `REG_A` is `42` and `REG_B` is `78336`, the hardware calculated sum is still `0`.

To find out if `REG_B` is stuck or if there is another issue, we need to test with a second set of values. I have modified the Python script [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to:
* Write `10` and `20` -> read back inputs and sum.
* Write `100` and `200` -> read back inputs and sum.

**What to do next:**
1. Re-upload [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to the Zynq board `/root/project/`.
2. Run `python3 test_adder.py`.
3. Check if `REG_B` updates (changes from `78336` to another value when we write new values), or if it is completely stuck.
</a>

---

### Q34: <q i=34>Both `.bin` and `.bit` files load without error, but the adder is not found at either 0x43C00000 or 0x40000000. What now?</q i=34>

**Answer:**
<a i=34>
After extensive diagnostic testing (v3.0), we confirmed:
1. The `.bit` file (4,045,676 bytes) **does reprogram the FPGA** — behavior at `0x43C00000` changed after loading.
2. But the adder IP is **not accessible at any known address** (`0x40000000` Bus Errors, `0x43C00000` shows stale data from the AXI bus).

**Root Cause:** The Vivado block design (`design_2`) has a wiring problem. Since this project was built on top of an existing design (not a fresh project), the `simple_adder` IP is likely not connected to the Zynq PS's `M_AXI_GP0` port through an AXI Interconnect, or the clock/reset signals are misconfigured.

**Resolution:** Create a **fresh Vivado project** from scratch following the step-by-step guide. Key things to verify:
1. **ZYNQ7 Processing System** block is present with `M_AXI_GP0` enabled
2. **AXI Interconnect** is between the PS and the `simple_adder` IP
3. **Run Connection Automation** in Vivado to auto-wire clock, reset, and AXI signals
4. **Address Editor** shows a valid mapping (e.g., `0x43C00000` range `4K`)
5. Validate design (`F6`), generate bitstream, and export the `.bit` file
</a>












