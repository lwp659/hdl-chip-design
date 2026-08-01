# Chapter 2: Synthesis Constraints and Optimization Tutorials

## Core Idea

Synthesis cannot optimize a design toward an unstated environment. Clock definitions, input arrival times, output required times, and path assumptions turn an RTL model into a constrained optimization problem.

## Frameworks Introduced

- **Clock-to-clock timing contract**: describe the source clock, destination clock, setup requirement, and external delays around the internal logic.
- **Arrival-time constraint**: tell the optimizer when data becomes available at a design input.
- **Required-time constraint**: tell the optimizer when data must leave a design output or reach an internal destination.
- **Combinational optimization**: use algebraic simplification and structural hints such as parentheses to make the desired logic easier to identify, while allowing the tool to restructure the result.

## Timing Equations

For a register-to-register path, a useful approximation is:

```text
max_delay(internal) = clock_period - setup_time - external_delay
max_delay(path) = required_time(destination) - real_arrival_time(source)
```

The source examples use a 20 ns clock, 0.4 ns setup time, and external delays. An input arriving at 2.2 ns leaves 17.4 ns for internal logic. An output required at 16.4 ns accounts for the destination clock edge, setup time, and external delay. When clocks are phase-shifted, include the actual destination edge in the subtraction; an example path with a 15.6 ns required time and a 5.0 ns clock edge plus 4.2 ns arrival has 6.4 ns for internal logic.

## Constraint Checklist

1. Define every relevant clock waveform and period.
2. For each input, derive arrival time from the external launching register and delay.
3. For each output, derive required time from the external receiving register and delay.
4. Constrain paths that do not begin or end at registers explicitly.
5. Account for clock phase, setup time, and external combinational logic.
6. Re-run timing after synthesis and after any structural change.

Tool commands in the book are product-specific examples. Translate the intent to the current timing constraint language rather than copying command names blindly.

## Mental Models

An arrival constraint says "the data is not available before this time." A required constraint says "the data is no longer useful after this time." The optimizer can only derive an internal budget when both ends of the path are known.

## Anti-patterns

- **Input-only constraints**: the tool knows when data arrives but not when it is needed.
- **Ignoring clock phase**: treating a nonzero-phase destination edge as time zero gives the wrong internal budget.
- **Over-constraining without an interface model**: the tool may spend area and power optimizing an impossible requirement.
- **Relying on RTL delays for synthesis timing**: synthesis generally ignores simulation delays; use clocks, I/O constraints, and library timing.

## Worked Example

For a path with a 20 ns clock, 0.4 ns setup time, 1.2 ns clock-to-Q delay, and 1.0 ns external input delay:

```text
arrival = 1.2 + 1.0 = 2.2 ns
internal budget = 20.0 - 0.4 - 2.2 = 17.4 ns
```

If the destination is reached through 2.0 ns of external logic and a 1.2 ns clock-to-Q term, the required internal arrival is reduced accordingly. Record the assumptions with the constraint file.

## Key Takeaways

1. A synthesis result is meaningful only under a complete timing contract.
2. Use arrival and required times together for every important path.
3. Parentheses can provide useful coarse structure, but verify the mapped result.
4. Treat constraints as executable design documentation.

## Connects To

- **Chapter 4**: recommends separating RTL functionality from implementation timing.
- **Chapter 6**: combinational structure directly affects the timing budget.
- **Chapter 9**: arithmetic architecture trades latency and area against the budget.
