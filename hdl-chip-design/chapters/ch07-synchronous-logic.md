# Chapter 7: Modeling Synchronous Logic Circuits

## Core Idea

Synchronous elements hold state. The book focuses on level-sensitive D latches, edge-triggered D flip-flops, linear feedback shift registers, counters, and clock dividers. The model must make enable, edge, reset, and legal state behavior unambiguous.

## Latches and Flip-Flops

A latch is transparent while enabled and holds its last value when disabled. Latches can enable cycle stealing in phased designs, but their timing analysis is more complex and some FPGA libraries do not contain native latches. A flip-flop samples data on a clock edge and is usually easier to constrain and verify.

Intentional latch template:

```vhdl
process (en, d)
begin
  if en = '1' then
    q <= d;
  end if;
end process;
```

Edge-triggered template:

```vhdl
process (clock)
begin
  if rising_edge(clock) then
    q <= d;
  end if;
end process;
```

The equivalent Verilog flip-flop uses `always @(posedge clock)` and a non-blocking assignment. Add asynchronous preset/clear in the sensitivity list and synchronous reset inside the clocked branch according to the target cell.

## Latch Inference

If an output is not assigned along some path of an `if` or `case`, it retains its previous value and a latch is inferred. This may be intentional, but it is a common error. In Verilog, a missing `default` can infer a latch because four-state values are not fully covered. In VHDL, `others` satisfies case coverage but each output still needs a value on every path.

## LFSRs

An LFSR uses XOR or XNOR feedback taps to generate a deterministic pseudo-random sequence. The tap polynomial controls the period. Avoid the prohibited all-zero or all-one state as appropriate, define reset, and verify that the sequence does not get stuck. Generic width and tap parameters make the model reusable.

## Counters and Clock Dividers

Define the terminal count, wrap value, reset value, enable, and whether the output is a pulse or a divided clock. Synchronous counters are easier to time than ripple counters. Ripple counters can reduce some logic but create generated-clock and skew concerns. The source examples include up/down counters and divide-by-13 and divide-by-16 constructions.

## Anti-patterns

- **Accidental latch in a flip-flop block**: missing assignment or incorrect reset structure.
- **Using simulator-only `wait` or Verilog `wait` for portable synthesis**: target support is limited.
- **Mixing blocking and non-blocking assignments in clocked state**: creates scheduling and hardware ambiguity.
- **No illegal-state policy for an LFSR or counter**: the circuit can remain stuck after upset or power-up.

## Key Takeaways

1. Choose latch versus flip-flop from timing architecture, not convenience.
2. Make reset polarity, synchrony, and enable semantics explicit.
3. A missing assignment is storage; check every branch.
4. Prove the sequence and recovery behavior of LFSRs, counters, and dividers.

## Connects To

- **Chapter 4**: signal/variable and blocking/non-blocking scheduling determines inferred stages.
- **Chapter 8**: FSM state registers use the same reset and clocking discipline.
- **Chapter 12**: the alarm clock and arbiter apply counters and synchronous control.
