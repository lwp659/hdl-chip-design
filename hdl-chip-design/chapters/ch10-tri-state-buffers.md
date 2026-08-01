# Chapter 10: Tri-State Buffers

## Core Idea

A tri-state driver places data on a shared bus when enabled and otherwise drives high impedance (`Z`). Correctness depends on mutually exclusive enables, a defined idle policy, and a clear distinction between bus sharing and ordinary multiplexing.

## Basic Pattern

```vhdl
bus <= data_a when en_a = '1' else (others => 'Z');
```

```verilog
assign bus = en_a ? data_a : 8'bz;
```

For multiple drivers, each driver must use `Z` when disabled and the control logic must guarantee that at most one driver is active. A bus with no active driver is undriven; define whether that is legal or whether a default driver is required.

## Design Guidance

- Generate enables from registers when skew matters.
- Use weak drivers where the target technology and bus architecture require them.
- Separate address, data, and read/write enables when loading or skew would otherwise be excessive.
- Pipeline arriving data before the bus if the source is late in the cycle.
- Verify contention and high-impedance behavior explicitly in simulation.

Tri-state modeling may map differently in ASIC and FPGA technologies. Some FPGA fabrics implement internal shared buses as multiplexers rather than physical tri-state wires. Confirm the target library and synthesis result before depending on internal `Z` behavior.

## Mental Models

Use a tri-state bus when sharing a physical or modeled connection is more valuable than a wide multiplexer and the arbitration contract is strong. Use a multiplexer when the target has no internal tri-state resource or when mutually exclusive selection should be structurally obvious.

## Anti-patterns

- **Two enables high at once**: bus contention and possible damage in physical hardware.
- **No reset value for enables**: an unknown driver can corrupt startup behavior.
- **Unregistered control with tight skew**: data and enable may not align.
- **Assuming `Z` is a storage value**: high impedance is a driver state, not memory.

## Worked Example

The book's area-efficiency pipeline receives three 8-bit buses in consecutive cycles and produces `(A+B)`, `(B+C)`, and `(C+A)` on one 9-bit output. It registers the inputs, uses a controlled tri-state bus and a delayed copy as adder operands, and shares one adder. The first valid result appears after four clock cycles; timing is relaxed while area is critical.

## Key Takeaways

1. `Z` must be driven by every disabled tri-state source.
2. Arbitration and reset are part of the bus specification.
3. Register enables when skew or contention risk matters.
4. Check the target technology before using internal tri-state buses.

## Connects To

- **Chapter 8**: FSMs often generate bus ownership enables.
- **Chapter 11**: test harnesses must check contention and idle behavior.
- **Chapter 12**: applies tri-state sharing to a pipeline and an arbiter.
