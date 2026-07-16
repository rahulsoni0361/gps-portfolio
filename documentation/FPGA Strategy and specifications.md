# GPS L1 C/A Tracking Engine — FPGA Strategy & Detailed Specifications
**Date:** June 21, 2026  
**Author:** Antigravity (AI Coding Assistant)  
**Target Platform:** Xilinx Zynq-7000 (Microphase Zynq-7020 Board)

---

## 1. Executive Summary & Design Philosophy

The objective is to implement a 4-channel GPS L1 C/A tracking engine in the Programmable Logic (PL) of a Zynq-7020. This engine will offload the computationally intensive carrier/code mixing, correlation, and loop filtering from the ARM Processing System (PS). 

### Design Principles:
1. **Accelerated Execution (Faster-than-Real-Time)**: Since samples are streamed from DDR memory via DMA rather than an active RF front-end, the hardware will process samples as fast as they can be streamed (up to 1 sample per clock cycle @ 100 MHz). A 500 ms raw sample file can be processed in less than 20 ms.
2. **Deterministic Architecture**: Each channel contains independent NCOs, correlation accumulators, and a dedicated CORDIC discriminator processor to update tracking loops at exactly 1 ms epoch boundaries.
3. **Register-Mapped Control**: All channel configuration (PRN select, nominal carrier/code frequencies) is written via AXI-Lite. Tracking results (Prompt/Early/Late correlators, locked Doppler, and code phase) are latched on epoch completion and read back via AXI-Lite.
4. **Strobe-Based Flow Control**: The PL uses a `sample_enable` strobe to step through samples. This separates the logic execution rate from the raw AXI clock, supporting both fast file-based simulation/streaming and future real-time ADC integration.

---

## 2. System Architecture & Data Path

The system is split into three main parts: Host PC, Zynq PS (ARM), and Zynq PL (FPGA).

```
 ┌───────────────┐                  ┌───────────────────────────────┐
 │    Host PC    │                  │          Zynq-7020            │
 │ (Python/Acq)  │                  │  ┌──────────┐   ┌──────────┐  │
 └───────┬───────┘                  │  │ Zynq PS  │   │ Zynq PL  │  │
         │                          │  │ (ARM A9) │   │ (Fabric) │  │
         │                          │  └────┬─────┘   └────┬─────┘  │
         │ Ethernet (TCP/IP)        │       │              │        │
         ├─────────────────────────►│       │◄──AXI-Lite──►│(Config)│
         │                          │       │              │        │
         │   Acquisition Parameters │       ├──────────────►│(Start) │
         ├─────────────────────────►│       │  AXI DMA     │        │
         │                          │       │ (DDR to PL)  │        │
         │   Raw IQ File Stream     │       │              │        │
         └─────────────────────────►│       │───AXIS──────►│(Stream)│
                                    │       │              │        │
                                    │       │◄──IRQ_EPOCH──┤(1 ms)  │
                                    │       │◄──IRQ_DONE───┤(Done)  │
                                    └───────┴──────────────┴────────┘
```

### 2.1 AXI-Stream Sample Unpacking & Flow Control
The AXI DMA controller streams raw I/Q samples from a DDR buffer into the PL via a 32-bit wide AXI-Stream interface.
- **Raw File Format**: Interleaved signed 8-bit integers ($I_0, Q_0, I_1, Q_1, \dots$).
- **AXI-Stream Word (32-bit `tdata`)**:
  - `tdata[7:0]`  : Sample $2k$ (In-phase, $I$)
  - `tdata[15:8]` : Sample $2k$ (Quadrature, $Q$, negated for I-jQ convention if needed)
  - `tdata[23:16]`: Sample $2k+1$ (In-phase, $I$)
  - `tdata[31:24]`: Sample $2k+1$ (Quadrature, $Q$)
  
Since one AXI-Stream transaction provides **two complex samples**, the PL must execute a state machine to unpack them and feed them sequentially into the tracking channels.

