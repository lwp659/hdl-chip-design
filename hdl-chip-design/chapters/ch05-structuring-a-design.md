# Chapter 5: Structuring a Design

## Core Idea

Use hierarchy to control complexity, reuse, synthesis scope, and verification boundaries. A design entity should represent a meaningful hardware block, and its interfaces should make the data and control structure obvious.

## Hierarchy and Connections

VHDL uses an entity-architecture pair; Verilog uses a module. A parent instantiates lower-level components/modules to form coarse-grain hierarchy. Use named connections for reviewability and resilience to port reordering. Positional connections are compact but fragile. VHDL permits mixed notation after positional connections, but the book considers it less readable; use one clear style per project.

Partition blocks so the synthesizer has enough scope for useful optimization without making compilation and optimization unmanageable. The book's practical guideline is roughly 2,000-5,000 equivalent gates per design entity, adjusted for the tool and technology.

## Structuring Levels

- **Coarse grain**: entities/modules and multiple levels of component hierarchy.
- **Medium grain**: `generate` replication, VHDL blocks, repeated datapath structures, and bus partitioning.
- **Fine grain**: procedures, functions, and Verilog tasks/functions for local reuse.

When a bus is split across components, document bit ownership and reconnection. When several instances share a function, decide whether the design needs separate hardware or can share one resource over time.

## VHDL-Specific Tools

- **Configuration** binds a component instance to a selected entity/architecture, enabling late binding and alternative implementations.
- **Generics** parameterize widths or behavior at instantiation.
- **Generate** replicates structures conditionally or iteratively.
- **Blocks** create local declarative and concurrent regions; use them for structure, not as a default RTL process replacement.
- **Packages** centralize types, constants, and reusable subprogram declarations.

Verilog uses parameters, module instantiation, separate source files, and compiler directives for comparable reuse. Keep nonstandard directives at a controlled boundary.

## Mental Models

Treat each hierarchy boundary as a contract: ports describe what crosses the boundary, the implementation may change, and the test harness can target the block independently. A good hierarchy lets synthesis optimize within a block while keeping system-level intent visible.

## Anti-patterns

- **Gate-level decomposition everywhere**: it hides intent and prevents useful optimization.
- **Huge top-level processes**: they mix unrelated state, paths, and reset behavior.
- **Unnamed or positional-heavy connections**: a port change silently wires the wrong signal.
- **Duplicated subprogram logic**: future fixes diverge across copies.
- **Parameterization without bounds**: illegal widths create invalid hardware or obscure errors.

## Key Takeaways

1. Make structural hierarchy match the architecture.
2. Prefer named port associations for maintainable integration.
3. Use packages, generics/parameters, generate, and subprograms for reuse.
4. Let RTL describe meaningful blocks, not individual gates.

## Connects To

- **Chapter 3**: defines entities, modules, packages, and declarations.
- **Chapter 6**: uses hierarchy to assemble datapath primitives.
- **Chapter 12**: demonstrates hierarchy in an arbiter, GCD, and EDAC system.
