# HDL Chip Design Cheatsheet

## Before Coding

| Ask | Decision |
|---|---|
| What is the interface contract? | Define ports, clocks, resets, valid/load/done, widths, signedness. |
| What is the architecture? | Partition into meaningful blocks; target roughly 2,000-5,000 equivalent gates per block as a starting point. |
| What must be tested? | Plan scan/BIST/observability and a reference-based harness early. |

## Combinational Review

- Every output gets a default or assignment on every path.
- Every read input appears in VHDL sensitivity or Verilog event control.
- `if/elsif` means priority unless proven otherwise; use `case` for a choice table.
- Add `others`/`default` for invalid and four-state conditions.
- Check widths, signedness, carry, truncation, and extension.

## Sequential Review

- Latch intended? Verify target library, enable level, and timing method.
- Flip-flop intended? Use an edge event and a clear reset policy.
- Clocked VHDL: signals schedule; variables update immediately.
- Clocked Verilog: non-blocking for state; blocking only for deliberate intermediates.
- Counter/LFSR/FSM: specify reset, legal sequence, terminal condition, and illegal-state recovery.

## Timing Contract

```text
max internal delay = required destination time - real source arrival time
register path budget ~= clock period - setup - external delays
```

Constrain clocks, inputs, and outputs together. Add clock phase and external logic; do not expect RTL `after` delays to constrain synthesis.

## FSM Choices

| Situation | Starting choice |
|---|---|
| Stable state-based output | Moore |
| Fast input-dependent response | Mealy, preferably registered at a risky boundary |
| Few states, compact registers | Sequential encoding |
| Glitch/transition concern | Gray or Johnson, with recovery |
| FPGA speed and simple decode | Often one-hot, verify resource cost |
| Unknown best encoding | Synthesis-selected, then inspect the result |

## Shared Bus

- Disabled driver is `Z`, not zero.
- Reset all enables to a safe state.
- Assert at most one owner.
- Test idle, handoff, contention, and unknown control.
- Confirm whether the target technology has internal tri-state resources.

## Verification Minimum

- Reset and startup.
- All legal control combinations and boundary values.
- Illegal state/value recovery.
- Sequential latency and valid/done alignment.
- Arithmetic carry, sign, overflow, zero, and divide-by-zero policy.
- Compare against an independent reference model.
- Run RTL and post-synthesis/gate-level checks when the flow requires it.
