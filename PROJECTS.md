# VLSI Design Projects

A collection of academic and hands-on digital design projects focused on Verilog RTL, functional simulation, FPGA-oriented design, and ASIC physical-design flows.

> **Project status and evidence:** These descriptions distinguish RTL simulation, FPGA implementation, and ASIC RTL-to-GDSII. A project is not described as an ASIC implementation unless a physical-design flow and its outputs were recorded. Detailed source files, testbenches, constraints, and reports will be added after they are checked and organized.

## Project overview

| Project | Implementation scope | Status |
|---|---|---|
| [8-bit ALU – Vivado](./8bit-ALU-Vivado/) | Verilog RTL, simulation, and synthesis in Vivado | Completed |
| [4-bit ALU – OpenLane RTL-to-GDSII](./4bit-ALU-OpenLane/) | Verilog RTL, Icarus Verilog simulation, SKY130A ASIC flow | Completed |
| [8-bit MAC Unit – OpenLane RTL-to-GDSII](./8bit-MAC-OpenLane/) | Sequential MAC RTL, simulation, SKY130A physical design | Completed |
| [RISC-V Processor](./RISC-V-Processor/) | Processor RTL, Vivado simulation, and reported RTL-to-GDSII work | Completed; artifacts to be organized |
| [16×8 Synchronous FIFO – Vivado](./16x8-Synchronous-FIFO/) | FIFO RTL, simulation, synthesis, and implementation reports | Implementation completed; verification scope documented |
| [16-bit Iterative CORDIC Processor](./16bit-CORDIC/) | Iterative CORDIC design for trigonometric computation | Completion reported; source and results to be organized |

## 8-bit ALU – Vivado

A combinational 8-bit arithmetic and logic unit written in Verilog HDL. It supports addition, subtraction, bitwise AND, OR, XOR, NOT, left shift, and right shift operations selected through a 3-bit control input.

- **Tool:** Xilinx Vivado
- **Scope recorded:** RTL design, behavioral simulation, and synthesis.
- **Target:** Artix-7 device part xc7a35tcpg236-1 was selected in the project.
- **Important distinction:** This is documented as a Vivado RTL/simulation project. An 8-bit ALU OpenLane RTL-to-GDSII run has not been verified in the available project records.

## 4-bit ALU – OpenLane RTL-to-GDSII

A combinational 4-bit ALU implementing addition, subtraction, bitwise AND, and bitwise OR.

- **RTL:** Verilog HDL
- **Simulation:** Icarus Verilog
- **ASIC flow:** OpenLane with SKY130A
- **Recorded run:** RUN_2026.11.02_10.40.49
- **Recorded final layout:** alu4.gds
- **Recorded results:** 165 physical cells, 52 synthesized cells, zero reported routing violations, and zero reported antenna violations.
- **Recorded area:** Die area 0.0024543 mm²; core area 1081.0368 µm².

The timing figures from this combinational design should be interpreted in the context of its configuration; it was configured without a functional clock port.

## 8-bit MAC Unit – OpenLane RTL-to-GDSII

A synchronous multiply-accumulate unit with 8-bit operands and a 16-bit accumulation path. The design registers the multiplication result and addend, then registers their sum.

- **RTL:** Verilog HDL
- **Flow:** Yosys and OpenLane
- **Technology:** SKY130A, sky130_fd_sc_hd
- **Recorded run:** RUN_2026.12.06_12.48.49
- **Recorded physical verification:** DRC report count 0; LVS report recorded no net, device, pin, or property mismatches (total errors 0).
- **Simulation:** A waveform file was generated and several test cases were exercised.

The simulation examples are not presented as exhaustive functional coverage. The RTL, testbench, and report artifacts should be reviewed together before making broader verification claims.

## RISC-V Processor

A processor design organized into modules including the program counter, instruction memory, instruction decode, register file, ALU, control unit, and data memory.

- **RTL:** Verilog HDL
- **Tools reported:** Vivado and OpenLane
- **Technology reported:** SKY130A
- **Scope reported:** Vivado simulation and an RTL-to-GDSII implementation flow.

The completion of the flow has been reported by the author. The source tree, supported instruction subset, test results, and final physical-design reports still need to be collected before publishing detailed performance or verification claims.

## 16×8 Synchronous FIFO – Vivado

A synchronous FIFO with 16 entries of 8 bits each (128-bit storage capacity), using read and write pointers and an occupancy counter.

- **RTL:** Verilog HDL
- **Tools:** Vivado; ModelSim was also used during the project.
- **Recorded implementation:** Simulation, synthesis, and implementation were completed.
- **Recorded timing summary:** WNS +8.065 ns, TNS 0; WHS +0.058 ns, THS 0; no failing endpoints were shown in the captured timing summary.

**Verification note:** The available testbench displays read data but does not implement a complete self-checking scoreboard. Simultaneous read/write, underflow/overflow attempts, and repeated pointer wrap-around were not all explicitly verified in the recorded tests. The timing report also showed missing external input/output delay constraints; positive slack should not be interpreted as complete interface timing signoff. The reported I/O DRC messages concern board pin and I/O-standard assignments, not proof of an RTL logic defect.

## 16-bit Iterative CORDIC Processor

An iterative CORDIC processor project intended for trigonometric computation, initially focusing on rotation-mode sine and cosine generation.

- **Architecture discussed:** Parameterized 16-bit iterative datapath with an angle lookup table.
- **Status:** Project completion has been confirmed by the author.
- **Pending documentation:** Exact RTL hierarchy, numeric format, iteration count, simulation vectors, accuracy measurements, and any synthesis or physical-design results will be added after the project files and reports are reviewed.

## Tools and technologies used across projects

- Verilog HDL
- Xilinx Vivado
- Icarus Verilog
- ModelSim
- Yosys
- OpenLane
- OpenROAD
- SKY130A PDK
- KLayout
- GTKWave

## Repository organization policy

Only source code and evidence that have been checked will be added. Generated build directories, large temporary files, machine-specific paths, and confidential credentials will be excluded. Simulation and physical-design claims will be tied to the corresponding testbench outputs and reports.