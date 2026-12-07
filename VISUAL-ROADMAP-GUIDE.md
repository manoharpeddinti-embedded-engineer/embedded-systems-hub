# Visual Roadmap Guide

Use this page to decide where to begin. The two roadmaps share a foundation, then branch into different engineering paths.

```mermaid
flowchart TD
    A[Start: C + digital electronics + problem solving] --> B{What do you enjoy building?}
    B -->|Hardware interacts with the real world| C[Embedded Systems]
    B -->|Designing and validating chips| D[VLSI / Semiconductor]
    C --> E[Microcontrollers → protocols → RTOS → embedded Linux]
    D --> F[Digital design → HDL → ASIC flow → specialization]
    E --> G[Firmware / drivers / BSP / validation / hardware]
    F --> H[RTL / DV / PD / STA / DFT / analog / FPGA]
```

| Roadmap | Start here | Main outcome |
|---|---|---|
| [Embedded Systems Roadmap](24-WEEK-EMBEDDED-ROADMAP.md) | C, electronics, microcontrollers | Firmware, embedded Linux, device-driver, RTOS, hardware, or validation roles |
| [VLSI Career Roadmap](VLSI-ROADMAP.md) | Digital logic, circuits, computer architecture | RTL, verification, physical design, DFT, analog/mixed-signal, or FPGA roles |

## Shared first steps

1. Learn C well enough to write, debug, and explain memory-safe code.
2. Learn digital electronics, timing, number systems, and basic circuit behavior.
3. Use Git and document each project.
4. Choose one direction after the basics; do not delay projects while trying to learn every specialization.
