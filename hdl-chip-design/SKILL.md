---
name: hdl-chip-design
description: "Practical HDL design knowledge from Douglas J. Smith's HDL Chip Design. Use when designing, reviewing, synthesizing, simulating, or verifying ASIC and FPGA RTL in VHDL or Verilog, especially for timing constraints, combinational and synchronous logic, FSMs, tri-state buses, and test harnesses."
---

<!-- argument-hint: [topic, framework, circuit, or chapter number] -->

# HDL Chip Design
**Author**: Douglas J. Smith | **Pages**: 416 | **Chapters**: 12 | **Generated**: 2026-07-31

This skill distills *HDL Chip Design: A Practical Guide for Designing, Synthesizing and Simulating ASICs and FPGAs using VHDL or Verilog*. The source was extracted with `pdftotext`; Docling was installed but could not complete the PDF because of a Windows `std::bad_alloc` at page 13. Treat code examples as source-informed patterns and verify syntax against the target tool and language revision.

## How to Use This Skill

- Ask for the core design rule or a decision such as "latch or flip-flop?".
- Ask about a topic such as `sensitivity lists`, `blocking assignments`, `FSM encoding`, `timing constraints`, or `EDAC`.
- Ask for `ch06` to study combinational logic, or `ch08` for finite-state machines.
- Ask for a design review and provide the RTL; apply the relevant checklist, then inspect the chapter file for details.

## Core Frameworks and Mental Models

### 1. Specify first, then partition

Define interfaces, functionality, timing, reset behavior, testability, and power requirements before writing RTL. Use a top-down design and modeling process, then optimize bottom-up by hierarchical block. Partition the design into natural entities; the book uses roughly 2,000-5,000 equivalent gates as a useful synthesis block size, not as a universal law. Make the HDL hierarchy reflect the intended hardware hierarchy.

### 2. Separate intent from implementation detail

Think in the target hardware: combinational paths, storage elements, clock domains, enables, and resource sharing. Keep timing delays out of ordinary synthesizable RTL except at genuine interface boundaries; technology cells and timing constraints should describe implementation timing. Use behavioral or RTL constructs only when the synthesis subset gives predictable hardware.

### 3. Build a timing contract

For every synchronous path, relate external arrival time, internal maximum delay, clock edge, setup time, and required output time. A useful model is:

`max_delay(internal) = required_time(destination) - real_arrival_time(source)`

For a register-to-register path, the available delay is approximately clock period minus setup time and all external delays. An input arrival constraint without a destination required-time constraint may leave the optimizer unable to constrain the internal path. Constrain clocks, inputs, and outputs together.

### 4. Completeness determines combinational logic

In a combinational process or `always` block, assign every output on every path. The safest pattern is to assign defaults at the top, then override them in `if` or `case` branches. A missing assignment describes state retention and therefore infers a latch. In a `case`, use VHDL `others` and Verilog `default` as defensive coverage, especially for unknown or illegal values.

### 5. Simulation scheduling is part of the design

VHDL signals and Verilog non-blocking assignments schedule updates; VHDL variables and Verilog blocking assignments update immediately within the procedural flow. This changes delta cycles, the number of inferred registers, and simulation behavior. Use variables or blocking assignments for intermediate values that must be consumed immediately; use signals or non-blocking assignments for clocked state and pipeline stages.

### 6. Choose language constructs deliberately

VHDL gives strong typing, packages, configurations, generics, and generate statements. Verilog gives simple `wire`/`reg` modeling, concise structural syntax, parameters, and strong gate-level constructs. Neither language removes the need to reason about hardware. VHDL type discipline can expose width errors; Verilog requires the designer to police widths, signedness, and padding explicitly.

### 7. Treat sequential logic as a contract

Use a latch only when level-sensitive storage and its timing model are intentional. Use edge-triggered flip-flops for ordinary synchronous RTL. Make reset polarity and synchrony explicit. For counters, LFSRs, and clock dividers, define the legal sequence, terminal condition, initial state, and behavior after an illegal state.

### 8. FSMs have three conceptual blocks

Model current-state storage, combinational next-state logic, and optional output logic as separate concerns even when the code combines them. Choose Mealy outputs for input-dependent response and Moore outputs for state-dependent, more stable response. Select state encoding according to area, speed, switching, and reset requirements; sequential, Gray, Johnson, one-hot, custom, and synthesis-selected encodings have different costs.

### 9. Trade area, latency, and timing explicitly

Combinational shifters, multipliers, and dividers finish in one operation but consume area and may create long paths. Sequential versions reuse hardware over multiple cycles and require registers, control, and a completion signal. Parentheses can guide coarse combinational structure, while synthesis optimization can still restructure the result. Resource sharing is useful when throughput permits it.

