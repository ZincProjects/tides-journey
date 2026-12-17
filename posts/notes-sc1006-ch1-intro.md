My first post for university instead of HTB. I read ahead in **SC1006 Computer Organisation & Architecture** (my only module with a final exam this semester), and Chapter 1 is the big picture: what counts as a computer, the two architectures that started it all, and what's actually inside a PC and a tablet. These are my notes in my own words, plus a few things the slides get wrong or leave out.

## 1. Three classes of computer

There's no single official way to sort computers, but the course uses three broad buckets:

| Class | What it is | Examples | Built for |
|---|---|---|---|
| **Supercomputer** | Huge, very expensive machines made of thousands of processors working together | Titan, Frontier, El Capitan | Raw number crunching on enormous data: weather and hurricane prediction, physics simulation, nuclear stockpile checks |
| **Microcomputer** | A **microprocessor** plus *separate* memory chips and support chips on a board | Desktop PC, laptop, servers | General-purpose work at home, in offices and in data centres |
| **Embedded system** | A single chip (**microcontroller**) holding the processor, memory and peripherals all in one | Washing machine, car ECU, smartwatch, router | One fixed job, often cheap and low-power. You don't even notice there's a computer inside |

Two ideas to remember:

- **Supercomputers scale out.** Need more power? Add more processors. Their speed is measured in **FLOPS** (floating-point operations per second).
- **Microprocessor vs microcontroller** is the difference between a microcomputer and an embedded system. A microprocessor needs external RAM and storage around it. A microcontroller has them built in.

> **Honest note: the slides' supercomputer is out of date.** The handout uses **Titan** (Oak Ridge, ~17–27 petaFLOPS), but Titan was switched off in 2019. Today the top machines are **exascale**: over 1,000 petaFLOPS. On the November 2026 TOP500 list, China's **LineShine** is No. 1 at about **2.2 exaFLOPS**, ahead of El Capitan and Frontier. That's roughly 100× Titan. The concept on the slide is still right. Only the example has aged.

## 2. Where it started: war maths

Big progress in computing came during **World War II**, mostly funded by the military to solve **ballistics**: given target speed and course, range, wind and your own ship's motion, where do you aim the gun? Early fire-control computers were **analogue and gear-based**: knobs in, gun motors out. Electronic digital computers came next.

## 3. Harvard vs von Neumann

This is the core of the chapter. Two rival designs came out of that era, and the difference is all about **memory**:

![Harvard architecture: separate code and data memories, each with its own bus to the CPU. Von Neumann architecture: one shared memory and one bus.](/posts/img/harvard-vs-von-neumann.svg)

| | Harvard | von Neumann |
|---|---|---|
| Memory | **Two separate** memories: one for instructions, one for data | **One shared** memory for both |
| Named after | Howard Aiken's relay calculators at Harvard (IBM ASCC / Harvard Mark I) | John von Neumann, who described it in 1945 |
| Speed | Can fetch an instruction **and** read data at the same time | Instruction fetches and data accesses **take turns** on one bus |
| Cost / flexibility | More hardware, fixed split between code and data space | Simpler and cheaper; memory can be used for code or data as needed |

**Why von Neumann won:** memory was *very* expensive early on. One shared memory meant less hardware and no wasted space. That's why most computers since are built on the von Neumann model.

The von Neumann model has four parts: the **CPU**, **memory** (holding both program and data), **input** and **output**.

The big idea hiding in it is the **stored-program concept**: a program is just data sitting in memory. So you can load a new program without rewiring anything. (Chapter 2 builds on this.)

**The trade-off to remember: the "von Neumann bottleneck."** Because the CPU fetches instructions and data over the same path, a fast CPU often sits waiting for memory. Chapter 1's last summary makes the same point: a fast processor with slow memory still runs slowly. Most of what's coming later in the course (cache, pipelines) exists to work around this.

> **Honest note: Harvard didn't lose. It went inside the chip.** Modern CPUs are usually called **"modified Harvard"**. Main memory (your RAM) is shared, von Neumann style. But right next to the core, the **L1 cache is split** into an instruction cache and a data cache, so the CPU can fetch both at once. Many **microcontrollers** (e.g. AVR in an Arduino, many ARM Cortex-M chips) are close to pure Harvard, with program code in flash and data in SRAM on separate buses. So the answer to "which one is used today?" is: **both**.

## 4. ENIAC

In 1943 the US Army funded **J. Presper Eckert and John Mauchly** at the University of Pennsylvania to build **ENIAC**. It was huge: about **30 tons, ~19,000 vacuum tubes, ~1,500 relays and 200 kW of power**, with only about 1.5 kilobits of memory.

