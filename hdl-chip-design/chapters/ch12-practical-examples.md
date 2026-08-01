# Chapter 12: Practical Modeling Examples

## Core Idea

The final examples combine architecture, RTL semantics, synthesis trade-offs, and verification into complete designs. They show how a written requirement becomes a partitioned hardware model rather than a single large expression.

## Examples and Lessons

### 1. Tri-state pipeline for area efficiency

Three 8-bit buses arrive in consecutive cycles and must produce three pairwise sums on one 9-bit output. The design registers inputs, controls a shared tri-state bus, delays one operand, and reuses one adder. Area is prioritized over latency; the first result arrives after a four-cycle pipeline delay. The control path keeps the bus driven and enables mutually exclusive owners.

### 2. Digital alarm clock

The design separates current time from alarm time. A one-second clock updates seconds, minutes, hours, and AM/PM; load controls set the time or alarm; reset starts at `00:00:00` and raises a flashing indication. A comparison of current time and stored alarm time activates the alarm, which clears when disabled or after the defined timeout. The example emphasizes bounded integer ranges, enumerated VHDL types, complete sequential assignments, and decomposition into clocked and comparison logic.

### 3. Three-way round-robin arbiter

Three processors share a synchronous RAM. An FSM cycles through `Idle`, `Grant_A`, `Grant_B`, and `Grant_C`, rotating priority so a continuous requester cannot starve others. A watchdog counter limits ownership to a programmable number of cycles, defaulting to 64 when no value is set. Separate registered enables drive address and data tri-state buffers to reduce skew.

### 4. Greatest Common Divisor

The Euclidean algorithm repeatedly replaces the larger operand with the remainder until the second operand is zero. The book first models the algorithm for simulation, then creates RTL with `Clock`, reset, load, holding registers, iterative control, `Done`, and result output. This is the pattern for turning an unbounded software loop into a bounded, clocked hardware transaction.

### 5. Error Detection and Correction

For 16-bit data, modified Hamming coding stores 6 parity bits with the data as a 22-bit memory word. Five parity bits form a syndrome that identifies a single erroneous position; an extra overall parity bit distinguishes no error, correctable single-bit error, double-bit error, and an overall-parity-bit error. The model partitions data direction control, parity generation, syndrome generation, correction, and status reporting.

## Mental Models

- **Area-critical pipeline**: reuse an operator, then pipeline the control and data so throughput is preserved.
- **Arbiter**: fairness is a state-transition property plus a bounded ownership timer.
- **Algorithm-to-RTL**: every software variable becomes a register, every loop iteration becomes a clocked transition, and completion becomes an explicit signal.
- **ECC/EDAC**: parity generation, syndrome decoding, correction, and status are separate combinational responsibilities.

## Anti-patterns

- **One giant process for the whole system**: hides interfaces and makes timing/verification unclear.
- **Resource sharing without a schedule**: operands arrive at the wrong cycle or overwrite each other.
- **No timeout or fairness rule in arbitration**: a requester can be locked out indefinitely.
- **Treating an algorithmic model as synthesizable RTL**: file I/O, unbounded loops, and software control must be replaced with hardware state.

## Key Takeaways

1. Start each example with storage, control, datapath, and interface requirements.
2. Use explicit valid, load, done, reset, and ownership signals.
3. Reuse hardware only when the schedule and latency are documented.
4. Test both normal and fault/illegal conditions.

## Connects To

- **Chapter 7**: counters and clocked holding registers implement the examples.
- **Chapter 8**: the arbiter is an FSM with a watchdog.
- **Chapter 10**: tri-state enables implement shared buses.
- **Chapter 11**: file-driven and reference-based harnesses verify the completed blocks.
