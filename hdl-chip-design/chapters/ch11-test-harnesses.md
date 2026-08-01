# Chapter 11: Test Harnesses

## Core Idea

A test harness should make the design's behavior observable and repeatable: instantiate the design under test, generate clocks and stimulus, compute or load expected results, compare outputs, and report failures. Harness code can use the full simulation language and should not be constrained to the synthesizable subset.

## Harness Components

- **DUT**: the RTL or gate-level model under test.
- **Clock/reset generator**: establishes known timing and startup conditions.
- **Stimulus generator**: drives directed, random, file-based, or repeatable vectors.
- **Reference model**: computes expected results independently of the DUT implementation.
- **Comparator and assertions**: records mismatches with enough context to debug.
- **Configuration**: selects VHDL architectures or alternate implementations when needed.

VHDL test harnesses can use configurations, assertions, packages, file types, and `TEXTIO`. Verilog harnesses can use system tasks/functions, `$readmemh`/`$readmemb`, file handles, formatted display, and `$finish`. These constructs are for simulation unless the tool explicitly states otherwise.

## Vector Strategy

For combinational blocks, cover all small truth-table inputs and boundary widths. For sequential blocks, include reset, enable, hold, wrap, illegal values, back-to-back transactions, and delayed responses. For a tri-state bus, test each owner alone, idle, ownership handoff, and deliberately invalid simultaneous enables. For arithmetic, include zero, maximum, sign boundaries, carry, overflow, and divide-by-zero policy.

Use a reference model that differs structurally from the RTL. A test that duplicates the same bug in both models is not a useful check.

## Assertions and Reporting

Assert protocol properties such as reset state, one-hot ownership, valid/done alignment, and no simultaneous bus drivers. On a data mismatch, report input vector, actual value, expected value, time, and relevant state. Continue where useful to find multiple errors, but fail the regression clearly.

## Anti-patterns

- **Only testing expected use**: startup, illegal, boundary, and contention behavior remain unknown.
- **Reference model copied from RTL**: identical errors can pass.
- **No clock/reset settling time**: the first vector is applied before the design is initialized.
- **Comparing at the wrong cycle**: sequential latency is mistaken for a functional failure.
- **Testing only RTL**: synthesis, test insertion, and gate-level timing can alter behavior.

## Worked Example

The source's GCD harness reads input/reference triples from a file, loads operands, waits for `Done`, compares the result, and writes a pass/fail report. The same harness structure can instantiate both an RTL and a synthesized gate-level model, allowing equivalence and timing-related differences to be found.

## Key Takeaways

1. Separate stimulus, reference calculation, and comparison.
2. Make cycle latency and valid timing explicit in every sequential test.
3. Use assertions for invariants, not only end-result comparisons.
4. Keep a reusable harness structure for both RTL and post-synthesis models.

## Connects To

- **Chapter 4**: catches incomplete event lists and simulation scheduling errors.
- **Chapter 7**: verifies reset, counters, LFSR sequences, and enables.
- **Chapter 12**: demonstrates file-driven tests for GCD and EDAC-style blocks.