> **Honest note: the slides oversimplify ENIAC in three ways.**
> 1. **It wasn't built on the von Neumann design.** ENIAC was programmed by **plugging cables and setting switches**, not by storing the program in memory. Von Neumann joined as a consultant and, in 1945, wrote the *First Draft of a Report on the EDVAC*, which described the stored-program design for ENIAC's **successor**, EDVAC. It's more accurate to say ENIAC's team **led to** the von Neumann architecture than that ENIAC used it. (ENIAC was later modified, around 1948, to run in a stored-program style.)
> 2. **"First digital computer" is debated.** It's usually called the first **programmable, electronic, general-purpose** digital computer. Machines like Colossus (UK) and the Atanasoff–Berry Computer each had some of those features earlier.
> 3. **Small details:** the "C" in ENIAC is usually given as **Computer**, not Calculator. And von Neumann worked at the **Institute for Advanced Study** in Princeton, not Princeton University itself.
>
> None of this changes what you need for the exam. Just know the real story if someone asks.

## 5. Inside a microcomputer

Every microcomputer has **three main parts** joined by a **bus**:

![Microcomputer: processor, main memory, input and output interfaces connected by a system bus of address, data and control lines, plus clock, reset and power supply.](/posts/img/microcomputer-components.svg)

- **Processor (CPU):** does the work.
- **Main memory:** holds instructions *and* data (von Neumann again).
- **I/O interfaces:** connect the outside world: keypad in, display out.
- **The bus:** a set of parallel wires carrying binary signals. It has three groups:
  - **address** lines say *where*
  - **data** lines carry *what*
  - **control** lines say *read or write, and when*

Three supporting parts keep it running:

**Clock.** Most computers are **synchronous**: everything steps in time to a master clock, usually from a quartz crystal. Many different clock speeds are derived from that one clock. Parts close to the CPU core (registers, the ALU) run fastest. External parts (memory, peripherals) run slower. Each instruction takes a **fixed number of clock cycles**, so a higher clock frequency means faster execution.

**Reset.** At power-on, the CPU needs to start from a **known state**. The reset circuit holds the CPU's **active-low** Reset pin low (logic 0 means "reset") for several clock cycles. When it lets go, the CPU starts running its boot-up code from a fixed place. There's usually also a **manual reset** button that restarts the CPU without cutting the power.

**Power supply.** Obvious, but it's on the diagram for a reason.

**The key takeaway:** memory is the critical part, because it holds both code and data, and **memory speed usually limits overall performance**.

## 6. Real hardware: a desktop vs an iPad 2

The same three blocks (CPU, memory, I/O) show up in both, just packaged very differently.

**Desktop PC** (spread out, upgradable):
- **Motherboard** with the CPU
- **DRAM** main memory (the slide says 4–8 GB; today 16–32 GB is normal)
- **GPU** for graphics
- **Hard disk / SSD** for storage
- **Power supply unit**
- **I/O peripherals**: monitor, keyboard, mouse

**iPad 2** (packed tight, battery-powered):
- **LCD display + touchscreen** glass
- Big **lithium-ion polymer battery**: 25 Wh, about 10 hours
- One circuit board holding:
  - the **A5 processor**
  - **NAND flash** (16 GB, used as storage)
  - touchscreen and display controllers
  - a **power management chip**

### The Apple A5: a system-on-a-chip

The A5 is an **SoC (system-on-a-chip)**: CPU, GPU and I/O support on one piece of silicon. Designed by Apple, made by Samsung. Inside:
- a **dual-core ARM Cortex-A9** CPU at **1 GHz**, which can slow itself down to save battery
- a dual-core **PowerVR SGX543MP2** GPU (the slide misspells it "PowerVX")
- **512 MB** of low-power DDR SDRAM

The memory is stacked **on top of** the processor using **package-on-package (PoP)**: two chip packages stacked vertically and joined with tiny solder balls (BGA). Why bother?

| Benefit | Why it matters |
|---|---|
| Saves board space | Thinner, smaller device |
| Very short wires between CPU and memory | Faster signals, less electrical noise |
| Memory tested separately before stacking | Fewer faulty finished chips, and Apple can buy memory from several suppliers |
| Different memory sizes on the same CPU | Easier to build several models |

Notice how this ties back to section 5: PoP is another trick to make **memory faster for the CPU**.

## 7. Chapter 1 in five lines

