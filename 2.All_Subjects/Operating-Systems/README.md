[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Operating Systems.pdf](<Operating Systems.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Operating Systems: Complete Interview Notes

## UNIT 1: Introduction to Operating Systems

### 1.1 What is an Operating System?

A computer has hardware: CPU, RAM, disk, keyboard, network card. Writing a program that directly drives all of this is painful. Imagine every app author having to write code to talk to the specific SSD in your laptop.

An **Operating System (OS)** is system software that sits between the hardware and the user programs. It does two jobs:

1. **Resource manager.** It decides who gets the CPU, how much memory each program gets, who can use the disk, and so on. Without it, programs would fight over resources.
2. **Extended machine (abstraction provider).** It hides ugly hardware details behind clean abstractions: *process* (an abstraction of a running program), *file* (an abstraction of disk blocks), *address space* (an abstraction of RAM), *socket* (an abstraction of a network card).

```
+-----------------------------------------------+
|   User applications (Chrome, VS Code, games)  | +-----------------------------------------------+
|   System libraries (libc, shell, GUI)         | +===============================================+  <- system call interface
|   OPERATING SYSTEM KERNEL                     |
|   (process mgmt, memory mgmt, file system,    |
|    device drivers, networking, security)      | +===============================================+
|   HARDWARE (CPU, RAM, Disk, NIC, ...)         | +-----------------------------------------------+
```

*"An OS is system software that manages hardware resources and provides abstractions and services so that application programs can run conveniently, efficiently and safely."*

### 1.2 Goals of an OS

- **Convenience:** easy to use (GUI, shell).
- **Efficiency:** use CPU, memory and I/O well.
- **Ability to evolve:** support new hardware.
- **Protection and security:** one program must not corrupt another or the OS.

### 1.3 Functions of an OS

|  | Function |  | What it does |
|---|---|---|---|
| Process management |  | Create, schedule, terminate processes; sync and communication |  |
| Memory management |  | Allocate and free RAM, virtual memory, protection |  |
| File management |  | Files, directories, permissions |  |
| Device management |  | Drivers, buffering, spooling |  |
| Security and protection |  | Authentication, access control |  |
| Networking |  | Protocol stacks, sockets |  |
| User interface |  | Shell and GUI |  |

### 1.4 Kernel vs OS vs Shell

- **Kernel:** the core, always-in-memory part of the OS that runs with full hardware privilege.
- **Shell:** a program (bash, zsh) that takes your commands and asks the kernel to execute them. It is a *user-space program*, not part of the kernel.
- **OS:** kernel + system utilities + libraries + shell.

### 1.5 User Mode vs Kernel Mode

**The problem:** if any program could execute any CPU instruction, a buggy or malicious program could halt the CPU, overwrite another program's memory, or reformat the disk.

**Solution: hardware-supported privilege levels.** The CPU has a **mode bit**:

|  |  | Kernel mode (supervisor, mode bit = 0) | User mode (mode bit = 1) |
|---|---|---|---|
| Who runs here | OS kernel |  | Applications |
| Privileged instructions | Allowed (I/O, halt, change page tables, disable interrupts) |  | Not allowed; the CPU raises an exception |
| Memory access | All memory |  | Only its own address space |

(On x86 these are *rings*: ring 0 is the kernel and ring 3 is user. On ARM they are EL0/EL1.)

**How does a user program ask the kernel for help?** Through a **system call**, which deliberately switches the CPU into kernel mode, runs *kernel-chosen* code, then switches back.

**Mode switch vs context switch:** a *mode switch* is user↔kernel within the same process (cheap). A *context switch* is switching from one process/thread to another (more expensive).

### 1.6 Types of Operating Systems

1. **Batch OS:** jobs with similar needs are batched and run one after another with no user interaction. Poor CPU use during I/O.
2. **Multiprogramming OS:** several jobs are kept in memory. When one waits for I/O, the CPU switches to another. Goal: maximize **CPU utilization**.
3. **Multitasking / Time-sharing OS:** an extension of multiprogramming where the CPU switches so rapidly (every few ms) that each user thinks they have the machine. Goal: minimize **response time**.
4. **Multiprocessing OS:** more than one CPU/core. Can be *symmetric (SMP)*, where all CPUs are equal, or *asymmetric*, with a master/slave split.
5. **Real-time OS (RTOS):** must meet deadlines. *Hard* RTOS: missing a deadline is a failure (airbag controller). *Soft* RTOS: occasional misses are tolerable (video streaming). Examples: FreeRTOS, VxWorks.
6. **Distributed OS:** many machines appear as one system.
7. **Embedded OS:** small, specialized (router, washing machine).

**Multiprogramming vs Multitasking vs Multiprocessing vs Multithreading** (a classic):

|  | Term |  | Meaning |
|---|---|---|---|
| Multiprogramming |  | Many programs in memory; switch on I/O wait |  |
| Multitasking |  | Multiprogramming + time slicing; switch even without I/O |  |
| Multiprocessing |  | Multiple physical CPUs/cores executing truly in parallel |  |
| Multithreading |  | Multiple threads inside one process |  |

### 1.7 OS Structures (Architectures)

**Monolithic kernel:** the entire OS (scheduler, file system, drivers, memory manager) runs in one big kernel address space. *Pros:* fast, since function calls are cheap. *Cons:* a bug in one driver can crash the whole system; hard to maintain. *Examples:* Linux, traditional Unix.

**Microkernel:** only the bare minimum (IPC, basic scheduling, basic memory management) is in the kernel. File systems and drivers run as user-space servers. *Pros:* reliable, secure, modular. *Cons:* slower, since services communicate by message passing, which means many context switches. *Examples:* Minix, QNX, L4.

**Hybrid kernel:** a mix. *Examples:* Windows NT, macOS (XNU).

**Layered approach:** the OS is divided into layers, and each layer uses only the one below it. Clean, but there is overhead.

**Modular kernel (Linux):** monolithic, but you can load or unload pieces (modules) at runtime (`insmod`, `modprobe`).

```
MONOLITHIC                      MICROKERNEL
+-------------------+           +-----------+ +---------+ +---------+
| FS | Sched | Mem  |           | File Svr | | Driver  | | Network |   <- user space | Drivers | Network |           +-----+-----+ +----+----+ +----+----+ +-------------------+                 |  IPC msgs  |           |
   (all in kernel)                +----v------------v-----------v----+
                                  | Microkernel: IPC, sched, memory  |
                                  +----------------------------------+
```

### 1.8 Booting Process

1. Power on: CPU starts executing firmware at a fixed address (**BIOS/UEFI**).
2. **POST** (Power-On Self Test) checks hardware.
3. Firmware finds a bootable device and loads the **bootloader** (GRUB, Windows Boot Manager).
4. Bootloader loads the **kernel** into memory and passes control to it.
5. The kernel initializes memory management, drivers and the scheduler, then starts the first user process (**init / systemd**, PID 1).
6. Init starts services and the login prompt or GUI.

## UNIT 2: System Calls, Interrupts, Traps and Signals

### 2.1 System Calls

A **system call** is the controlled doorway through which a user program requests a service from the kernel (open a file, create a process, allocate memory).

**Categories:**

|  | Category |  | Examples (Linux) |
|---|---|---|---|
| Process control |  | fork, exec, exit, wait | fork |
| File management |  | open, read, write, close, lseek |  |
| Device management |  | ioctl, read, write |  |
| Information maintenance |  | getpid, time |  |
| Communication |  | pipe, socket, shmget, mmap |  |
| Protection |  | chmod, chown |  |

**API vs system call:** programmers usually call library functions (like `printf` from libc). `printf` formats the text and eventually calls the `write()` system call. The library function is the *API*; `write` is the actual *system call*.

#### Exactly what happens when you call a system call (frequently asked: "how does the kernel know which service you asked for?")

1. The user program calls a wrapper such as `write(fd, buf, n)` in libc.

| er (for example, write n other registers (rdi, | write |  |  |  |
|---|---|---|---|---|
|  |  | rdi | , | rsi |

specific register (`rax`) and the arguments in other registers (`rdi`, `rsi`, `rdx`...).

3. It executes a special instruction: `syscall` (older: `int 0x80`, or `sysenter`). This instruction is a **trap**: the CPU switches to kernel mode and jumps to a fixed, kernel-controlled address (the system call entry point). The user cannot choose where to jump. That is a key security point.
4. The kernel saves user registers, then uses the system call number as an **index into the system call table** (an array of function pointers) to find the right kernel function (`sys_write`).
5. The kernel **validates the arguments** (is the pointer valid? does the process have permission?), then does the work.
6. The result is placed in `rax`; the kernel restores registers and executes `sysret`/`iret`, which drops back to user mode.
7. The wrapper returns the result (or sets `errno` on error).

```
User:  write(1, "hi", 2)
         |  rax=1 (syscall #), rdi=1, rsi=ptr, rdx=2
         v  `syscall` instruction (trap) --------------------------------------------- mode switch
Kernel: syscall_table[1] -> sys_write()
         validate -> copy data -> driver -> hardware
         result in rax
--------------------------------------------- mode switch
User:  continues, return value = bytes written
```

**Parameter passing methods:** registers (fast, limited), a memory block/table whose address is in a register (Linux when there are many params), the stack.

### 2.2 Interrupts

An **interrupt** is a signal that makes the CPU stop what it is doing, handle an event, then resume.

**Why?** Without interrupts the CPU would have to *poll* (keep checking if the keyboard was pressed). Polling wastes CPU. With interrupts the device taps the CPU on the shoulder.

**Types:**

- **Hardware interrupts (asynchronous):** from devices (keyboard, timer, disk, NIC). Can happen at any time. *Maskable* interrupts can be disabled; *non-maskable (NMI)* cannot (e.g. hardware failure).
- **Software interrupts / traps (synchronous):** caused by the program's own instruction (system call, breakpoint).
- **Exceptions (synchronous):** caused by a faulty instruction: divide by zero, invalid memory access (segmentation fault), **page fault**.

**Interrupt handling steps:**

1. Device raises an interrupt line.
2. CPU finishes the current instruction.
3. Hardware saves the minimum state (PC, flags) and switches to kernel mode.
4. CPU uses the **interrupt number** to index the **Interrupt Vector Table (IVT)** (x86 protected mode: **IDT**, Interrupt Descriptor Table) to find the **Interrupt Service Routine (ISR)** address.
5. ISR runs: saves other registers, services the device, and acknowledges it.
6. Restore state, return from interrupt (`iret`), and the interrupted program continues.

**Top half / bottom half:** the ISR (top half) must be *very fast* because interrupts may be disabled. It does the minimum and schedules the rest of the work (bottom half: softirq, tasklet, workqueue) to run later with interrupts enabled.

**Interrupt latency:** time between the interrupt occurring and the first instruction of the ISR. Very important for RTOS.

**Nested interrupts:** a higher-priority interrupt can interrupt a lower-priority ISR.

**DMA (Direct Memory Access):** instead of the CPU copying every byte from a disk to RAM, a DMA controller does the transfer and raises *one* interrupt when done. This frees the CPU.

### 2.3 Trap vs Interrupt vs Exception vs Signal (a common trick question)

|  |  | Source |  | Sync/Async |  | Example |
|---|---|---|---|---|---|---|
| Interrupt | External hardware |  | Asynchronous |  | Keyboard press, timer tick |  |
| Trap | Program deliberately |  | Synchronous |  | System call, breakpoint |  |
| Exception/Fault | Program error |  | Synchronous |  | Divide by 0, page fault |  |
| Signal | Software notification to a process from OS/another process |  | Asynchronous (to the process) |  | SIGINT (Ctrl+C), SIGSEGV |  |

A **signal** is a user-level notification mechanism. The kernel sets a flag in the target process, and when the process next runs, a **signal handler** executes (or the default action happens).

Common Linux signals:

|  | Signal |  | Meaning |  | Catchable? |
|---|---|---|---|---|---|
| SIGINT (2) |  | Ctrl+C |  | Yes |  |
| SIGTERM (15) |  | Polite terminate request |  | Yes |  |
| SIGKILL (9) |  | Force kill |  | No |  |
| SIGSTOP (19) |  | Pause |  | No |  |
| SIGSEGV (11) |  | Invalid memory access |  | Yes (but dangerous) |  |
| SIGCHLD (17) |  | Child terminated |  | Yes |  |
| SIGALRM |  | Timer expired |  | Yes |  |

```cpp
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

void handler(int sig) {
    write(1, "Caught SIGINT\n", 14);   // use async-signal-safe functions only
}
int main() {
    signal(SIGINT, handler);   // register handler
    while (1) pause();         // wait for signals
```

**Relation:** the hardware *exception* (e.g., invalid address) is turned by the kernel into a *signal* (SIGSEGV) delivered to the process.

### 2.4 "What happens when you run a program?" (the classic big question)

Suppose you type `./a.out` in the shell.

1. **Shell calls `fork()`**: the kernel creates a child process (copy of the shell, with a new PCB and PID).
2. **Child calls `execve("./a.out")`**: the kernel: o checks permissions and the executable format (**ELF** on Linux), o discards the child's old address space, o sets up a new address space: maps the code, data, creates the stack and heap, o loads the **dynamic linker** if the program uses shared libraries, o sets the program counter to the entry point (`_start`).
3. Memory is set up using **virtual memory**: pages are mapped lazily. Pages are loaded from disk only when touched (**demand paging**), causing page faults.
4. The process is put in the **ready queue**. The **scheduler** eventually picks it, and a **context switch** loads its registers onto the CPU.
5. The CPU executes instructions (fetch-decode-execute). When the program calls `printf`, a **system call** (`write`) is made. Output goes through a buffer (stdout is line-buffered for a terminal, fully buffered for a file) to the device driver, then to the terminal.
6. If it needs input (`scanf`), the process goes to the **waiting/blocked** state until the I/O completes (interrupt), then moves back to ready.
7. On `exit()`, the kernel frees memory and resources, the process becomes a **zombie** until the parent calls `wait()`, and the exit status is collected. The PCB is removed.
8. The shell, which was blocked in `wait()`, gets **SIGCHLD**/returns and prints the next prompt.

## UNIT 3: Processes

### 3.1 Program vs Process

- **Program:** a *passive* file on disk (the executable). Just bytes.
- **Process:** a program **in execution**. It is *active*, with a program counter, registers, stack, heap, open files, and so on.

One program can have many processes (open Chrome twice).

### 3.2 Process Memory Layout (very commonly asked)

```
High address  +--------------------+
              |       Stack        |  local variables, function frames,
              |         |          |  return addresses. Grows DOWN.
              |         v          |
              |                    |
              |         ^          |
              |         |          |
              |       Heap         |  malloc/new. Grows UP.
              +--------------------+
              |   .bss             |  UNinitialized globals/statics (zeroed)
              +--------------------+
              |   .data            |  Initialized globals/statics
              +--------------------+
              |   .rodata          |  string literals, constants
              +--------------------+
 Low address  |   .text (Code)     |  machine instructions (read-only)
              +--------------------+
```

|  | Segment |  | Stores |  | Notes |
|---|---|---|---|---|---|
| Text |  | Instructions |  | Read-only, can be shared among processes |  |
| Data |  | Initialized global/static vars |  |  |  |
| BSS |  | Uninitialized globals/statics |  | Takes no space in the executable file, just a size |  |
| Heap |  | Dynamic memory (malloc, new) |  | Programmer manages; leaks possible |  |
| Stack |  | Function call frames, locals |  | Automatic; stack overflow possible |  |

```cpp
int g = 5;            // .data
int u;                // .bss
static int s = 7;     // .data (static is NOT on stack or heap)
const char* str = "hi"; // pointer in .data, "hi" in .rodata

int main() {
    int local = 1;           // stack
    int *p = malloc(40);     // p on stack, 40 bytes on heap
```

**A stack frame** contains: function arguments, return address, saved frame pointer, local variables.

### 3.3 Process Control Block (PCB)

The kernel's record for each process (in Linux: `task_struct`). Contains:

- **PID**, parent PID
- **Process state**
- **Program counter** and **CPU registers** (saved on context switch)
- **CPU scheduling info:** priority, queue pointers
- **Memory management info:** page table pointer, base/limit
- **Accounting:** CPU time used
- **I/O status:** open file table, devices
- **Credentials:** user ID, permissions

### 3.4 Process States

```
        admitted                 scheduler dispatch
NEW ------------> READY <------------------------- (picked)
                   ^  |                                |
 I/O or event done |  |  interrupt (time slice over)   v
                   |  +------------------------> RUNNING --exit--> TERMINATED
                   |                                  |
                WAITING  <---- I/O or event wait -----+
                (BLOCKED)
```

- **New:** being created.
- **Ready:** in memory, waiting for the CPU.
- **Running:** executing on a CPU.
- **Waiting/Blocked:** waiting for I/O or an event.
- **Terminated:** finished, resources being freed.
- **Suspended (swapped out):** moved to disk to free memory (suspend-ready, suspend-wait).

### 3.5 Schedulers (long, medium, short)

|  | Scheduler |  | Also called |  | Job |  | Frequency |
|---|---|---|---|---|---|---|---|
| Long-term |  | Job scheduler |  | Picks which jobs from disk are admitted to memory; controls the degree of multiprogramming |  | Rare |  |
| Short-term |  | CPU scheduler |  | Picks which ready process gets the CPU next |  | Very frequent (ms) |  |
| Medium-term |  | Swapper |  | Swaps processes in/out of memory |  | Occasional |  |

The good mix is **I/O-bound** processes (short CPU bursts) plus **CPU-bound** processes (long CPU bursts).

**Dispatcher:** the module that actually gives CPU control to the process chosen by the short-term scheduler (context switch, switch to user mode, jump to the right location). **Dispatch latency** is the time it takes.

### 3.6 Context Switch

Switching the CPU from process A to process B.

**Steps:**

1. A timer interrupt (or A blocks or yields) enters the kernel.
2. The kernel **saves A's context** into A's PCB: program counter, general-purpose registers, stack pointer, status flags, floating point/vector state.
3. A's state changes (Running → Ready/Waiting).
4. The scheduler picks B.
5. The kernel **loads B's context** from B's PCB: registers, stack pointer, PC. It also **switches the address space** (loads B's page-table base register, e.g. CR3 on x86). The **TLB** is flushed unless it has process IDs (ASID/PCID).
6. B's state is set to Running; the CPU resumes B exactly where it left off.

**Why is it costly (overhead)?** Pure overhead, since no useful work is done during the switch. Plus indirect costs: **TLB flush** and **cold CPU caches** (B's data isn't in the cache), pipeline flush.

**Thread context switch within the same process is cheaper**, because the address space does not change (no page table switch or TLB flush).

### 3.7 Process Creation: fork, exec, wait, exit

#### fork()

Creates a **child** process that is a near-exact copy of the parent.

- Returns **0 in the child**, **child's PID in the parent**, **-1 on failure**.
- The child gets a copy of the parent's address space (modern OS use **Copy-On-Write (COW)**: pages are shared read-only and copied only when either process writes).

```cpp
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    printf("Before fork\n");
    pid_t pid = fork();
    if (pid < 0) {
        perror("fork failed");
    } else if (pid == 0) {
        printf("Child: pid=%d, parent=%d\n", getpid(), getppid());
    } else {
        wait(NULL);            // wait for child
        printf("Parent: child was %d\n", pid);
    }
    return 0;
```

**Classic question: how many processes are created by n consecutive `fork()` calls?** `2^n` total, so `2^n - 1` new ones.

```
fork(); fork(); fork();   // total processes = 2^3 = 8
printf("hi\n");           // printed 8 times
```

With a condition: `if (fork() && fork()) fork();` Work out the tree: the first fork gives P and C1. In P, fork() returns nonzero, so the second fork runs (gives P and C2); P has both nonzero, so the third fork runs. C1 got 0, so it short-circuits. Count: P, C1, C2, C3 (from the third fork), and the child of the third fork is C3. Total = **5**? Let's recount: P→C1 (first fork). P evaluates second fork → C2. Both P and C2 see their own return values: P gets nonzero (true), C2 gets 0 (false). So only P runs the third fork → C3. Processes: P, C1, C2, C3 = **4**. Always draw the tree.

#### exec() family

`execl, execv, execvp, execve...` **Replace** the current process's memory image with a new program. The PID stays the same. It **does not return** on success.

**fork + exec** is how a shell launches a command:

```cpp
pid_t pid = fork();
if (pid == 0) {
    execlp("ls", "ls", "-l", NULL);   // child becomes `ls`
    perror("exec failed");           // only reached on error
    _exit(1);
}
wait(NULL);                          // shell waits
```

**Why separate fork and exec?** Between them, the child can set up redirection, pipes, and change the environment, which is how `ls > out.txt` and `a | b` work.

#### wait() and exit()

- `exit(status)`: process terminates, status is stored in the PCB.
- `wait()`: parent blocks until a child exits, reads the exit status, and the child's PCB is released (**reaping**).

### 3.8 Zombie and Orphan Processes

- **Zombie (defunct):** o A **zombie process** is a process that has completed execution, but its parent has not yet collected its exit status using wait(). o Child process finishes execution. o Its resources are mostly released. o Its entry still remains in the process table because the parent hasn't called wait(). o It is called a zombie because it has terminated but still has a process table entry. o Suppose the child finishes before the parent. The child becomes a zombie until the parent collects its exit status.
- **Orphan:** An **orphan process** is a process whose parent has terminated while the child is still executing. `▫` Parent process terminates. `▫` Child process is still running. `▫` The child gets adopted by a system process (typically init or systemd on Linux). `▫` The adopted process's parent will eventually collect its exit status.

**Daemon:** a background process with no controlling terminal, usually created as an orphan on purpose.

### 3.9 Inter-Process Communication (IPC)

Processes have **separate address spaces**, so to talk they need OS help.

#### A) Shared Memory

The OS maps the same physical memory region into both processes' address spaces. *Fastest* IPC, because after setup there are no system calls per message. But the processes must **synchronize** themselves (semaphores/mutex) to avoid race conditions.

```cpp
// Writer
int id = shmget(1234, 4096, IPC_CREAT | 0666);
char *mem = shmat(id, NULL, 0);
strcpy(mem, "hello");
// Reader attaches with the same key and reads mem
```

Also: `mmap` with `MAP_SHARED`, and POSIX `shm_open`.

#### B) Message Passing

The kernel copies messages between processes via `send`/`receive`. Slower (kernel involvement and copying) but easier and safer, with no sharing and no shared-memory races. Good for distributed systems.

#### C) Pipes

- **Unnamed pipe:** unidirectional byte stream between *related* processes (parent-child). `pipe(fd)` gives `fd[0]` = read end and `fd[1]` = write end. This is what the shell's `|` uses.
- **Named pipe (FIFO):** has a name in the file system (`mkfifo`), usable by unrelated processes.

```cpp
int fd[2];
pipe(fd);
if (fork() == 0) {          // child writes
    close(fd[0]);
    write(fd[1], "hi", 3);
} else {                    // parent reads
    close(fd[1]);
    char buf[10];
    read(fd[0], buf, 10);
    printf("%s\n", buf);
}
```

**How the shell implements `ls | wc -l` (asked to write this at MathWorks):**

```cpp
int fd[2]; pipe(fd);
if (fork() == 0) {            // child 1: ls
    dup2(fd[1], STDOUT_FILENO); // stdout -> pipe write end
    close(fd[0]); close(fd[1]);
    execlp("ls", "ls", NULL);
}
if (fork() == 0) {            // child 2: wc
    dup2(fd[0], STDIN_FILENO);  // stdin <- pipe read end
    close(fd[0]); close(fd[1]);
    execlp("wc", "wc", "-l", NULL);
}
close(fd[0]); close(fd[1]);
wait(NULL); wait(NULL);
```

**`dup` / `dup2`:** `dup(fd)` returns the *lowest unused* file descriptor that refers to the same open file. `dup2(old, new)` makes `new` refer to the same file as `old` (closing `new` first if needed). Used for redirection.

#### D) Others

- **Message queues** (`msgget`, POSIX `mq_open`): kernel-managed queues of messages.
- **Sockets:** communication across a network or locally (Unix domain sockets).
- **Signals:** simple notifications.
- **Memory-mapped files.**

|  | IPC |  | Speed |  | Direction |  | Related procs only? |  | Sync needed? |
|---|---|---|---|---|---|---|---|---|---|
| Shared memory |  | Fastest |  | Both |  | No |  | Yes, by you |  |
| Pipe |  | Medium |  | One-way |  | Yes |  | Built-in blocking |  |
| FIFO |  | Medium |  | One-way |  | No |  | Built-in |  |
| Message queue |  | Medium |  | Both |  | No |  | Built-in |  |
| Socket |  | Slower |  | Both |  | No (even across machines) |  | Built-in |  |

## UNIT 4: Threads

### 4.1 What is a Thread?

A process is heavy: it has its own address space, file table, and so on. Creating one (`fork`) and switching between them is expensive. Often we just want **several flows of execution doing related work in the same program** (a browser: one thread renders, one downloads, one handles the UI).

A **thread** is the smallest unit of CPU scheduling, a *lightweight process*. A process can contain many threads, and they **share** most resources.

```
        ONE PROCESS
+---------------------------------------------------+
|  SHARED by all threads:                           |
|   Code (text) | Data/BSS | Heap | Open files      |
|   Signal handlers | Address space | PID           |
|                                                   |
|  Thread 1        Thread 2        Thread 3         |
|  +--------+      +--------+      +--------+       |
|  | Stack  |      | Stack  |      | Stack  |       |   <- PRIVATE
|  | Regs   |      | Regs   |      | Regs   |       |   <- PRIVATE
|  | PC     |      | PC     |      | PC     |       |   <- PRIVATE
|  | TID    |      | TID    |      | TID    |       |   <- PRIVATE
|  +--------+      +--------+      +--------+       | +---------------------------------------------------+
```

**Private per thread:** stack, program counter, registers, thread ID, errno, thread-local storage (TLS), signal mask. **Shared:** code, global/static data, heap, open file descriptors, current directory.

### 4.2 Why Threads? (Benefits)

1. **Responsiveness:** the UI stays alive while another thread works.
2. **Resource sharing:** cheap shared memory, with no IPC needed.
3. **Economy:** creating and context-switching a thread is far cheaper than a process (no new address space, no TLB flush).
4. **Scalability:** use multiple cores in parallel.

### 4.3 Process vs Thread (ALWAYS asked)

|  |  | Process |  | Thread |
|---|---|---|---|---|
| Definition | Program in execution |  | Unit of execution inside a process |  |
| Address space | Separate |  | Shared with sibling threads |  |
| Creation/termination cost | High |  | Low |  |
| Context switch | Slow (page table switch, TLB flush) |  | Fast |  |
| Communication | IPC (pipes, sockets, shared mem) |  | Directly through shared memory |  |
| Isolation | Strong: one crash doesn't kill others |  | Weak: one thread crash can kill the whole process |  |
| PCB | Own PCB |  | Own TCB (Thread Control Block), shares the process's PCB |  |
| Need for sync | Only when using shared IPC |  | Almost always |  |

**Say it in the interview:** *"A thread is a lightweight unit of execution. Threads of the same process share code, data, heap and open files, but each has its own stack, registers and program counter. So creation and switching are cheaper and communication is easier, but there is no isolation and I need synchronization to avoid races."*

### 4.4 User-Level vs Kernel-Level Threads

1. **User-Level Threads (ULT)** User-level threads are threads managed by a thread library in user space. The kernel is not directly aware of the individual threads.
    - Thread creation and management are handled by a user-level library.
    - Creating and switching threads is generally faster because kernel involvement is not required.
    - The kernel sees the process as a single schedulable entity in a many-to-one model.
    - If one thread makes a blocking system call, the entire process may get blocked in this model.
    - In a many-to-one model, threads cannot execute in parallel on multiple CPU cores.

**Example:** A user-level thread library manages multiple threads within an application without asking the kernel to manage each thread separately.

2. **Kernel-Level Threads (KLT)** Kernel-level threads are managed directly by the OS kernel.
    - The kernel knows about each individual thread.
    - Thread creation and context switching involve kernel operations.
    - If one thread blocks, other threads of the same process can continue executing.
    - Multiple threads can run simultaneously on multiple CPU cores.
    - Management has relatively higher overhead due to kernel involvement.

**"What happens if one thread crashes with a page fault / segfault?"**

- A *legitimate* page fault (page not in RAM) is handled by the OS: only that thread blocks while the page is loaded. With **kernel threads**, other threads keep running. With **user-level threads**, the kernel sees one process, so the *whole process* blocks.
- An *illegal* access (segmentation fault) sends SIGSEGV to the **process**, and by default the **entire process dies**, since all threads share the address space.

### 4.5 Multithreading Models

```
Many-to-One         One-to-One            Many-to-Many
U U U               U  U  U               U U U U
 \|/                |  |  |                \|X|/
  K                 K  K  K                K K K
```

- **Many-to-one:** many user threads map to one kernel thread. No parallelism; one blocking call blocks all.
- **One-to-one:** each user thread maps to a kernel thread (Linux and Windows). Parallel, but there is a limit on the number of threads.
- **Many-to-many:** M user threads multiplexed onto N kernel threads (N ≤ M). Flexible but complex (Go's goroutines are similar).

### 4.6 POSIX Threads (pthreads) Code

```cpp
#include <pthread.h>
#include <stdio.h>

void* worker(void* arg) {
    int id = *(int*)arg;
    printf("Hello from thread %d\n", id);
    return NULL;
}

int main() {
    pthread_t t[3];
    int ids[3] = {0, 1, 2};
    for (int i = 0; i < 3; i++)
        pthread_create(&t[i], NULL, worker, &ids[i]);
    for (int i = 0; i < 3; i++)
        pthread_join(t[i], NULL);    // wait for the thread to finish
    return 0;
```

- `pthread_create(&tid, attr, func, arg)`: starts a thread running `func(arg)`.
- `pthread_join(tid, &retval)`: **blocks until that thread finishes**, and collects its return value (like `wait()` for processes). Without join, the main thread may exit and kill the process (and all threads) before they finish. Also, a joined thread's resources are freed; unjoined joinable threads leak like zombies.
- `pthread_detach`: the thread cleans itself up on exit and cannot be joined.
- `pthread_exit`: terminates the calling thread only. (`exit()` terminates the **whole process**.)

**Common bug:** passing the address of a loop variable (`&i`) to threads. The value may change before the thread reads it. Use a separate array as above.

### 4.7 Multithreading vs Forking

|  | Threads |  | fork() |
|---|---|---|---|
| Share memory, so easy and fast data sharing |  | Separate memory, so you need IPC |  |
| Cheap to create |  | Costly (even with COW) |  |
| Fast context switch |  | Slower |  |
| One bug can crash all |  | Crash isolation |  |
| Needs locks |  | Fewer sync problems |  |

Use **threads** when tasks share a lot of data and need low overhead. Use **processes** when you need isolation, stability, or security (Chrome uses a process per tab).

**fork() in a multithreaded program:** only the *calling thread* is duplicated in the child. Other threads vanish. This can leave locks in a locked state, so the recommendation is to call `exec` right after `fork`.

### 4.8 Thread Pools

Creating a thread for every request is wasteful. A **thread pool** creates N worker threads at startup. Tasks go into a queue, and idle workers pick them up. Benefits: avoids creation overhead, limits the number of threads (prevents resource exhaustion). Web servers and your P2P projects use this.

### 4.9 Thread Safety and Related Terms

- **Thread-safe code** works correctly when called from many threads at once.
- **Reentrant function:** can be interrupted and called again safely before the first call finishes. It uses no static/global state. (`strtok` is non-reentrant; `strtok_r` is reentrant.)
- **Thread-Local Storage (TLS):** each thread gets its own copy of a variable (`__thread` or `thread_local`). `errno` is an example.
- **Python GIL:** CPython has a Global Interpreter Lock, so only one thread executes Python bytecode at a time. Threads help for I/O but not for CPU-bound parallelism (use multiprocessing).
- **Concurrency vs Parallelism:** *Concurrency* is dealing with many things at once (interleaving, possible on one core). *Parallelism* is doing many things at the *same instant* (needs multiple cores).

## UNIT 5: CPU Scheduling

### 5.1 Why Scheduling?

Processes alternate between **CPU bursts** (computing) and **I/O bursts** (waiting). Scheduling picks which *ready* process runs next so the CPU is never idle and users are happy.

**When does the scheduler run?**

1. Running → Waiting (I/O request)
2. Running → Ready (timer interrupt)
3. Waiting → Ready (I/O done)
4. Process terminates
- **Non-preemptive:** only at (1) and (4). A process keeps the CPU until it blocks or finishes.
- **Preemptive:** the OS can also take the CPU away at (2) and (3). Required for time-sharing, but it causes race conditions and overhead.

### 5.2 Scheduling Criteria and Terms

|  | Term |  | Meaning |  | Formula |
|---|---|---|---|---|---|
| Arrival Time (AT) |  | When the process enters the ready queue |  |  |  |
| Burst Time (BT) |  | CPU time required |  |  |  |
| Completion Time (CT) |  | When it finishes |  |  |  |
| Turnaround Time (TAT) |  | Total time in the system |  | CT - AT |  |
| Waiting Time (WT) |  | Time spent in the ready queue |  | TAT - BT |  |
| Response Time (RT) |  | First CPU time minus arrival |  | first_run - AT |  |
| Throughput |  | Processes completed per unit time |  |  |  |
| CPU Utilization |  | % of time CPU is busy |  |  |  |

**Goal:** maximize CPU utilization and throughput; minimize turnaround, waiting and response time.

### 5.3 Algorithms, With Worked Examples

#### FCFS (First Come First Served), non-preemptive

Run in arrival order. Simple, uses a FIFO queue.

**Convoy effect:** short processes stuck behind one long process.

Example: P1 (BT 24), P2 (3), P3 (3), all arrive at 0.

```
| P1                       | P2  | P3  |
0                          24    27    30
WT: P1=0, P2=24, P3=27  ->  avg = 17
```

If the order were P2, P3, P1: WT = 0, 3, 6, so avg = **3**. The order matters a lot.

#### SJF (Shortest Job First), non-preemptive

Pick the ready process with the **smallest burst time**. **Provably optimal for minimum average waiting time.** Problem: you can't know the next burst in advance (it is *predicted* using exponential averaging: `τ(n+1) = α·t(n) + (1-α)·τ(n)`), and long jobs may **starve**.

#### SRTF (Shortest Remaining Time First), the preemptive SJF

Whenever a new process arrives, if its burst is less than the *remaining* time of the running one, preempt.

Worked example: P1 (AT 0, BT 8), P2 (AT 1, BT 4), P3 (AT 2, BT 9), P4 (AT 3, BT 5).

|  | Process |  | AT |  | BT |  |  | SJF (non-preemptive) CT / TAT / WT |  | SRTF CT / TAT / WT |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
| P1 |  | 0 |  | 8 |  |  | 8 / 8 / 0 |  | 17 / 17 / 9 |  |  |
| P2 |  | 1 |  | 4 |  |  | 12 / 11 / 7 |  | 5 / 4 / 0 |  |  |
| P3 |  | 2 |  | 9 |  |  | 26 / 24 / 15 |  | 26 / 24 / 15 |  |  |
| P4 |  | 3 |  | 5 |  |  | 17 / 14 / 9 |  | 10 / 7 / 2 |  |  |
| Avg WT |  |  |  |  |  |  | 7.75 |  | 6.5 |  |  |
| Gantt chart for SRTF: |  |  |  |  |  | P1(0-1) \| P2(1-5) \| P4(5-10) \| P1(10-17) \| P3(17-26) |  |  |  |  | . |

#### Priority Scheduling (preemptive or non-preemptive)

Each process has a priority. The highest runs first. **Starvation** (indefinite blocking) of low-priority processes is the problem. **Aging:** gradually increase the priority of processes that wait long.

#### Round Robin (RR), preemptive, designed for time-sharing

Each process gets a **time quantum (q)**, e.g. 10–100 ms. After q expires it goes to the back of the ready queue.

- Large q → behaves like FCFS. Tiny q → too many context switches (overhead).
- Rule of thumb: q should be larger than the context-switch time, and about 80% of CPU bursts should be shorter than q.
- Good response time, no starvation.

Example: P1 (24), P2 (3), P3 (3), q = 4:

```
| P1 | P2 | P3 | P1 | P1 | P1 | P1 | P1 |
0    4    7    10   14   18   22   26   30
WT: P1 = 10-4 = 6, P2 = 4, P3 = 7  -> avg = 5.67
```

#### Multilevel Queue (MLQ)

Several queues (system, interactive, batch), each with its own algorithm. A process is permanently assigned to one queue. Scheduling *between* queues is fixed priority or time slices.

#### Multilevel Feedback Queue (MLFQ)

Processes **move between queues** based on behavior: a process that uses its full quantum is demoted (CPU-bound); one that gives up the CPU early (I/O-bound) stays high; long-waiting ones are promoted (aging). It approximates SJF without knowing burst lengths. Used in many real OSes.

#### Summary Table

|  | Algorithm |  | Preemptive? |  | Starvation? |  | Notes |
|---|---|---|---|---|---|---|---|
| FCFS |  | No |  | No |  | Convoy effect |  |
| SJF |  | No |  | Yes |  | Optimal avg WT; needs burst prediction |  |
| SRTF |  | Yes |  | Yes |  | Optimal avg WT overall |  |
| Priority |  | Both |  | Yes (use aging) |  |  |  |
| RR |  | Yes |  | No |  | Best response time; depends on q |  |
| MLQ/MLFQ |  | Yes |  | Possible |  | Flexible |  |

### 5.5 Priority Inversion (asked at NVIDIA)

**Scenario:** three tasks, High (H), Medium (M), Low (L).

1. L takes a lock (mutex) on a shared resource.
2. H becomes ready and preempts L, then needs the same lock → **H blocks**, waiting for L.
3. M becomes ready. M has higher priority than L, so it preempts L.
4. Now L can't run to release the lock, so H waits for M, a *lower-priority* task. The priorities are effectively **inverted**.

**Solutions:**

- **Priority Inheritance:** L temporarily inherits H's priority while it holds the lock, so M can't preempt it. (Used in Linux `PTHREAD_PRIO_INHERIT`, VxWorks.)
- **Priority Ceiling Protocol:** a lock has a ceiling priority equal to the highest priority of any task that may use it; a task holding it runs at that priority.
- Disable interrupts in short critical sections.

## UNIT 6: Process Synchronization

### 6.1 The Problem: Race Condition

When threads/processes share data and the result depends on the **order of execution**, we have a **race condition**.

```cpp
int counter = 0;            // shared
// Thread A and Thread B each run:
for (int i = 0; i < 100000; i++) counter++;
// Expected 200000, but you'll get less!
```

`counter++` is **not atomic**. It compiles to three steps:

```
1. LOAD  R, counter
2. ADD   R, 1
3. STORE counter, R
```

Bad interleaving:

```
A: LOAD  (R=5)
B: LOAD  (R=5)
A: ADD, STORE  -> counter = 6
B: ADD, STORE  -> counter = 6   (should be 7: an update was LOST)
```

### 6.2 Critical Section Problem

The **critical section (CS)** is a code segment that accesses shared data. Structure:

```
loop:
   ENTRY SECTION   (request permission)
   CRITICAL SECTION
   EXIT SECTION    (release)
   REMAINDER SECTION
```

A correct solution must satisfy **three requirements**:

1. **Mutual Exclusion:** at most one process in the CS at a time.
2. **Progress:** if no one is in the CS and some want to enter, only those wanting to enter decide who goes next, and the decision can't be postponed indefinitely.
3. **Bounded Waiting:** after a process requests entry, there is a limit on how many times others may enter before it does (no starvation).

### 6.3 Software Solutions

**Attempt 1: lock variable** (`while(lock); lock=1; CS; lock=0;`). Fails: checking and setting `lock` is itself not atomic, so both can see lock = 0 and enter.

**Attempt 2: strict alternation** (`turn` variable: P0 enters if `turn==0`, then sets `turn=1`). Guarantees mutual exclusion but violates **progress**: a process can be blocked by a process in its remainder section.

#### Peterson's Algorithm (for 2 processes).

Shared: `bool flag[2]` (flag[i] = Pi wants to enter) and `int turn` (whose turn it is to *yield*).

```
// Process i  (j = 1 - i)
flag[i] = true;          // I want to enter
turn = j;                // but you go first if you also want
while (flag[j] && turn == j)
    ;                    // busy-wait
// ---- critical section ----
flag[i] = false;         // I'm done
```

**Why it works:**

- *Mutual exclusion:* for both to be in the CS, both must have passed the while loop. That needs

| turn==i. |  | If both a has one |
|---|---|---|
| nce turn terested, | turn |  |

`flag[j]==false` or `turn==i`. If both are at the CS, both flags are true, so `turn` must equal both

- 
- *Bounded waiting:* if Pj leaves and tries again, it sets `turn = i`, letting Pi in. Pi waits at most one turn of Pj.

**Limitations:** works for **2 processes** only (for N processes use the **Filter lock** or **Lamport's Bakery algorithm**). It uses **busy waiting** (wasteful), and on modern CPUs, **compiler and CPU reordering** can break it unless you use memory barriers or atomics. Because of that, real systems use hardware atomic instructions.

### 6.4 Hardware Support

- **Disable interrupts:** works on a single CPU but is dangerous and does not work on multiprocessors. Used only inside the kernel for tiny sections.
- **Test-and-Set (TAS):** an atomic instruction that returns the old value and sets the memory to true.

```cpp
bool test_and_set(bool *target) {   // executes ATOMICALLY
    bool old = *target;
    *target = true;
    return old;
}
// Spinlock:
while (test_and_set(&lock)) ;   // spin until old value was false
/* critical section */
lock = false;
```

- **Compare-And-Swap (CAS):** `CAS(addr, expected, new)` atomically sets `*addr = new` only if `*addr == expected`. It is the foundation of **lock-free data structures** (watch out for the **ABA problem**).
- **Spinlock:** busy-waits. Good for *very short* critical sections on multiprocessors (cheaper than a context switch). Bad if the wait is long or on a single CPU.

### 6.5 Mutex (Mutual Exclusion Lock)

A **mutex** is a lock with **ownership**: only the thread that locked it may unlock it. Blocking mutexes put the waiting thread to **sleep** (instead of spinning).

```cpp
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
int counter = 0;

void* inc(void* a) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&m);
        counter++;                 // critical section
        pthread_mutex_unlock(&m);
    }
    return NULL;
```

Variants: **recursive mutex** (same thread can lock multiple times), **try-lock** (non-blocking), **timed lock**.

### 6.6 Semaphores

Invented by Dijkstra. A semaphore is an **integer variable** accessed only through two atomic operations:

```cpp
wait(S)  / P(S) / down:     signal(S) / V(S) / up:
   S--;                          S++;
   if (S < 0) block the          if (S <= 0) wake up one
   calling process               blocked process
```

(The simple busy-wait version: `while (S <= 0); S--;`.)

- **Binary semaphore:** value 0 or 1 (works like a lock).
- **Counting semaphore:** value 0..N, controls access to N identical resources (e.g., 5 database connections).

#### Mutex vs Semaphore (VERY frequently asked)

|  |  | Mutex |  | Semaphore |
|---|---|---|---|---|
| Purpose | Mutual exclusion (locking) |  | Signaling / resource counting |  |
| Type | Locking mechanism |  | Signaling mechanism |  |
| Value | Locked/unlocked |  | Integer |  |
| Ownership | Yes: the locker must unlock |  | No: any thread can signal |  |
| Typical use | Protect a critical section |  | Producer-consumer, limit N resources, order events |  |

**Real-life analogy:** a **mutex** is the key to a single toilet: whoever holds the key is the one who returns it. A **semaphore** is the number of free tables in a restaurant: the host can say "a table is free" (signal), regardless of who left it.

**"Situation only a semaphore can solve":** ordering or signaling between threads (thread B must run only after thread A has produced data), or managing a pool of N resources. **"Only a mutex":** protecting a shared structure where ownership matters and you want priority inheritance.

#### Producer-Consumer (Bounded Buffer) Problem

A producer puts items in a buffer of size N; a consumer takes items out. Constraints: don't add to a full buffer, don't remove from an empty one, and don't access the buffer simultaneously.

```cpp
semaphore empty = N;    // number of empty slots
semaphore full  = 0;    // number of filled slots
semaphore mutex = 1;    // protects buffer

Producer:                 Consumer:
while (1) {               while (1) {
    item = produce();         wait(full);        // wait for an item
    wait(empty);              wait(mutex);
    wait(mutex);              item = remove();
    insert(item);             signal(mutex);
    signal(mutex);            signal(empty);     // one more empty slot
    signal(full);             consume(item);
```

**Order matters:** if you do `wait(mutex)` *before* `wait(empty)`, a producer holding the mutex could block forever on a full buffer while the consumer can't get the mutex, which causes **deadlock**.

#### Readers-Writers Problem

Many readers may read together; a writer needs exclusive access.

```cpp
semaphore rw = 1, mutex = 1;  int readcount = 0;

Writer:                   Reader:
wait(rw);                 wait(mutex);
  write();                readcount++;
signal(rw);               if (readcount == 1) wait(rw);   // first reader locks out writers
                          signal(mutex);
                            read();
                          wait(mutex);
                          readcount--;
                          if (readcount == 0) signal(rw); // last reader lets writers in
```

This is the *readers-preference* version, so **writers may starve**. Real implementations: `pthread_rwlock_t`.

#### Dining Philosophers

5 philosophers sit around a table with 5 forks (one between each pair). Eating needs *two* forks (left and right). If all pick up their left fork simultaneously, everyone waits forever: **deadlock**.

**Solutions:**

1. Allow at most 4 philosophers to sit at once.
2. Pick up both forks only if both are available (inside a critical section).
3. **Asymmetric:** odd philosophers pick left first, even pick right first.
4. **Resource ordering:** number the forks and always pick the lower-numbered one first (breaks circular wait).

### 6.7 Monitors and Condition Variables

Semaphores are error-prone (forget a `signal` and you hang). A **monitor** is a high-level construct: a module whose data can only be accessed through its methods, and **only one thread can be active inside at a time**. Java's `synchronized` methods are monitors.

Inside, **condition variables** let a thread wait for a condition: `wait(cond)` (releases the monitor lock and sleeps), `signal(cond)` (wakes one waiter), `broadcast` (wakes all).

```cpp
// Producer-consumer with a mutex + condition variables (pthreads)
pthread_mutex_lock(&m);
while (count == N)                 // MUST be a while, not if
    pthread_cond_wait(&notFull, &m);   // atomically unlock m + sleep
buffer[in] = item; in = (in+1) % N; count++;
pthread_cond_signal(&notEmpty);
pthread_mutex_unlock(&m);
```

**Why `while` and not `if`?** (1) **Spurious wakeups** can happen. (2) Another thread might have changed the condition between the signal and your wake-up. Always recheck the condition.

**The odd/even printing problem** (asked at Qualcomm): two threads print odd and even numbers alternately. Use a shared `turn` variable, one mutex and one condition variable:

```cpp
int n = 1, MAX = 100;
void* odd(void* a) {
    pthread_mutex_lock(&m);
    while (n <= MAX) {
        while (n <= MAX && n % 2 == 0) pthread_cond_wait(&cv, &m);
        if (n <= MAX) { printf("%d\n", n); n++; }
        pthread_cond_broadcast(&cv);
    }
    pthread_mutex_unlock(&m);
    return NULL;
}
// even() is identical with the condition n % 2 == 1
```

### 6.8 Other Concurrency Concepts

- **Atomic operations / `std::atomic`:** hardware-level indivisible operations, with no lock needed for simple counters.
- **`volatile`:** tells the compiler *"this variable may change outside the program's control, so don't cache it in a register or optimize away reads"* (hardware registers, flags changed by ISRs/signal handlers). **`volatile` does NOT provide atomicity or thread safety** in C/C++. `const volatile int x` is valid: *your code may not write to it, but it can change by itself* (a read-only hardware status register).
- **Memory barrier/fence:** prevents the CPU and compiler from reordering memory operations across it.
- **Livelock:** threads keep changing state in response to each other but make no progress (two people stepping aside in a corridor).
- **Starvation:** a thread never gets the resource.
- **Reader-writer lock, barrier, futex** (Linux's fast user-space mutex: it only enters the kernel when there is contention).

## UNIT 7: Deadlocks

### 7.1 What is a Deadlock?

A set of processes is **deadlocked** when each process in the set is waiting for a resource held by another process in the same set, so **none can ever proceed**.

**Real-life analogy:** two cars meet on a one-lane bridge from opposite sides. Neither can move forward, and neither will back up.

```cpp
// Classic code deadlock
pthread_mutex_t A, B;

void* t1(void* x) { lock(A); sleep(1); lock(B); /*work*/ unlock(B); unlock(A); }
void* t2(void* x) { lock(B); sleep(1); lock(A); /*work*/ unlock(A); unlock(B); }
```

**Fix:** make both threads acquire locks in the **same global order** (always A then B). That breaks the circular wait.

(In an interview: *"Write a program that causes deadlock"* is exactly the code above.)

### 7.2 The Four Necessary Conditions (Coffman Conditions)

Deadlock can occur **only if ALL four hold simultaneously**:

1. **Mutual Exclusion:** at least one resource is non-shareable (one process at a time).
2. **Hold and Wait:** a process holds at least one resource while waiting for others.
3. **No Preemption:** a resource can only be released voluntarily by the holder, not forcibly taken.
4. **Circular Wait:** a cycle P0→P1→...→Pn→P0 where each waits for a resource held by the next.

### 7.3 Resource Allocation Graph (RAG)

Vertices: processes (circles) and resources (rectangles, with dots for instances). Edges: *request edge* P→R, *assignment edge* R→P.

- If the graph has **no cycle**, there is no deadlock.
- If there is a cycle and **every resource has a single instance**, there is a deadlock.
- If there is a cycle but resources have **multiple instances**, deadlock is *possible* but not certain.

### 7.4 Handling Deadlocks

|  | Strategy |  | Idea |
|---|---|---|---|
| Prevention |  | Design so at least one Coffman condition can never hold |  |
| Avoidance |  | Grant requests only if the system remains in a safe state (needs advance info) |  |
| Detection and Recovery |  | Allow deadlock, detect it, then recover |  |
| Ignore (Ostrich algorithm) |  | Pretend it never happens (Unix and Windows do this for most resources; deadlocks are rare and prevention is costly) |  |

#### A) Deadlock Prevention

Break this How Drawback

|  | Break this |  | How |  | Drawback |
|---|---|---|---|---|---|
| Mutual exclusion |  | Make resources shareable (read-only files), spooling |  | Not possible for many (printer, mutex) |  |
| Hold and wait |  | Request all resources at once before starting, or release all before requesting more |  | Low utilization; starvation |  |
| No preemption |  | If a request can't be met, release everything held; or preempt from waiting processes |  | Works only for resources whose state can be saved (CPU registers, memory) |  |
| Circular wait |  | Impose a total order on resources; request only in increasing order |  | Most practical, and the one used in real code |  |

#### B) Deadlock Avoidance: Safe State and Banker's Algorithm

**Safe state:** there exists a **safe sequence** &lt;P1, P2, ..., Pn&gt; such that each process's maximum remaining need can be satisfied by the currently available resources plus what all earlier processes in the sequence will release.

- Safe state → **no deadlock** possible.
- Unsafe state → deadlock *may* occur (not necessarily).
- Deadlock ⊂ Unsafe.

**Banker's Algorithm** (Dijkstra): the OS is like a banker who never lends cash if it can't guarantee that all customers can finish.

Data: `Available[m]`, `Max[n][m]`, `Allocation[n][m]`, `Need = Max - Allocation`.

**Safety algorithm:**

| Work = Available |  |  | , | Finish[i] = false |  |  | for all i. |
|---|---|---|---|---|---|---|---|
| Find i with F |  | inish[i] == false |  |  | and | Need[i] <= Work |  |
| Work += Allocation[i] |  |  |  |  |  |  |  |
| If all | Finish[i] |  |  |  |  |  |  |

**Worked example** (3 resource types A, B, C):

|  | Process | Allocation |  | Max |  | Need = Max - Alloc |
|---|---|---|---|---|---|---|
| P0 |  | 0 1 0 | 7 5 3 |  | 7 4 3 |  |
| P1 |  | 2 0 0 | 3 2 2 |  | 1 2 2 |  |
| P2 |  | 3 0 2 | 9 0 2 |  | 6 0 0 |  |
| P3 |  | 2 1 1 | 2 2 2 |  | 0 1 1 |  |
| P4 |  | 0 0 2 | 4 3 3 |  | 4 3 1 |  |

Available = (3, 3, 2).

- Work = (3,3,2). P1's need (1,2,2) ≤ Work → run P1, Work = (3,3,2)+(2,0,0) = (5,3,2).
- P3 need (0,1,1) ≤ (5,3,2) → Work = (5,3,2)+(2,1,1) = (7,4,3).
- P4 need (4,3,1) ≤ (7,4,3) → Work = (7,4,3)+(0,0,2) = (7,4,5).
- P0 need (7,4,3) ≤ (7,4,5) → Work = (7,4,5)+(0,1,0) = (7,5,5).
- P2 need (6,0,0) ≤ (7,5,5) → Work = (10,5,7).

**Safe sequence: &lt;P1, P3, P4, P0, P2&gt;**. The system is safe.

**Resource-request algorithm:** when Pi requests Request_i: check Request ≤ Need, check Request ≤ Available, *pretend* to allocate, and run the safety algorithm. If the result is safe, grant; otherwise make Pi wait.

**Drawbacks:** needs the max demand in advance, a fixed number of processes, and is costly. Rarely used in general-purpose OSes.

#### C) Detection and Recovery

- **Single instance per resource:** detect a cycle in the **wait-for graph** (RAG with resource nodes removed), O(n²).
- **Multiple instances:** a Banker's-like detection algorithm.
- Run it periodically or when CPU utilization drops.

**Recovery:**

- *Process termination:* abort all deadlocked processes, or abort one at a time until the cycle is gone (choose by priority, work done, resources held).
- *Resource preemption:* take a resource from a victim, **roll back** the victim to a safe state, and guard against starvation (don't always choose the same victim).

### 7.5 Deadlock vs Starvation vs Livelock

|  |  | Deadlock |  | Starvation |  | Livelock |
|---|---|---|---|---|---|---|
| State | Processes are blocked forever, waiting on each other |  | One process waits indefinitely while others progress |  | Processes are running but make no progress |  |
| Cause | Circular wait |  | Unfair scheduling/priority |  | Processes keep reacting to each other |  |
| Fix | Prevention/avoidance/detecti on |  | Aging |  | Randomized backoff |  |

## UNIT 8: Memory Management

### 8.1 Why Memory Management?

RAM is limited and shared. The OS must: (1) track which parts are free or used, (2) allocate and free memory, (3) **protect** processes from each other, (4) let programs be bigger than RAM (virtual memory), and (5) let a program be loaded anywhere (relocation).

### 8.2 Logical vs Physical Addresses

- **Logical (virtual) address:** generated by the CPU, which the program sees. Every process thinks memory starts at 0.
- **Physical address:** the actual location in RAM.
- The **MMU (Memory Management Unit)**, hardware, translates logical → physical at runtime.

**Address binding:** compile time (absolute addresses; must be known at compile time), load time (relocatable code), **execution time** (needs MMU; used by modern OSes, allows moving a process while it runs).

**Simple relocation (base and limit registers):**

```
CPU logical addr --> [ < limit? ] --yes--> [ + base ] --> physical addr
                          | no
                          v
                  trap: addressing error (segfault)
```

Every access is checked, so a process can't touch another's memory.

### 8.3 Contiguous Memory Allocation

Each process gets **one contiguous block**.

- **Fixed partitioning:** memory divided into fixed-size blocks. Causes **internal fragmentation** (unused space inside a block) and limits the degree of multiprogramming.
- **Variable partitioning:** the partition size equals the process size. No internal fragmentation, but causes **external fragmentation**.

**Placement strategies** (which hole to choose):

|  | Strategy |  | Rule |  | Notes |
|---|---|---|---|---|---|
| First Fit |  | The first hole large enough |  | Fast; good in practice |  |
| Next Fit |  | First fit starting from the last allocation |  |  |  |
| Best Fit |  | The smallest hole large enough |  | Leaves tiny useless holes; slow (search all) |  |
| Worst Fit |  | The largest hole |  | Usually performs worst |  |

**Fragmentation:**

- **Internal:** wasted space *inside* an allocated block (allocated 4 KB, used 3.5 KB).
- **External:** enough *total* free memory exists, but it is split into non-contiguous holes, so a large request fails. Solved by **compaction** (move processes together; expensive; needs dynamic relocation) **or by non-contiguous schemes** (paging, segmentation).

### 8.4 Paging (the most important topic)

**Idea:** divide physical memory into fixed-size blocks called **frames**, and logical memory into blocks of the **same size** called **pages** (commonly 4 KB). Any page can go in any free frame, so **no external fragmentation**.

A **page table** (one per process) maps *page number → frame number*.

#### Address translation

A logical address is split into:

```
| Page number (p) | Page offset (d) |
```

- Page size = 2^d bytes (d bits of offset).
- If the logical address has m bits, the page number has (m − d) bits.

```
Logical address (p, d)
      |
      |   Page table (in memory)
      |   +-------+----------+
      +-> | p ->  | frame f  |
          +-------+----------+
                      |
   Physical address = (f, d)  =  f * pageSize + d
```

**Worked example:**

- Logical address space = 32 bits, page size = 4 KB = 2^12.
- Offset d = 12 bits. Page number = 32 − 12 = **20 bits** → 2^20 = **1,048,576 entries**.
- If each page table entry (PTE) is 4 bytes → page table size = 4 MB **per process**.
- Physical memory = 1 GB = 2^30 → frame number needs 30 − 12 = 18 bits.
- Translate logical address 0x00003A7C: page number = 0x00003 = 3, offset = 0xA7C. If the page table says page 3 → frame 0x1A, physical = (0x1A << 12) + 0xA7C = **0x1AA7C**.

**Internal fragmentation in paging:** only the **last page** of a process is partly empty, on average half a page per process.

**Page size trade-off:**

- Smaller pages: less internal fragmentation, but a bigger page table and more TLB misses.
- Larger pages: smaller table, fewer TLB misses, better disk transfer, but more internal fragmentation.

#### Page Table Entry (PTE) fields

|  | Bit |  | Meaning |
|---|---|---|---|
| Frame number |  | Where the page is in RAM |  |
| Present/Valid |  | Is the page in RAM? (if 0 → page fault) |  |
| Read/Write |  | Write permission |  |
| User/Supervisor |  | Can user mode access it? |  |
| Dirty (modified) |  | Page was written; must be written back on eviction |  |
| Accessed (reference) |  | Used recently (for replacement algorithms) |  |
| No-execute (NX) |  | Page can't be executed (security) |  |

#### Where is the page table stored?

In **RAM**; the CPU has a **PTBR** (Page Table Base Register, CR3 on x86). The problem: every memory access now needs **two** accesses (one for the page table, one for the data), which makes memory twice as slow. The fix is the TLB.

#### TLB (Translation Lookaside Buffer)

A small, very fast **hardware cache** (associative memory) of recent page→frame translations (typically 64–1536 entries).

```
CPU -> (p) -> TLB lookup
              |hit: frame number immediately
              |miss: walk page table in RAM, then load entry in TLB
```

**Effective Memory Access Time (EAT):**

```
EAT = h * (t_tlb + t_mem)  +  (1 - h) * (t_tlb + 2 * t_mem)
```

Example: TLB = 10 ns, memory = 100 ns, hit ratio h = 80%: EAT = 0.8×(110) + 0.2×(210) = 88 + 42 = **130 ns**. With h = 98%: 0.98×110 + 0.02×210 = **112 ns**.

**TLB and context switch:** the TLB entries belong to the previous process. So either **flush** the TLB on every context switch (costly), or tag entries with an **ASID (Address Space ID)** so entries from different processes can coexist.

**TLB vs Cache (asked at Qualcomm):**

TLB CPU Cache

|  |  | TLB |  | CPU Cache |
|---|---|---|---|---|
| Stores | Address translations (page → frame) |  | Actual data/instructions from memory |  |
| Purpose | Speed up address translation |  | Speed up data access |  |
| Indexed by | Virtual page number |  | Physical (or virtual) address |  |

**Order of events for a memory access:** CPU emits the virtual address → TLB lookup (miss → page table walk, and if the page isn't present → page fault) → get the physical address → check the CPU cache (L1 → L2 → L3) → on a cache miss go to RAM → on a page fault, go to disk.

#### Multilevel (Hierarchical) Page Tables

**Problem:** a 4 MB page table per process, mostly empty, is wasteful, and it must be contiguous. **Solution:** page the page table itself. Only allocate the second-level tables that are actually used.

```
32-bit address, 4KB pages, two-level:
| p1 (10 bits) | p2 (10 bits) | offset (12 bits) |
   |               |
   v               v
 Outer table --> Inner table --> frame
```

x86-64 uses **4 levels** (9+9+9+9 bits + 12-bit offset = 48-bit virtual addresses); newer CPUs allow 5 levels. The cost: a TLB miss now takes multiple memory accesses (this is why the TLB matters more).

#### Inverted Page Table

One global table with **one entry per physical frame** (not per virtual page): `(pid, page number)`. Saves memory (size ∝ RAM, not virtual space) but lookup is slow, so it uses a hash table. Used in PowerPC, UltraSPARC.

#### Hashed Page Tables

For large (64-bit) address spaces: the virtual page number is hashed to index a table of chains.

#### Shared Pages

Two processes can map the same frame (e.g., shared libraries like libc, read-only code). This is the basis of shared memory IPC and **copy-on-write**.

### 8.5 Segmentation

**Idea:** divide a program into **logical units** (segments) as the programmer sees it: code, data, stack, heap, each function or array. Segments have **variable size**.

Logical address = **(segment number s, offset d)**.

**Segment table:** each entry has a **base** (starting physical address) and a **limit** (length).

```
(s, d) -> segment table[s] = (base, limit)
          if d < limit:  physical = base + d
          else: trap (segmentation fault)
```

Example: segment 2 has base 4300, limit 400. Address (2, 53) → 4353. Address (2, 500) → trap.

|  |  | Paging |  | Segmentation |
|---|---|---|---|---|
| Division | Fixed-size pages (by OS) |  | Variable-size segments (logical, by programmer/compiler) |  |
| User's view | Invisible |  | Visible |  |
| Fragmentation | Internal |  | External |  |
| Table | Page table |  | Segment table (base + limit) |  |
| Sharing/protection | Harder (per page) |  | Easier (per logical unit) |  |
| Address | single number (split by hardware) |  | two parts (s, d) |  |

**Segmentation with paging (Intel x86 old, MULTICS):** segments are divided into pages, which gives the logical view of segmentation plus no external fragmentation. Modern x86-64 uses a flat model (segmentation is mostly disabled; paging does the work).

**"Drawback of paging that segmentation solves":** paging has no logical view, so it is awkward to share or protect a function or data structure. **"Drawback of segmentation":** external fragmentation, plus complex allocation of variable-size segments.

### 8.6 Swapping

Moving an entire process out of RAM to a **backing store (swap space)** on disk and later bringing it back. Increases the degree of multiprogramming. Modern systems swap *pages* instead of whole processes (paging-out).

### 8.7 Memory Allocation Inside a Program (C/C++ view, often asked)

- **Stack allocation:** automatic, fast (move the stack pointer), limited size (typically 8 MB), freed on function return. Risk: *stack overflow* (deep recursion, huge local arrays).
- **Heap allocation:** `malloc`/`free`, `new`/`delete`. Flexible lifetime, slower, can cause **fragmentation**, **memory leaks** (allocated, never freed), **dangling pointers** (use after free), **double free**.
- **How `malloc` works:** it asks the OS for memory using `brk/sbrk` (move the heap top) for small requests or `mmap` for large ones, then manages a **free list** of blocks itself (glibc ptmalloc, jemalloc). `free` returns the block to the free list, not necessarily to the OS.
- **`malloc` vs `calloc` vs `realloc`:** `malloc(n)`: n bytes, uninitialized. `calloc(cnt, size)`: zero-initialized. `realloc(ptr, n)`: resize (may move the block).
- **Bug in `ptr = realloc(ptr, new_size)`:** if realloc fails it returns NULL, and you have overwritten `ptr`, so the **original block leaks**. Use a temp pointer.
- **Why logical addresses are 32 or 64 bits** (NVIDIA question): the address width is fixed by the CPU's register and **address bus design** (and page-table hardware). More bits means a bigger/slower page-table walk, wider datapaths and more cost; the architecture picks a width that's enough (48 bits is currently used on x86-64) rather than an unlimited one.
- **Memory leak infinite loop:** `while(1){ int *p = new int; }` allocates forever without delete, so the process's heap grows until the OS kills it (OOM killer).

## UNIT 9: Virtual Memory

### 9.1 The Idea

Phone with 4 GB RAM runs apps whose total size is far more than 4 GB, and everything still works. How?

**Virtual memory** separates the logical memory the programmer sees from physical RAM. Only the **parts of a program currently needed** are kept in RAM; the rest stays on disk (swap/backing store). Each process sees a huge private address space (e.g., 2^48 bytes).

**Benefits:**

1. A program can be larger than physical RAM.
2. More processes fit in memory (higher multiprogramming and CPU utilization).
3. Isolation and protection (each process has its own address space).
4. Less I/O at startup (load only what is needed).
5. Easy sharing (libraries, shared memory).

**"Does the number of pages assigned to a process depend on RAM size?"** The *virtual* address space size depends on the CPU's address width, not RAM. The number of *frames* a process gets in RAM depends on available RAM and the OS's allocation policy (and a process's working set). A process can have far more virtual pages than frames.

### 9.2 Demand Paging

A page is brought into RAM **only when it is accessed** (lazy loading). The page table's **valid/present bit** says whether the page is in RAM (1) or not (0).

#### Page Fault Handling (asked at Qualcomm in detail)

```
1. CPU references a page -> MMU finds present bit = 0 -> PAGE FAULT (trap to OS)
2. OS checks (using PCB's table): is the reference legal?
      - illegal -> terminate process (segmentation fault)
      - legal but page on disk -> continue
3. OS finds a FREE FRAME (from the free-frame list/bitmap).
      - none free -> run PAGE REPLACEMENT (choose a victim; if victim is dirty write it to disk)
4. OS schedules a disk read to load the page into that frame.
      (the process is BLOCKED; the CPU runs another process meanwhile)
5. Disk I/O completes -> interrupt.
6. OS updates the page table: frame number, present = 1. (TLB updated)
7. Process moved to READY; later, the faulting instruction is RESTARTED.
```

**Why can the instruction be restarted?** The CPU saves enough state so the instruction re-executes from the beginning once the page is present. Hardware must support it.

**Effective Access Time with page faults:**

```
EAT = (1 - p) * memory_access + p * page_fault_service_time
```

p = page fault rate. Example: memory access = 200 ns, fault service = 8 ms = 8,000,000 ns. If p = 1/1000: EAT = 0.999×200 + 0.001×8,000,000 ≈ **8,200 ns**, a slowdown by 40×! To keep slowdown under 10%, p must be < 0.0000025. So page-fault rates must be extremely small.

**Pure demand paging:** start a process with *no* pages in memory. **Prepaging** loads some pages ahead of time.

### 9.3 Page Replacement Algorithms

When there is no free frame, choose a **victim** page to evict. If the victim's **dirty bit** = 1, it must be written to disk first (so prefer clean victims: it saves one disk write).

**Goal:** minimize the number of page faults.

We will use the classic **reference string**: `7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1` with **3 frames**.

#### FIFO

Evict the **oldest** page in memory (queue). Simple, but may evict a heavily used page.

**Belady's Anomaly:** with FIFO, *more frames can cause more page faults*. Example: reference string `1 2 3 4 1 2 5 1 2 3 4 5` gives **9 faults with 3 frames but 10 faults with 4 frames**. LRU and OPT are *stack algorithms* and never suffer from it.

FIFO result on the classic string with 3 frames: **15 faults**.

#### Optimal (OPT / Belady's MIN)

Evict the page that **will not be used for the longest time in the future**. Gives the **minimum possible faults**, but is **impossible to implement** (needs the future); used as a benchmark. Result: **9 faults**.

#### LRU (Least Recently Used)

Evict the page **not used for the longest time in the past** (assumes the past predicts the future). Good performance. Result: **12 faults**.

Step-by-step LRU (frames shown after each reference; F = fault):

```
Ref: 7  0  1  2  0  3  0  4  2  3  0  3  2  1  2  0  1  7  0  1
     F  F  F  F  .  F  .  F  F  F  F  .  .  F  .  .  .  F  .  .   -> count the F's = 12
```

**Implementing LRU:** needs tracking of last use. (a) **Counter/timestamp** per page (a search to find the minimum), (b) **stack** of page numbers (move to top on use; bottom = LRU) via a doubly linked list + hash map (exactly the interview's "LRU cache"). Exact LRU is expensive in hardware, so real OSes use approximations.

#### LRU Approximations

- **Reference bit:** the hardware sets a bit on access; the OS periodically clears them.
- **Second-chance / Clock algorithm:** pages are in a circular list with a pointer (clock hand). If the reference bit is 0, evict. If 1, clear it (give a second chance) and advance. Cheap and widely used.
- **Enhanced clock:** also considers the dirty bit; classes (ref, dirty): (0,0) best victim → (0,1) → (1,0) → (1,1) worst.
- **LFU / MFU:** least or most frequently used count.

|  | Algorithm |  | Faults (classic string, 3 frames) |  | Notes |
|---|---|---|---|---|---|
| FIFO |  | 15 |  | Belady's anomaly |  |
| LRU |  | 12 |  | Good; costly exact version |  |
| OPT |  | 9 |  | Theoretical best |  |

### 9.4 Allocation of Frames

How many frames per process? Minimum is dictated by the architecture (an instruction may need several pages). Policies: **equal**, **proportional** (by process size), **priority-based**.

- **Global replacement:** a process can take a frame from any process (better throughput, but one process can hurt another).
- **Local replacement:** a process replaces only its own frames (predictable, but may under-use memory).

### 9.5 Thrashing

**Thrashing:** a process (or the system) spends **more time paging than executing**. The CPU sits mostly idle waiting for page-ins.

**Chain of events:** too many processes → each gets too few frames → high page-fault rates → processes block on disk I/O → CPU utilization *drops* → the OS thinks "we need more multiprogramming" and admits *more* processes → even fewer frames → collapse.

```
CPU
utilization
  |         ____
  |       /      \
  |     /          \___   <- thrashing region
  |   /                \___
  +------------------------------ degree of multiprogramming
```

**Solutions:**

- **Working Set Model:** the *working set* of a process = the set of pages it referenced in the last Δ references. Give each process enough frames for its working set; if the total working sets exceed RAM, **suspend** (swap out) a process.
- **Page Fault Frequency (PFF) control:** set upper and lower bounds on the fault rate. If too high, give more frames; if too low, take frames away.
- Use local replacement, reduce the degree of multiprogramming, add RAM.

**Locality of reference** (why demand paging works): programs access a small set of pages at a time (temporal locality: reuse recent data; spatial locality: access nearby data).

### 9.6 Copy-on-Write (COW)

After `fork()`, parent and child *share* the same physical pages marked **read-only**. If either writes, a page fault occurs, and the OS **copies that one page** and gives the writer a private copy. This makes `fork()` very fast, especially when followed by `exec()`.

### 9.7 Memory-Mapped Files

`mmap()` maps a file into the address space. Reading memory reads the file (via demand paging); writes can be flushed to disk. Used for loading executables, shared libraries, fast file I/O and IPC.

### 9.8 Kernel Details Worth Knowing

- **Free frame tracking:** a **free list** or **bitmap** (1 bit per frame).
- **Zero-fill-on-demand:** new anonymous pages (heap/stack) are zeroed before being given to a process (security).
- **Linux OOM killer:** when memory and swap are exhausted, the kernel kills a process (chosen by a badness score).
- **Swap space:** a dedicated partition or file used as the backing store.
- **Huge pages (2 MB/1 GB):** fewer TLB misses for large workloads.
- **Kernel vs user virtual space:** in Linux the upper part of every process's virtual space maps the kernel (shared), so a system call does not need to switch page tables.

## UNIT 10: File Systems

### 10.1 The File Abstraction

A **file** is a named collection of related data stored on secondary storage. The OS hides disk blocks behind this abstraction.

**File attributes:** name, type, location, size, protection (permissions), time stamps (created/modified/accessed), owner. **File operations:** create, open, read, write, seek (reposition), delete, truncate, close.

**Access methods:** *sequential* (read in order), *direct/random* (jump to any block), *indexed*.

### 10.2 Directory Structure

- **Single-level:** one directory for all files (name clashes).
- **Two-level:** a directory per user.
- **Tree-structured (hierarchical):** what we use; absolute and relative paths.
- **Acyclic graph:** allows sharing through **links**.
- **General graph:** cycles are possible and need garbage collection.

### 10.3 File Allocation Methods (how are file blocks placed on disk?)

|  | Method |  | How |  | Pros |  | Cons |
|---|---|---|---|---|---|---|---|
| Contiguous |  | A file occupies consecutive blocks (start, length) |  | Fast sequential and random access; simple |  | External fragmentation; hard to grow |  |
| Linked |  | Each block holds a pointer to the next |  | No external fragmentation; grows easily |  | Slow random access; pointer overhead; one bad pointer breaks the chain |  |
| FAT (File Allocation Table) |  | The links are kept in a table in one place on disk (cached in RAM) |  | Random access is better than plain linked |  | Table can be large |  |
| Indexed |  | An index block lists all the file's block addresses |  | Fast direct access, no external fragmentation |  | Index block overhead; large files need multiple index levels |  |

#### Unix inode (VERY common in interviews)

An **inode** (index node) stores everything about a file **except its name**: owner, permissions, size, timestamps, link count, and **block pointers**. Directories map *names → inode numbers*.

```
inode:
  mode, uid, gid, size, timestamps, link count
  12 direct pointers          --> data blocks
  1 single indirect pointer   --> block of pointers --> data blocks
  1 double indirect pointer   --> block of pointers --> blocks of pointers --> data
  1 triple indirect pointer   --> 3 levels
```

**Max file size calculation:** block size 4 KB, pointer size 4 B → a block holds 4096/4 = **1024 pointers**.

- Direct: 12 × 4 KB = **48 KB**
- Single indirect: 1024 × 4 KB = **4 MB**
- Double indirect: 1024² × 4 KB = **4 GB**
- Triple indirect: 1024³ × 4 KB = **4 TB**
- Max ≈ 4 TB + 4 GB + 4 MB + 48 KB.

Small files need only direct pointers (fast), and big files are supported by indirection.

### 10.4 Links

- **Hard link:** another directory entry pointing to the **same inode**. The inode has a *link count*; the data is deleted only when the count reaches 0. Can't cross file systems; can't link directories.
- **Soft (symbolic) link:** a special file containing the **path** of the target. Can cross file systems and point to directories; it **dangles** if the target is deleted.

### 10.5 File Descriptors and the Open File Tables

In Unix, `open()` returns a small integer, the **file descriptor (fd)**. Three tables:

```
Per-process fd table  -->  System-wide open file table  -->  inode table
(fd 0,1,2,3...)            (offset, mode, ref count)         (file metadata)
```

- fd 0 = stdin, 1 = stdout, 2 = stderr.

| After | fork |
|---|---|
| dup2 | make |

- After `fork`, parent and child **share the same open file table entry** (so they share the file offset).
- `dup2` makes two fds point to the same entry (redirection).

### 10.6 Free-Space Management

Bitmap (1 bit per block), linked list of free blocks, grouping, counting.

### 10.7 Permissions (Unix)

`rwxr-xr--` = owner `rwx`, group `r-x`, others `r--`. Octal: r=4, w=2, x=1, so `chmod 754 file`. **setuid** bit: run with the file owner's privileges (e.g., `passwd`).

### 10.8 Journaling and Crash Consistency

A crash during a multi-step update (update inode, bitmap, data) can leave the FS inconsistent. **Journaling (ext3/ext4, NTFS):** first write the intended changes to a **journal (log)**, then apply them. After a crash, replay or discard the journal (fast recovery, instead of a full `fsck`). It is the same idea as **write-ahead logging** in databases.

### 10.9 Virtual File System (VFS)

A layer in the kernel that gives one common interface (`open`, `read`, `write`) over many file systems (ext4, NTFS, NFS, procfs). It is an application of **polymorphism** in the kernel.

## UNIT 11: I/O Systems and Disk Management

### 11.1 Three Ways to Do I/O

|  | Method |  | How |  | Drawback |
|---|---|---|---|---|---|
| Programmed I/O (polling) |  | The CPU repeatedly checks the device status |  | Wastes CPU (busy waiting) |  |
| Interrupt-driven |  | The device interrupts when ready |  | An interrupt per byte/word is costly for bulk transfer |  |
| DMA |  | A DMA controller moves a whole block between the device and RAM; one interrupt at completion |  | Needs the hardware controller |  |

**Device driver:** kernel code that knows how to talk to one specific device and hides the details from the rest of the OS.

**Buffering, caching, spooling:**

- **Buffering:** temporary storage to match speed differences (and for double buffering).
- **Caching:** keeping a copy of data in faster memory (disk block cache / page cache).
- **Spooling:** holding output for a device that cannot interleave jobs (printer queue).

Why does `printf` output sometimes appear late? stdout is **line-buffered** on a terminal and **fully buffered** when redirected. Use `fflush` or `\n`.

### 11.2 Disk Structure

HDD: platters → tracks → sectors; a read/write head on an arm.

**Disk access time = seek time + rotational latency + transfer time.** *Seek time* (moving the arm to the right track) dominates.

**SSD:** flash memory, no moving parts, no seek time, much faster random access; wear leveling and the TRIM command; limited write cycles.

### 11.3 Disk Scheduling (minimize head movement)

Example: cylinders 0–199, request queue `98, 183, 37, 122, 14, 124, 65, 67`, head at **53**.

|  | Algorithm |  | Idea |  | Total head movement |
|---|---|---|---|---|---|
| FCFS |  | In arrival order |  | 45+85+146+85+108+110+59+2 = 640 |  |
| SSTF |  | Closest request next (like SJF; may starve far requests) |  | 12+2+30+23+84+24+2+59 = 236 |  |
| SCAN (elevator) |  | Move in one direction serving requests to the end, then reverse |  | Going down first: 53→0 (53) then 0→183 (183) = 236 |  |
| C-SCAN |  | Go one direction only; at the end jump back to the start and continue (more uniform wait) |  |  |  |
| LOOK / C-LOOK |  | Like SCAN/C-SCAN, but only go as far as the last request |  | Going down first: 53→14 (39) then 14→183 (169) = 208 |  |

On SSDs the scheduling matters much less (no seek).

### 11.4 RAID

|  | Level |  | Idea |  | Fault tolerance |  | Notes |
|---|---|---|---|---|---|---|---|
| RAID 0 |  | Striping |  | None |  | Fast; any disk failure loses all |  |
| RAID 1 |  | Mirroring |  | 1 disk |  | 50% capacity |  |
| RAID 5 |  | Striping + distributed parity |  | 1 disk |  | Good balance |  |
| RAID 6 |  | Double parity |  | 2 disks |  |  |  |
| RAID 10 |  | Mirror + stripe |  | 1 per mirror pair |  | Fast and safe, costly |  |

## UNIT 12: Rapid-Fire Interview Cheat Sheet

**Definitions you must say in one breath**

- **OS:** manages hardware, provides abstractions and services to programs.
- **Process:** a program in execution (own address space, PCB).
- **Thread:** a unit of execution within a process; shares code, data, heap; has own stack and registers.
- **Context switch:** save the state of the running process, load the state of the next; pure overhead.
- **Deadlock:** circular waiting; needs mutual exclusion, hold-and-wait, no preemption, circular wait.
- **Paging:** fixed-size non-contiguous memory allocation; page → frame via the page table.
- **Virtual memory:** a technique that lets execution of processes that aren't completely in RAM, using disk as an extension.
- **Page fault:** access to a page not present in RAM; the OS loads it from disk.
- **Thrashing:** more time paging than executing.
- **TLB:** a cache of page-table entries.
- **Race condition:** result depends on the interleaving of unsynchronized accesses.
- **Semaphore:** an integer with atomic wait/signal; **mutex:** an owned lock.
- **Zombie:** terminated but not yet reaped by the parent. **Orphan:** parent died; adopted by init.
- **Starvation:** indefinite waiting; fixed by aging.
- **Spinlock:** busy-wait lock; good for very short waits on multiprocessors.

**Quick numeric facts**

- `n` forks → `2^n` processes.
- Page-number bits = address bits − offset bits; page-table size = 2^(page bits) × PTE size.
- EAT with TLB = h(t + m) + (1 − h)(t + 2m).
- TAT = CT − AT; WT = TAT − BT.
- SJF/SRTF minimize average waiting time; RR gives the best response time.
- FIFO has Belady's anomaly; LRU and OPT do not.

## UNIT 13: Previous-Year Questions (PYQs) With Model Answers

### A. Kernel, System Calls, Interrupts (Unit 1–2)

**Q1. User mode vs kernel mode?** The CPU has a **mode bit**. In **kernel mode** (ring 0) code can execute privileged instructions (I/O, halting, changing page tables, disabling interrupts) and access all memory; the OS runs here. In **user mode** (ring 3) applications run with restricted instructions and access only their own address space; a privileged instruction raises an exception. This protects the system from buggy or malicious programs. A program moves to kernel mode only through controlled entry points: **system calls, interrupts and exceptions**.

**Q2. How does the kernel know which service a system call requests?** The wrapper function (e.g. libc `write`) places the **system call number** in a register (`rax` on x86-64) and the arguments in other registers, then executes a trap instruction (`syscall`). The CPU switches to kernel mode and jumps to a **fixed entry point chosen by the kernel** (not the user). The kernel saves registers, uses the number as an **index into**

| sys_write |  | , v |
|---|---|---|
| s with | sysret |  |

**the system call table** (array of function pointers) to find e.g. `sys_write`, **validates arguments** (pointers, permissions), executes it, stores the result in `rax`, and returns with `sysret`. For hardware access, the kernel finds the **device driver** through the file descriptor → open file → inode/device number (major/minor), and the driver talks to the hardware.

**Q3. Interrupt vs trap vs signal?** An **interrupt** is an *asynchronous* hardware event (timer, keyboard, disk). A **trap** is a *synchronous*, deliberate switch to the kernel by software (system call, breakpoint). An **exception/fault** is synchronous, caused by a faulting instruction (divide by zero, page fault). A **signal** is a *software notification delivered to a process* (SIGINT, SIGSEGV, SIGKILL); the kernel may translate a hardware exception into a signal (invalid address → SIGSEGV).

**Q4. Types of interrupts; what happens when one occurs; what is an ISR?** Types: **hardware** (maskable and non-maskable), **software/traps**, and **exceptions**. Steps: the device raises a line; the CPU finishes the current instruction; hardware saves PC/flags and enters kernel mode; the CPU uses the interrupt number to index the **IVT/IDT** and jumps to the **Interrupt Service Routine (ISR)**; the ISR saves registers, services the device, acknowledges it, and does the minimum work (**top half**), deferring the rest to a **bottom half** (softirq/tasklet); then `iret` restores state and the interrupted program resumes. In memory, a small **kernel stack** holds the saved context. A DMA controller can raise one interrupt for a whole block transfer.

**Q5. Everything that happens from running a program to the output on screen?** (1) The shell calls `fork()` (new PCB/PID, copy-on-write address space). (2) The child calls `execve`: the kernel checks permissions, parses the **ELF**, builds a new address space (text, data, bss, heap, stack), loads the dynamic linker, and sets the PC to `_start`. (3) Memory is mapped lazily: pages are loaded by **demand paging** (page faults). (4) The process is placed in the **ready queue**; the scheduler dispatches it via a **context switch**. (5) The CPU runs instructions; `printf` formats text in a user buffer, and when flushed calls `write()`, a **system call**; the kernel passes data to the tty driver, then to the terminal/display. (6) Input waits put the process in **blocked** state until an interrupt. (7) On `exit`, resources are freed and the process is a **zombie** until the parent `wait()`s; the shell then prints the next prompt.

| mmand like es with dup2 | dup2 | ls |
|---|---|---|
| wait() | /waitpid() |  |

child exits, the parent gets `SIGCHLD`, reaps it, and prints the prompt.

### B. Processes (Unit 3)

**Q7. Memory layout of a process. Where are static variables stored?** From low to high address: **text** (code, read-only), **.rodata**, **.data** (initialized globals/statics), **.bss** (uninitialized globals/statics, zeroed), **heap** (grows up: `malloc`/`new`), and **stack** (grows down: frames with locals, return addresses). **Static variables are neither on the stack nor the heap:** initialized ones are in `.data`, uninitialized ones in `.bss`, for the whole program lifetime (a static local keeps its value across calls).

**Q8. Steps of a context switch; what is saved; why costly?** A timer interrupt (or block/yield) enters the kernel. The kernel **saves the running process's context into its PCB**: program counter, general-purpose registers, stack pointer, status flags, FP/vector state, and the memory-management info. It updates the state (Running→Ready/Waiting), the scheduler selects the next process, and the kernel **loads that process's context** and switches the address space (page-table base register, e.g. CR3), then resumes it. **Costly** because no useful work is done during the switch, plus indirect costs: **TLB flush** (unless ASID-tagged), **cold caches**, and pipeline flush. Thread switches in the same process are cheaper (no address-space switch).

**Q9. Zombie and orphan processes; identify and kill a zombie?** A **zombie** has finished, but its parent hasn't called `wait()`, so its PCB entry (PID, exit status) lingers; `ps` shows state `Z` / `<defunct>`. An **orphan** is a still-running child whose parent died; it is adopted by **init/systemd (PID 1)** and reaped later. **You can't kill a zombie** (it's already dead, so `kill -9` has no effect). Fix: make the parent `wait()` (send it `SIGCHLD`), or **kill the parent** so init adopts and reaps the zombie. Prevent with `wait()/waitpid()`, a `SIGCHLD` handler, or `SIG_IGN` on `SIGCHLD`.

**Q11. IPC mechanisms; shared memory issue and solutions? Shared memory** (fastest; `shmget/shmat`, `mmap`), **pipes** (unnamed, related processes), **named pipes/FIFOs**, **message queues**, **sockets** (also across machines), **signals**, memory-mapped files. **Shared memory issue:** no built-in synchronization, so concurrent access causes **race conditions**. **Solutions:** semaphores, mutexes placed in shared memory (`PTHREAD_PROCESS_SHARED`), file locks, or atomic operations.

### C. Threads (Unit 4)

**Q13. Process vs thread; why threads?** A process is a program in execution with its **own address space**; a thread is a unit of execution **inside a process**, sharing code, data, heap and open files but having its own **stack, registers and PC**. Threads are cheaper to create and switch (no address-space switch), communicate directly through shared memory, and give responsiveness and multi-core parallelism. Drawbacks: **no isolation** (one crash kills all) and the need for **synchronization**.

**Q14. User-level vs kernel-level threads; what if one crashes with a page fault? ULT:** managed by a library, kernel sees one process; fast switching, but **one blocking call blocks all threads** and there is **no multi-core parallelism**. **KLT:** managed by the kernel; slower switching, but they run in parallel and blocking affects only one thread. A **legit page fault** (page not in RAM): with KLT only that thread blocks while the page loads; with ULT the **whole process** blocks. An **illegal access** raises `SIGSEGV` to the **process**, killing **all threads** by default.

**Q15. Multithreading vs forking? What does `pthread_join` do?** Threads: cheap creation, shared memory, fast switch, but a bug or crash affects everyone and needs locks. `fork`: strong isolation (separate memory), robust and secure, but heavier and needs IPC. Use threads for shared-data concurrency, processes for isolation (a browser's tab per process). `pthread_join(t, &ret)` **blocks until thread `t` finishes** and collects its return value, releasing its resources (like `wait()` for processes). Without it, `main` may exit early and kill the threads.

| Q16. | accept() |  |  | bl |
|---|---|---|---|---|
| select() |  | / | poll() |  |

**Q16. `accept()` blocks, so a server can't see a "terminate" flag set by another thread. Fix?** Use **`select()`/`poll()`/`epoll`** on the listening socket **with a timeout** (or along with a **self-pipe/eventfd** the stopping thread writes to), then check the flag when it times out or wakes. Alternatives: make the socket **non-blocking**, or have the stopper call `shutdown()`/`close()` on the listening socket to make `accept()` return an error.

### D. Scheduling (Unit 5)

**Q17. Compare FCFS, SJF, SRTF, Priority, Round Robin. FCFS:** simple FIFO, non-preemptive, suffers the **convoy effect**. **SJF:** shortest burst first, **optimal average waiting time**, but needs burst prediction and **starves** long jobs. **SRTF:** preemptive SJF, best average waiting, higher overhead. **Priority:** highest priority first; **starvation** solved by **aging**. **Round Robin:** each process gets a time quantum, good **response time**, no starvation; too small a quantum → context-switch overhead, too large → FCFS. **Best average WT:** SRTF/SJF.

**Q18. Long-term vs medium-term vs short-term scheduler? Long-term (job scheduler):** decides which jobs enter memory; controls the **degree of multiprogramming**; runs rarely. **Short-term (CPU scheduler):** selects the next ready process for the CPU; runs very frequently (ms). **Medium-term (swapper):** swaps processes out and in to reduce memory pressure. A healthy mix is I/O-bound and CPU-bound processes.

**Q19. Priority inversion and solution?** A low-priority task L holds a lock needed by a high-priority task H; a medium-priority task M preempts L, so **H waits on M**, effectively inverting priorities (Mars Pathfinder bug). Solutions: **priority inheritance** (L temporarily gets H's priority while holding the lock), **priority ceiling protocol**, or avoiding locks in critical real-time paths.

### E. Synchronization (Unit 6)

**Q20. What is a race condition?** When the result depends on the **relative timing** of unsynchronized access to shared data. Example: `counter++` is LOAD, ADD, STORE; two threads interleaving these lose an update (both read 5, both write 6). Fix with a mutex, atomics, or by avoiding shared state.

**Q21. Mutex vs semaphore; situation only a semaphore solves; only a mutex solves?** A **mutex** is a locking mechanism with **ownership** (the locker must unlock) used for **mutual exclusion**. A **semaphore** is an integer with atomic wait/signal, a **signaling/counting** mechanism with no ownership. **Only a semaphore:** signaling between threads (thread B must wait until thread A produces data; ISR signals a task) or managing a pool of N resources (counting). **Only a mutex:** protecting a critical section where the same thread must unlock, with **priority inheritance** and recursive locking support. Analogy: a mutex is the key to one room; a semaphore is a count of free tables.

**Q22. Peterson's algorithm; deadlock? why not n processes?**

```cpp
flag[i] = true; turn = j;
while (flag[j] && turn == j) ;   // wait
/* critical section */
flag[i] = false;
```

It gives **mutual exclusion** (turn has one value), **progress** and **bounded waiting** for **two** processes. It is **deadlock-free**: `turn` makes exactly one of the two proceed. For **n processes** you need the **Filter algorithm or Lamport's Bakery**. Also, it **busy-waits** and, on modern CPUs, **memory reordering** breaks it without barriers/atomics, which is why real systems use hardware atomics (test-and-set, CAS).

| bles; why while and not if? A cond rue: pthread_cond_wait(&cv, &m) | pthread_cond_wait(&cv, &m) |  |  | while | and not |  | if | ? A cond |
|---|---|---|---|---|---|---|---|---|
| signal |  | / | broadcast |  |  | after changing th |  |  |

**wakeups** and because another thread may have changed the condition between the signal and your wake-up, so you must **recheck**.

**Q24. Print 1–100 with two threads (odd and even) in order.** Share an integer `n`, a mutex and a condition variable. The odd thread waits `while (n % 2 == 0)`; prints and increments `n` when it's odd; then

| broadcast |  |  | s. Th |  |
|---|---|---|---|---|
| odd=1 | , | even=0: |  |  |
| signal(odd) |  |  |  | . |

`broadcast`s. The even thread is symmetrical. (Code in Unit 6.7.) Alternative: two binary semaphores `odd=1`, `even=0`: odd does `wait(odd); print; signal(even)`, even does `wait(even); print;`

**Q25. What does `volatile` do? `const volatile int`?** `volatile` tells the compiler a variable **may change outside the program's control** (hardware register, ISR, another thread/signal handler) so it must **re-read from memory every time** and not cache it in a register or optimize reads away. It does **not** give atomicity or thread safety. `const volatile int x;`: the program can't write it, but it can change by itself, e.g. a read-only hardware status register.

### F. Deadlocks (Unit 7)

**Q26. Four conditions for deadlock; write a program that deadlocks, then fix it. Mutual exclusion, hold and wait, no preemption, circular wait**: all must hold. Program: thread 1 locks A then B; thread 2 locks B then A (with a `sleep` between to force interleaving) → each holds one and waits for the other. **Fix:** a global **lock ordering** (always A before B), which breaks circular wait; or `trylock` with back-off, or acquire both atomically (`std::scoped_lock(a, b)`).

**Q27. Prevention vs avoidance vs detection; Banker's algorithm? Prevention:** break one of the four conditions (practically: impose lock ordering). **Avoidance:** grant a request only if the resulting state is **safe**, needing advance max-demand information (**Banker's algorithm**). **Detection and recovery:** allow deadlocks, find cycles (wait-for graph), then kill processes or preempt resources. **Banker's:** keep

| Available |  | , | Max | , | Allocation |  |
|---|---|---|---|---|---|---|
| whose | Need ≤ Work |  |  |  |  | , assume |

| Need = Max − Allocation |  | ; to |
|---|---|---|
| t finishes ( | Work += Allocation |  |

A request is granted only if, after tentatively allocating, the state is still safe. (See the worked example in Unit 7.4.) Most real OSes just **ignore** deadlocks (ostrich algorithm).

### G. Memory Management and Virtual Memory (Units 8–9)

**Q28. Explain paging, address translation, TLB; TLB vs cache?** Memory is split into fixed-size **frames**; a process's logical memory into **pages** of the same size. A logical address = (**page number p**, **offset d**); the **page table** (per process, in RAM, located by PTBR/CR3) maps p to a frame f; physical = f × pagesize + d. This removes external fragmentation but requires two memory accesses per reference, solved by the **TLB**, a small associative **hardware cache of recent page→frame translations**. `EAT = h(t_tlb + t_mem) + (1−h)(t_tlb + 2t_mem)`. **TLB vs cache:** the TLB caches **address translations**; the CPU cache caches **data/instructions**. On a context switch the TLB is flushed or ASID-tagged.

**Q29. Paging vs segmentation; drawback of paging solved by segmentation; drawback of segmentation?** Paging: fixed-size, invisible to the programmer, **internal** fragmentation, one page table. Segmentation: variable-size **logical units** (code, stack, data), visible to the programmer, **external** fragmentation, segment table with base+limit. **Segmentation solves** paging's lack of a logical view (easier **sharing and protection** of a function/array/stack). **Drawback of segmentation: external fragmentation** and complex allocation of variable-sized segments. Hybrid: segmentation with paging.

**Q30. Why are logical addresses 32 or 64 bits? Why not a billion bits?** The width is fixed by the CPU architecture: register size, ALU datapath and the **page-table hardware/address bus**. Wider addresses make hardware (registers, buses, TLB tags, page-table walks) bigger, slower and costlier, so architects choose a width that covers realistic needs (2^64 bytes is astronomically more than any memory; x86-64 actually implements 48 bits). Physical limits (bus lines) and cost prevent arbitrarily wide addresses.

**Q31. Problem with `ptr = realloc(ptr, n)`? Dangling pointer and leak?** If `realloc` fails it returns `NULL` and the **original block remains allocated**, but you've overwritten `ptr`, causing a **memory leak**. Use `tmp = realloc(ptr, n); if (tmp) ptr = tmp;`. A **dangling pointer** points to memory that's been freed or gone out of scope (set to `NULL` after `free`). A **leak** is memory allocated but never freed, so the heap keeps growing (e.g. `while(1){ int *p = new int; }`).

**Q32. A phone with 4 GB RAM runs apps larger than 4 GB. How? Virtual memory.** Each process gets a large virtual address space; the OS keeps only the **currently needed pages** in RAM and the rest on disk (flash), loading pages on demand (**demand paging**). Thanks to **locality of reference**, a small working set is enough. Pages that are not in use get evicted (swapped out/compressed/killed on mobile). The MMU translates addresses; page faults bring pages in.

**Q33. Demand paging and what happens on a page fault? Demand paging** loads a page only when first accessed. On access to a page with `present = 0`, the MMU raises a **page fault**: the OS checks the address is legal (else SIGSEGV), finds a free frame (or runs **page replacement**), schedules a disk read, **blocks the process** (CPU runs another), and on the I/O-complete interrupt updates the page table (frame, present = 1) and TLB, moves the process to ready, and **restarts the faulting instruction**.

**Q34. How does the OS choose a page to evict; dirty bit; tracking free pages?** A **replacement algorithm** (FIFO, LRU, Clock/second-chance, optimal as a benchmark) picks the victim. The **dirty (modified) bit** says whether the page was written: a **clean** victim can simply be discarded (it's identical to disk), but a **dirty** victim must be **written back first**, so clean pages are preferred. Free frames are tracked with a **free list** or a **bitmap** (1 bit per frame).

**Q35. What is thrashing and how to prevent it? Does a process's page count depend on RAM size? Thrashing:** a process or the system spends **more time paging than executing**, so CPU utilization collapses (too many processes, too few frames → constant faults → the OS admits more processes). Prevent with the **working-set model** (give each process enough frames for its working set, suspend others), **page-fault-frequency** control, local replacement, lower multiprogramming, or more RAM. The **virtual page count** depends on the architecture (address width), not RAM; the **frames** a process gets depend on RAM, the number of processes and the allocation policy.

**Q36. Project-linked: where did you use fork/exec/pipes, mutexes, thread pools?** Answer with a **story**: *what the project needed → which primitive you chose and why → what went wrong → how you fixed it.*

| shell: | fork |  |
|---|---|---|
| SIGCHLD |  | h |

Examples: **POSIX shell:** `fork` + `execvp` per command, `pipe` + `dup2` for `|`, `waitpid` for foreground vs background jobs, `SIGCHLD` handler to reap zombies, process groups and `tcsetpgrp` for job control. **P2P/distributed:** a **thread pool** for peer connections, a **mutex** protecting the piece/bitfield table, a **condition variable** for the work queue, `select/poll` for non-blocking sockets, reasoning about deadlock (lock ordering) and race conditions.

## UNIT 14: More Expected Questions With Answers

**E1. Multiprogramming vs multitasking vs multiprocessing vs multithreading?** Multiprogramming: several programs in memory, CPU switches when one waits for I/O (max CPU use). Multitasking: multiprogramming + time slicing (good response time). Multiprocessing: multiple CPUs/cores executing truly in parallel. Multithreading: multiple threads in one process.

**E2. Monolithic vs microkernel?** Monolithic: all OS services in kernel space (fast, but a driver bug can crash everything; Linux). Microkernel: only minimal services (IPC, scheduling, basic memory) in the kernel and everything else in user space (reliable and secure, but slower because of message passing; QNX, Minix).

**E3. What is a PCB and what does it contain?** The kernel's per-process record (`task_struct`): PID/PPID, state, program counter and registers, scheduling info, memory management info (page-table pointer), open files/I/O status, accounting and credentials.

**E4. How does the scheduler act during an interrupt routine?** The ISR runs in **interrupt context**: it cannot sleep or block and is not scheduled like a process; it does minimal work and defers the rest to bottom halves. If the ISR wakes a higher-priority task, a flag (`need_resched`) is set, and on **return from the interrupt** the kernel calls the scheduler, which may preempt the interrupted task. The timer interrupt is what drives time-slice preemption.

**E5. What happens if two processes try to take a lock at the same time?** The lock acquisition is an **atomic** operation (test-and-set/CAS, or futex), so exactly one wins; the other **spins** (spinlock) or is **put to sleep** on the lock's wait queue (mutex) and is woken on unlock.

**E6. Spinlock vs mutex?** A spinlock **busy-waits**, good for very short critical sections on multiprocessors (no context switch) and in interrupt context; a mutex **sleeps**, better for longer waits because it frees the CPU. Spinning on a single CPU is wasteful (the lock holder can't run).

**E7. Binary vs counting semaphore; producer–consumer with semaphores?** Binary: 0/1 (lock-like);

| counting: 0..N for N resources. Producer–consumer: |  |  |  |  | empty = N | , | full = 0, | mutex = 1 |
|---|---|---|---|---|---|---|---|---|
| wait(empty); wait(mutex); insert; signal(mutex); signal(full) |  |  |  |  |  |  |  |  |
| Reversing | wait(mutex) | and | wait(empty) | causes deadlock. |  |  |  |  |

**E8. Dining philosophers: how do you avoid deadlock?** Allow at most N−1 diners, pick up both forks atomically, or break symmetry (odd pick left first, even pick right first), or **order the forks** and pick the lower-numbered first (breaks circular wait).

**E9. Deadlock vs starvation vs livelock?** Deadlock: processes blocked forever waiting on each other (circular wait). Starvation: one process waits indefinitely while others proceed (fix: aging). Livelock: processes keep changing state in response to each other and make no progress (fix: randomized back-off).

**E10. Preemptive vs non-preemptive scheduling; convoy effect?** Preemptive: the OS can take the CPU from a running process (timer, higher priority); non-preemptive: the process runs until it blocks or ends. Convoy effect (FCFS): short processes queue behind a long CPU-bound one, raising average waiting time.

**E12. Belady's anomaly? Which algorithms avoid it?** With FIFO, more frames can produce **more** page faults (`1 2 3 4 1 2 5 1 2 3 4 5`: 9 faults with 3 frames, 10 with 4). Stack algorithms (LRU, OPT) never show it.

**E13. How would you implement LRU?** A **hash map + doubly linked list**: on access move the node to the front; evict from the tail → O(1) each (the interview's "LRU cache"). Hardware uses approximations such as the **reference bit/Clock algorithm**.

**E14. Internal vs external fragmentation?** Internal: wasted space *inside* an allocated block (fixed partitions, last page of a process). External: enough total free memory but split into non-contiguous holes (variable partitions, segmentation). Paging eliminates external fragmentation; compaction reduces it.

**E15. What is copy-on-write?** After `fork`, parent and child share the same physical pages marked read-only. On the first write, a page fault occurs and the kernel copies **just that page** for the writer. This makes `fork` fast and saves memory, especially when followed by `exec`.

**E16. Virtual memory vs swap vs paging?** Virtual memory is the **abstraction** (each process sees a big private address space); paging is the **mechanism** (fixed-size pages mapped to frames); swap is the **disk area** (backing store) where pages that are not in RAM live.

**E17. What causes a segmentation fault?** Accessing memory the process doesn't own or isn't permitted to use: null/wild/dangling pointer dereference, buffer overflow, writing to read-only memory (string literal), stack overflow (infinite recursion). The MMU raises a fault, and the kernel sends `SIGSEGV`.

**E18. `fork` vs `vfork` vs `clone`?** `fork` copies the address space (COW). `vfork` shares the parent's address space and suspends the parent until the child calls `exec`/`_exit` (obsolete). `clone` is Linux's general call: flags choose what to share (memory, files, signals); **threads are created with `clone`** (pthreads on Linux).

**E19. System call vs library function?** A library function (`printf`, `malloc`) runs in user mode and may or

| ll ( | write |  |
|---|---|---|
| malloc |  | c |
| brk |  | ) is |
| lls | brk |  |

OS.

**E20. How does `malloc` work?** It manages a **free list** of heap blocks. For small requests it carves blocks from the heap (extended via `brk/sbrk`); large requests use `mmap`. `free` returns the block to the free list (and may coalesce neighbours), not necessarily to the OS. Problems: fragmentation, leaks, double free.

**E21. Stack vs heap?** Stack: automatic, LIFO frames, fast, limited (about 8 MB), freed on return, one per thread. Heap: manual (`malloc/free`), flexible lifetime, slower, can fragment, shared by all threads.

**E22. What is the Android kernel based on?** The **Linux kernel** (with Android-specific additions such as Binder IPC, wakelocks, low-memory killer). Android userspace (ART runtime, framework) sits above it.

**E23. Hard link vs soft link; what is an inode?** An inode stores a file's metadata and block pointers (not its name); directories map names to inode numbers. A **hard link** is another name for the same inode (link count; can't cross file systems); a **soft link** is a file containing a path (can cross file systems, can dangle).

**E24. What is DMA and why use it?** A DMA controller transfers blocks between a device and RAM **without CPU involvement** and interrupts the CPU once at the end, instead of an interrupt per byte, freeing the CPU for other work.

**E25. What are thread-safe and reentrant functions?** Thread-safe: correct when called by multiple threads concurrently (uses locks or no shared state). Reentrant: can be re-entered before a previous call finishes (no static/global state; safe even in signal handlers). `strtok` is non-reentrant; `strtok_r` is reentrant.

| main | exiting before |
|---|---|
| Use | pthread_join |

**E26. Why is `main` exiting before threads finish a problem?** When `main` returns, the process exits and **all threads die**. Use `pthread_join` (or `pthread_exit` in `main`) to wait.

**E27. Disk scheduling: SSTF vs SCAN?** SSTF picks the closest request (low movement, but can starve far requests). SCAN (elevator) sweeps in one direction then reverses (fairer). For queue `98,183,37,122,14,124,65,67`, head 53: FCFS = 640, SSTF = 236, SCAN (down first) = 236, LOOK (down first) = 208.

**E28. What is the difference between a process and a program? Between a daemon and a normal process?** A program is a passive file; a process is a running instance. A daemon is a background process with no controlling terminal, usually started at boot (or created by double-forking) to provide a service.

---

## ➕ Additions: Topics Seniors Were Asked That Were Not Yet in These Notes

*Your notes above are kept exactly as written. These sections only add the few things from the seniors' interview sheets that were missing, in the same style.*

### A.1 The full story: from double-click to output on screen (Qualcomm, NVIDIA, Mathworks)

*"A program is stored on disk. Explain every step until the output appears on the screen."*

```
 shell: fork()  ->  child: execve("./a.out")  ->  parent: waitpid()
                         |
   1. KERNEL: create PCB (pid, parent pointer, state=NEW, open-file table copied from parent:
      stdin/stdout/stderr), allocate page tables
   2. LOADER (inside execve): read ELF header -> map .text (r-x), .data/.bss (rw-),
      set up user stack (argc, argv, envp), map shared libs via the dynamic linker (ld.so);
      pages are mapped but NOT loaded yet (demand paging)
   3. state = READY -> scheduler picks it -> RUNNING; context switch loads registers, PC = entry (_start)
   4. first instruction -> PAGE FAULT -> kernel loads the page from disk -> resume (repeats lazily)
   5. _start -> libc init -> main() runs in USER MODE (fetch-decode-execute on the CPU)
   6. printf("hi\n") -> libc buffers in user space (line-buffered for terminals)
        -> write(1, "hi\n", 3)  SYSTEM CALL: trap instruction (syscall/svc), CPU -> KERNEL MODE,
           kernel looks up handler in the syscall table by number, validates the buffer
        -> tty/terminal driver -> terminal emulator / display  -> "hi" appears
        -> return to user mode
   7. main returns -> exit() flushes stdio buffers -> exit_group syscall -> kernel frees memory,
      closes fds, process becomes ZOMBIE until the parent's wait() reaps it -> TERMINATED
```

### A.2 How the kernel knows which service you asked for (NVIDIA)

The program puts the **system-call number** in a register (x86-64: `rax`; ARM64: `x8`) and the arguments in other registers, then executes a **trap instruction** (`syscall` / `svc #0`). The CPU switches to kernel mode and jumps to the single kernel entry point registered at boot; the kernel indexes the **system-call table** with that number (e.g. 1 = `write` on x86-64 Linux) and calls the handler. Hardware is never touched directly by the user program; the handler talks to the right **device driver**. Return value comes back in `rax`.

```c
/* printf-like output using only system calls (NVIDIA: "implement printf using system calls") */
#include <unistd.h>
static void print_str(const char *s) { int n = 0; while (s[n]) n++; write(1, s, n); }
static void print_int(long v) {
    char buf[21]; int i = 20; buf[i] = '\0';
    int neg = v < 0; unsigned long u = neg ? -(unsigned long)v : (unsigned long)v;
    do { buf[--i] = '0' + u % 10; u /= 10; } while (u);
    if (neg) buf[--i] = '-';
    print_str(buf + i);
}
/* a mini printf supporting %d, %s, %c, %% using <stdarg.h> va_list follows the same idea:
   walk the format string, write literal runs with write(), convert arguments as above. */
```

### A.3 Schedulers and interrupt handling (NVIDIA)

```
  user code running ... timer/device IRQ fires
        |  CPU saves PC + flags, switches to kernel stack, disables (some) interrupts
        v
  ISR top half: acknowledge device, minimal work, maybe wake a waiting process
        |  defer heavy work -> bottom half (softirq / tasklet / workqueue)
        v
  on return from interrupt: if need_resched flag set (timer tick ended the quantum, or a
  higher-priority task was woken) -> schedule() -> context switch; else resume same process
```
The scheduler is **not** run inside the ISR itself; the ISR only marks that rescheduling is needed, and the switch happens at the safe point when returning from the interrupt (pre-emption point). ISRs must not sleep or take blocking locks.

### A.4 Containers: what Docker really uses (SAP, Oracle)

```
  container = ordinary Linux process + isolation + limits + layered filesystem

  NAMESPACES (what it can SEE)          CGROUPS (how much it can USE)
  pid  - own process tree (PID 1)       cpu    - shares / quota
  net  - own interfaces, IPs, ports     memory - limit (OOM-kill when exceeded)
  mnt  - own mount table / root fs      blkio  - disk I/O bandwidth
  uts  - own hostname                   pids   - max processes
  ipc  - own SysV IPC / shm
  user - root inside maps to non-root outside

  OVERLAYFS (image layers)
  container writable layer   (upper)   <- copy-on-write: modifying a file copies it up
  ---------------------------------
  image layer 3: COPY app/   (read-only, shared by all containers of the image)
  image layer 2: RUN pip install
  image layer 1: base ubuntu
```
- **Container vs VM:** containers share the host kernel (start in ms, MBs); VMs run their own kernel on a hypervisor (stronger isolation, GBs, seconds to boot).
- **Container lifecycle:** created → running → paused → stopped (exited) → removed; `docker run` = create + start; PID 1 receives SIGTERM on `docker stop`, then SIGKILL after a timeout.
- **Docker architecture:** CLI → `dockerd` (REST API) → `containerd` → `runc` (creates namespaces/cgroups and execs the process); images pulled from a registry.

### A.5 Sorting a huge array with little RAM: external merge sort (Oracle)

```
 Disk: 100 GB unsorted, RAM: 1 GB

 PASS 0 (create runs):  read 1 GB -> sort in RAM -> write sorted RUN; repeat -> 100 runs
 PASS 1 (k-way merge):  keep one input buffer per run + one output buffer in RAM,
                        min-heap of the current head of each run:
                        pop smallest -> output buffer -> flush when full;
                        refill a run's buffer when it empties
 Cost ≈ 2·N·(1 + ⌈log_k(runs)⌉) block I/Os; read/write sequentially in large blocks
```
If runs > what fits as buffers, merge in multiple passes. Same idea as database sort-merge joins and `sort` on Linux.

### A.6 Why does summing a sorted array run faster? (Oleria)

The array's **contents** don't matter for a plain sum, but they do for code with a data-dependent branch (`if (a[i] >= 128) sum += a[i];`). On sorted data the branch is false, false, ..., then true, true: the **branch predictor** is almost always right; on random data it mispredicts ~50% of the time and each misprediction flushes the pipeline (~15–20 cycles). (Both versions have the same **cache** behaviour because access is sequential.) Fix for unsorted data: branchless code (`sum += (a[i] >= 128) * a[i]`) or let the compiler use conditional moves/SIMD.

### A.7 Quick answers to other one-liners from the sheets

- **Why can't logical addresses be a billion bits? (NVIDIA)** Address width is tied to the CPU's registers, address bus and page-table structures: more bits need wider registers/ALUs, more page-table levels (slower translation, more memory for tables) and buses with more physical lines. 64-bit CPUs today use only 48–57 virtual address bits for this reason.
- **Does the number of pages given to a process depend on RAM size? (Qualcomm)** The *virtual* pages a process may use depend on the virtual address space (and swap), not RAM; the number of *resident frames* at any moment is limited by RAM and the OS's allocation/replacement policy (working-set). That is how a 4 GB phone runs apps whose total size exceeds 4 GB.
- **What happens if one thread hits a fatal page fault? (Qualcomm)** A valid page fault is just serviced. An invalid access (segfault) sends SIGSEGV to the **whole process**: all threads die (kernel threads share the address space). With pure user-level threads the kernel sees one process, so the effect is the same.
- **Android kernel is based on?** The **Linux kernel** (with Android-specific additions such as Binder IPC, wakelocks, low-memory killer); user space is the Android runtime (ART).
- **Exceptions that can happen while running a program (Qualcomm):** C++ exceptions (`bad_alloc`, `out_of_range`, user exceptions) and OS/hardware-level faults delivered as signals: segmentation fault (SIGSEGV), bus error (SIGBUS), divide-by-zero/FP exception (SIGFPE), illegal instruction (SIGILL), abort (SIGABRT), stack overflow, page fault (normally handled transparently).
- **Terminal running a command (Qualcomm):** shell parses the line → `fork()` → child `execvp(cmd, argv)` (with redirections via `dup2` before exec) → parent `waitpid()` (unless `&` background job).

---

## 📘 Additions: Remaining Concepts

*Added so that every concept from the MCQ-practice notes is covered here too (your notes above are unchanged).*

### O.1 Booting, kernels and virtualization

- **Booting process:** power on → CPU starts executing firmware (**BIOS** or **UEFI**) from ROM → POST (power-on self-test) → find a boot device → load the **bootstrap program / boot loader** (MBR's first stage or the UEFI EFI partition → GRUB / Windows Boot Manager) → load the kernel + initramfs into memory → kernel initializes hardware, memory management, drivers, mounts the root file system → starts the first user process (`init`/`systemd`, PID 1) → services and login. Cold boot vs warm boot (restart).
- **Kernel designs:** monolithic (Linux: all services in kernel space; fast, less isolated), microkernel (QNX, Minix: only IPC/scheduling/memory in the kernel; drivers in user space; robust, slower IPC), hybrid (Windows NT, macOS XNU), **exokernel** (minimal kernel that only securely multiplexes hardware; applications manage resources via library OSes), modular (loadable kernel modules).
- **OS as a resource manager / allocator** (CPU, memory, I/O, files) and as a control program (prevents errors and misuse).
- **Virtual machines / hypervisors:** **Type 1 (bare-metal)** runs directly on hardware (VMware ESXi, Xen, Hyper-V, KVM); **Type 2 (hosted)** runs on top of a host OS (VirtualBox, VMware Workstation). Hardware support: Intel VT-x / AMD-V. Containers share the host kernel instead (see A.4).
- **Other must-know terms:** spooling (buffer jobs on disk for slow devices like printers), buffering vs caching, multiprogramming degree, throughput, system programs, shell, firmware.

### O.2 Processes and scheduling extras

- **Process state transitions to remember:** new → ready (admitted), ready → running (dispatched), running → ready (interrupt/time-slice over), running → waiting (I/O or event wait), waiting → ready (I/O done), running → terminated. Suspended states (ready-suspend, blocked-suspend) when swapped out by the medium-term scheduler.
- **Independent vs cooperating processes:** cooperating processes affect each other and need IPC + synchronization.
- **fork count:** `n` consecutive `fork()` calls create **2ⁿ processes in total** (2ⁿ − 1 children); `fork(); fork(); fork();` → 8 processes, so "hello" prints 8 times.
- **Scheduling formulas:** Turnaround time = Completion − Arrival; Waiting time = Turnaround − Burst; Response time = first run − Arrival; throughput = jobs / time; CPU utilization = busy / total.
- **HRRN (Highest Response Ratio Next):** non-preemptive; pick the job with the highest **response ratio = (waiting time + burst) / burst**. Favours short jobs but ages long ones, so **no starvation** (a compromise between SJF and FCFS).
- **Choosing the round-robin time quantum:** too large → RR becomes FCFS; too small → too many context switches (overhead). Rule of thumb: ~80% of CPU bursts shorter than the quantum.
- **Linux scheduling:** the **CFS (Completely Fair Scheduler)** keeps runnable tasks in a **red-black tree** ordered by virtual runtime and always runs the leftmost (least vruntime) task: O(log n). Since Linux 6.6 it is replaced by **EEVDF** (Earliest Eligible Virtual Deadline First), which adds latency-aware deadlines. Real-time classes SCHED_FIFO / SCHED_RR run before normal tasks.

### O.3 Synchronization extras

- **Hardware instructions:** **Test-and-Set (TSL)** atomically reads a lock word and sets it to 1 (`while (TestAndSet(&lock)); /* CS */ lock = 0;`: busy waiting, no bounded waiting by itself); **Compare-and-Swap (CAS)** atomically updates a value only if it equals the expected one (basis of lock-free data structures); disabling interrupts works only on a single CPU.
- **Strict alternation** (turn variable) gives mutual exclusion but violates progress; **Bakery algorithm** (Lamport) solves the n-process critical section with ticket numbers.
- **Counting-semaphore numerical:** initial S, after x P (wait) operations and y V (signal) operations: **final value = S − x + y** (negative value = number of blocked processes, in the classical definition).
- **Sleeping Barber problem:** one barber, n waiting chairs; customers leave if no chair is free; the barber sleeps when no customers. Solved with semaphores `customers` (counts waiting customers), `barber` (barber ready), and a mutex protecting the `waiting` counter.

### O.4 Deadlock extras

- **Ignorance (Ostrich algorithm):** pretend deadlocks don't happen (most general-purpose OSes, including Linux/Windows for user resources) because prevention is costly and deadlocks are rare.
- **Resource-allocation graph:** a cycle is **necessary but not sufficient** for deadlock when resources have multiple instances; with single-instance resources, a cycle ⇔ deadlock. The **resource-allocation-graph algorithm** (with claim edges) is used for avoidance with single instances; Banker's algorithm for multiple instances.
- **Important formula (very common MCQ):** n processes each needing at most k instances of a resource: deadlock is impossible if **R ≥ n(k − 1) + 1** (give each process k−1, one extra lets someone finish). With different maximums kᵢ: **R ≥ Σ(kᵢ − 1) + 1**. Example: 3 processes each needing 2 units → R ≥ 3·1 + 1 = 4. Reverse form: with R = 6 units and each process needing 3, the maximum number of processes that can never deadlock is n where n·2 + 1 ≤ 6 → n = 2.

### O.5 Memory management extras

- **Address binding times:** compile time (absolute code), load time (relocatable code), execution time (needs MMU; allows moving processes: modern systems).
- **Linking:** **static linking** copies library code into the executable (bigger file, no runtime dependency); **dynamic linking** resolves library calls at load/run time through a small **stub** that locates the shared library (`.so`/`.dll`): smaller binaries, shared memory, easy updates. **Dynamic loading** loads a routine only when called.
- **Allocation strategy numerical:** partitions 100, 500, 200, 300, 600 KB; processes 212, 417, 112, 426 KB. First-fit: 212→500, 417→600, 112→288 (remaining of 500), 426 waits. Best-fit: 212→300, 417→500, 112→200, 426→600 (all fit). Worst-fit: 212→600, 417→500, 112→388 (rest of 600), 426 waits. Best-fit wins here.
- **50-percent rule (first fit):** with N allocated blocks, about 0.5N blocks are lost to fragmentation, i.e. one-third of memory may be unusable.
- **Paging numericals:** logical address → page number = address / page size, offset = address mod page size; **physical address = frame_number × page_size + offset**. E.g. page size 1 KB, logical 3085 → page 3, offset 3085 mod 1024 = 13. Page table size = (number of pages) × (PTE size): 32-bit addresses, 4 KB pages, 4-byte PTEs → 2²⁰ × 4 B = 4 MB per process (hence multilevel tables).
- **Segmented paging:** segments divided into pages (each segment has its own page table): logical sharing/protection of segmentation without external fragmentation (x86 historically).
- **Kernel memory allocators:** **buddy system** (blocks of power-of-2 sizes; split a block in two "buddies" on allocation and merge free buddies back: fast coalescing, internal fragmentation) and **slab allocator** (caches of pre-initialized objects of a fixed kernel type, e.g. inodes, PCBs: no fragmentation, fast reuse).

### O.6 Virtual memory extras

- **Pager** = the part of the OS that swaps individual pages (vs the swapper for whole processes); lazy swapper = demand paging.
- **Optimal (OPT/MIN):** replace the page that **won't be used for the longest time in the future**; lowest possible faults, **can't be implemented** (needs future knowledge), used as a benchmark. **Belady's anomaly** affects FIFO (and FIFO-based algorithms) but never stack algorithms (OPT, LRU).
- **Counting-based replacement:** LFU (least frequently used) and MFU (most frequently used); rarely used in practice.
- **Thrashing** = high paging activity, low CPU utilization; the scheduler sees idle CPU and adds more processes, making it worse. Fixes: working-set model, page-fault-frequency control, reduce the degree of multiprogramming.
- **Number of page faults ≥ number of distinct pages** in the reference string (when frames start empty).
- **Effective access time:** EAT = (1 − p) × memory access + p × page-fault service time (p = fault rate); with TLB: EAT = h(t + m) + (1 − h)(t + 2m) for single-level paging.

### O.7 File system extras

- **On-disk structures:** boot control block (boot sector), **superblock / volume control block** (file-system size, block size, free-block count, inode count), directory structure, **FCB (File Control Block) = inode** in Unix (permissions, owner, size, timestamps, block pointers; not the file name).
- **Unix inode (combined scheme):** 12 direct block pointers + single indirect + double indirect + triple indirect. With 4 KB blocks and 4-byte pointers: 1024 pointers per block → max ≈ 48 KB + 4 MB + 4 GB + 4 TB.
- **Directory implementation:** **linear list** (simple, O(n) search) vs hash table (fast lookup, collisions).
- **Mounting:** attaching a file system (device) at a directory of the existing tree (the mount point); the OS checks it and records it in the mount table.
- **Reliability and performance:** **journaling (log-structured) file systems** write metadata changes to a journal first, so after a crash only the journal is replayed (**ext3/ext4, NTFS, XFS**); consistency checkers (`fsck`); **backup & restore** (full, incremental, differential); **unified buffer cache** (one page cache for both memory-mapped files and normal read/write, avoiding double caching); read-ahead, free-behind.
- **Hard link vs soft link:** a hard link is another directory entry for the same inode (can't cross file systems or link directories; data **still accessible** after the original name is deleted); a soft (symbolic) link stores a path (can cross file systems; dangles if the target is removed).

### O.8 Disk and I/O extras

- **Disk structure:** platters with two **surfaces**, tracks, sectors, cylinders; **access time = seek time + rotational latency (avg = half a rotation) + transfer time**.
- **Disk scheduling in one line each:** FCFS (fair, slow), SSTF (closest next; starvation possible), SCAN/elevator (sweep to the end, reverse), C-SCAN (sweep one way, jump back: uniform wait), LOOK / C-LOOK (like SCAN/C-SCAN but turn around at the last pending request, not the disk end; C-LOOK jumps back to the **lowest pending request**, then continues **moving toward** higher cylinders).
- **RAID levels:** RAID 0 striping (**no redundancy**, fastest), RAID 1 mirroring, RAID 5 striping + distributed parity (tolerates 1 disk failure), RAID 6 double parity (2 failures), **RAID 10 (1+0)** striped mirrors (fast + redundant, 50% capacity).
- **I/O techniques:** programmed I/O (polling, busy wait), interrupt-driven I/O, **DMA** (controller transfers whole blocks, interrupts at the end; **cycle stealing** = DMA takes the memory bus for a cycle while the CPU waits).
- **Device types:** **block devices** (disks; random access to fixed-size blocks), **character devices** (keyboard, serial port; stream of bytes), network devices (sockets).
- **Kernel I/O subsystem services:** I/O scheduling, buffering, caching, spooling, device reservation, error handling, protection.

### O.9 Scenario and command questions

- **"How does Chrome isolate tabs?"** Multi-process architecture: each site/tab runs in a separate **renderer process** in a sandbox (separate address spaces + restricted system calls), so a crash or exploit in one tab doesn't take down the browser or read another site's memory (site isolation).
- **Useful Linux commands:** `ps aux`, `top`/`htop`, `kill -9 PID` / `kill -SIGTERM`, `nice`/`renice`, `jobs`, `fg`, `bg`, `&`, `free -h`, `vmstat`, `df -h`, `du -sh`, `lsof`, `strace` (system calls), `ls -l` (permissions), `chmod 755`, `chown`, `ln -s`, `mount`, `pstree`, `ulimit`, `/proc/<pid>/`.
