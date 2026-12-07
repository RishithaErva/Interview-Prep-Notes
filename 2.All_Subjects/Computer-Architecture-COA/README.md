[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Computer Architecture (COA) and Embedded Basics.pdf](<Computer Architecture (COA) and Embedded Basics.pdf>)

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Computer Architecture (COA) and Embedded Basics

*Qualcomm and NVIDIA test COA ("focus on C, OS fundamentals, a bit of COA"; "a hardware company, so they go into the depths of OS and OOP"; the interviewer asked about **ARM, machine language, kernel/user mode, interrupts, data/control bus**). Core ideas first, then pipelines and caches, then embedded/ARM.*

## B.1 Digital logic in brief

- **Number systems:** binary, octal, hex; **two's complement** for signed integers (invert + 1); IEEE 754 floating point (C notes Unit 2).
- **Logic gates:** AND, OR, NOT, NAND, NOR (universal gates), XOR, XNOR. **Boolean algebra:** De Morgan: `¬(A·B) = ¬A + ¬B`; `¬(A+B) = ¬A·¬B`. **K-map** simplification.
- **Combinational circuits** (output depends only on current inputs): **half adder** (sum = A⊕B, carry = A·B), **full adder** (sum = A⊕B⊕Cin, carry = AB + Cin(A⊕B)), **ripple-carry adder** (simple, delay grows with n) vs **carry-lookahead adder** (computes carries in parallel, O(log n) delay), **multiplexer** (selects 1 of n inputs), **decoder/encoder**, **ALU** (arithmetic + logic + comparison, with status flags **Z, N, C, V**).
- **Sequential circuits** (have state/memory, clocked): **latch/flip-flops** (SR, D, JK, T), **registers**, **counters**, **shift registers**, **finite state machines** (Moore: output depends on state; Mealy: on state + input). **Clock, setup/hold time, propagation delay, clock frequency = 1 / critical path delay.**
- **Memory elements:** SRAM (flip-flop based: fast, expensive: caches), DRAM (capacitor-based, needs refresh: main memory).

## B.2 CPU organization and the instruction cycle

**Von Neumann** architecture: one memory holds instructions and data (one bus → the *von Neumann bottleneck*). **Harvard**: separate instruction and data memories/buses (simultaneous fetch and data access: used in many microcontrollers and as split L1 I-cache/D-cache).

**Key registers: PC** (program counter: address of the next instruction), **IR** (instruction register), **MAR** (memory address register), **MDR/MBR** (memory data register), **accumulator/general-purpose registers**, **SP** (stack pointer), **flags/status register (PSW/CPSR)**, **LR** (link register in ARM).

**Instruction cycle (fetch–decode–execute):**

1. **Fetch:** `MAR ← PC; MDR ← Mem[MAR]; IR ← MDR; PC ← PC + instruction size`.
2. **Decode:** the control unit interprets the opcode and operand fields.
3. **Execute:** ALU operation, memory access (load/store), branch (PC changes).
4. **Write-back** the result to a register or memory.
5. **Interrupt check** at the end of each instruction (see B.4).

**Control unit: hardwired** (combinational logic: fast, hard to change; RISC) vs **microprogrammed** (control store of microinstructions: flexible, slower; CISC).

**Datapath:** register file, ALU, multiplexers, memory interface; **single-cycle** (CPI = 1, slow clock), **multi-cycle**, **pipelined** (B.5).

## B.3 Instruction set architecture (ISA)

|  | RISC (ARM, RISC-V, MIPS) | CISC (x86) |
|---|---|---|
| Instructions | Few, simple, fixed length, one cycle ideal | Many, complex, variable length, multi-cycle |
| Memory access | Load/store only (arithmetic works on registers) | Arithmetic can use memory operands |
| Registers | Many | Fewer |
| Pipelining | Easy | Harder (modern x86 decodes into RISC-like micro-ops) |
| Code density | Lower | Higher |
| Examples | ARM Cortex, Apple M-series, RISC-V | Intel/AMD x86-64 |