1. Three classes: **supercomputers** (scale out, measured in FLOPS), **microcomputers** (microprocessor + external chips), **embedded systems** (all-in-one microcontroller).
2. **Harvard** = separate code and data memory. **Von Neumann** = one shared memory. Von Neumann won on cost, but modern CPUs are **modified Harvard** inside.
3. Stored program = programs are just data in memory. The price is the **von Neumann bottleneck**.
4. A microcomputer = **CPU + memory + I/O on a bus** (address/data/control), plus **clock, reset and power**.
5. A desktop and an iPad have the same blocks. The iPad squeezes them into an **SoC with stacked memory (PoP)**.

## Practice questions

Try these before looking at the answers at the bottom.

1. Give one key difference between a **microprocessor** and a **microcontroller**, and say which class of computer each one usually goes into.
2. A microwave oven's control board is a single chip containing the processor, RAM and flash. Which class of computer is it?
3. Draw (or describe) the Harvard and von Neumann architectures. Why did von Neumann become the more popular design?
4. What is the **von Neumann bottleneck**? Name one technique that reduces it.
5. A modern laptop CPU has a split L1 instruction cache and data cache, but one shared main memory. Is it Harvard, von Neumann, or something else?
6. Name the three groups of signals on a system bus and what each one carries.
7. Why does a CPU need reset circuitry? What does "active-low" mean for the reset pin?
8. CPU A runs at 2 GHz. CPU B runs at 3 GHz but is paired with much slower memory. Why might CPU B **not** be faster in practice?
9. Give **three** benefits of package-on-package (PoP) packaging.
10. True or false: "ENIAC stored its programs in memory, like a modern computer." Explain.

---

**Answers**

1. A microprocessor contains only the processing unit and needs external memory and peripheral chips, so it goes in **microcomputers**. A microcontroller has the processor, memory and peripherals on **one chip**, so it goes in **embedded systems**.
2. An **embedded system**, because it's a single-chip microcontroller doing one fixed job.
3. Harvard: separate instruction memory and data memory, each with its own path to the CPU. Von Neumann: one memory, shared by code and data, on one path. Von Neumann won mainly because **memory was expensive**, and one shared memory needed less hardware and wasted no space.
4. Instructions and data share one path to memory, so the CPU often waits for memory instead of computing. **Cache memory** reduces it. Split instruction/data caches and pipelining also help.
5. **Modified Harvard.** It's Harvard-style at the L1 cache and von Neumann-style at main memory.
6. **Address bus:** which memory location or device. **Data bus:** the actual binary data being moved. **Control bus:** read or write, timing and other control signals.
7. So that at power-on (or a manual reset) the CPU starts from a **known state** and runs its boot code from a fixed place. **Active-low** means the reset is triggered when the pin is held at logic **0**, and it must be held low for several clock cycles.
8. Instructions and data come from memory. If memory is slow, the faster CPU spends its extra cycles **waiting**, so overall speed is limited by memory, not the clock.
9. Any three of: saves board space (smaller product); shorter CPU–memory connections (faster signals, less noise); memory can be tested separately before stacking (better yield, multiple suppliers); different memory sizes can be paired with the same CPU (easier inventory).
10. **False.** ENIAC was originally programmed by plugboard wiring and switches. The stored-program design was described by von Neumann in 1945 for its successor, EDVAC. ENIAC was only later modified to run in a stored-program style.

---

## Where Chapter 1 fits: the SC1006 roadmap

I sorted my handouts into teaching-week order. **Weeks 1–7 are only my best guess:** they're based on the dates on last batch's slides, so I'll fix this once this semester's NTULearn schedule is out. Weeks 8–12 come straight from the file names.

| Week | Topics |
|---|---|
| 1 | **Ch 1 Introduction** (this post) · start Ch 2 |
| 2 | Ch 2 Data organisation in memory · Ch 3 Instruction organisation |
| 3 | Ch 4 Addressing modes · Ch 5 Instruction set |
| 4 | Ch 6 Modular programming: subroutines, parameters, the stack |
| 5 | Ch 6 Nested subroutines & recursion |
| 6 | Ch 7 Flow control: IF, AND/OR, branchless code |
| 7 | Ch 7 SWITCH & loops · Ch 8 Instruction encoding & ISA |
| — | *Recess week* |
| 8 | ADC/DAC signal chain · parallel & serial transfer · interrupts vs polling · DMA |
| 9 | Memory: SRAM/DRAM, flash, HDD vs SSD, data centre storage |
| 10 | Cache · virtual memory *(online week)* |
| 11 | Communication & user interface · computer arithmetic |
| 12 | Processor pipeline · arithmetic pitfalls in code |
| 13 | No handout. Probably revision |

Next up: Chapter 2, where the stored-program idea gets real. How numbers, characters, arrays, structs and pointers actually sit in memory.

— Tides
