# Chapter 9: Circuit Functions Modeled Combinationally or Sequentially

## Core Idea

Many datapath functions have both combinational and sequential implementations. The design choice is a deliberate trade-off: combinational logic gives low latency but consumes area and timing margin; sequential logic reuses hardware over multiple cycles and needs storage and control.

## Shifters

A combinational shifter uses multiplexers and can shift by any selected amount in one operation. A sequential shifter loads a register and shifts over clock cycles, reducing area at the cost of latency and a completion protocol. Use `case` tables for readable shift modes, including no shift, left/right shifts, serial input/output, and zero-fill behavior. Define arithmetic sign extension separately from logical zero-fill.

## Adders and Subtractors

Ripple-carry adders are simple and compact but have carry propagation delay. Carry-look-ahead structures reduce delay at the cost of more logic. A subtractor can use two's complement: invert the subtrahend and add one. Combine adder/subtractor control with explicit carry-in and signedness. Use width extension before arithmetic so the carry or borrow is not accidentally discarded.

## Multipliers

A combinational shift-and-add multiplier builds all partial products and adds them in one operation. A sequential multiplier reuses an adder and shifts operands across cycles. Booth's algorithm reduces work for signed multiplication and is useful in a parameterized sequential architecture. Select the architecture from throughput, clock period, area, and operand width.

## Dividers

Combinational division can be fast for small fixed widths but can become large. A sequential divider iterates over quotient/remainder decisions and exposes a `Done` or valid signal. Define divide-by-zero behavior, signedness, quotient width, and iteration count.

## Mental Models

| Need | Prefer | Cost |
|---|---|---|
| One-cycle response and modest width | Combinational datapath | Area and critical path |
| Low area and relaxed throughput | Sequential reused operator | Registers, control, latency |
| Predictable physical timing | Pipelined or staged architecture | Additional latency and state |

## Anti-patterns

- **Choosing an algorithm without a timing/area budget**: functional correctness does not imply implementability.
- **Dropping carry or sign bits**: width errors change arithmetic at the boundaries.
- **No valid/done protocol for sequential functions**: consumers sample incomplete data.
- **Assuming a source mux or adder shape survives synthesis**: inspect mapped logic and timing.

## Worked Example

The source compares combinational and sequential shifters, adders, multipliers, and dividers. The sequential GCD example in Chapter 12 makes the trade-off explicit: inputs load into holding registers, the Euclidean iteration runs over clock cycles, and `Done` marks a valid result. The same algorithmic function therefore becomes a reusable hardware block rather than an unbounded combinational path.

## Key Takeaways

1. Select architecture from latency, throughput, area, and timing together.
2. Make width, sign extension, carry, divide-by-zero, and completion behavior explicit.
3. Use sequential implementations when hardware reuse outweighs added cycles.
4. Verify the post-synthesis critical path, not only the RTL expression.

## Connects To

- **Chapter 2**: arithmetic depth consumes the internal timing budget.
- **Chapter 6**: combinational building blocks and selection logic.
- **Chapter 12**: resource sharing and the RTL GCD architecture.
