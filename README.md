# Agentura

**Agent-oriented execution architecture for Z80 systems**

```text id="qmrzvj"
One CPU.
Thousands of agents.
```

Agentura is an experimental execution architecture for Z80-based systems built around isolated software contexts called agents.

Instead of treating CPU registers as temporary shared resources, Agentura treats them as persistent independent execution states.

Each agent owns:

* its own register set
* its own execution flow
* its own internal state
* its own behavior

At the core of Agentura is:

# SwapSet

A lightweight context-switching primitive extending the hardware ideas behind:

```asm id="91v8k0"
EXX
EX AF,AF'
```

from two hardware contexts into an arbitrary number of RAM-backed software agents.

---

# Philosophy

Traditional Z80 programming is based on:

* linear execution
* stack discipline
* shared registers
* push/pop ownership rules

Agentura explores a different computational model:

```text id="r9pryu"
program != sequence

program = network of interacting agents
```

Execution becomes non-linear.

Contexts become persistent.

Registers become private state.

---

# Core Idea

Each agent is an isolated execution context:

```text id="h0rtg6"
[F][A][C][B][E][D][L][H]
```

An agent may represent:

* a task
* a game entity
* a parser state
* a coroutine
* a scheduler node
* a virtual CPU
* a swarm unit
* an autonomous behavior

Agents may cooperate, yield, spawn other agents, or form execution graphs.

---

# Minimal Example

```asm id="3k7s2y"
MainLoop:
    call SwapSet0
    call Agent0

    call SwapSet1
    call Agent1

    call SwapSet2
    call Agent2

    jr MainLoop
```

Each agent works with its own private register state.

No stack balancing.
No register ownership conflicts.
No hidden execution dependencies.

---

# Architecture

## Layer 1 — Hardware Contexts

Ultra-fast hardware switching:

```asm id="83t75k"
exx
ex af,af'
```

Approximate cost:

```text id="db2s9g"
~8T
```

Acts as a hardware context cache.

---

## Layer 2 — SwapSet

Software-defined RAM-backed contexts:

```text id="9ydr3r"
EXX            -> 2 hardware contexts
SwapSet        -> N software contexts
RAM            -> thousands of possible agents
```

This effectively virtualizes the Z80 register file.

---

## Layer 3 — Agent Systems

Schedulers, swarms, coroutines, and execution graphs are built on top of SwapSet.

---

# What Makes Agentura Different?

Agentura is NOT:

* a traditional RTOS
* preemptive threading
* stack virtualization
* a VM interpreter
* an operating system

It is an alternative execution architecture.

The goal is not to emulate modern systems.

The goal is to rethink execution itself on Z80 hardware.

---

# Context-Oriented Programming

Traditional assembly:

```text id="lj4u4o"
registers = temporary workspace
```

Agentura:

```text id="w4feyf"
registers = persistent agent identity
```

This changes the mental model completely.

---

# Object-like Behavior

Agentura naturally enables object-oriented patterns:

```asm id="f6n9iu"
call SwapSet0
call DrawObject

call SwapSet1
call DrawObject
```

Same code.

Different context.

Different behavior.

---

# Cooperative Multitasking

Agentura enables lightweight deterministic multitasking:

* UI
* sound
* gameplay
* communication
* timers
* AI

All may operate as independent agents.

---

# Swarm Execution

Agentura naturally supports swarm-like computation.

Each agent may:

* explore
* propagate
* communicate
* terminate
* spawn children

Potential applications:

* flood fill
* pathfinding
* distributed search
* procedural generation
* simulations

---

# Coroutine-style Execution

Unlike stack-based execution:

```text id="5uljzl"
A -> B -> C -> B -> A
```

Agentura allows free non-linear execution:

```text id="w9bx5f"
A -> D -> Q -> B -> Z
```

Execution becomes a graph instead of a line.

---

# EXX as Context Cache

Agentura treats:

```asm id="gdf70t"
EXX
EX AF,AF'
```

as a hardware fast-path for hot contexts.

Architecture hierarchy:

```text id="kh81tf"
L1 -> hardware contexts
L2 -> SwapSet software contexts
L3 -> persistent serialized states
```

---

# Performance

| Method   | Speed      | Scalability | Isolation |
| -------- | ---------- | ----------- | --------- |
| push/pop | excellent  | poor        | none      |
| EXX      | ultra-fast | 2 contexts  | good      |
| SwapSet  | slower     | massive     | excellent |

Agentura prioritizes:

* execution flexibility
* isolation
* scalability
* architectural clarity

over raw throughput.

---

# Why It Matters

Agentura demonstrates that even a classic 8-bit CPU can support:

* agent-oriented execution
* coroutine systems
* context graphs
* software context virtualization
* swarm computation
* deterministic schedulers

without requiring modern hardware features.

---

# Project Structure

```text id="5g7kbe"
Agentura/
│
├── core/
│   ├── SwapSet.asm
│   ├── Scheduler.asm
│   └── Context.asm
│
├── examples/
│   ├── multitask/
│   ├── swarm_fill/
│   ├── parser/
│   ├── music_agents/
│   └── coroutine_demo/
│
├── docs/
│   ├── philosophy.md
│   ├── contexts.md
│   ├── agents.md
│   ├── swarm.md
│   ├── exx_layer.md
│   └── scheduling.md
│
└── README.md
```

---

# Status

Experimental research project.

Exploring alternative execution architectures for Z80 systems.

---

# Future Ideas

* Dynamic schedulers
* Agent pools
* Message passing
* Live context inspection
* Snapshot/rollback systems
* Persistent execution graphs
* Self-modifying agent networks
* Context-based virtual machines
* Hybrid EXX + SwapSet scheduling

---

# License

MIT / Public Domain / Use it wisely.

---

# Author

Dmytro

ZX Spectrum / Z80 experimental architecture research
