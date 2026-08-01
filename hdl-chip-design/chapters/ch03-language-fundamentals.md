# Chapter 3: Language Fundamentals

## Core Idea

Good HDL starts with a correct mapping between language structure and hardware structure. Partition the design into entities or modules, understand which statements are concurrent or sequential, and choose data objects and operators with width, type, and scheduling behavior in mind.

## VHDL Design Units

- **Entity declaration**: interface ports and generics.
- **Architecture body**: one implementation of the entity; multiple architectures can represent RTL, gate-level, or alternative implementations.
- **Configuration declaration**: binds entities to architecture bodies across a hierarchy.
- **Package declaration**: shared types, constants, and subprogram declarations.
- **Package body**: bodies of package functions and procedures.

Verilog uses a module as the design unit. The module contains the interface and implementation. Parameters and `include` files provide reuse, but there is no direct package/configuration equivalent in the language described by the book.

## Concurrent and Sequential Statements

Concurrent statements model independent hardware activity. In VHDL, outside a process, signal assignments, blocks, and procedure calls are concurrent; a process itself is concurrent but contains sequential statements. In Verilog, continuous assignments and `always` blocks are concurrent; procedural statements inside an `always` block execute in sequence.

Use the distinction to answer: what hardware is independent, what is state, and what order matters only for simulation scheduling?

## Data Types and Objects

VHDL supports strong and user-defined types, enumerations, arrays, records, `std_logic`, `signed`, and `unsigned`. Standardize on `IEEE.STD_LOGIC_1164` and `IEEE.NUMERIC_STD` for common RTL. Avoid unconstrained or unbounded choices that make synthesis infer more hardware than intended. Explicitly convert between incompatible types.

Verilog commonly uses nets such as `wire` for connections and `reg` for procedural variables. Width and signedness mismatches may be silently padded, truncated, or optimized, so review them explicitly.

## Scheduling Rules

- VHDL signal assignment (`<=`) schedules a new value; a variable assignment (`:=`) updates immediately.
- Verilog non-blocking assignment (`<=`) schedules updates together and is the normal clocked-state idiom.
- Verilog blocking assignment (`=`) updates immediately and is useful for combinational intermediates when the coding style is consistent.

Do not mix these rules casually. Two sequential signal or non-blocking assignments can describe successive registers; an intermediate variable or blocking assignment can describe combinational calculation within one clocked process.

## Operators and Subprograms

Expressions contain operands and operators for arithmetic, logical, relational, equality, concatenation, slicing, indexing, and conditional selection. VHDL overloading is powerful but can hide type ambiguity; resolve it with explicit types and conversions. Use VHDL procedures/functions and Verilog tasks/functions to reuse behavior, while keeping synthesis restrictions visible.

## Anti-patterns

- **Treating VHDL and Verilog as text substitutions**: their type and scheduling rules differ.
- **Implicit width conversion**: especially dangerous in Verilog arithmetic and comparisons.
- **Using unsynthesizable constructs in RTL**: initial blocks, arbitrary waits, and simulator-only features belong in a harness unless the target tool explicitly supports them.
- **Overly large entities**: a single monolithic unit makes synthesis, simulation, and reuse harder.

## Key Takeaways

1. Put interface, structure, and shared declarations in the language's intended constructs.
2. Separate concurrent hardware from sequential procedural flow.
3. Make widths, signedness, and type conversions explicit.
4. Use signal/non-blocking assignments for state and variable/blocking assignments for immediate intermediates.

## Connects To

- **Chapter 4**: applies scheduling and type rules to simulation/synthesis pitfalls.
- **Chapter 5**: uses entities, modules, packages, and generics to build hierarchy.
- **Appendices**: provide language construct and standard-package reference material.
