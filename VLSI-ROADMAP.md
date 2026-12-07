# Complete VLSI Career Roadmap

This roadmap is for a student or early-career engineer targeting digital VLSI, RTL design, verification, physical design, DFT, analog/mixed-signal, or FPGA roles. Build the common foundation first; then choose one primary specialization rather than trying to master every track at once.

```mermaid
flowchart LR
    A[Foundation] --> B[Digital Design]
    B --> C[HDL + Simulation]
    C --> D[ASIC Design Flow]
    D --> E{Choose a primary track}
    E --> F[RTL / Microarchitecture]
    E --> G[Design Verification]
    E --> H[Physical Design / STA]
    E --> I[DFT]
    E --> J[Analog / Mixed Signal]
    E --> K[FPGA]
    F --> L[Projects + Interview Preparation]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
```

## Phase 0 — Choose your destination

Before spending months on tools, understand the role families:

- **RTL / microarchitecture:** designs logic blocks, pipelines, state machines, interfaces, and SoC subsystems.
- **Design verification (DV):** proves a design works using SystemVerilog, UVM, assertions, coverage, and debugging.
- **Physical design (PD) / STA:** turns a netlist into a timing-closed physical layout.
- **DFT:** makes a chip testable through scan, ATPG, MBIST, and diagnosis.
- **Analog / mixed signal:** designs circuits such as amplifiers, PLLs, ADCs, DACs, and interfaces.
- **FPGA:** implements and validates digital designs on programmable logic; it is an excellent practical route into RTL.

Use the [Role Map](EMBEDDED-AND-SEMICONDUCTOR-ROLE-MAP.md) alongside this page when deciding.

## Phase 1 — Engineering and electronics foundation

Learn these before HDL and tools:

1. Number systems, Boolean algebra, Karnaugh maps, combinational logic, sequential logic, finite-state machines, counters, multiplexers, encoders/decoders, and memories.
2. Basic circuit analysis: Ohm’s law, KCL/KVL, RC behavior, diodes, MOSFET basics, CMOS inverter behavior, noise margins, power, and timing.
3. Semiconductor basics: PN junctions, MOS capacitors, MOSFET operating regions, CMOS logic, process nodes, leakage, dynamic power, and reliability vocabulary.
4. Computer architecture: datapath/control, pipelining, cache basics, interrupts, buses, memory hierarchy, and ISA fundamentals.

**Checkpoint:** draw and explain a synchronous digital system with a clock, reset, datapath, control FSM, and memory interface.

## Phase 2 — Digital design and timing

Build confidence in design, not just theory:

1. Clocked vs combinational logic; blocking vs non-blocking intent.
2. Setup, hold, clock-to-Q, propagation delay, skew, jitter, metastability, synchronization, and clock-domain crossing (CDC).
3. Reset strategies: synchronous/asynchronous assertion, reset-domain crossing, and safe reset release.
4. PPA trade-offs: performance, power, and area.

**Projects:** parameterized FIFO, UART transmitter/receiver, SPI controller, I²C controller, arbiter, and a small pipelined ALU.

## Phase 3 — Verilog and SystemVerilog

1. Write synthesizable Verilog: modules, parameters, `always_comb`, `always_ff`, `assign`, `case`, arrays, generate blocks, and clean reset logic.
2. Learn simulation: testbenches, waveform reading, race conditions, lint warnings, and debug discipline.
3. Add SystemVerilog: interfaces, packages, classes, randomization, constraints, assertions (SVA), functional coverage, and covergroups.
4. Use Git for every project; keep a short README explaining the architecture, interfaces, test plan, and waveform evidence.

**Checkpoint:** independently code, simulate, debug, and document an interface IP block.

## Phase 4 — Understand the ASIC flow

Learn the flow even if you specialize early:

1. Specification → microarchitecture → RTL → lint/CDC/RDC → synthesis → formal equivalence → DFT → floorplan/place/CTS/route → extraction → STA/signoff → tape-out → bring-up.
2. Know the purpose of standard cells, libraries, constraints (SDC), timing reports, netlists, parasitics, and process design kits.
3. Understand why the same bug can appear as a functional, timing, power, physical, or test problem.

## Phase 5 — Pick a specialization

### RTL design / microarchitecture

- Learn design specifications, latency/throughput, arbitration, pipelining, resource sharing, low-power intent, and interface protocols such as AXI/AHB/APB.
- Build a small subsystem: bus-connected timer/GPIO/UART, cache-like controller, RISC-V peripheral block, or DMA controller.

### Design verification

- Learn test planning, constrained-random testing, scoreboards, reference models, sequences, drivers, monitors, agents, assertions, code coverage, functional coverage, and coverage closure.
- Learn UVM after you can write a reliable non-UVM SystemVerilog testbench.
- Verify one of your RTL projects with a documented test plan and coverage goals.

### Physical design / STA

- Learn floorplanning, power planning, placement, CTS, routing, congestion, IR drop, electromigration, DRC/LVS, extraction, and signoff.
- Learn STA deeply: timing paths, constraints, uncertainty, OCV, derates, false paths, multicycle paths, recovery/removal, and hold fixing.

### DFT

- Learn scan architecture, scan insertion, ATPG, fault models, controllability/observability, test coverage, MBIST, LBIST, compression, and silicon diagnosis.

### Analog / mixed signal

- Strengthen device physics, small-signal analysis, feedback, frequency response, noise, mismatch, layout parasitics, and PVT corners.
- Choose a starter circuit: current mirror, differential pair, op-amp, bandgap concept, comparator, or simple ADC building block.

### FPGA

- Learn vendor flows, constraints, pin planning, timing closure, on-board debugging, memories, PLL/MMCM concepts, and interfaces.
- Implement one well-documented design on real hardware if possible.

## Phase 6 — Portfolio and interview readiness

Your portfolio should include:

1. Two or three clean HDL projects with code, testbench, waveforms, block diagrams, and clear READMEs.
2. One focused project in your chosen track: UVM verification environment, timing-analysis case study, DFT exercise, FPGA demonstration, or analog simulation report.
3. A concise resume that names your target role, core skills, tools you actually used, and measurable project outcomes.
4. Interview preparation in digital logic, Verilog/SystemVerilog, timing, debugging, computer architecture, basic semiconductor concepts, and your projects.

## Suggested 24-week cadence

| Weeks | Focus | Output |
|---|---|---|
| 1–4 | Digital logic, circuits, semiconductor basics | Logic/timing notes and solved exercises |
| 5–8 | Verilog and simulation | FIFO, UART, and interface-IP projects |
| 9–12 | SystemVerilog, assertions, verification basics | Self-checking testbench and waveform-based debug notes |
| 13–16 | ASIC flow and timing | Flow summary, STA exercises, CDC/reset study |
| 17–20 | Chosen specialization | One track-specific project |
| 21–24 | Portfolio, interview practice, applications | Polished GitHub projects, resume, mock interviews |

## Important rule

Depth beats collecting tool names. Be able to explain what you built, why each design decision exists, how you tested it, what failed, and how you debugged it.