#### Sample Input State Machine (at 100 MHz `clk`):
```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PROCESS_SAMPLE_0 : s_axis_tvalid = '1'
    state PROCESS_SAMPLE_0 {
        Direction: Latch data, Assert sample_enable, Output sample 0 I/Q
    }
    PROCESS_SAMPLE_0 --> PROCESS_SAMPLE_1
    state PROCESS_SAMPLE_1 {
        Direction: Assert sample_enable, Output sample 1 I/Q, Assert s_axis_tready
    }
    PROCESS_SAMPLE_1 --> IDLE : s_axis_tvalid = '0'
    PROCESS_SAMPLE_1 --> PROCESS_SAMPLE_0 : s_axis_tvalid = '1'
```

- **Execution Speed**: The state machine processes 2 samples every 2 clock cycles. At 100 MHz, this corresponds to an ingestion rate of 100 MSPS, which is **25 times faster than the 4.000 MHz GPS sample rate**.
- **Sample Strobe (`sample_enable`)**: Pushes one sample to all tracking channels. All sub-components (carrier NCO, code NCO, correlators) execute only when `sample_enable = '1'`.

---

## 3. Multi-Channel PL Architecture

The top-level PL wrapper (`gps_tracking_top.vhd`) coordinates the input stream, splits the samples to 4 parallel tracking channels, manages register reads/writes via AXI-Lite, and generates system interrupts.

```
                      s_axi (AXI-Lite Config & Readback)
                                     │
                                     ▼
                     ┌──────────────────────────────┐
                     │     AXI-Lite Register Map    │
                     └──────────────┬───────────────┘
                                    │ (PRN, NCO, Control)
                                    ▼
 s_axis ┌──────────┐    ┌───────────────────────┐
───────►│ AXI-S    ├───►│  Tracking Channel 0   ├────► IRQ_CH0
 (DMA)  │ Unpacker │ IQ │  (PRN 31, etc.)       │
        └──────────┘    ├───────────────────────┤
                        │  Tracking Channel 1   ├────► IRQ_CH1
                        ├───────────────────────┤
                        │  Tracking Channel 2   ├────► IRQ_CH2
                        ├───────────────────────┤
                        │  Tracking Channel 3   ├────► IRQ_CH3
                        └───────────────────────┘
                                    │
                                    └────────────────► IRQ_EPOCH (OR-gate / status register)
                                                       IRQ_DONE  (from DMA TLAST)
```

### 3.1 Tracking Channel Internal Blocks
Each tracking channel runs the VHDL design verified in Milestone 2:
- **PRN Generator**: Generates the 1023-chip C/A code sequence for the selected PRN using G1 and G2 LFSRs.
- **Carrier NCO**: 32-bit phase accumulator. Outputs 12-bit Sine/Cosine replica waveforms via a Look-Up Table (LUT) or CORDIC core.
- **Code NCO**: 32-bit phase accumulator that controls code execution rate. Generates Early, Prompt, and Late replicas spaced at $\pm0.5$ chips.
- **Correlators**: 6 parallel MAC structures (Early I/Q, Prompt I/Q, Late I/Q) that accumulate products of mixed baseband signals and replicas over 1 ms epochs.
- **CORDIC & Divider (Loop Filter)**: Executes fixed-point phase error ($atan(Q/I)$) and code error ($(E-L)/(E+L)$) calculations. Updates NCO phase steps at the end of every epoch.

---

## 4. Register Map (AXI-Lite Interface)

The custom PL tracking engine will be mapped to a 4KB memory segment (standard for AXI-Lite IPs, e.g., base address `0x43C0_0000`).

### 4.1 Global Registers
| Offset | Register Name | Type | Reset | Description |
|--------|---------------|------|-------|-------------|
| `0x00` | `GLOB_CTRL`   | R/W  | `0x0` | **Bit 0**: Global Enable<br>**Bit 1**: Global Soft Reset<br>**Bit 7..4**: Interrupt Enable Mask |
| `0x04` | `GLOB_STATUS` | R/W1C| `0x0` | **Bit 3..0**: Channel 3..0 Epoch Interrupt Flags (Write '1' to clear)<br>**Bit 4**: Streaming Done (TLAST detected) |
| `0x08` | `SAMPLE_COUNT`| R    | `0x0` | 32-bit counter of total samples processed. |

