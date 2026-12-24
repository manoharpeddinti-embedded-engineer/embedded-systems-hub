# Embedded, VLSI & Linux Learning Resources

**112 curated resources for engineering students, freshers and working engineers**  
Updated 24 December 2026

Companion resource to the *Stop Learning From One Resource* reel by Sai Manohar Peddinti.

## How to use this library

For each concept, choose **one video/course, one written reference and one practical exercise**. This helps you understand why something works, check the details and prove your knowledge through a project. Use AI as a tutor to clarify doubts, then check its answers against documentation and run your own code or simulation.

| Learning goal | Watch / study | Read | Practise |
| --- | --- | --- | --- |
| C and pointers | Jacob Sorber or NPTEL C | Beej's Guide + cppreference | Exercism / C exercises below |
| Microcontrollers | Quantum Leaps or FastBit | The target MCU datasheet / CMSIS / ControllersTech | Wokwi or a board for GPIO, timers and UART |
| RTOS | Shawn Hymel's RTOS series | Mastering the FreeRTOS Kernel | Build tasks, a queue and a mutex |
| Embedded Linux | NPTEL OS + Bootlin slides | Kernel documentation / man pages | Linux Kernel Labs or QEMU |
| RTL and verification | NPTEL Verilog + Nandland | ChipVerify / lowRISC / Accellera | HDLBits then a testbench on EDA Playground |
| Physical design | NPTEL Physical Design & STA | Yosys, OpenROAD, OpenLane docs | Synthesize and lay out a small RTL block |

**Access and cost.** Most links lead to free videos, public documentation, open-source tools or free course materials. Some platforms offer paid courses, certificates, hardware kits, or extra simulator features. Access labels identify these where relevant. Check current provider terms.

## Contents

