# Chapter 8: Modeling Finite State Machines

## Core Idea

An FSM is a current-state register plus next-state logic and, when needed, output logic. Design the state diagram and illegal-state behavior first; then choose a portable coding structure and an encoding appropriate to area, speed, switching, and reset constraints.

## Three Conceptual Blocks

1. **Current-state register**: sequential storage updated by the active clock edge.
2. **Next-state logic**: combinational function of current state and inputs.
3. **Output logic**: combinational Moore/Mealy logic or optional registered output logic.

The next-state and output blocks must assign defaults before a `case` or explicitly cover every branch. Use VHDL `others` and Verilog `default` to recover from unused binary states.

## Reset and Fail-Safe Behavior

An asynchronous reset initializes state before normal clocked operation and can reduce the need to decode unused states. With no reset or only a synchronous reset, physical flip-flops may power up in any binary state. Decode all possible values and route unused states to a known safe state. The area cost of this recovery logic should be measured against the reset implementation.

## State Encoding

| Encoding | Main property | Typical trade-off |
|---|---|---|
| Sequential | Compact binary numbering | Few flip-flops; possibly more decode logic |
| Gray | One bit changes between adjacent states | Useful when transition glitches matter |
| Johnson | Shift-like sequence with unused states | Simple transitions; needs careful recovery |
| One-hot | One flip-flop per state | More registers, often simple/fast next-state logic |
| Custom | Designer-selected assignments | Can target a known physical constraint |
| Synthesis-selected | Tool chooses encoding | Requires tool directives and inspection |

Use one encoding consistently and verify the synthesized encoding if downstream logic or debug depends on it.

## Mealy and Moore Outputs

A Mealy output depends on current state and primary inputs, so it can respond quickly but may glitch with input changes. A Moore output depends only on current state and is easier to reason about at a state boundary, but may require an extra state or register for latency. A combined FSM can use both.

## Sequential Logic Inside an FSM

Next-state and output logic are conceptually combinational, but the implementation may include additional registers or accumulated flags. Use this only when the required behavior needs memory, and name those registers separately. Otherwise, an omitted branch silently creates an unwanted latch.

## Anti-patterns

- **State transitions coded without a default**: invalid states or unlisted inputs retain stale values.
- **Reset behavior left to simulation initialization**: hardware power-up is not guaranteed.
- **Encoding chosen by habit**: area, timing, and switching needs differ by design.
- **Unregistered Mealy output on an asynchronous input**: glitch-prone interface behavior.

## Worked Example

For a three-state controller, define `IDLE`, `GRANT_A`, and `GRANT_B`, assign a safe default next state of `IDLE`, then override transitions in a `case`. Store state on the clock edge. Derive Moore grant outputs from state; derive a Mealy acknowledge only when the request and state jointly authorize it. Add a default branch that returns to `IDLE`.

## Key Takeaways

1. Design the state table and illegal-state policy before writing HDL.
2. Keep current state, next state, and outputs conceptually separate.
3. Choose Mealy/Moore and encoding from interface and implementation requirements.
4. Default every next-state and output signal.

## Connects To

- **Chapter 7**: state storage is ordinary synchronous logic.
- **Chapter 10**: FSM-controlled enables must avoid bus contention.
- **Chapter 12**: the round-robin arbiter is an applied FSM with a watchdog.
