# Modeling Patterns

## Complete Combinational Process
**When to use**: muxes, decoders, ALUs, and other logic with no storage.
**How**: include every read input in the event control; assign defaults first; override in `if`/`case`; cover invalid values.
**Trade-offs**: clear and safe, but a long priority chain may hurt timing.

## Clocked Register
**When to use**: ordinary synchronous state.
**How**: use a clock edge, explicit reset policy, and VHDL signal or Verilog non-blocking assignments.
**Trade-offs**: easy timing analysis; adds a cycle of latency.

## Intentional Latch
**When to use**: level-sensitive design with a deliberate enable and supported target cells.
**How**: assign `q` only while enable is active; verify the latch library and timing flow.
**Trade-offs**: permits cycle stealing; complicates timing and verification.

## Three-Block FSM
**When to use**: portable controllers with explicit state, transition, and output logic.
**How**: state register; combinational next-state with default; output logic with default; recover illegal states.
**Trade-offs**: more code, but easier review and tool portability.

## Round-Robin Arbitration
**When to use**: several requesters share one resource.
**How**: store current grant, rotate priority after release or timeout, and add a watchdog.
**Trade-offs**: fairness and bounded service time require state and counter logic.

## Shared Operator Schedule
**When to use**: area matters more than minimum latency.
**How**: register inputs, select operands over cycles, reuse one adder/multiplier, and expose valid/done latency.
**Trade-offs**: lower area, more control and cycles.

## Tri-State Bus Ownership
**When to use**: a shared physical or modeled bus is appropriate.
**How**: drive `Z` when disabled, register enables where skew matters, and assert one-hot ownership.
**Trade-offs**: saves muxing in some technologies; contention is a serious failure mode.

## Generic Width and Tap Model
**When to use**: reusable counters, LFSRs, datapaths, or protocol widths.
**How**: parameterize width and legal values; constrain minimum/maximum values; test representative instantiations.
**Trade-offs**: reuse improves, but invalid parameters need diagnostics.

## Input/Output Timing Contract
**When to use**: a block crosses an interface or clocked boundary.
**How**: define clocks, input arrival, output required time, setup, phase, and external delay in the constraint file.
**Trade-offs**: prevents ambiguous optimization; constraints are technology/tool dependent.

## Independent Reference Harness
**When to use**: verify arithmetic, control, or protocol logic.
**How**: drive vectors, compute expected results independently, compare at the correct latency, and report inputs/time/state on failure.
**Trade-offs**: more verification code, much better bug isolation.

## Modified Hamming EDAC
**When to use**: protect fixed-width data with single-error correction and double-error detection.
**How**: reserve power-of-two positions for parity, form a syndrome, add overall parity, correct only the classified single-bit case.
**Trade-offs**: extra storage and XOR logic in exchange for fault coverage.