- **Instruction formats:** opcode + operands; **0-, 1-, 2-, 3-address** instructions (stack machines, accumulator, register-memory, three-register `ADD R1, R2, R3`).
- **Addressing modes: immediate** (`ADD R1, #5`: operand in the instruction), **register**, **direct/absolute**, **register indirect** (`[R2]`), **indexed/displacement** (`[R2 + 8]`: arrays, struct fields), **base + index**, **PC-relative** (branches, position-independent code), **auto-increment/decrement** (`*p++`, stack push/pop). *Why many modes?* They map C constructs (pointers, arrays, struct members) to single instructions.
- **Little vs big endian**, **alignment**, **word size** (32/64-bit).
- **Procedure calls and the stack:** `CALL` pushes the return address (x86) or stores it in **LR** (ARM), parameters in registers (ABI: x86-64 System V uses `rdi, rsi, rdx, rcx, r8, r9`; ARM AAPCS uses `r0–r3`) or on the stack; a **stack frame** holds saved registers, locals and the return address; **callee-saved vs caller-saved** registers.
- **Machine language** is the binary encoding of instructions the CPU executes; **assembly** is its human-readable form; the **assembler** translates assembly into machine code. *"Do you know machine language?"* → *"I understand the idea and can read basic assembly: for example, a simple C function compiles to a few instructions (load, add, store, return); I've looked at compiler output with `gcc -S` / `objdump -d`."* Show one example:

```
// int add(int a, int b) { return a + b; }  on ARM (AArch32), arguments in r0, r1, result in r0
add  r0, r0, r1     @ r0 = r0 + r1
bx   lr             @ return: branch to the link register
```

## B.4 Buses, memory interface, I/O and interrupts

**System bus = three groups of lines:**

- **Address bus (unidirectional, CPU → memory/devices):** width **n bits → 2ⁿ addressable locations** (a 32-bit address bus addresses 4 GB of byte-addressable memory).
- **Data bus (bidirectional):** width = how many bits move per transfer (8/16/32/64); wider → more bandwidth.
- **Control bus:** signals such as **read/write**, **memory/IO select**, **clock**, **interrupt request (IRQ) / acknowledge**, **bus request/grant**, **reset**, **ready/wait**.
- **Bus bandwidth = bus width × clock frequency (× transfers per cycle, e.g. DDR).** Example: 64-bit data bus at 100 MHz = 800 MB/s.
- **Bus arbitration** (several masters: CPU, DMA): daisy chain, centralized, distributed; **synchronous** (shared clock) vs **asynchronous** (handshake) buses.

**I/O addressing: Memory-mapped I/O** (device registers appear at ordinary addresses and are accessed with load/store; the ARM/embedded norm; use **`volatile`** pointers) vs **port-mapped I/O** (separate address space and special `IN/OUT` instructions: x86).

**I/O transfer methods: programmed I/O (polling)** wastes CPU; **interrupt-driven I/O** lets the device signal the CPU; **DMA** (a controller moves blocks between device and memory, raising one interrupt at the end) frees the CPU. (OS notes Unit 11.1.)

**Interrupts (hardware view, ARM/Qualcomm favourite):**

- The device asserts an **IRQ line**; the CPU finishes the current instruction, **saves the return address and status** (ARM Cortex-M pushes `R0–R3, R12, LR, PC, xPSR` automatically on the stack), switches to **handler mode (privileged)** and fetches the **ISR address from the interrupt vector table**; the ISR runs and returns (`BX LR` with a special value / `IRET`), restoring state.
- **Priorities and nesting:** an **interrupt controller (NVIC on Cortex-M, GIC on Cortex-A, APIC on x86)** prioritizes, masks and routes interrupts; a higher-priority interrupt may pre-empt a running ISR. **Maskable vs non-maskable (NMI)**. **Interrupt latency** = time from the request to the first ISR instruction (critical in real-time systems). **Exceptions** (faults, SVC/system calls, resets) share the same mechanism.
- **ISR rules:** keep it **short**, no blocking calls or `printf`, access shared data with **`volatile`** and atomic operations, defer heavy work to a task/bottom half.
- **What happens in memory on an interrupt?** The CPU **stacks the context** (registers/return address) on the **current stack**, the ISR may use its own stack (ARM has **MSP/PSP** stack pointers), and the context is **restored from the stack** on return. A **stack overflow inside an ISR** corrupts memory.

## B.5 Kernel mode vs user mode (hardware level)

The CPU has **privilege levels** (x86 rings 0–3; ARM Cortex-A **EL0–EL3**, Cortex-M **thread vs handler mode + privileged/unprivileged**). **User mode cannot execute privileged instructions** (disable interrupts, change page tables/MPU, access protected registers); it enters the kernel via **SVC/SWI (ARM) or `syscall` (x86)**, an exception that switches to privileged mode at a **fixed vector address**. The **MMU/MPU** enforces memory protection. (OS notes Units 1.5, 2.1.)