### 4.2 Channel Registers (Base Offset: `0x10 + Ch * 0x40`, where `Ch = 0, 1, 2, 3`)
| Offset | Register Name | Type | Description |
|--------|---------------|------|-------------|
| `0x10 + Ch*0x40` | `CH_CTRL` | R/W | **Bit 0**: Channel Enable<br>**Bit 1**: Initialize / Sync Strobe (loads seeds)<br>**Bit 7..2**: PRN ID (1 to 32) |
| `0x14 + Ch*0x40` | `CH_INIT_C_STEP` | R/W | Initial Carrier NCO Phase Step (32-bit). |
| `0x18 + Ch*0x40` | `CH_INIT_CODE_STEP`| R/W | Initial Code NCO Phase Step (32-bit). |
| `0x1C + Ch*0x40` | `CH_CURR_C_STEP` | R | Current Active Carrier NCO Phase Step (32-bit). |
| `0x20 + Ch*0x40` | `CH_CURR_CODE_STEP`| R | Current Active Code NCO Phase Step (32-bit). |
| `0x24 + Ch*0x40` | `CH_EPOCH_COUNT` | R | Number of epochs processed by this channel (16-bit). |
| `0x28 + Ch*0x40` | `CH_LATCH_IP` | R | Prompt In-phase Accumulator Value (32-bit signed). |
| `0x2C + Ch*0x40` | `CH_LATCH_QP` | R | Prompt Quadrature Accumulator Value (32-bit signed). |
| `0x30 + Ch*0x40` | `CH_LATCH_IE` | R | Early In-phase Accumulator Value (32-bit signed). |
| `0x34 + Ch*0x40` | `CH_LATCH_QE` | R | Early Quadrature Accumulator Value (32-bit signed). |
| `0x38 + Ch*0x40` | `CH_LATCH_IL` | R | Late In-phase Accumulator Value (32-bit signed). |
| `0x3C + Ch*0x40` | `CH_LATCH_QL` | R | Late Quadrature Accumulator Value (32-bit signed). |

---

## 5. Interrupt & Synchronization Strategy

Since the channels lock onto different satellite code phases, their 1 ms epoch boundaries occur asynchronously relative to each other.

### 5.1 Epoch Interrupts (`IRQ_EPOCH`)
1. **Trigger**: When a channel's internal PRN generator completes a full 1023-chip cycle, it latches its accumulators to `CH_LATCH_XX`, updates its loop filters, and asserts its bit in `GLOB_STATUS` (e.g., bit 0 for Channel 0).
2. **Interrupt Line**: The PL OR-gates the unmasked channel flags into a single interrupt line `IRQ_EPOCH` connected to the Zynq Core (F2P Shared Peripheral Interrupt, SPI).
3. **PS Response (ISR)**:
   - Read `GLOB_STATUS` to determine which channel fired the interrupt.
   - Read the latched correlator values and tracking steps for the active channel.
   - Write a `1` to the corresponding bit in `GLOB_STATUS` to clear the interrupt flag.

### 5.2 Stream Complete Interrupt (`IRQ_DONE`)
1. **Trigger**: The final AXI-Stream packet containing the sample data asserts `s_axis_tlast`.
2. **Action**: The PL sets the `Streaming Done` bit in `GLOB_STATUS` and asserts `IRQ_DONE`.
3. **PS Response**: Statically signals the DMA client program that the buffer transfer has fully concluded.

---

## 6. Zynq PS Software Strategy

The Zynq PS coordinates the high-speed transfer and registers. The system can be implemented using either a Python PYNQ environment or a lightweight C program running on Linux.

### 6.1 Memory Management & DMA Setup
- **Continuous Buffer**: Allocates a contiguous buffer in DDR (e.g., using `pynq.allocate` or Linux `/dev/udmabuf`).
- **Cache Flushing**: PS must flush caches for the buffer before launching DMA to ensure that raw samples written by the Ethernet task are actually present in DDR.
- **DMA Controller Configuration**: Use Xilinx's AXI DMA in **Simple Transfer Mode** (Register-based, non-SG). The PS starts the DMA by writing the source address register and the length register.

