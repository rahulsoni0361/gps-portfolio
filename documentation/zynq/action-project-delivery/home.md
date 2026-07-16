### Project Tasks Checklist

#### 🛠️ Phase 0: Learning Project (AXI Register Adder)
- [ ] Open Vivado and package [simple_adder.vhd](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/simple_adder.vhd) as a custom IP
- [ ] Create block design with Zynq PS and AXI Adder IP
- [ ] Generate Bitstream (`.bin` file)
- [ ] Transfer bitstream and [test_adder.py](file:///d:/GPS_M1/july26/fpga-specs/learning-by-test/test_adder.py) to Zynq
- [ ] Run Python verification script and confirm successful register addition

#### 🛰️ Phase 1: GPS L1 Receiver Implementation
- [x] Get Ethernet/SSH working on your board
- [ ] Feed the HLS C file into Vitis HLS, run C-Simulation
- [ ] Open Vivado, create block design, add Zynq PS & GPS Tracking Core
- [ ] Run Vivado Synthesis to see if design is valid
- [ ] Get a bitstream that loads onto the board
- [ ] Full end-to-end tracking loop working