### 10. Verification is a first-class design activity

Use a test harness to generate stimulus, provide a reference result, compare actual and expected outputs, and report failures. Assertions, file-driven vectors, clock generators, configurations, and simulator system tasks belong in the non-synthesizable harness. Verify both RTL and, where appropriate, the synthesized or gate-level model so that test insertion, timing, and synthesis do not change intended behavior.

## Chapter Index

| # | Chapter | Key topics |
|---|---|---|
| [ch01](chapters/ch01-introduction.md) | Introduction | ASIC/FPGA flow, abstraction, VHDL vs Verilog |
| [ch02](chapters/ch02-synthesis-constraints.md) | Synthesis Constraints and Optimization | clocks, arrival/required time, max delay |
| [ch03](chapters/ch03-language-fundamentals.md) | Language Fundamentals | entities, types, statements, operators |
| [ch04](chapters/ch04-modeling-recommendations.md) | Design and Modeling Recommendations | simulation accuracy, synthesis pitfalls |
| [ch05](chapters/ch05-structuring-a-design.md) | Structuring a Design | hierarchy, generate, packages, subprograms |
| [ch06](chapters/ch06-combinational-logic.md) | Modeling Combinational Logic | muxes, encoders, decoders, ALUs |
| [ch07](chapters/ch07-synchronous-logic.md) | Modeling Synchronous Logic | latches, flip-flops, LFSRs, counters |
| [ch08](chapters/ch08-finite-state-machines.md) | Modeling Finite State Machines | encoding, reset, Mealy/Moore |
| [ch09](chapters/ch09-circuit-functions.md) | Circuit Functions | shifters, arithmetic, multipliers, dividers |
| [ch10](chapters/ch10-tri-state-buffers.md) | Tri-State Buffers | `Z`, bus enables, shared resources |
| [ch11](chapters/ch11-test-harnesses.md) | Test Harnesses | stimulus, reference models, assertions |
| [ch12](chapters/ch12-practical-examples.md) | Practical Modeling Examples | pipeline, alarm, arbiter, GCD, EDAC |

## Topic Index

- **ALU** -> [ch06](chapters/ch06-combinational-logic.md)
- **arrival time / required time** -> [ch02](chapters/ch02-synthesis-constraints.md)
- **blocking vs non-blocking** -> [ch03](chapters/ch03-language-fundamentals.md), [ch04](chapters/ch04-modeling-recommendations.md)
- **clock divider** -> [ch07](chapters/ch07-synchronous-logic.md)
- **combinational completeness** -> [ch04](chapters/ch04-modeling-recommendations.md), [ch06](chapters/ch06-combinational-logic.md)
- **EDAC / Hamming code** -> [ch12](chapters/ch12-practical-examples.md)
- **entity / architecture / module** -> [ch03](chapters/ch03-language-fundamentals.md), [ch05](chapters/ch05-structuring-a-design.md)
- **FSM** -> [ch08](chapters/ch08-finite-state-machines.md)
- **latch inference** -> [ch04](chapters/ch04-modeling-recommendations.md), [ch07](chapters/ch07-synchronous-logic.md)
- **LFSR** -> [ch07](chapters/ch07-synchronous-logic.md)
- **Mealy / Moore** -> [ch08](chapters/ch08-finite-state-machines.md)
- **multiplexer / decoder / encoder** -> [ch06](chapters/ch06-combinational-logic.md)
- **resource sharing** -> [ch09](chapters/ch09-circuit-functions.md), [ch12](chapters/ch12-practical-examples.md)
- **sensitivity list / event list** -> [ch04](chapters/ch04-modeling-recommendations.md)
- **test harness** -> [ch11](chapters/ch11-test-harnesses.md)
- **tri-state bus** -> [ch10](chapters/ch10-tri-state-buffers.md), [ch12](chapters/ch12-practical-examples.md)
- **VHDL packages / generics** -> [ch03](chapters/ch03-language-fundamentals.md), [ch05](chapters/ch05-structuring-a-design.md)

## Supporting Files

- [glossary.md](glossary.md) - compact definitions and chapter references
- [patterns.md](patterns.md) - reusable modeling and verification patterns
- [cheatsheet.md](cheatsheet.md) - decision rules and review checklist

## Scope and Limits

This skill covers the source book's design guidance and examples. It does not replace the VHDL or Verilog language reference, the synthesis tool manual, the target technology library, or CDC/STA signoff methodology. Validate generated RTL with the exact simulator, synthesizer, device family, and coding standard used by the project.
