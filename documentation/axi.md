# AXI (Advanced eXtensible Interface) Protocol Guide

Welcome to the AXI Protocol Guide. This document provides a comprehensive breakdown of the ARM AMBA AXI protocol, covering standard AXI4 (Memory-Mapped), AXI-Lite (Register/Control), and AXI-Stream (Data Streaming). 

This guide is tailored to help you understand how AXI operates generally, and how it is applied in systems like our [GPS L1 C/A Tracking Engine](file:///d:/GPS_M1/FPGA%20Strategy/FPGA%20Strategy%20and%20specifications.md) on the Zynq-7000 SoC.

---

## 1. Architectural Overview

The **Advanced eXtensible Interface (AXI)** is a [[point-to-point interface protocol]] designed for high-performance, high-frequency system designs. AXI is a part of ARM’s **AMBA (Advanced Microcontroller Bus Architecture)** [[amba]] specification.

```
       ┌────────────────────────┐                   ┌────────────────────────┐
       │                        ├────── AWADDR ────►│                        │
       │                        ├────── WDATA  ────►│                        │
       │         MASTER         │◄───── BRESP  ─────┤         SLAVE          │
       │  (e.g., Zynq ARM PS)   │◄───── ARADDR ─────┤   (e.g., GPS PL IP)    │
       │                        │◄───── RDATA  ─────┤                        │
       └────────────────────────┘                   └────────────────────────┘
```

AXI interfaces come in three main variants:
1. **AXI4 (Full)**: High-performance [[memory-mapped]] interface supporting burst transfers up to 256 beats.
2. **AXI-Lite**: A simplified, low-throughput memory-mapped interface with no burst support (single read/write beats). Ideal for control registers.
3. **AXI-Stream**: An address-free streaming interface for high-bandwidth data pipes. Ideal for packets, DSP samples, and DMA streaming.

---

## 2. 20 Key Points to Master AXI

### Point 1: Master-Slave Topology
AXI is fundamentally a **point-to-point** protocol. A **Master** initiates transactions (reads or writes) by providing addresses and control signals. A **Slave** responds to these requests by accepting write data or returning read data. Multiple masters and slaves communicate through an **AXI Interconnect** or **AXI Crossbar** that handles routing and arbitration.

### Point 2: The Ready/Valid Handshake
All AXI communication channels utilize a standardized, symmetric **Ready/Valid Handshake** mechanism to control flow. 
* The source asserts `VALID` when data or control information is available.
* The destination asserts `READY` when it is capable of accepting the information.
* A transaction occurs on the rising edge of the clock when **both** `VALID` and `READY` are high.

```mermaid
sequenceDiagram
    autonumber
    participant Source
    participant Destination
    Note over Source,Destination: Clock cycle 1: Source puts data, asserts VALID
    Source->>Destination: VALID = 1 (Data on bus)
    Destination->>Source: READY = 0 (Busy)
    Note over Source,Destination: Clock cycle 2: Destination becomes ready
    Source->>Destination: VALID = 1 (Data remains)
    Destination->>Source: READY = 1 (Ready)
    Note over Source,Destination: Transaction occurs on next rising edge!
```

### Point 3: Handshake Protocol Rules (No Deadlocks)
To prevent deadlocks, the AXI protocol defines strict dependency rules:
* A Master/Slave **must not** wait for `READY` to be asserted before asserting `VALID`. If `VALID` waits for `READY`, a deadlock can occur if the other side is waiting for `VALID` to assert `READY`.
* A destination **is allowed** to wait for `VALID` before asserting `READY`.

### Point 4: Five Independent Channels (Memory-Mapped)
Standard AXI4 and AXI-Lite split reads and writes into five distinct unidirectional channels. Each channel has its own set of `VALID`/`READY` signals:
1. **Write Address Channel (AW)**: Carries target write address, burst size, type, and IDs.
2. **Write Data Channel (W)**: Carries the actual payload data to be written.
3. **Write Response Channel (B)**: Confirms the status of the write operation from the slave.
4. **Read Address Channel (AR)**: Carries target read address, burst size, type, and IDs.
5. **Read Data Channel (R)**: Carries data payload and response status from the slave to the master.

```
┌────────────────────────────────────────────────────────────────────────┐
│                              AXI Master                                │
└─────┬──────────────┬───────────────▲──────────────┬───────────────▲────┘
      │              │               │              │               │
  AW (Write      W (Write         B (Write       AR (Read        R (Read
   Address)        Data)          Response)       Address)        Data)
      │              │               │              │               │
┌─────▼──────────────▼───────────────┴──────────────▼───────────────┴────┐
│                              AXI Slave                                 │
└────────────────────────────────────────────────────────────────────────┘
```

### Point 5: Burst-Based Communication
AXI4 uses burst-based transfers to maximize memory bus utilization. A master starts a transfer by sending the start address on the address channel. AXI then automatically transfers successive data beats on the data channel without needing an address for each beat. A burst can consist of 1 to 256 data transfers (beats) in AXI4, and 1 to 16 beats in AXI3.

### Point 6: Three Core Burst Types
AXI defines three different types of addressing modes during bursts:
1. **FIXED**: The address remains constant (useful for FIFO read/write ports).
2. **INCR**: The address increments automatically based on the transfer width (used for standard memory access).
3. **WRAP**: The address increments up to a boundary, then wraps around to the start of the cache-line (used for CPU cache line fills).

### Point 7: Out-of-Order Execution & Transaction IDs
AXI supports out-of-order transaction processing via **Transaction IDs** (e.g., `ARID`, `AWID`, `RID`, `WID`, `BID`). Transactions with the same ID must complete in-order, but transactions with different IDs can bypass each other. This allows a fast memory block (like internal SRAM) to respond to a read request before a slow DDR controller completes an earlier request.

### Point 8: AXI-Lite for Register Configurations
AXI-Lite is a stripped-down subset of AXI4. It is designed for low-throughput register programming (e.g., setting the nominal carrier frequency or PRN ID in your GPS channels). It does not support bursts (every transaction is exactly one beat of size 32 or 64 bits), does not support IDs (all transfers are in-order), and requires simplified logic footprints.

### Point 9: Write Response Channel (B) is Crucial
In AXI, all write transactions require a formal write response from the slave via the **B Channel** (`BRESP`). The slave reports status codes like `OKAY` (success), `SLVERR` (slave error, e.g., accessing an unmapped register), or `DECERR` (decode error). A write is not considered complete by the master until it receives a valid response on the B channel.

### Point 10: Read Responses are In-Band
Unlike write operations, read operations **do not** have a separate response channel. Instead, the read status (`RRESP`) is multiplexed directly inside the **Read Data Channel (R)** along with the read payload (`RDATA`). This saves routing overhead because data and status travel in the same direction.

### Point 11: AXI-Stream for High-Speed Streams
AXI-Stream (AXIS) is designed for continuous, unidirectional streaming data. It strips away all five address-based channels, replacing them with a single data path controlled by `TVALID` and `TREADY`. Because there are no addresses, it is highly efficient for transferring raw streams like digitized RF samples from an ADC or DMA.

### Point 12: Packet Boundary Signaling via TLAST
In AXI-Stream, packets are bordered using the active-high `TLAST` signal. The source asserts `TLAST` during the final beat of a packet. In DMA operations, detecting `TLAST` triggers the DMA controller to close the current descriptor and raise a "Transfer Complete" interrupt (like your `IRQ_DONE` signal).

### Point 13: Data Formatting via TKEEP and TSTRB
AXI-Stream uses byte qualifiers to handle non-aligned data packets:
* **TKEEP (Keep)**: Indicates whether a byte contains valid payload data that should be preserved.
* **TSTRB (Strobe)**: Indicates whether a byte is a valid position byte (often used for alignment/padding inserts).

### Point 14: Synchronous Clock & Active-Low Reset
AXI interfaces operate on a single clock domain, `ACLK`. All interface signals are sampled on the rising edge of `ACLK`. The reset signal, `ARESETn`, is active-low and must be deasserted synchronously with the rising edge of `ACLK` to avoid metastability issues in the internal register pipelines.

### Point 15: Outstanding Transactions
AXI allows a master to issue multiple "outstanding" transactions. A master can write three read addresses on the `AR` channel before receiving any data back on the `R` channel. This hides memory latency, keeping the read/write pipelines fully saturated.

### Point 16: Asynchronous Interconnects and Clock Crossing
When an AXI Master and Slave operate at different frequencies (e.g., PS running at 150 MHz and PL running at 100 MHz), an AXI Interconnect integrates **Clock Domain Crossing (CDC)** FIFOs to handle data transfer safety across boundaries without corrupting the signals.

### Point 17: Narrow Transfers
AXI supports transfers that are narrower than the physical bus width. For instance, if you write a single byte on a 32-bit data bus, the master uses the write strobes (`WSTRB[3:0]`) to indicate which byte lanes contain valid data (e.g., `0001` for byte 0, `0010` for byte 1, etc.).

### Point 18: Backpressure Handling
Because of the `READY`/`VALID` handshakes, AXI natively supports flow control and **backpressure**. If a consumer (like a correlator accumulator or a FIFO buffer) is temporarily full, it drops its `READY` signal. This backpressure propagates upstream all the way to the sender, pausing the flow safely without data loss.

### Point 19: Unaligned Address Support
AXI4 supports unaligned memory access. A master can request a multi-byte transfer starting at an address that is not aligned to the data width boundary (e.g., writing a 32-bit word to address `0x1001` instead of `0x1000`). The interconnect or slave handles formatting using byte lane strobes.

### Point 20: Strobe-to-Clock Isolation (GPS Engine Context)
In custom signal processing engines (such as your GPS tracker), AXI-Stream is often run at the high FPGA system clock (e.g., 100 MHz ACLK), but the actual processing is gated by a **sample strobe** (`sample_enable`). This decouples the AXI bus handshaking rate from the physical sample rate, preventing data processing blocks from over-accumulating data.

---

## 3. AXI Protocol FAQ

### Q1: What is the difference between AXI, AHB, and APB?
* **AXI (Advanced eXtensible Interface)**: High performance, separate read/write channels, supports bursts, outstanding transactions, and out-of-order execution. Used for high-bandwidth blocks (DRAM, DMA, CPU).
* **AHB (Advanced High-performance Bus)**: Older, single-channel shared bus. No separate read/write paths, no out-of-order processing. Used for moderate bandwidth system buses.
* **APB (Advanced Peripheral Bus)**: Extremely simple, non-pipelined, low-frequency 2-cycle interface. No handshaking. Used for simple peripherals (UART, GPIO, Timers).

### Q2: What happens if I connect an AXI-Lite Master to a full AXI4 Slave?
An AXI Interconnect or smart bridge will automatically translate the signals. Since AXI-Lite is a subset of AXI4, the bridge will:
1. Hardcode burst length (`AxLEN`) to 0 (which means 1 beat).
2. Hardcode burst size (`AxSIZE`) to match the data width.
3. Hardcode burst type (`AxBURST`) to `INCR` (though it doesn't matter for a single beat).
4. Provide default values for transaction IDs (`AxID`).

### Q3: Why does my AXI-Lite register interface hang the entire ARM PS when I read an invalid address?
If the AXI slave does not respond to an address request (i.e., it never asserts `S_AXI_RVALID` or `S_AXI_BVALID`), the AXI master (the ARM CPU) will wait indefinitely. In Zynq systems, this causes a **bus lockup** and crashes the software thread. 
* *Solution*: Always implement a default address decoder branch in your PL register logic. If an unmapped address is requested, immediately return `VALID = 1` with a `DECERR` or `SLVERR` response status, rather than ignoring the request.

### Q4: Can I tie `TREADY` permanently high in my AXI-Stream slave receiver?
**Yes**, if your receiver is designed to process data on every single clock cycle without ever stalling (e.g., a simple DSP filter logic). Tieing `TREADY = '1'` simplifies your state machine since you only have to check `TVALID` to capture data. However, if your downstream logic can ever get congested, you must drive `TREADY` dynamically to apply backpressure.

### Q5: Can I tie `TVALID` high permanently on an AXI-Stream master?
**No**, unless you are generating data on every single clock cycle. If you tie `TVALID = '1'` when data is not ready, the receiver will read stale or garbage values on the clock cycles where `READY` is also high. `TVALID` must only be asserted when genuine data is present on the bus.

### Q6: How do I handle clock domain crossings (CDC) with AXI?
Do not try to synchronize AXI control signals manually using dual flip-flop synchronizers, as the relative timing between channels will break. Instead, use an **AXI CDC IP block** (such as Xilinx's *AXI Register Slice* or *AXI FIFO Generator*). These IPs use asynchronous dual-port FIFOs to safely buffer address, data, and control handshakes across clock domains.

### Q7: Why do we have separate `AW` and `W` channels for writes, but reads only have `AR` and `R`?
Write operations need to send data *to* the slave, and the master might not have the write data ready at the exact moment it sends the write address. Separating the address (`AW`) and data (`W`) channels allows the master to queue write addresses ahead of time. For reads, the master only needs to send the address (`AR`); the data (`R`) flows in the opposite direction from the slave, so there is no need to split the read command.

### Q8: What are `WSTRB` (Write Strobes) used for?
`WSTRB` is a bitmask where each bit corresponds to one byte lane of the write data bus. For a 32-bit data bus:
* `WSTRB = 1111` means all 4 bytes (32 bits) are valid.
* `WSTRB = 0001` means only byte 0 (bits 7..0) is valid.
* This allows masters to perform 8-bit or 16-bit writes directly on a 32-bit (or wider) bus without needing to read-modify-write the surrounding memory.

### Q9: How does the ARM PS communicate with the PL using AXI on Zynq-7000?
The Zynq PS exposes several hardwired AXI interfaces to the PL:
* **M_AXI_GP0 / GP1 (General Purpose Masters)**: AXI-Lite compliant. Used by the CPU to configure registers in the PL (e.g., config registers of your tracking channels).
* **S_AXI_GP0 / GP1 (General Purpose Slaves)**: Allows PL IPs to access PS memory space.
* **S_AXI_HP0 to HP3 (High Performance Slaves)**: 32/64-bit interfaces. Ideal for AXI DMA controllers in the PL to stream large data arrays directly into the DDR controller.

### Q10: How does AXI-Stream DMA handle packets of unknown size?
Using the `TLAST` signal. The DMA controller is programmed with a maximum buffer size. If the PL asserts `TLAST` before the maximum size is reached, the DMA immediately stops streaming, writes the actual transferred byte count into its status registers, and triggers a CPU interrupt to process the packet.

### Q11: What is the purpose of the `BRESP` and `RRESP` status signals?
They return the status of the transaction. The 2-bit status code can represent:
* `00` (**OKAY**): Normal access success.
* `01` (**EXOKAY**): Exclusive access success (used for atomic operations).
* `10` (**SLVERR**): Slave Error. The slave was reached, but it returned an error (e.g., write-protect violation).
* `11` (**DECERR**): Decode Error. Usually generated by the interconnect if no slave exists at the targeted address.

### Q12: How does the "Axi-Stream Unpacker" in our GPS project interact with AXI flow control?
The DMA sends 32-bit words containing 2 samples ($I_0, Q_0, I_1, Q_1$). Because your tracking logic runs sequentially (1 sample at a time), the unpacker must assert backpressure (`s_axis_tready = '0'`) on the first cycle while it processes sample 0, and then assert `s_axis_tready = '1'` on the second cycle while it processes sample 1, allowing the next 32-bit word to load.

### Q13: What is the difference between "Simple DMA" and "Scatter-Gather DMA"?
* **Simple DMA**: The CPU programs a starting physical source address and length directly into the DMA registers. The DMA executes that single transfer and stops.
* **Scatter-Gather (SG) DMA**: The CPU creates a chain of transfer descriptors in DDR memory. The DMA fetches these descriptors via AXI and executes them sequentially. This allows transferring fragmented packets into non-contiguous memory without CPU intervention.

### Q14: What is an "AXI Register Slice" and why is it used?
An **AXI Register Slice** is a pipeline stage IP that inserts registers on all AXI signals (data, address, and handshakes). It is used to break long combinational routing paths in the FPGA fabric, helping the design meet timing closure (raising the maximum clock frequency `Fmax`) at the cost of 1-2 clock cycles of latency.

### Q15: Can AXI address lines wrap automatically during writes?
Yes, if the transaction is configured as a `WRAP` burst type. This is exclusively used for cache lines where, for example, a CPU requesting memory at address `0x0C` wraps around to `0x00` after reaching the cache-line boundary, filling the entire cache line in a single burst.

### Q16: What is the difference between `TKEEP` and `TSTRB` in AXI-Stream?
* `TKEEP` indicates whether the byte is a part of the content stream. Deasserting a `TKEEP` bit means the byte is a dummy spacer.
* `TSTRB` indicates whether the byte contains valid user data.
In most typical DSP configurations, `TKEEP` and `TSTRB` are tied to all-ones (`1111`) as data is always dense and aligned.

### Q17: What happens if `ARESETn` is deasserted asynchronously?
If AXI reset is deasserted asynchronously, flip-flops near the clock boundary might enter a metastable state. AXI requires that `ARESETn` must be deasserted **synchronously** to the rising edge of `ACLK` to ensure all register slices and state machines exit reset on the same clock cycle.

### Q18: What is the AXI Interconnect "Interconnect Regrading"?
It is the process where the interconnect modifies transaction parameters to match the capabilities of a slave. For example, if a master initiates an AXI4 burst of 128 beats, but the destination is an AXI3 slave (which only supports bursts up to 16 beats), the interconnect will automatically split the single transaction into 8 smaller bursts of 16 beats.

### Q19: Why is there no "Write Strobe" signal on the Read Data channel?
Because reads are controlled by the Master. The Master specifies the exact size and alignment in the read address phase (`ARSIZE`), so it already knows which byte lanes will contain valid data. The Slave does not need to send byte-specific flags.

### Q20: How do I debug AXI handshake issues in Vivado?
Use the **Integrated Logic Analyzer (ILA)** IP to probe the target AXI interface. Set a trigger on `VALID = '1'` and `READY = '0'` for a specific channel to catch instances where the master is stalls waiting for the slave, or trace the `TLAST` signal to verify packet size alignment during DMA streams.
