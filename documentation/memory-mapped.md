# Memory-Mapped I/O (MMIO) Guide

Welcome to the Memory-Mapped I/O (MMIO) Guide. This document explains the concept of memory mapping in computer architecture, processor-peripheral communication, and how it is implemented in embedded platforms like the Zynq-7000 SoC for custom FPGA IP blocks.

For its application in our system, refer to the register structures mapped in the [GPS L1 C/A Tracking Engine Specification](file:///d:/GPS_M1/FPGA%20Strategy/FPGA%20Strategy%20and%20specifications.md#L115-L141).

---

## 1. Concept of Memory Mapping

In a processor system, **Memory-Mapped I/O (MMIO)** is a mechanism where peripheral device registers (such as control, status, and data registers of a hardware accelerator) are mapped directly into the CPU's primary address space. 

```
  Unified CPU Address Space
  ┌─────────────────────────┐ 0x0000_0000
  │                         │
  │   System RAM (DDR)      │
  │                         │
  ├─────────────────────────┤ 0x4000_0000
  │  AXI DMA Registers      │ (Peripheral Address Range)
  ├─────────────────────────┤ 0x43C0_0000
  │  GPS PL IP Registers    │ (Peripheral Address Range)
  ├─────────────────────────┤ 0xE000_0000
  │  CPU Internal Register  │ (SRAM, Interrupts, etc.)
  └─────────────────────────┘ 0xFFFF_FFFF
```

Instead of requiring specialized I/O instructions (like the `IN`/`OUT` instructions in the x86 architecture), the CPU accesses registers using standard load and store instructions (`LDR`/`STR` in ARM, or pointer dereferencing in C/C++).

---

## 2. 20 Key Points on Memory-Mapped I/O

### Point 1: Unified Address Space
In MMIO, both memory (RAM, ROM) and peripheral devices share a single, unified address space. The processor distinguishes between memory and I/O devices based solely on the target address, routing the transaction over the appropriate bus (e.g., DDR controller vs. AXI interconnect).

### Point 2: Uniform Instruction Set
Because memory and peripherals share the same address space, any instruction that can read from or write to system RAM can also be used to access peripheral registers. This simplifies CPU design since no dedicated I/O instructions are needed.

### Point 3: Base Address and Offsets
Each memory-mapped peripheral is assigned a **Base Address** (e.g., `0x43C0_0000` for our GPS IP). Individual configuration registers within the device are then accessed using relative **Offsets** (e.g., offset `0x04` for status, offset `0x10` for channel control).

### Point 4: Register Classification (Control, Status, Data)
Memory-mapped register spaces are typically divided into three types of registers:
* **Control Registers**: Writable registers used by the CPU to configure the hardware (e.g., starting an acquisition, setting Doppler step size).
* **Status Registers**: Read-only registers updated by the hardware to report state (e.g., channel sync achieved, stream complete).
* **Data Registers**: Input/output buffers used to pass raw payloads (like FIFO ports).

### Point 5: Address Decoding Logic
When the CPU issues an address, the system's interconnect (such as the AXI Crossbar) decodes the address lines. It asserts the select signal (like `S_AXI_AWVALID`/`ARVALID`) for the specific slave device that owns that address range, ensuring only one peripheral responds.

### Point 6: The "volatile" Keyword in C/C++
When writing software to interface with MMIO registers, pointers must be declared with the `volatile` qualifier (e.g., `volatile uint32_t* reg`). This tells the compiler that the memory location can change dynamically outside of the program's control, preventing the compiler from optimizing away redundant reads or caching the value in CPU registers.

### Point 7: Non-Cacheable Memory Attributes
Peripherals mapped via MMIO must be configured in the CPU's Memory Management Unit (MMU) or Memory Protection Unit (MPU) as **Device** or **Strongly-Ordered** memory. This disables CPU caching and write buffering. If caching were enabled, a read would fetch stale data from L1 cache instead of querying the physical hardware registers, and writes might sit in a buffer indefinitely.

### Point 8: Read and Write Side-Effects
Unlike RAM, where writing a value simply stores it, writing or reading a memory-mapped register often triggers a physical hardware action. For example, reading a data register might pop a value from a FIFO, and writing a '1' to a bit in a status register might clear a hardware interrupt.

### Point 9: Memory Barriers (`DMB`, `DSB`, `ISB`)
Modern CPUs execute instructions out-of-order and buffer writes. When writing to MMIO, you must use **Memory Barriers** (such as ARM's `DSB` - Data Synchronization Barrier) to force the processor to complete all pending register writes before proceeding. This ensures configuration changes are applied before launching a hardware trigger.

### Point 10: Virtual-to-Physical Address Translation
In operating systems with virtual memory (like Linux), user-space applications cannot access physical hardware addresses directly. The physical MMIO address range must be mapped into the application's virtual address space using functions like `mmap()` or custom kernel drivers (like UIO - Userspace I/O).

### Point 11: Security and Protection
The MMU/MPU can enforce access permissions on memory-mapped regions. For instance, critical control registers can be restricted to privileged kernel mode (Supervisor Mode), preventing user-space processes from directly tampering with system clocks, power states, or critical hardware pins.

### Point 12: APB/AXI-Lite as Preferred Protocols
Buses like [AXI-Lite](file:///d:/GPS_M1/FPGA%20Strategy/axi.md) and [AMBA APB](file:///d:/GPS_M1/FPGA%20Strategy/amba.md) are specifically tailored for memory-mapped control registers. They lack complex burst handling or out-of-order logic, reducing the silicon area required to implement register banks in FPGA logic.

### Point 13: Size and Alignment Constraints
Most memory-mapped buses enforce strict alignment rules. A 32-bit register space must be accessed using 32-bit aligned reads and writes (addresses ending in `0x0`, `0x4`, `0x8`, `0xC`). Making an unaligned or partial-word access (like a byte-wide access) to an unaligned offset can cause a processor bus exception or crash the program.

### Point 14: Read-Modify-Write (RMW) Operations
To update a single bit inside a control register without corrupting the other bits, the CPU must perform a Read-Modify-Write sequence: read the entire register, apply a bitmask (AND/OR), and write the modified value back. Alternatively, some IPs provide separate "SET", "CLEAR", and "TOGGLE" registers at different offsets to allow atomic bit modifications.

### Point 15: Hardware-Initiated Updates & Race Conditions
Since both the CPU and the physical FPGA logic can modify memory-mapped registers, race conditions can occur. For instance, if the CPU is in the middle of a Read-Modify-Write cycle on a register while the PL logic updates a status flag in the same register, the PL update may be overwritten. Designs must separate CPU-writable control bits from HW-writable status bits.

### Point 16: Shadow and Latch Registers
For high-speed registers (such as correlators accumulating at 1 ms boundaries), reading values directly while they are changing leads to corrupt data. Hardware blocks implement **Shadow Registers** that capture and freeze the current accumulator values on an epoch trigger, allowing the CPU to read them statically while the active registers continue accumulating.

### Point 17: Memory Space Footprint
In standard SoC architectures, physical space is carved out in chunks. Even if a peripheral only has three 32-bit registers, it is typically allocated a minimum block size of 4KB (the standard page size for MMUs) to simplify decoding and memory protection boundaries.

### Point 18: Comparison with Port-Mapped I/O (PMIO)
Unlike MMIO, Port-Mapped I/O (used in x86 architectures) utilizes a completely separate address space and dedicated assembly instructions (like `IN` and `OUT`). PMIO saves physical address space for system memory but requires additional control pins on the processor package and increases CPU design complexity.

### Point 19: Hardware Loopback/Writeback Verification
During FPGA verification, a common way to test the AXI-Lite MMIO register bus is to write dummy values to configuration registers and read them back. This validates that the AXI transaction handshake, address decoder, and write-strobe signals are working correctly before testing actual data path logic.

### Point 20: DMA Configuration via MMIO
While DMA controllers move bulk data using high-speed streaming or memory bursts, the DMA controllers *themselves* are configured and managed via MMIO. The CPU writes the source address, destination address, and transfer size to the DMA controller's memory-mapped control registers to initiate streaming.

---

## 3. Comparison: MMIO vs PMIO

| Feature | Memory-Mapped I/O (MMIO) | Port-Mapped I/O (PMIO) |
|:---|:---|:---|
| **Address Space** | Shared with system RAM | Separate I/O address space |
| **Instructions** | Standard memory instructions (`LDR`, `STR`, `mov`) | Specialized instructions (`IN`, `OUT`) |
| **Control Signals** | Standard memory read/write signals | Separate I/O read/write control lines |
| **Caching** | Must be manually disabled via MMU | Naturally non-cacheable |
| **Processor Arch** | Common in ARM, RISC-V, MIPS, PowerPC | Found in x86 (Intel/AMD) |
| **Register Limit** | Virtually unlimited (bounded by address bus) | Limited (e.g., 64KB I/O ports in x86) |