### 6.2 Linux Driver Strategy
- **Option A: PYNQ (Python)**:
  Use PYNQ's MMIO class to configure tracking channels and control DMA:
  ```python
  from pynq import Overlay, allocate
  overlay = Overlay("gps_tracking.bit")
  dma = overlay.axi_dma_0
  # Configure registers
  overlay.gps_tracking_0.write(CH0_INIT_C_STEP, 0xFD330C12) # Doppler seed
  ```
- **Option B: UIO (Userspace I/O) / `/dev/mem` (C/C++)**:
  Map the physical addresses `0x43C0_0000` (PL registers) and `0x4040_0000` (AXI DMA registers) using standard `mmap()` to access them directly from userspace.

---

## 7. Implementation Tasks & Strategy Checklist

To minimize integration risk, we follow an incremental approach:

```mermaid
gantt
    title FPGA Implementation Tasks
    dateFormat  YYYY-MM-DD
    section Milestone 3 (Multi-Channel)
    AXI-Lite Register Mapping              :a1, 2026-06-22, 2d
    4-Channel Instance & Clocking          :a2, after a1, 2d
    Global Status & Interrupt Logic        :a3, after a2, 1d
    xsim Simulation & Testbench            :a4, after a3, 2d
    section Milestone 4 (DMA Integration)
    Vivado Block Design Setup              :b1, after a4, 2d
    AXI-Stream Unpacker Design             :b2, after b1, 2d
    PS-PL Streaming Loopback test          :b3, after b2, 2d
    DMA + Tracking HW Integration          :b4, after b3, 3d
    section Milestone 5 (Validation)
    End-to-End HW-vs-Python Tracking       :c1, after b4, 3d
    Performance & Multi-Channel Tuning     :c2, after c1, 2d
```

### Milestone 3: Multi-Channel VHDL & Register Integration (PL Focus)
- [ ] **Task 3.1**: Create AXI-Lite register interface (`gps_axi_lite.vhd`) with registers mapped as defined in Section 4.
- [ ] **Task 3.2**: Instantiate 4 tracking channels inside a top-level wrapper, routing AXI-Lite registers to channel inputs/outputs.
- [ ] **Task 3.3**: Implement the epoch interrupt latching and the `GLOB_STATUS` interrupt clear logic.
- [ ] **Task 3.4**: Create a multi-channel VHDL testbench simulating 4 channels tracking simultaneously (using pre-synthesized signal samples). Verify that registers latch properly.

### Milestone 4: DMA, PS/PL Integration & Streaming (System Focus)
- [ ] **Task 4.1**: Create the AXI-Stream Unpacker state machine to ingest 32-bit DMA words and generate `sample_enable` strobes.
- [ ] **Task 4.2**: Set up the Vivado Block Design containing: Zynq PS, AXI DMA, Custom GPS Tracking IP, and AXI Interconnects.
- [ ] **Task 4.3**: Implement a DMA streaming loopback test to verify that the DMA controller is streaming raw data from DDR to the PL correctly.
- [ ] **Task 4.4**: Integrate the DMA stream to feed sample data directly into the tracking channels via the unpacker. Configure interrupts `IRQ_EPOCH` and `IRQ_DONE` in Vivado.

### Milestone 5: PS Software & End-to-End Validation (Testing Focus)
- [ ] **Task 5.1**: Write the Zynq PS software (C or Python) to read acquisition JSON seeds, load the bitstream, configure the PL registers, run the DMA, and catch interrupts.
- [ ] **Task 5.2**: Write host PC script (`pc_harness.py`) to stream raw binary files to the PS, receive tracking outputs, and save them.
- [ ] **Task 5.3**: Run verification scripts (similar to `verify_vhdl.py`) to check that the HW-locked Doppler, code phase, and correlator outputs match the Python reference model.
- [ ] **Task 5.4**: Measure execution time of a 500 ms file. Confirm execution speedup factor (expected > 20x). Generate the final test report.