## B.6 Performance: CPI, Amdahl's law

- **CPU time = Instruction count (IC) × CPI × clock period = IC × CPI / clock rate.** *CPI* = average cycles per instruction. Three levers: fewer instructions (compiler/ISA), lower CPI (pipelining, caches), faster clock.
- **Example:** 1 billion instructions, CPI 2, 2 GHz → time = 10⁹ × 2 / (2×10⁹) = **1 s**.
- **MIPS = IC / (time × 10⁶)** (misleading across different ISAs). **Speedup = time_old / time_new.**
- **Amdahl's law:** if a fraction *f* of the work is sped up by a factor *s*, **overall speedup = 1 / ((1 − f) + f / s)**. Example: f = 0.8, s = 4 → 1 / (0.2 + 0.2) = **2.5×**; even with s → ∞ the limit is 1/(1 − f) = 5×. *Take-away:* optimize the common case; the serial part limits parallel speedup.

## B.7 Pipelining, hazards and branch prediction

**Idea:** overlap the execution of several instructions, like an assembly line. A classic 5-stage RISC pipeline: **IF** (fetch), **ID** (decode + register read), **EX** (ALU), **MEM** (memory access), **WB** (write back).

```
Cycle:      1    2    3    4    5    6    7
Instr 1:   IF   ID   EX  MEM   WB
Instr 2:        IF   ID   EX  MEM   WB
Instr 3:             IF   ID   EX  MEM   WB
```

- **Throughput** approaches **1 instruction per cycle** (CPI → 1) while **latency** per instruction stays ≥ k cycles. For *n* instructions on a *k*-stage pipeline: **(k + n − 1) cycles** (vs n·k without pipelining) → **speedup = n·k / (k + n − 1) → k** for large n. Example: 5 stages, 100 instructions: 104 cycles vs 500 → 4.8×.
- The clock period is set by the **slowest stage** (+ register overhead); balance the stages. Deeper pipelines allow faster clocks but increase hazard/branch penalties.

### Hazards (situations that stop the next instruction from executing in its cycle)

| Hazard | Cause | Fixes |
|---|---|---|
| Structural | Two instructions need the same hardware (one memory port for fetch and data) | More resources (separate I/D caches: Harvard-style), stalls |
| Data | An instruction needs a result not yet written: RAW (read after write: the real one), WAR, WAW (only in out-of-order machines) | Forwarding/bypassing (send the ALU result straight to the next EX), stalls (bubbles), compiler instruction scheduling. A load-use hazard ( lw r1,...; add r2,r1,... ) still needs 1 stall even with forwarding |
| Control | A branch's outcome/target isn't known until EX/MEM, but the pipeline already fetched later instructions | Branch prediction, flushing wrong-path instructions, delay slots (older RISC), early branch resolution |

`>= 128) sum += x`), a **sorted array makes the branch predictable** (a long run of one outcome, then the other), so the predictor is almost always right and the pipeline isn't flushed; **random data gives ~50% mispredictions**, each costing ~10–20 cycles. The same code can run 3–6× faster when sorted. (Fixes for unsorted data: branchless code with conditional moves/bit tricks `sum += (x >= 128) * x`, or sorting first when the data is reused.) **Cache/prefetch behaviour** also helps sequential access in general.

## B.8 Memory hierarchy and caches

| Level | Typical size | Latency | Technology |
|---|---|---|---|
| Registers | ~100s of bytes | 0–1 cycle | flip-flops |
| L1 cache (I and D) | 32–64 KB per core | ~1 ns (3–5 cycles) | SRAM |
| L2 cache | 256 KB–1 MB per core | ~3–10 ns | SRAM |
| L3 cache (shared) | 8–64 MB | ~10–40 ns | SRAM |
| Main memory | GBs | ~60–100 ns | DRAM |
| SSD / HDD | 100s of GB–TB | ~100 µs / ~10 ms | flash / disk |

**Principle of locality** makes it work: **temporal** (recently used data is used again) and **spatial** (nearby data is used soon, so caches fetch whole **blocks/lines**, typically 64 bytes). **SRAM** (6 transistors, fast, costly, no refresh) for caches; **DRAM** (1 transistor + capacitor, dense, needs **refresh**, organized in banks/rows with a **row buffer**) for main memory.