- [1. YouTube channels and playlists](#1-youtube-channels-and-playlists)
- [2. C, embedded C and interview preparation](#2-c-embedded-c-and-interview-preparation)
- [3. Embedded firmware blogs and official training](#3-embedded-firmware-blogs-and-official-training)
- [4. RTOS, embedded Linux and systems engineering](#4-rtos-embedded-linux-and-systems-engineering)
- [5. VLSI, RTL, verification and semiconductor design](#5-vlsi-rtl-verification-and-semiconductor-design)
- [6. NPTEL and university courses](#6-nptel-and-university-courses)
- [7. NIELIT Virtual Academy and Indian virtual labs](#7-nielit-virtual-academy-and-indian-virtual-labs)
- [8. Practical tools and project resources](#8-practical-tools-and-project-resources)

## 1. YouTube channels and playlists

Start with the topic playlist or a particular series. The public videos are free to watch, some creators also sell courses, memberships or hardware kits.

- **[C programming playlist](https://www.youtube.com/watch?v=9wqvDPfjGvo&list=PLUQpHm_JtukKo2fvS9d8hqc7n1dgAyXBN)** — C foundations and worked programs. *Beginner.*
- **[Basics of Embedded Systems playlist](https://www.youtube.com/watch?v=nccWuB5ypxI&list=PLcbIZiT62e1gNZ-VWPO3rpTpXkHBMZa2n)** — Embedded architecture, terms and applications. *Beginner.*
- **[Jacob Sorber](https://www.youtube.com/jacobsorber)** — C pointers, memory, debugging, processes, threads and systems programming. *Beginner–intermediate.*
- **[CodeVault](https://www.youtube.com/@CodeVault)** — C programming, POSIX threads, mutexes and systems examples. *Beginner–intermediate.*
- **[Neso Academy](https://www.youtube.com/channel/UCQYMhOMi_Cdj1CEAU-fv80A)** — C, digital logic, microprocessors, operating systems and architecture. *Beginner.*
- **[ALL ABOUT ELECTRONICS](https://www.youtube.com/channel/UCBkOVp1Cqz4MR0LYR8vKpZg)** — Analog/digital circuits, op amps, MOSFETs, basic communication concepts. *Beginner–intermediate.*
- **[Quantum Leaps (Miro Samek)](https://www.youtube.com/channel/UCMGXFEew8I6gzjg3tWen4Gw)** — Modern Embedded Systems Programming, Cortex-M, registers, interrupts, state machines and RTOS. *Beginner–advanced.*
- **[FastBit Embedded Brain Academy](https://www.youtube.com/channel/UCa1REBV9hyrzGp2mjJCagBg)** — MCU peripherals, embedded C, CAN and firmware debugging. *Intermediate.*
- **[ControllersTech](https://www.youtube.com/channel/UCkdqtSMnhYuMsJkyHOxiPZQ)** — STM32 and ESP32, GPIO, ADC, DMA, UART, SPI, I2C, USB and FreeRTOS. *Beginner–intermediate.*
- **[Phil's Lab](https://www.youtube.com/channel/UCVryWqJ4cSlbTSETBHpBUWw)** — PCB design, STM32 projects, debugging, signal integrity, DSP and hardware design. *Intermediate–advanced.*
- **[DigiKey / Shawn Hymel – Introduction to RTOS](https://www.youtube.com/watch?v=F321087yYy4)** — Scheduling, tasks, queues, semaphores and hands-on FreeRTOS challenges, follow the linked installments. *Beginner–intermediate.*
- **[Ben Eater](https://www.youtube.com/@beneater)** — Learn digital logic and CPU architecture by building an 8-bit computer and 6502 systems. *Beginner–intermediate.*
- **[Nandland](https://www.youtube.com/c/nandland)** — FPGA fundamentals, Verilog, VHDL and practical digital logic. *Beginner–intermediate.*
- **[Low Level](https://www.youtube.com/@LowLevelTV)** — C, systems programming, assembly and low-level security concepts. *Intermediate.*
- **[Bootlin](https://www.youtube.com/@Bootlin)** — Embedded Linux, kernel internals, BSP, build systems and conference talks. *Intermediate–advanced.*
- **[Linux Foundation](https://www.youtube.com/@LinuxfoundationOrg)** — Linux/open-source conference lectures and engineering discussions. *Intermediate.*
- **[VLSI System Design (VSD)](https://www.youtube.com/@VLSISystemDesign)** — Open-source EDA, RTL, physical design, RISC-V and ASIC flow. *Intermediate–advanced.*
- **[EEVblog](https://www.youtube.com/@EEVblog)** — Electronics troubleshooting, test instruments, hardware design and measurement. *Intermediate.*
- **[Branch Education](https://www.youtube.com/@BranchEducation)** — Visual explanations of CPUs, GPUs, memory and hardware internals. *Beginner–intermediate.*

## 2. C, embedded C and interview preparation

Use a course to build the foundation, a reference to check details, and a practice platform to write and debug your own code.

- **[Beej's Guide to C Programming](https://beej.us/guide/bgc/)** — Free online book/tutorial for C syntax, pointers, memory and language fundamentals. *Free.*
- **[C language reference (cppreference)](https://en.cppreference.com/c)** — Look up language rules, integer types, memory, operators and standard-library functions. *Free.*
- **[Harvard CS50x](https://cs50.harvard.edu/x/)** — Free course, focus on the C, arrays, algorithms, memory and data structures weeks. *Free course materials.*
- **[GeeksforGeeks – Embedded C Interview Questions](https://www.geeksforgeeks.org/c/top-embedded-c-interview-questions-and-answers-for-2024/)** — Interview-oriented embedded C review, check answers against C and target MCU documentation. *Free article.*
- **[Exercism C track](https://exercism.org/tracks/c)** — Write small C programs and run exercise tests. *Free, account features.*
- **[HackerRank C](https://www.hackerrank.com/domains/c)** — Practice pointers, loops, functions, arrays, structures and bitwise operations. *Free practice, account.*
- **[Compiler Explorer](https://godbolt.org/)** — Compare generated assembly at different optimization levels, inspect how C maps to the CPU. *Free online tool.*
- **[C / Embedded C Concepts to Master](C-EMBEDDED-C-CONCEPTS.md)** — Topic checklist for pointers, registers, interrupts, volatile, const and compiler behavior. *Free.*
- **[150 C / Embedded C Interview Questions](C-EMBEDDED-C-INTERVIEW-QUESTIONS.md)** — Structured self-testing across the concepts you need for firmware interviews. *Free.*
- **[Hands-on C / Embedded C Exercises](C-EMBEDDED-C-PRACTICAL-EXERCISES.md)** — Write and test bit manipulation, memory, string, array and low-level C solutions. *Free.*

## 3. Embedded firmware blogs and official training

For firmware, read the documentation for the exact microcontroller and implementation you use. Blogs and videos help you understand the trade-offs and debugging process.

- **[Interrupt (Nordic Semiconductor, formerly Memfault)](https://interrupt.nordicsemi.com/blog/)** — Practical firmware debugging, crash diagnostics, memory, testing, toolchains, logging and reliability. *Free articles.*
- **[Embedded Artistry](https://embeddedartistry.com/blog/)** — Firmware architecture, build systems, testing, design patterns and engineering habits. *Free articles, paid offerings.*
- **[EmbeddedRelated](https://www.embeddedrelated.com/)** — Technical articles and discussions on firmware, MCU architecture, RTOS, hardware and protocols. *Free articles, paid courses may exist.*
- **[ControllersTech website](https://controllerstech.com/)** — Hands-on STM32 and ESP32 peripheral tutorials and debugging examples. *Free tutorials.*
- **[DeepBlue Embedded](https://deepbluembedded.com/)** — Microcontroller tutorials and project examples for STM32, ESP32, PIC and Arduino. *Free articles, some paid.*
- **[Microchip University](https://techtrain.microchip.com/mu)** — On-demand training in embedded control, microcontrollers and firmware engineering. *Free selected training, account may be needed.*
- **[STMicroelectronics STM32 MOOCs](https://www.st.com/content/st_com/en/support/learning/stm32-moocs.html)** — STM32 development, MCU/MPU peripherals, RTOS and official training. *Free selected material, hardware may be needed.*
- **[TI Precision Labs](https://www.ti.com/en-us/design-development/educational-resources/video/series/precision-labs)** — Analog signal chains, amplifiers, ADCs and embedded processing. *Free training material.*
- **[Arm Learning Paths – Embedded & Microcontrollers](https://learn.arm.com/learning-paths/embedded-and-microcontrollers/)** — Hands-on Arm development, Cortex-M, IoT and embedded tools. *Free tutorials.*
- **[Arm CMSIS-Core documentation](https://arm-software.github.io/CMSIS_6/v6.3.0/Core/index.html)** — Processor core access, NVIC, SysTick and device headers, use matching version for your target. *Free official reference.*
- **[Nordic Developer Academy](https://academy.nordicsemi.com/)** — Hands-on nRF Connect SDK, Zephyr, Bluetooth LE and IoT courses. *Free, registration and boards may be needed.*
- **[ESP-IDF programming guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/)** — Official ESP32 SDK, driver APIs, networking, power and application examples. *Free docs.*
- **[Raspberry Pi microcontroller documentation](https://www.raspberrypi.com/documentation/microcontrollers/)** — Pico/RP-series MCU datasheets, getting started guides and C SDK. *Free docs.*
- **[Qualcomm Academy](https://academy.qualcomm.com/)** — Use the free eLearning filter for selected AI, IoT, 5G and edge learning. *Free and paid options.*
- **[Free Technology Courses directory](https://github.com/manoharpeddinti-embedded-engineer/free-technology-courses)** — Additional official vendor training platforms, including semiconductor and embedded topics. *Mixed, access noted in directory.*

## 4. RTOS, embedded Linux and systems engineering

Start with tasks, memory, interrupts, and scheduling. Then learn userspace Linux, kernel, drivers, bootloader and image build systems.

- **[FreeRTOS official documentation](https://www.freertos.org/Documentation/00-Overview)** — Kernel concepts, scheduling, synchronization and API reference. *Free.*
- **[Mastering the FreeRTOS Real-Time Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book)** — Official open book for tasks, queues, notifications, semaphores and timers. *Free book.*
- **[FreeRTOS official examples and source](https://github.com/FreeRTOS/FreeRTOS)** — Read demo applications and learn how the kernel is integrated. *Open source.*
- **[Shawn Hymel RTOS exercises](https://github.com/ShawnHymel/introduction-to-rtos)** — Companion code and challenges for the DigiKey video series. *Open source.*
- **[Zephyr documentation](https://docs.zephyrproject.org/latest/)** — RTOS, device tree, Kconfig, drivers, networking and sample applications. *Free docs, match SDK version.*
- **[Introduction to Linux (LFS101)](https://training.linuxfoundation.org/training/introduction-to-linux/)** — Start from zero with Linux command line, filesystem and system basics. *Free training.*
- **[Bootlin training materials](https://bootlin.com/docs/)** — Free slides and labs on embedded Linux, kernel drivers, Yocto, Buildroot, debugging and real-time Linux. *Free materials, instructor-led training paid.*
- **[Linux kernel documentation](https://docs.kernel.org/)** — Authoritative kernel driver APIs, locking, memory, device tree and subsystem documentation. *Free.*
- **[Linux Kernel Labs](https://linux-kernel-labs.github.io/refs/heads/master/)** — Hands-on kernel modules, character devices, interrupts and driver exercises, check the target kernel version. *Free labs.*
- **[Linux Device Drivers, 3rd edition](https://lwn.net/Kernel/LDD3/)** — Legally available classic driver book, useful for concepts, with older kernel APIs that require modern documentation checks. *Free book.*
- **[Linux man pages](https://man7.org/linux/man-pages/)** — System calls and C library references for processes, threads, files, sockets and IPC. *Free.*
- **[Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)** — Free online book on process scheduling, virtual memory, concurrency and persistence. *Free chapters.*
- **[U-Boot documentation](https://docs.u-boot.org/en/latest/)** — Boot flow, board support, environment, device tree and boot commands. *Free docs.*
- **[Yocto Project documentation](https://docs.yoctoproject.org/)** — BitBake, layers, recipes, images and BSP, choose your release version. *Free docs.*
- **[Buildroot manual](https://buildroot.org/downloads/manual/manual.html)** — Build minimal embedded Linux images, cross-toolchains and root filesystems. *Free docs.*

## 5. VLSI, RTL, verification and semiconductor design

Build digital electronics first. Continue with HDL, simulation and testbenches. Use the open-source flows for projects once you understand synthesis, timing and placement.

- **[Nandland tutorials](https://nandland.com/)** — FPGA, Verilog and VHDL tutorials with worked code. *Free tutorials, hardware/books optional paid.*
- **[ChipVerify](https://chipverify.com/)** — Verilog, SystemVerilog, UVM, assertions, digital design and verification. *Free tutorials, lab features may vary.*
- **[HDLBits](https://hdlbits.01xz.net/wiki/Problem_sets)** — Interactive Verilog exercises from basic logic through FSMs and sequential design. *Free practice.*
- **[EDA Playground](https://www.edaplayground.com/)** — Write and simulate HDL/testbenches in the browser. *Free registration, some simulator access restricted.*
- **[Verification Academy](https://verificationacademy.com/)** — Verification methodology, UVM, functional coverage, assertions and community discussion. *Public resources, access/account varies.*
- **[Accellera UVM standard resources](https://www.accellera.org/downloads/standards/uvm)** — Official UVM reference implementations and documentation. *Free downloads.*
- **[ZipCPU](https://zipcpu.com/)** — FPGA design, timing, buses, debugging and formal verification. *Free tutorials and articles.*
- **[lowRISC style guides](https://github.com/lowRISC/style-guides)** — Readable SystemVerilog and design/verification coding practices. *Open source.*
- **[cocotb documentation](https://docs.cocotb.org/en/stable/)** — Python-based HDL testbench development and automation. *Free docs and examples.*
- **[Verilator documentation](https://verilator.org/guide/latest/)** — Open-source Verilog/SystemVerilog simulation, lint and C++ model generation. *Free/open source.*
- **[Yosys documentation](https://yosyshq.readthedocs.io/projects/yosys/en/latest/)** — RTL synthesis, technology mapping and synthesis scripting. *Free/open source.*
- **[OpenROAD documentation](https://openroad.readthedocs.io/en/latest/)** — Physical design flow, placement, CTS, routing and timing-related tools. *Free/open source.*
- **[OpenLane documentation](https://openlane2.readthedocs.io/en/latest/)** — Automated open-source RTL-to-layout ASIC flow. *Free/open source.*
- **[SkyWater SKY130 PDK](https://skywater-pdk.readthedocs.io/en/main/)** — Explore process design kit, device models and physical layout information. *Free/open PDK.*
- **[Tiny Tapeout](https://tinytapeout.com/)** — Learn chip-design project structure and explore real community silicon designs, manufacturing is optional paid. *Free learning, tapeout costs.*
- **[Nand to Tetris](https://www.nand2tetris.org/)** — Build a simple computer from logic gates to CPU and software using course tools. *Free self-study materials.*
- **[JKU VLSI Design course](https://iic-jku.github.io/vlsi-design/vlsi.html)** — University-level ASIC design course using a modern open-source RTL-to-GDSII toolchain. *Free course material.*
- **[OpenTitan documentation](https://opentitan.org/book/)** — Study real open silicon IP, architecture, RTL and design verification practices. *Open source.*
- **[RISC-V ratified specifications](https://riscv.org/specifications/ratified/)** — Official ISA and architecture specifications for processor engineering. *Free references.*
- **[FPGARelated](https://www.fpgarelated.com/)** — Practical FPGA articles, Verilog/VHDL, architecture and verification discussions. *Free articles, paid offerings may exist.*

## 6. NPTEL and university courses

NPTEL lectures and auditing are free to learn. A live SWAYAM enrollment can offer assignment submission, and the optional proctored certificate exam may carry a fee. Each link opens the official course page, including earlier lectures where available. Check the [NPTEL course index](https://nptel.ac.in/course-index) for live enrollment dates.

- **[Problem Solving through Programming in C](https://nptel.ac.in/courses/106105171)** — C basics, functions, arrays, pointers, structures and algorithms. *IIT Kharagpur • beginner.*
- **[Introduction to Programming in C](https://nptel.ac.in/courses/106104128)** — Problem solving with C, modular programs and recursion. *IIT Kanpur • beginner.*
- **[Digital Circuits](https://nptel.ac.in/courses/108105113)** — Number systems, Boolean algebra, combinational and sequential logic, memories. *Beginner.*
- **[Microprocessors and Microcontrollers](https://nptel.ac.in/courses/108105102)** — Processor architecture, registers, memory and interfacing basics. *IIT Kharagpur • beginner–intermediate.*
- **[Introduction to Embedded System Design](https://nptel.ac.in/courses/108102169)** — MSP430-based practical MCU design, GPIO, interrupts, timers, interfaces and prototyping. *Beginner–intermediate.*
- **[Embedded Systems](https://nptel.ac.in/courses/108105057)** — Embedded architecture, communication, RTOS concepts and testing. *Intermediate.*
- **[Embedded Software Testing](https://nptel.ac.in/courses/117106112)** — Embedded test strategies, V-model, test planning and verification. *IIT Madras • intermediate.*
- **[Computer Architecture](https://nptel.ac.in/courses/106102157)** — Instruction sets, pipelining and memory/cache systems. *IIT Delhi • intermediate.*
- **[Introduction to Operating Systems](https://nptel.ac.in/courses/106106144)** — xv6, process management, virtual memory, system calls and interrupts. *IIT Madras • intermediate.*
- **[Operating System Fundamentals](https://nptel.ac.in/courses/106105214)** — OS processes, memory, storage, scheduling and security. *IIT Kharagpur • beginner–intermediate.*
- **[Introduction to Semiconductor Devices](https://nptel.ac.in/courses/108106181)** — Semiconductor device physics and foundations for IC design. *IIT Hyderabad • beginner–intermediate.*
- **[Hardware Modeling using Verilog](https://nptel.ac.in/courses/106105165)** — HDL, combinational/sequential modeling, testbenches, simulation and processor design. *Intermediate.*
- **[Digital System Design](https://nptel.ac.in/courses/108106177)** — Digital circuit design, RTL, finite-state machines, FPGA/ASIC flows. *Intermediate.*
- **[VLSI Design](https://nptel.ac.in/courses/117101058)** — CMOS technology, logic, delay, layout and memories. *Intermediate.*
- **[Digital IC Design](https://nptel.ac.in/courses/108106158)** — Transistor-level CMOS, digital circuits, sizing, delay and memory. *Advanced.*
- **[CMOS Digital VLSI Design](https://nptel.ac.in/courses/108107129)** — CMOS inverters, power, sequential logic and memory design. *Advanced.*
- **[VLSI Physical Design with Timing Analysis](https://nptel.ac.in/courses/108107380)** — Placement, routing, partitioning, clock tree and STA with tool demos. *IIT Roorkee • advanced.*
- **[Digital VLSI Testing](https://nptel.ac.in/courses/117105137)** — DFT, logic and fault simulation, test algorithms and scan concepts. *Advanced.*
- **[MIT OpenCourseWare – Circuits and Electronics](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/)** — Analog and digital circuit fundamentals, lectures, labs, problem sets. *Free course material.*

## 7. NIELIT Virtual Academy and Indian virtual labs

NIELIT has both free and low-cost self-paced courses. The following links are useful for students looking for structured technical training in India. Check current fees and eligibility before enrollment.

- **[NIELIT Virtual Academy (NVA)](https://nva.nielit.gov.in/)** — Official platform, including self-paced and internship offerings. *Free and paid options.*
- **[NIELIT course catalog](https://nva.nielit.gov.in/courses.php)** — Relevant catalog titles include VLSI Fundamentals, Static Timing Analysis, Verilog Programming, FPGA Prototyping using Verilog HDL, Device Driver Development. The catalog listed these at ₹600 each at the time of checking, Intro to Python was free. *Mixed, fees may change.*
- **[Virtual Labs – Electronics & Communications](https://new.vlab.co.in/broad_area.php?ba_id=1)** — Government-supported online electronics, communications, microelectronics and digital-circuit experiments. *Free online experiments, some login.*
- **[Virtual Labs – VLSI Virtual Laboratory](https://new.vlab.co.in/electronics-and-communications/vlsi-virtual-laboratory-199)** — Try schematic design, layout/design-rule exercises, digital circuits and Verilog. *Free online labs.*

## 8. Practical tools and project resources

You can learn a great deal before buying hardware. Use simulators and test tools to practise, then validate real electrical behavior on a development board when possible.

- **[Wokwi](https://wokwi.com/)** — Browser-based Arduino, ESP32, STM32 and RP2040 simulation, use for GPIO, timers, communication and RTOS projects. *Free basic use, Pro paid.*
- **[Renode](https://renode.readthedocs.io/)** — Emulate supported embedded boards, peripherals and system integration for firmware debugging/testing. *Open source.*
- **[QEMU system emulation](https://www.qemu.org/docs/master/system/targets.html)** — Boot supported Arm/RISC-V and other machine targets and practise operating systems without a board. *Open source.*
- **[KiCad learning resources](https://www.kicad.org/help/learning-resources/)** — Circuit schematics, PCB layout, design-rule checks and board design practice. *Free/open source.*
- **[Unity C unit-test framework](https://github.com/ThrowTheSwitch/Unity)** — Write unit tests for embedded C modules, including host-side testing. *Open source.*
- **[Git – Pro Git book](https://git-scm.com/book/en/v2)** — Track firmware/RTL source changes, commits, branches and collaboration. *Free book.*
- **[GDB documentation](https://www.sourceware.org/gdb/documentation/)** — Breakpoints, memory inspection, stack traces and source-level debugging. *Free docs.*
- **[GCC documentation](https://gcc.gnu.org/onlinedocs/)** — Compiler options, optimization, diagnostics and target-specific details. *Free docs.*
- **[CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)** — Learn reproducible builds and basic C/C++ project structure. *Free tutorials.*
- **[All About Circuits – online textbook](https://www.allaboutcircuits.com/textbook/)** — DC/AC, semiconductors, digital circuits and electrical fundamentals. *Free book.*

## Make your learning visible

- Choose a path first with the [Embedded Systems Roadmap](24-WEEK-EMBEDDED-ROADMAP.md) or [VLSI Career Roadmap](VLSI-ROADMAP.md).
- Practise a small topic until you can explain it without notes. For example, write a circular buffer in C, explain a mutex versus a semaphore, or simulate a synchronous counter and verify its waveform.
- Keep your own code, experiment notes, tests, screenshots and troubleshooting findings in GitHub. These are useful for interview preparation.
- When an AI tool explains a concept, ask it to show a worked example and give you a few questions without the answers. Confirm the answers using the linked documentation or a test.

This is a curated directory of third-party resources and original hub materials. The links point to the providers. Video lectures, course content and branding belong to their respective owners. Course availability and costs can change.

[Return to Embedded Systems Hub](README.md)
