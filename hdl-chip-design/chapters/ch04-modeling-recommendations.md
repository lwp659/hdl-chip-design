# Chapter 4: Design and Modeling Recommendations, Issues and Techniques

## Core Idea

Most RTL failures come from a small set of predictable mismatches between simulation, synthesis, and the intended hardware. Complete event lists, complete assignments, explicit types, stable coding conventions, and early testability decisions prevent these failures.

## Design Rules

- Use top-down architecture and bottom-up block optimization.
- Define functionality, interfaces, timing, and reset behavior before coding.
- Prefer global clocks and resets where the system allows it.
- Plan scan, boundary scan, BIST, controllability, and observability early. A fast synthesis flow can otherwise create a large untestable circuit.
- Keep models generic and reusable; parameterize bit widths.
- Use meaningful names, active-low suffixes such as `_n`, and comments that explain intent.
- Keep timing annotations at interface boundaries and in technology/timing data.

## Simulation Accuracy

The VHDL process sensitivity list and the Verilog `always` event list must include every signal read by combinational logic. An incomplete list can make RTL simulation stale even though synthesis derives the intended logic. For edge detection, prefer `rising_edge` and `falling_edge` where supported; use `'event` only with suitable two-valued objects and be careful with multi-valued `std_logic` transitions.

Use fewer, purposeful processes when simulation speed matters. Too many small processes create scheduling overhead. Do not use a VHDL block statement as an RTL substitute for a process when it adds no hardware value.

## Synthesis Safety

Assign combinational outputs on every path. A default assignment before `if`, `case`, or a loop is usually the clearest protection against latch inference. In Verilog, include `default` in a `case`; in VHDL, use `others` where required and assign outputs in every branch. Assign loop-carried objects before the loop when they represent combinational results.

VHDL `case` is often clearer and less priority-oriented than a long `if/elsif` chain. Do not use unbounded integer types when a bounded range or explicit vector width describes the hardware. Use `std_logic`, `signed`, and `unsigned` consistently with the standard IEEE packages.

## Delta Cycles and Procedural Assignment

Signals schedule updates and can create extra simulation cycles or registers when intermediate values are read before they update. Variables update immediately within a process. In Verilog, blocking assignments behave like immediate variables; non-blocking assignments model simultaneous clocked updates. In a clocked loop, a non-blocking assignment infers the intended shift-register stages independent of loop direction; blocking assignments can change which old values are read and therefore change the inferred structure.

## Anti-patterns

- **Incomplete sensitivity/event list**: simulation and synthesized netlist disagree.
- **Missing default output**: an accidental latch appears in a supposedly combinational block.
- **Mixed assignment semantics without a reason**: readers cannot tell whether a value is state or an intermediate.
- **Unbounded integers and hidden width conversion**: unnecessary logic or silent data loss.
- **Repeated logic in conditional branches**: slower simulation and less maintainable RTL.
- **Asynchronous feedback or race conditions**: difficult timing and poor testability.

## Key Takeaways

1. Write the default combinational result first, then override it.
2. Make sensitivity lists, event controls, resets, and widths reviewable.
3. Choose signal/variable or non-blocking/blocking semantics intentionally.
4. Design for power and testability before synthesis, not after the netlist is large.

## Connects To

- **Chapter 3**: explains the language semantics behind these issues.
- **Chapter 6**: applies completeness rules to combinational circuits.
- **Chapter 7**: shows how incomplete assignments infer latches.
- **Chapter 11**: catches simulation mismatches with a test harness.
