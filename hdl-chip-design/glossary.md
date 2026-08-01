# Glossary

**ALU** - Arithmetic logic unit; a selectable arithmetic and logical datapath (Ch 6).

**Arrival time** - Time at which input data becomes available to internal logic (Ch 2).

**ASIC** - Application-specific integrated circuit with a fixed technology implementation (Ch 1).

**Architecture** - VHDL implementation body associated with an entity (Ch 3, Ch 5).

**Blocking assignment** - Verilog assignment that updates immediately in procedural flow (Ch 3, Ch 4).

**Combinational logic** - Logic whose outputs depend only on current inputs (Ch 6).

**Configuration** - VHDL binding of entities/components to architecture bodies (Ch 3, Ch 5).

**DFT** - Design for test; techniques such as scan, BIST, and boundary access (Ch 4).

**EDAC** - Error detection and correction using parity/syndrome logic (Ch 12).

**Entity** - VHDL interface and top-level design unit (Ch 3, Ch 5).

**FSM** - Finite state machine built from state storage, next-state logic, and outputs (Ch 8).

**Generic / parameter** - Instantiation-time value used to make a model reusable (Ch 3, Ch 5).

**Latch** - Level-sensitive storage element; inferred when a value must be held while disabled (Ch 7).

**LFSR** - Linear feedback shift register generating a deterministic sequence from feedback taps (Ch 7).

**Mealy machine** - FSM whose output depends on state and inputs (Ch 8).

**Moore machine** - FSM whose output depends on state only (Ch 8).

**Non-blocking assignment** - Verilog `<=` scheduling style normally used for clocked state (Ch 3, Ch 4).

**Required time** - Latest useful arrival time at an output or destination (Ch 2).

**RTL** - Register-transfer level; a model of registers and combinational transfers between them (Ch 1, Ch 9).

**SDF** - Standard Delay Format for transferring timing data between tools (Ch 1).

**Sensitivity list** - VHDL process inputs that trigger reevaluation; incomplete lists cause simulation errors (Ch 4).

**Signal** - VHDL object with scheduled updates; also a general HDL connection concept (Ch 3, Ch 4).

**Synthesis** - Translation of synthesizable HDL into gates and technology cells (Ch 1, Ch 2).

**Test harness** - Non-synthesizable environment that drives and checks a DUT (Ch 1, Ch 11).

**Tri-state** - Driver mode with data, zero, or high impedance `Z` (Ch 10, Ch 12).

**Variable** - VHDL procedural object updated immediately within a process (Ch 3, Ch 4).

**VHDL** - Strongly typed HDL with entities, architectures, packages, configurations, and generics (Ch 1, Ch 3).

**Verilog** - HDL with modules, nets, registers, procedural blocks, parameters, and gate-level constructs (Ch 1, Ch 3).

**Watchdog** - Counter that limits ownership or operation duration (Ch 8, Ch 12).
