# Agentura
## Nano-Hypervisor / Execution Substrate for Z80

---

## Overview

Agentura is a software execution model for the Z80 processor that virtualizes a single physical CPU into multiple independent virtual processors (**Contessors**), each maintaining its own execution context and stack.

Unlike traditional multitasking approaches based on interrupts and process schedulers, Agentura is built on a single fundamental observation:

```
The stack is not a subroutine call mechanism.
The stack is the carrier of computation.

SP defines continuation.
Continuation defines execution.
```

From this follows the entire model.

---

## Key Concepts

### The Stack as Continuation

On Z80:
```
call  = push PC
ret   = pop PC + jp
push  = SP--, (SP) = rr
pop   = rr = (SP), SP++
```

SP is not just a stack pointer. It is a self-advancing iterator over computation state. Every `push`/`pop` is an atomic read/write with automatic position advance. `ret` is not a "return from subroutine" — it is `pop PC + jp`: the same operation as any other `pop`, just with an automatic jump to the read value.

This means: **whoever controls SP controls the computation**.

### Contessor (Continuation Processor)

A Contessor is a virtual processor. It is not a process, thread, coroutine, or fiber. It is an autonomous execution entity that:

- owns its own isolated stack
- maintains its own continuation (execution point)
- executes a Contract (program)
- can be suspended, resumed, cloned, inspected, and reassigned

```
Physical Z80
    │
    ▼
Agentura Microkernel (resume / yield)
    │
    ▼
Contessors (Virtual CPUs)
    │
    ▼
Contracts (Programs)
```

### Contract

Executable code defining behavior. A Contract contains no execution state of its own — state lives in the Contessor. One Contract can be executed by multiple Contessors simultaneously, each with independent state.

```
Contract answers: What to do?
Continuation answers: Where to continue?
Contessor answers: Who executes?
```

Analogy: a pool of executors and contracts waiting for assignment. The executor exists independently of the contract. The contract exists independently of the executor.

### Biome

Shared address space accessible to all Contessors. The environment through which Contessors interact — data, messages, events, world state. Since all contracts are trusted, isolation is replaced by cooperation.

---

## Architecture

### Two-Level Separation

```
Mechanism:  resume / yield    (never changes)
Policy:     home / scheduler  (anything you want)
```

The microkernel provides only the switching primitive. All scheduling policy lives outside the kernel in `home`.

### Contessor Profiles

Agentura supports two Contessor profiles defining who is responsible for register state:

#### Full Profile

The kernel owns the complete CPU state. Contracts require no knowledge of register saving.

```
Memory layout:
┌──────────────────────┐
│   ds 32              │  ← Local Stack (Continuation Body)
├──────────────────────┤
│ AF   ← SP            │
│ BC                   │  ← StateShot (Continuation Header)
│ DE                   │     10 bytes, fixed format
│ HL                   │
│ PC                   │
├──────────────────────┤
│ CSP: dw SP           │  ← Contessor header (fixed address)
└──────────────────────┘
```

Initialization:
```asm
        ds 32

vsp0:
        dw 0            ; AF
        dw 0            ; BC
        dw 0            ; DE
        dw 0            ; HL
        dw Contract0    ; PC — entry point

csp0:
        dw vsp0         ; CSP → top of StateShot
```

#### Light Profile

The kernel switches only the stack pointer. Contracts decide what to save.

```
Memory layout:
┌──────────────────────┐
│   Stack              │  ← Local Stack
├──────────────────────┤
│ CPC                  │  ← Initial continuation
│ CSP                  │  ← Current stack pointer
└──────────────────────┘
```

**Adaptive Context Switching:** switching cost depends only on how many registers the contract saves. Light contracts switch faster than heavy ones.

| Profile | Cost | Who saves registers |
|---------|------|-------------------|
| Full | 205T fixed | Kernel |
| Light | 138..226T adaptive | Contract |

---

## Microkernel Primitives

### RESUME (VMENTRY)

Allocates physical CPU to a selected Contessor.

```asm
; HL = CSP address of target Contessor
resume:
    ld (rmod+2),hl     ; patch: where to read SP from
    ld (ymod+2),hl     ; patch: where to write SP on yield
    di
rmod:
    ld sp,(0)          ; restore SP from CSP
    pop af             ; restore StateShot (Full Profile)
    pop bc
    pop de
    pop hl
    ei
    ret                ; → jump to saved PC
```

Semantics: `continuation → execution`

### YIELD (VMEXIT)

Voluntary release of physical CPU by virtual Contessor.

```asm
yield:
    di
    push hl            ; save StateShot (Full Profile)
    push de
    push bc
    push af
ymod:
    ld (0),sp          ; save SP to CSP
    jp home            ; → policy
```

