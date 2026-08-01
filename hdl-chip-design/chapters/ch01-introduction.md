# Chapter 1: Introduction

## Core Idea

HDL design is a hardware-development flow, not software written in a different syntax. Start from a precise specification, partition the system hierarchically, express hardware intent at a suitable abstraction level, simulate it, synthesize it, constrain it, and verify the resulting implementation.

## Frameworks Introduced

- **Top-down design, bottom-up optimization**: define the system and its interfaces first; refine into blocks; optimize each hierarchical block after the architecture is stable.
- **Abstraction ladder**: algorithmic and behavioral descriptions capture function; RTL describes registers and transfers; gate-level models capture the mapped implementation. Move down the ladder only when the next tool or verification step requires it.
- **HDL design flow**: specification -> architecture -> RTL -> simulation -> synthesis -> timing/area/power optimization -> netlist and back-annotated verification.

## Key Concepts

- **ASIC**: fixed-function integrated circuit optimized for a product and technology.
- **FPGA**: programmable fabric whose implementation is constrained by available lookup tables, registers, routing, and dedicated resources.
- **Synthesis**: translation of a synthesizable HDL subset into a technology-mapped circuit.
- **SDF**: Standard Delay Format used to pass timing information between layout, synthesis, and simulation tools.
- **Test harness**: non-synthesizable environment that drives and checks a design under test.

## VHDL and Verilog Trade-offs

| Concern | VHDL | Verilog |
|---|---|---|
| Types | Strong typing and user-defined types | Small built-in set such as `wire` and `reg` |
| Reuse | Packages, procedures, functions, configurations | Modules, parameters, separate files, `include` |
| Structure | Entity/architecture, generate, configuration | Module instantiation and parameters |
| Compilation | Design units can be separately compiled | Compilation order can affect interpretation and simulation |
| Gate-level modeling | General operators and libraries | Strong native gate, UDP, and specify constructs |

Choose based on tool availability, team practice, portability, and the desired modeling level. Do not choose solely on which language looks shorter.

## Mental Models

Think of every RTL statement as a claim about hardware: a missing assignment may mean storage, a clock edge means a register boundary, and a concurrent assignment means an independent combinational path. Keep implementation timing in constraints and technology models rather than scattering arbitrary delays through RTL.

## Anti-patterns

- **Code before specification**: it is easy to synthesize the wrong behavior correctly.
- **Unbounded language extensions**: PLI, vendor primitives, or nonstandard constructs can destroy portability; isolate them at explicit interfaces.
- **Ignoring verification effort**: the book treats synthesizable RTL and its test harness as roughly equal design responsibilities.
- **Thinking only in source code**: a clean-looking model can still infer unwanted latches, long paths, or untestable logic.

## Worked Example

For a new datapath, first identify ports and clock/reset behavior, then choose blocks such as input registers, combinational function, output registers, and test access. Write the hierarchy so that each block can be simulated and synthesized independently. Add input/output timing constraints before judging whether the RTL meets performance.

## Key Takeaways

1. Define function, interfaces, timing, reset, and testability before RTL.
2. Make the HDL hierarchy mirror the intended hardware hierarchy.
3. Keep synthesizable RTL portable and leave technology timing to constraints and cells.
4. Treat the simulator, synthesizer, and test harness as one connected workflow.

## Connects To

- **Chapter 2**: converts the design's timing intent into optimizer constraints.
- **Chapter 3**: provides the language constructs used to express the hierarchy.
- **Chapter 11**: verifies that the model implements the specification.
