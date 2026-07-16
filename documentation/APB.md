# APB (Advanced Peripheral Bus) Protocol Guide

Welcome to the APB Protocol Guide. This document provides a detailed overview of the **Advanced Peripheral Bus (APB)**, a key component of ARM's AMBA (Advanced Microcontroller Bus Architecture) family.

For an overview of the broader AMBA architecture, see the [AMBA Guide](file:///d:/GPS_M1/FPGA%20Strategy/amba.md).

---

## 1. Architectural Overview

**APB** is designed for low-bandwidth control accesses, such as register interfaces on system peripherals (e.g., UARTs, Timers, GPIOs, and interrupt controllers). It is optimized for minimal power consumption and reduced interface complexity.

Because it is unpipelined and relatively slow, APB is never used for high-bandwidth data transfers (like DMA or memory access). Instead, a high-performance system bus (like AXI or AHB) connects to an **APB Bridge**, which acts as the single master on the APB bus to communicate with multiple low-power slaves.

```
       ┌────────────────────────┐
       │   High-Speed Bus       │ (e.g., AXI / AHB)
       │   (Memory/DMA)         │
       └───────────┬────────────┘
                   │
       ┌───────────▼────────────┐
       │      APB Bridge        │ (The single APB Master)
       └─────┬────────────┬─────┘
             │            │
  PSEL1      ▼    PSEL2   ▼
┌─────────┐      ┌─────────┐
│ UART    │      │ GPIO    │ (APB Slaves)
│ (APB)   │      │ (APB)   │
└─────────┘      └─────────┘
```

---

## 2. 20 Key Points to Master APB

### Point 1: Low-Power Focus
APB is fundamentally designed to consume as little power as possible. Its unpipelined nature and simple signal transitions minimize dynamic power consumption in SoC designs.

### Point 2: Low-Bandwidth Peripherals
It is strictly intended for peripherals that do not require high data throughput. Typical APB slaves include UARTs, I2C controllers, SPI controllers, and configuration register banks.

### Point 3: Bridge as the Single Master
An APB bus always has exactly one master: the APB Bridge. The bridge translates transactions from a higher-speed bus (like AXI or AHB) into the slower APB protocol. The CPU or DMA talks to the bridge, and the bridge talks to the APB peripherals.

### Point 4: Unpipelined Protocol
Unlike AXI or AHB, APB is strictly unpipelined. An APB transaction must fully complete before the next one can begin. There are no overlapping address and data phases.

### Point 5: Minimum Two Cycles Per Transfer
Every standard APB transfer takes a minimum of two clock cycles to complete: the **Setup Phase** and the **Access Phase**.

### Point 6: Setup Phase (Cycle 1)
In the first clock cycle of a transfer, the APB Bridge drives the address (`PADDR`), the write/read control (`PWRITE`), the write data (`PWDATA`), and asserts the select signal (`PSELx`) for the target slave.

### Point 7: Access Phase (Cycle 2)
In the second clock cycle, the bridge asserts the `PENABLE` signal. This tells the slave that the setup is complete and it should now latch the write data or provide the read data (`PRDATA`).

### Point 8: Dedicated Select Signals (`PSELx`)
Instead of having slaves decode a shared address bus, the APB Bridge performs the address decoding. It drives a dedicated `PSEL` (Peripheral Select) signal to each slave. Only one `PSEL` is active at a time.

### Point 9: No Burst Transfers
APB does not support burst transfers. Every single read or write is an independent transaction requiring its own Setup and Access phases.

### Point 10: Wait States via `PREADY` (APB3)
AMBA 3 (APB3) introduced the `PREADY` signal. If a slave is slow and needs more than one cycle during the Access Phase to return data, it can hold `PREADY` low. The bridge will keep `PENABLE` high and wait until `PREADY` goes high to complete the transfer.

### Point 11: Error Reporting via `PSLVERR` (APB3)
Also introduced in APB3, the `PSLVERR` (Peripheral Slave Error) signal allows a slave to indicate an error condition (e.g., writing to a read-only register or accessing an invalid offset) during the Access Phase.

### Point 12: Protection Support via `PPROT` (APB4)
AMBA 4 (APB4) added the `PPROT` signal, which provides protection information. It indicates whether the transaction is privileged/unprivileged, secure/non-secure, and data/instruction. This is crucial for TrustZone security implementations.

### Point 13: Write Strobes via `PSTRB` (APB4)
APB4 introduced `PSTRB` (Write Strobes). This allows the master to indicate which specific byte lanes within the data bus are valid during a write, enabling sparse data transfers (e.g., writing a single byte to a 32-bit register).

### Point 14: Wake-up Signaling via `PWAKEUP` (APB5)
AMBA 5 (APB5) introduced a wake-up signal to support aggressive power management, allowing the bridge to wake a powered-down peripheral just before initiating a transfer.

### Point 15: Fully Synchronous Design
All signal transitions and sampling in APB are highly synchronous to the rising edge of the APB clock (`PCLK`).

### Point 16: Simplified Slave Logic
Because the protocol is so simple (wait for `PSEL`, then wait for `PENABLE`, then read/write), the hardware footprint for an APB slave interface is incredibly small, requiring very few logic gates compared to an AXI-Lite slave.

### Point 17: Fixed Data Bus Widths
APB buses are typically implemented with fixed 32-bit data widths (`PWDATA` and `PRDATA`), though the specification supports up to 32 bits. It does not scale to 128-bit or 512-bit widths like AXI.

### Point 18: State Machine Simplicity
The APB master state machine essentially has three states: IDLE, SETUP, and ACCESS. It transitions from IDLE to SETUP when a transfer is requested, then to ACCESS, and back to IDLE (or directly to another SETUP for back-to-back transfers).

### Point 19: Write Data Stability
During a write operation, `PWDATA` is guaranteed to remain stable throughout both the Setup Phase and the Access Phase, simplifying the slave's timing requirements for capturing the data.

### Point 20: Cost-Effective for Large SoCs
By moving dozens of low-speed peripherals (timers, watchdogs, UARTs, I2C) onto a single APB bus, chip designers significantly reduce the routing congestion and logic overhead that would be required if every peripheral had a full AXI interface.

---

## 3. APB State Diagram

The operation of the APB protocol can be summarized by its simple state machine:

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SETUP : Transfer Requested
    SETUP --> ACCESS : Next Clock Cycle
    ACCESS --> ACCESS : PREADY = 0 (Wait State)
    ACCESS --> SETUP : PREADY = 1 & Another Transfer Pending
    ACCESS --> IDLE : PREADY = 1 & No More Transfers
```