Semantics: `execution → continuation`

**Critical:** yield must be called via `call yield`, not `jp yield`. The `call` instruction places the return address (PC) on the stack before entering yield — this address becomes the continuation point. Without `call`, the Continuation Invariant is violated.

### Symmetry

```
resume:  continuation → execution   stack → registers
yield:   execution → continuation   registers → stack
```

`resume` and `yield` form a reversible pair. Context switch cost: **O(1)**.

### Continuation Invariant

```
At the address pointed to by saved SP,
there always exists a valid Continuation Header.
```

This invariant is the foundation of the entire model. It guarantees that any suspended Contessor can be resumed with a single operation:

```asm
ld sp,(cspN)
```

---

## Timing

### Full Profile

```
resume:              110 T
call yield + yield:   95 T
─────────────────────────
Total per switch:    205 T  ≈ 59 μs at 3.5MHz
```

Switches per frame (20ms): **~237**
Full pool orbits per frame (5 Contessors): **~47**

### Comparison

| Approach | Cost |
|----------|------|
| Agentura Light (direct) | ~138 T |
| Agentura Full | ~205 T |
| Agentura Full + round-robin scheduler | ~295 T |
| Classic preemptive (IRQ, full save) | ~430 T |

### Why not IRQ-based

IRQ-based scheduling switches context on every interrupt — 50 times per second on ZX Spectrum — regardless of whether any task needs switching. Agentura switches **on demand**, exactly when a contract decides it has nothing to do right now. For I/O-bound workloads (sensors, keyboard, display) this turns sequential waits into overlapping ones.

---

## Scheduler

The scheduler is not part of the kernel. It lives in `home` — the point where the physical CPU returns after each `yield`.

### Minimal skeleton

```asm
home:
    ; compute HL = CSP of next Contessor
    ; fall through to resume
```

### Round-robin example

```asm
cur_a:  db 0
cur_hl: dw 0

wrap:
    ld a, COUNT
    ld (cur_a), a
    ld hl, pool + 46
    ld (cur_hl), hl

home:
    ld hl,(cur_hl)
    ld de,SIZE
    add hl,de
    ld (cur_hl),hl
    ld a,(cur_a)
    dec a
    ld (cur_a),a
    jr z,wrap
    ; HL = CSP ready → fall through to resume
```

### Table-based (fastest dynamic scheduler)

```asm
next:   dw csp_table

home:
    ld sp,(next)       ; SP → table position
    pop hl             ; HL = CSP, SP advances by 2
    ld (next),sp       ; save next position
    ld a,h
    jr z,wrap          ; H=0 → terminator, wrap around
    ; HL = CSP ready → fall through to resume
```

### No scheduler (direct transfer)

```asm
; Contessor transfers control directly to another
ld hl, target_csp
jp resume
```

---

## Contessor Lifecycle

### Spawn

```
1. Allocate memory block (ds 32 + StateShot + CSP)
2. Form initial StateShot (AF=0 BC=0 DE=0 HL=data PC=EntryPoint)
3. Set CSP to point at StateShot top
4. (optional) Register in pool/table
```

### SetPC — Contract replacement

Replace a Contessor's contract without stopping the system:

```asm
; HL = CSP of target Contessor
; DE = new contract address
SetPC:
    push hl
    ld bc, 8
    add hl, bc         ; → PC field in StateShot
    ld (hl), e
    inc hl
    ld (hl), d
    pop hl
    ret
```

### Stub — Idle state

```asm
Stub:
    call yield
    jr Stub
```

A Contessor executing Stub exists in the pool but consumes only one `yield` per scheduler orbit. It can be reactivated at any time via `SetPC`.

**Kill = SetPC(Stub)**

### Full lifecycle

```
Spawn → Stub → SetPC(Contract) → Work → SetPC(other) → ... → Stub
```

---

## Sovereign Contessor

A Contessor can independently determine the address of the next continuation by writing a CSP to `next` before calling `yield`:

```asm
; transfer control directly to target, bypassing scheduler
ld hl, target_csp
ld (next), hl
call yield
```

This gives two transfer modes:

```
Passive yield:   let home/scheduler choose next Contessor
Active yield:    Contessor itself chooses next Contessor
```

Same primitive. Same mechanism. Different value in `next`.

### Execution Chain

Contessors can form autonomous chains, passing control among themselves without returning to the scheduler:

```
home
 ↓
Scout → Combat → Logistics → Scout → ...
 ↓ (eventually)
home
```

The scheduler launched Scout and waited. The chain managed itself internally.

---

