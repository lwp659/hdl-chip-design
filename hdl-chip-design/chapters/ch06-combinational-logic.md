# Chapter 6: Modeling Combinational Logic Circuits

## Core Idea

Combinational RTL maps current inputs to current outputs. The central discipline is to define every output for every input condition, then use readable structure and constraints to guide synthesis without over-specifying gates.

## Frameworks Introduced

- **Equation modeling**: use concurrent assignments or a combinational process/`always` block for Boolean and arithmetic equations.
- **Structure by parentheses**: grouping an expression can reduce the longest adder or logic path and make synthesis faster, although the optimizer may still restructure it.
- **Selection structures**: muxes, encoders, decoders, comparators, and ALUs are most maintainable when their choice table is visible in `case` or clearly nested conditional logic.

## Common Circuits

- **Multiplexer**: select one of `2^n` inputs with `n` select bits. A `case` statement is usually shorter and clearer than a long priority chain; explicit macro instantiation is needed only when a technology-specific mux cell is required.
- **Encoder**: maps an asserted input to a binary code. Define the behavior for zero, multiple assertions, and priority explicitly.
- **Priority encoder**: checks conditions in priority order; use it when first-match behavior is intended, and account for the resulting critical path.
- **Decoder**: produces one-hot or selected outputs. Include enable behavior and default values.
- **Comparator**: compare equal, greater, or less values with explicit width and signedness.
- **ALU**: combine arithmetic and logical functions behind a controlled selection structure.

## Safe RTL Pattern

```vhdl
process (sel, a, b, c, d)
begin
  y <= (others => '0');
  case sel is
    when "00" => y <= a;
    when "01" => y <= b;
    when "10" => y <= c;
    when "11" => y <= d;
    when others => null;
  end case;
end process;
```

The default assignment makes the combinational intent explicit. In Verilog, use an equivalent `always @*` block with a default `y` and a `case` with `default`.

## Mental Models

An `if/elsif` chain normally implies priority. A `case` communicates mutually exclusive selection, but the exact mapping remains tool- and coding-style-dependent. If timing matters, inspect the synthesized path rather than assuming the source shape is preserved.

## Anti-patterns

- **Output not assigned on a branch**: infers a latch.
- **Incomplete sensitivity list**: simulation misses input changes.
- **Implicit signed/unsigned conversion**: comparator and arithmetic results become misleading.
- **Overly fine gate-level code**: limits synthesis optimization.
- **Long priority chain used as parallel selection**: creates unnecessary delay.

## Worked Example

The source models the same 2:1 and 4:1 mux with selected assignments, conditional assignments, nested `if`, and `case`. The circuits are functionally equivalent; choose the form that makes priority, defaults, and portability obvious. For wide adders, use parentheses to balance the structure when the timing budget favors a tree over left-to-right evaluation.

## Key Takeaways

1. Assign defaults before combinational conditionals.
2. Use `case` when a choice table is the natural specification.
3. State priority, invalid input, enable, and signedness behavior explicitly.
4. Verify the mapped path; source syntax is not the final circuit.

## Connects To

- **Chapter 2**: combinational depth consumes the timing budget.
- **Chapter 4**: lists completeness and simulation-accuracy rules.
- **Chapter 9**: extends combinational modeling to shifters and arithmetic.