### Cache organization

The memory address is split into **tag | index | block offset**:

- **Offset bits = log₂(block size)** (selects the byte in the block). **Index bits = log₂(number of sets)** (selects the set). **Tag** = the remaining high bits (identifies which block is stored; compared on lookup). A **valid bit** (and a **dirty bit** for write-back) accompany each line.
- **Direct-mapped:** each block maps to exactly one line (index = block number mod #lines): simple, fast, but **conflict misses**. **Fully associative:** a block can go anywhere (compare all tags): no conflicts, expensive. **N-way set associative:** each block maps to one **set** of N lines (the usual compromise; L1 often 4–8 way).
- **Worked example 1:** 32 KB cache, 4-way, 64 B lines, 32-bit addresses. Lines = 32768/64 = **512**; sets = 512/4 = **128**. Offset = log₂ 64 = **6**, index = log₂ 128 = **7**, tag = 32 − 6 − 7 = **19 bits**.
- **Worked example 2 (direct-mapped):** 16 KB cache, 32 B blocks → 512 lines → index **9**, offset **5**, tag **18** (32-bit address). Address `0x12345678`: offset = low 5 bits (`0x18`), index = next 9 bits, tag = the top 18 bits.
- **Conflict example:** a 4-line direct-mapped cache, accessing blocks 0, 4, 0, 4, 0, 4: blocks 0 and 4 map to the same line (4 mod 4 = 0), so **every access misses**; a 2-way cache (or fully associative) holds both after the first 2 compulsory misses → all later accesses hit.

**Replacement policies** (associative caches): **LRU** (best, costly hardware: pseudo-LRU in practice), **FIFO**, **random**. **Write policies: write-through** (write to cache and memory: simple, more traffic; used with a write buffer) vs **write-back** (write only the cache and mark **dirty**; write to memory on eviction: less traffic, standard). On a **write miss**: **write-allocate** (load the block, then write; paired with write-back) vs **no-write-allocate** (write directly to memory; paired with write-through).

**The three Cs of misses: compulsory** (first access), **capacity** (working set > cache), **conflict** (too many blocks map to one set); in multiprocessors also **coherence** misses.

**AMAT (average memory access time) = hit time + miss rate × miss penalty.** Example: hit time 1 ns, miss rate 5%, penalty 100 ns → **6 ns**. **Two levels:** AMAT = L1 hit + L1 miss rate × (L2 hit + L2 miss rate × memory penalty). Lowering the miss rate (bigger/more associative cache, better locality, prefetching) or the penalty (L2/L3, faster memory) both help. **Effective CPI = base CPI + memory stall cycles per instruction.**

### Cache coherence and multicore

Each core has private L1/L2 caches, so copies of the same line must stay consistent: **snooping protocols** (caches watch a shared bus) such as **MESI** (**M**odified, **E**xclusive, **S**hared, **I**nvalid) or directory-based protocols at scale; writing a shared line **invalidates** other copies. **False sharing:** two threads write *different variables that live on the same cache line*, causing the line to ping-pong between cores and slowing the program drastically; fix with **padding/alignment to 64 bytes** (`alignas(64)`). Memory ordering/barriers matter on weakly-ordered CPUs like ARM.

### Cache-friendly programming

```
// Row-major arrays: iterate with the LAST index innermost so memory is accessed sequentially
for (int r = 0; r < N; r++) for (int c = 0; c < N; c++) sum += a[r][c];   // fast: sequential, uses every byte of each cache line
for (int c = 0; c < N; c++) for (int r = 0; r < N; r++) sum += a[r][c];   // slow: stride of N*4 bytes, a cache miss per access for large N
```

- **Why arrays beat linked lists:** contiguous memory = spatial locality + hardware **prefetching**; list nodes scatter across memory (pointer chasing = a miss per node).
- **Blocking/tiling** (matrix multiply in sub-blocks that fit the cache), **struct of arrays** vs array of structs, avoid **false sharing**, keep hot data compact, **align** data, use **prefetch hints** sparingly.
- **TLB vs cache** (OS notes Unit 8): the TLB caches *address translations*, the cache caches *data*. A memory access: virtual address → **TLB** (translation; page walk on a miss; page fault if not resident) → physical address → **L1/L2/L3** (cache lookup; with **VIPT** L1 caches the index uses virtual bits while the tag uses the physical address) → DRAM on a miss → disk on a page fault.
- **Embedded caveat:** memory-mapped device registers must be **uncacheable** (and accessed via `volatile`), or reads would return stale cached values.

**"Given scenarios (cache/paging), what would you do to make the system efficient?" (a Qualcomm panel):** improve locality (data layout and access order), increase TLB reach with **huge pages**, size working sets to fit caches, reduce page faults (pre-faulting, locking critical pages), avoid false sharing, use appropriate cache/associativity and prefetching, and measure with **performance counters** (`perf stat`: cache-misses, branch-misses, IPC).

## B.9 Embedded systems and ARM basics

**ARM families: Cortex-A** (application processors with MMU: phones, Linux), **Cortex-R** (real-time, safety), **Cortex-M** (microcontrollers: no MMU, low power, deterministic interrupts). Qualcomm's Snapdragon SoCs use ARM-based CPU cores alongside DSP/GPU/modem blocks.

**Programmer's model (AArch32 / Cortex-M):** registers **R0–R12** (general), **R13 = SP** (MSP/PSP: main and process stacks), **R14 = LR** (link register: return address), **R15 = PC**, **xPSR/CPSR** (flags **N, Z, C, V** + mode). **Load/store architecture** (only `LDR/STR` touch memory), **Thumb/Thumb-2** (16/32-bit mixed encoding for code density), AArch64 has 31 64-bit registers.

**Exceptions and interrupts (Cortex-M): vector table** at the start of memory: initial **SP value**, **Reset handler**, NMI, **HardFault**, **SVC** (system call), **PendSV** (context switch in RTOSes), **SysTick** (periodic timer tick), then peripheral IRQs. **NVIC** provides priorities, nesting, masking; hardware automatically stacks `R0–R3, R12, LR, PC, xPSR`.

**Boot/startup sequence:** after reset the CPU loads SP and PC from the vector table → the **reset handler** (1) **copies initialized data (`.data`) from flash to RAM**, (2) **zeroes `.bss`** , (3) sets up clocks/stack/heap, (4) calls constructors (C++) and **`main()`** . The **linker script** decides where `.text` (flash), `.data/.bss/heap/stack` (RAM) live. A **bootloader** can verify and load the application.

**Memory-mapped peripheral access (the idiom interviewers love):**

```
#define GPIOA_ODR  (*(volatile uint32_t *)0x40020014u)   // output data register at a fixed address
#define LED_PIN    5

GPIOA_ODR |=  (1u << LED_PIN);     // set bit: LED on   (read-modify-write)
GPIOA_ODR &= ~(1u << LED_PIN);     // clear bit: LED off
GPIOA_ODR ^=  (1u << LED_PIN);     // toggle

volatile uint32_t flag = 0;                       // shared between ISR and main loop
void TIM2_IRQHandler(void) { TIM2_SR &= ~1u; flag = 1; }   // ISR: acknowledge the source, set a flag, return quickly
```

`volatile` is mandatory for registers and ISR-shared variables; `const volatile` for read-only status registers; **read-modify-write is not atomic** (an interrupt in between can corrupt it: use atomic bit-set registers (BSRR), bit-banding, or disable interrupts briefly).

**Common peripherals and buses:**

| Interface | Wires | Speed | Notes |
|---|---|---|---|
| UART | TX, RX (async, no clock), baud rate agreement | up to ~Mbps | Point-to-point serial, start/stop bits, optional parity |
| SPI | MOSI, MISO, SCLK, CS per slave (synchronous) | 10s of MHz | Full duplex, fast, more wires |
| I²C | SDA, SCL (open-drain, pull-ups), addressed slaves | 100 kHz– 3.4 MHz | Multi-device on 2 wires, slower, ACK per byte |
| GPIO, ADC/DAC, PWM/timers, DMA, watchdog, RTC, CAN, USB |  |  | Know what each does and a typical use |

**Bare-metal vs RTOS:** a **super-loop** with interrupts vs an **RTOS** (FreeRTOS, Zephyr) providing **tasks/threads, a priority scheduler, queues, semaphores, mutexes (with priority inheritance), timers**; trade-offs: determinism and footprint vs structure and scalability. **Real-time concepts:** deadlines, **interrupt latency**, jitter, priority inversion (OS notes Unit 5.5), WCET.

**Other embedded points: debouncing** switches, **watchdog timers**, **low-power modes** (sleep, wake on interrupt), **endianness** in protocols, **stack sizing** (no virtual memory to save you), **memory protection (MPU)**, **JTAG/SWD** debugging, **cross-compilation**, avoiding dynamic allocation after initialization, `static` buffers, fixed-width types, and **MISRA C** style rules.

## B.10 COA/embedded questions your seniors were asked

**Q1. What is the data bus, control bus and address bus? How does bus width matter? (Qualcomm)** B.4: address bus (unidirectional, width = addressable memory, 2ⁿ), data bus (bidirectional, width = bits per transfer), control bus (read/write, clock, interrupt, bus grant). Bandwidth = width × frequency.

**Q2. What are interrupts? Types? What happens in memory when an interrupt occurs? (Qualcomm)** B.4: hardware (maskable, NMI) vs software/exceptions; the CPU stacks the context, jumps to the ISR through the vector table, restores on return; ISR rules.

**Q3. Kernel mode vs user mode (Qualcomm).** B.5 and OS notes Unit 1.5.

**Q4. "Do you know machine language? Tell me about ARM." (Qualcomm)** B.3 and B.9: be honest, explain the ISA/assembly relation, show the 2-line ARM example, and talk about registers, load/store, Thumb, exceptions.

**Q5. Explain from the point where an application requests a page to fetching it from disk (paging, TLB, cache). (Qualcomm)** The B.8 flow plus OS notes Units 8–9: virtual address → TLB hit/miss → page table walk → page fault → disk read (DMA, interrupt) → update page table/TLB → restart instruction → cache lookup.

**Q6. TLB vs cache; multi-level cache with TLB; scenarios to make the system efficient. (Qualcomm)** B.8.

**Q7. Why is the size of `int` 4 bytes; struct padding; 32-bit vs 64-bit systems? (Qualcomm)** C/C++ notes Units 2, 7 and Q18–Q19 in Unit 14: word size and alignment; x64 has more registers and bigger address space.

**Q8. A real situation where not using `volatile` crashes an embedded program. (Qualcomm)** An ISR sets `flag` and the main loop does `while(!flag);`: without `volatile` the compiler caches `flag` in a register, the loop never exits. Likewise a hardware status register polled in a loop. (C/C++ notes 4.5)

**Q9. Why are logical addresses 32/64 bits, not a billion? (NVIDIA)** OS notes Unit 8.7 / C notes Q30: fixed by the architecture's address/datapath width; more bits = more hardware cost and slower page-table walks.

**Q10. What happens internally when a program runs after memory is allocated? Explain the internal working after the executable is generated. (NVIDIA)** Compile→link (ELF) → `execve` loads segments, sets up page tables lazily → PC set to `_start` → demand paging, cache fills, scheduler dispatch (OS notes Unit 2.4; C notes Unit 1.2).

**Q11. Sorted vs unsorted array sum timing (OS/COA).** B.7 (branch prediction + locality).

**Q12. System call internals, how the kernel identifies the requested service. (NVIDIA)** OS notes Unit 2.1.

**Q13. Difference between RISC and CISC; pipelining and hazards; cache mapping; write policies; Amdahl's law (expected).** B.3, B.6–B.8 summaries above.

---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 Von Neumann machine and the system bus (Qualcomm: data/control bus, bus width)

```
          +---------------------------- CPU ----------------------------+
          |  Control Unit   ALU   Registers (PC, IR, MAR, MDR, SP, GPRs) |
          +--------+----------------+-------------------+---------------+
                   |                |                   |
   ADDRESS BUS ====+================+===================+====  (CPU -> memory/devices, unidirectional)
   DATA BUS    ====+================+===================+====  (bidirectional, width = bits per transfer)
   CONTROL BUS ====+================+===================+====  (read/write, clock, IRQ, bus grant ...)
                   |                |                   |
              +----------+   +-------------+    +----------------+
              |  Memory  |   | I/O devices |    | DMA controller |
              +----------+   +-------------+    +----------------+
 n-bit address bus -> 2^n addressable bytes ; bandwidth = width × clock × transfers per cycle
```

### V.2 Five-stage pipeline and hazards

```
 cycle:      1    2    3    4    5    6    7
 instr 1:   IF   ID   EX   MEM  WB
 instr 2:        IF   ID   EX   MEM  WB
 instr 3:             IF   ID   EX   MEM  WB
 ideal CPI = 1 ; k stages, n instructions -> k + n - 1 cycles

 DATA hazard (RAW):  ADD r1,r2,r3 ; SUB r4,r1,r5  -> forwarding EX->EX, or stall (load-use: 1 bubble)
 CONTROL hazard:     branch outcome known late -> branch prediction + flush on mispredict
 STRUCTURAL hazard:  two stages need one resource (single memory port) -> split I/D caches
```

### V.3 In-order vs out-of-order execution (SAP: "how does the compiler/hardware handle OoO?")

```
 Fetch/Decode (in order) -> Rename registers (removes WAR/WAW false deps)
   -> Reservation stations / issue queue: instruction waits until its operands are ready
   -> execute OUT OF ORDER on free functional units
   -> Reorder Buffer (ROB): results RETIRE IN ORDER (precise exceptions, mispredict recovery)
```
Out-of-order execution is done by **hardware at run time** (Tomasulo's algorithm, ROB); the compiler does **static instruction scheduling** (reordering independent instructions, loop unrolling, software pipelining) using the dependence graph (DAG) built in the back end after instruction selection, based on data dependences it can prove at compile time. VLIW machines rely fully on the compiler.

### V.4 Memory hierarchy and a cache address breakdown

```
 Registers  < 1 ns     ~KB
 L1 cache   ~1 ns      32–64 KB per core (split I/D)
 L2 cache   ~4 ns      256 KB–2 MB
 L3 cache   ~10–20 ns  several MB, shared
 DRAM       ~60–100 ns GBs
 SSD        ~50–100 µs
 HDD        ~5–10 ms

 32-bit address, 32 KB cache, 64 B blocks, 4-way set associative:
 sets = 32K / (64 × 4) = 128 -> index = 7 bits ; offset = log2 64 = 6 bits ; tag = 32 - 7 - 6 = 19 bits
 | tag (19) | index (7) | offset (6) |
 AMAT = hit time + miss rate × miss penalty   (multi-level: L1 hit + L1 miss × (L2 hit + L2 miss × mem))
```

### V.5 Virtual address → data (Qualcomm: "explain everything from the application requesting a page to fetching it from disk")

```
 CPU issues VA ─> TLB lookup ─hit─> PA ─> L1/L2/L3 cache ─hit─> data
                     │miss                    │miss -> DRAM
                     v
              page-table walk (multi-level: PML4 -> PDPT -> PD -> PT), possibly cached
                     │ PTE valid? ─yes─> fill TLB, retry
                     │ no
                     v
              PAGE FAULT (trap to kernel): find frame (free list or evict a victim via
              LRU/clock; write back if DIRTY) -> schedule disk read -> process BLOCKED
              -> I/O completes (interrupt) -> update PTE (valid, frame no.) -> process READY
              -> restart the faulting instruction
 TLB vs cache: TLB caches TRANSLATIONS (VA page -> frame); data caches cache DATA (by address).
```

### V.6 Interrupt handling step by step (Qualcomm, NVIDIA)

```
 device raises IRQ -> interrupt controller (GIC/APIC) -> CPU finishes current instruction
 -> save PC + status (CPSR/flags), switch to kernel mode + kernel stack, mask lower priority IRQs
 -> vector table: jump to ISR for that IRQ number
 -> ISR: save registers, acknowledge device, minimal work, schedule bottom half
 -> restore registers, return-from-interrupt (restores PC + mode)
 Types: hardware (maskable / non-maskable NMI), software interrupts/traps (syscalls), exceptions
 (faults: page fault, div-by-zero; aborts). Polling vs interrupts vs DMA for I/O.
```

## ➕ Gaps Filled

- **Why is `int` 4 bytes?** It's chosen by the compiler/ABI, not the C standard (standard only says ≥ 16 bits): 32-bit arithmetic is natural and efficient on 32- and 64-bit CPUs, and LP64/LLP64 keep `int` at 32 bits for compatibility (see the C notes, "Why is int 4 bytes?").
- **"Do you know machine language?" / ARM:** see B.3 and B.9 above; be ready to read `add r0, r0, r1; bx lr` and explain registers r0–r3 for arguments, LR for return address, CPSR flags, and ARM's load/store RISC design.
- **Summing a sorted vs unsorted array (Oleria):** branch prediction effect; see OS notes A.6.