## Two Communication Channels

### Biome (shared memory)

Anonymous, non-directed, concurrent:
```
write to address X → another reads from X
```

### Get/Put (direct Contessor access)

Addressed, precise, safe (target must be suspended):
```asm
; Get HL from Contessor N
ld hl,(cspN)
ld de, 6
add hl,de
ld e,(hl)
inc hl
ld d,(hl)     ; DE = HL of Contessor N
```

| | Biome | Get/Put |
|---|---|---|
| Access | anonymous | addressed |
| Synchronization | needed (races) | not needed (target suspended) |
| Reads | world state | another Contessor's state |
| Use | emergent behavior, physics | IPC, control, debugging |

---

## Pool Structure

```asm
COUNT   equ 5
SIZE    equ 48

pool:
;--- Contessor 0 ---
        ds 36           ; Local Stack
        dw 0            ; AF  ┐
        dw 0            ; BC  │
        dw 0            ; DE  │ StateShot
        dw 0            ; HL  │
        dw Contract0    ; PC  ┘
        dw $-10         ; CSP (= address of AF above)
;--- Contessor 1 ---
        ds 36
        dw 0,0,0,0
        dw Contract1
        dw $-10
; ... and so on
```

`$-10` is the assembler expression that evaluates to the address of the AF field in the same block — a self-referencing CSP, initialized correctly at assembly time.

---

## Complete Kernel Listing

### Full Profile

```asm
;-----------------------------------------
; Agentura Core — Full Profile
; Interface:
;   HL = CSP of next Contessor (set by home)
;   home — external label, defined by user
;-----------------------------------------

; HL = CSP of next Contessor (provided by home/scheduler)
resume:
    ld (rmod+2),hl     ; patch resume: SP source
    ld (ymod+2),hl     ; patch yield:  SP destination
    di
rmod:
    ld sp,(0)          ; restore SP from CSP
    pop af             ; restore StateShot
    pop bc
    pop de
    pop hl
    ei
    ret                ; → saved PC (continuation point)

yield:
    di
    push hl            ; save StateShot
    push de
    push bc
    push af
ymod:
    ld (0),sp          ; save SP to CSP
    jp home            ; → policy (external)
```

### Light Profile

```asm
;-----------------------------------------
; Agentura Core — Light Profile
; Registers: contract's responsibility
;-----------------------------------------

resume:
    ld (rmod+2),hl
    ld (ymod+2),hl
    di
rmod:
    ld sp,(0)
    ei
    ret

yield:
    di
ymod:
    ld (0),sp
    jp home
```

---

## Properties

| Property | Value |
|----------|-------|
| Model | cooperative |
| Switch cost | O(1) |
| Full Profile cost | 205T / 59μs |
| Light Profile cost | 138..226T adaptive |
| Preemption | none |
| Isolation | stack-based (no MMU) |
| Privileges | none |
| Scheduler | user code (home) |
| Minimum Contessor | 12 bytes + stack |
| Trusted contracts | axiom of the model |

---

## Philosophy

```
Agentura does not manage computations.
It represents one physical processor
as a set of independent virtual processors (Contessors),
giving computations the ability to organize
their own execution.
```

```
resume  =  allocate physical CPU to a Contessor
yield   =  release physical CPU, save state
home    =  root-mode: choose next Contessor
```

```
Mechanism:  resume / yield    (immutable kernel)
Policy:     home              (anything)
```

The boundary between mechanism and policy runs through a single instruction: `jp home` inside `yield`. Everything before it is the kernel. Everything after it is yours.

---

## Origin

Agentura grew from the observation that Z80's stack instructions already implement continuation semantics:

```
push/pop  — move data between registers and memory via SP
call/ret  — push/pop for PC specifically
ld sp,/ld (nn),sp — direct SP access
```

These instructions were designed for subroutine calls. Agentura reinterprets them: what was a "temporary storage during a call" becomes "permanent storage of continuation between activations."

The architects of Z80 (1976) did not intend this use. But by making the stack simple and orthogonal — `push`/`pop` work identically for all registers, `call`/`ret` are just `push PC`/`pop PC` — they made the reinterpretation possible.

```
Z80 already had continuation support since 1976.
Hidden inside push, pop, call, ret, and SP.
Agentura just found it.
```

---

## Repository Structure

```
/                   — this file
/spec               — formal specification
/core               — kernel source (Full and Light profiles)
/scheduler          — scheduler examples (round-robin, table-based)
/contracts          — example contracts
/demos              — demo programs
/ltvm               — Linear Text Video Memory library
```

---

*Agentura — Continuation Processor Model*
*Z80 / ZX Spectrum · 2026*
