[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [POSIX Shell – Interview Prep.pdf](<POSIX Shell – Interview Prep.pdf>)

# POSIX Shell – Interview Prep

### How to use this doc

This doc covers your C++ shell: a prompt, built-ins (`cd`, `pwd`, `echo`, `ls`, `search`, `pinfo`, `history`), external commands through `fork` + `execvp`, `< > >>` redirection, `|` pipelines, `&` background jobs, Ctrl+C / Ctrl+Z handling, persistent history and Tab completion with GNU Readline. It is written from your code.

This project is a gift in interviews: it is pure operating systems. Seniors were asked straight from it: SAP (foreground vs background, "what is a zombie, how do you find and kill one?", "which system calls do `cd` and `ls` use?", "how did you implement pipes?"), MathWorks (" `dup` vs `dup2` ", "how many processes does this `fork()` code create?", "implement the pipe operator"), and Qualcomm ("how does a terminal run a command?").

Read in this order: the pitch, the loop diagram, the three concept sections (processes, file descriptors, signals), then Weak spots, then practise the question bank aloud.

#### Suggested resume bullets

- Built a POSIX-style shell in C++ using `fork`, `execvp`, `waitpid`, `pipe` and `dup2`, supporting multi-stage pipelines, I/O redirection (`<`, `>`, `>>`) and `;` -separated commands.
- Implemented background jobs and Ctrl+C / Ctrl+Z handling with process groups and signals, reaping finished children through a `SIGCHLD` handler to avoid zombies.
- Wrote `ls -la`, recursive `search` and `pinfo` from system calls (`opendir` / `readdir`, `lstat`, `/proc/<pid>/stat`), with persistent history and Tab completion via GNU Readline.

### The pitch

#### 30 seconds

"I wrote a Unix shell in C++ from system calls. It reads a line, splits it into commands, and for each command decides whether the shell itself must run it, like `cd`, or whether to `fork` a child that sets up redirection with `dup2` and then `execvp` s the program. It supports pipelines of any length, input and output redirection, background jobs with `&`, Ctrl+C and Ctrl+Z, and it reaps finished background children through a `SIGCHLD` handler so no zombies are left."

#### 2 minutes (add in order, stop when interrupted)

1. **What a shell is.** An ordinary user program that reads commands and asks the kernel to run them. It is not part of the kernel; it uses the same system calls any program can.
2. **The core loop.** Read a line with Readline, save it to history, split on `;`, then for each command: pipeline, built-in or external.
3. **Running a program.** `fork()` clones the shell. In the child, open the redirect files and `dup2` them onto standard input or output, then `execvp` replaces the child with the program. The parent `waitpid` s for it, unless it is a background job.
4. **Pipelines.** For n commands, create n − 1 pipes, fork n children, connect each child's output to the next one's input with `dup2`, and close every unused pipe end so readers see end-of-file.
5. **Built-ins.** `cd` must run in the shell process, because a child changing its directory does not affect the parent. `pwd`, `echo`, `ls` and `search` run in a forked child, so redirection works the same way as for external programs.
6. **Jobs and signals.** A background job gets its own process group so Ctrl+C at the terminal does not hit it. Ctrl+C and Ctrl+Z in the shell are caught and forwarded to the foreground child. A stopped job is recorded in a job table. A `SIGCHLD` handler reaps finished children with `waitpid(-1, WNOHANG)`.
7. **Extras.** `ls -a -l` built from `opendir`, `readdir` and `lstat`; recursive `search`; `pinfo` reading `/proc/<pid>/stat`; history saved to a file; Tab completion of commands and file names.

#### Motivation, if asked

It was an Advanced Operating Systems assignment. Say so plainly, then: "I wanted to understand what actually happens between pressing Enter and a program running: process creation, file descriptors and signals. Writing the shell forced me to understand each of them."

### Architecture: the command loop

Every line goes through the same loop. Practise drawing it.

the shell's command loop · 3 decisions

The key split: things that must change the shell's own state run in the shell; everything else runs in a child.

#### Files and what each does

| File | Job |
|---|---|
| main.cpp | The loop; puts spaces around < > >> ; splits on ; ; dispatches |
| display.cpp | Prompt user@host:dir> with the start directory shown as ~ ; tokenising |
| IO.cpp | Fork, redirection, background jobs, job table, SIGCHLD handler |
| pipeline.cpp | Pipes between stages; redirection on the first and last stage |
| signals.cpp | Ctrl+C and Ctrl+Z handlers that forward to the foreground child |
| cd_pwd_echo.cpp | cd (with - , ~ , .. ), pwd , echo with quotes |
| ls_search.cpp | ls with -a , -l , several paths; recursive search |
| pinfo.cpp | Process state, memory and executable path from /proc |
| history.cpp , autocomplete.cpp | GNU Readline history file (20 kept, 10 shown) and Tab completion |

#### What happens for ls -l > out.txt

1. `preprocess` makes sure `>` is a separate token; the tokens are `ls`, `-l`, `>`, `out.txt`.
2. No `|`, not a shell built-in, so `IO_redir` runs.
3. It pulls out `>` and `out.txt` as the output file; the arguments left are `ls -l`.
4. `fork()`. In the child: `open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644)`, then `dup2(fd, 1)` so standard output now points at the file, then `close(fd)`.
5. `ls` is your own built-in, so the child calls `lsCommand` directly; its `cout` now goes into the file. The child flushes and exits.
6. The parent waits for that child, then shows the prompt again.

For `sort < in.txt` the same steps happen, except `dup2(fd, 0)` and then `execvp("sort", ...)` replaces the child with the real `sort` program, which reads standard input without knowing it is a file.

#### What happens for cat f | grep x | wc -l

1. Two pipes are created up front: pipe 0 and pipe 1, each a read end and a write end.
2. Three children are forked:

    `cat`: standard output → write end of pipe 0.

    `grep`: standard input ← read end of pipe 0; standard output → write end of pipe 1.

    `wc`: standard input ← read end of pipe 1.
3. Every child closes **all** original pipe descriptors after its `dup2` s; the parent closes all of them too.
4. The parent calls `wait` three times.

In your code each pipeline child calls `IO_redir`, which forks once more, so each stage is a child plus a grandchild. That is why built-ins like `ls` also work inside pipelines.

### Concept 1: Processes – fork, exec, wait, zombies

#### How a shell runs a command (Qualcomm asked exactly this)

The answer in one line: **the shell `fork` s, the child `exec` s the program, the parent `wait` s.** Then expand:

1. **`fork()`** creates a new process that is a copy of the shell: same code, same memory contents, same open files. It is called once and **returns twice**: 0 in the child, the child's PID in the parent, -1 on failure. That return value is the only way each copy knows which one it is.
2. **`execvp(file, argv)`** replaces the child's program with a new one. The kernel loads the new executable (ELF on Linux), throws away the old code, data, heap and stack, builds a new stack holding `argv` and the environment, and jumps to the new program's entry point. The PID stays the same. **Open file descriptors stay open** (unless marked close-on-exec), which is exactly why redirection done before `exec` works. On success `exec` never returns; if it returns, it failed.
3. **`waitpid(pid, &status, 0)`** makes the parent sleep until that child ends, then collects its exit status.

Why two steps instead of one "spawn" call? Because the gap between `fork` and `exec` is where the child sets itself up: redirect files, join a process group, change signal handling, change directory. None of that touches the shell. (`posix_spawn` exists for the common cases; `vfork` is a faster fork for the case where exec follows immediately.)

#### What fork copies: copy-on-write

Copying a shell's whole memory on every command would be slow. Instead, after `fork` both processes share the same physical pages, marked read-only. The first write to a page by either process causes a page fault; the kernel then copies just that page. Since the child usually calls `exec` almost immediately, most pages are never copied.

Inherited by the child: memory (copy-on-write), open file descriptors (pointing to the **same** open files, sharing the file offset), current directory, environment, signal handlers, signal mask, process group and session. Not inherited: PID, parent PID, pending signals, locks, timers.

#### The exec family

All are front ends to one system call, `execve(path, argv, envp)`. The letters say how you pass things:

- **l** = arguments as a list (`execl("/bin/ls", "ls", "-l", NULL)`); **v** = as an array (vector).
- **p** = search the `PATH` environment variable for the file name. This is why `execvp("ls", ...)` works without `/bin/ls`.
- **e** = you pass the environment explicitly.

`argv[0]` is the program's name by convention, and the array must end with a NULL pointer. Your code builds `vector<char*>` from the tokens and pushes `nullptr` at the end.

#### Process states

New → **Ready** (waiting for a CPU) → **Running** → either back to Ready (time slice over), **Blocked / Sleeping** (waiting for I/O, `wait`, a pipe), **Stopped** (got SIGSTOP or SIGTSTP; resumes on SIGCONT) or **Terminated**. Linux shows these as R (running or runnable), S (interruptible sleep), D (uninterruptible sleep, usually disk I/O), T (stopped), Z (zombie). Your `pinfo` prints this letter from `/proc/<pid>/stat`.

#### Zombies (SAP asked: what is one, how do you find it, how do you kill it?)

When a process exits, the kernel frees its memory and files but keeps a tiny entry in the process table: its PID, exit status and resource usage. The parent may still want that status. Until the parent calls `wait` / `waitpid`, the dead child is a **zombie** (state Z, shown as `<defunct>`).

- **Why it matters:** a zombie uses almost no memory, but it holds a PID. A shell that never reaps would leak PIDs until `fork` fails.
- **How to find one:** `ps aux | grep defunct`, or `ps -eo pid,ppid,stat,cmd` and look for `Z` in the STAT column. `pinfo <pid>` in your shell shows state Z.
- **How to "kill" one:** you cannot: it is already dead, so `kill -9` does nothing. You make its **parent** reap it: send the parent SIGCHLD (`kill -CHLD <ppid>`) in case it has a handler, or kill the parent. The zombie is then **re-parented** to init (PID 1, or a "subreaper"), which reaps it immediately.
- **How your shell prevents them:** foreground children are reaped by `waitpid`. Background children are reaped by the `SIGCHLD` handler, which loops `while (waitpid(-1, &status, WNOHANG) > 0)`. **-1** means any child; **WNOHANG** means "return 0 straight away if none has finished" instead of blocking; the **loop** matters because several children can finish while one SIGCHLD is pending, and pending signals of one type are not counted, they merge into one.

#### Orphans

The opposite case: the **parent** dies first. The child keeps running and is adopted by init (or a subreaper), which will reap it when it exits. Orphans are harmless; that is how daemons are made deliberately (fork, parent exits, child calls `setsid`).

#### wait vs waitpid, and the status macros

- `wait(&status)` waits for any child. `waitpid(pid, &status, options)` waits for a particular one (or -1 for any, or -pgid for any in a group) and takes options.
- Options you use: **WNOHANG** (don't block) and **WUNTRACED** (also return when the child is **stopped**, for example by Ctrl+Z; without it the shell would hang waiting for a stopped child). **WCONTINUED** reports a child resumed by SIGCONT.
- Decode the status with macros: `WIFEXITED` + `WEXITSTATUS` (normal exit and its code), `WIFSIGNALED` + `WTERMSIG` (killed by a signal), `WIFSTOPPED` + `WSTOPSIG` (stopped). The shell's `$?` is built from these; a process killed by signal N shows as 128 + N in bash.

#### Counting processes with fork (MathWorks asked this)

- `fork(); fork(); fork();` → each call doubles the processes: 2³ = **8 processes** in total (7 new). n calls in a row → 2ⁿ.
- `printf("hi\n")` after three forks prints 8 times.
- `if (fork() && fork()) fork();` → trace it: the parent gets a non-zero result from the first fork, so it evaluates the second; the child gets 0 and stops (short-circuit). Draw the tree, never guess.
- Trap: `printf("hi")` **without** `\n` before a `fork`, with output to a file or pipe, prints twice, because the unflushed stdio buffer is copied into the child. Your built-ins call `cout << flush` before `exit` for the same reason: buffered output must be written before the process ends.

#### Why built-ins must sometimes run in the shell

`cd` calls `chdir()`, which changes the **calling process's** current directory. If a child did it, the child's directory would change and then the child would exit; the shell would not move. Same for `exit` (must end the shell) and anything that changes shell state (`history`, `export`, `alias`, `fg`). Your `pwd`, `echo`, `ls` and `search` only produce output, so running them in a child is fine and gives them redirection for free. The trade-off: one extra `fork` per call.

### Concept 2: File descriptors, redirection and pipes

#### What a file descriptor really is

A file descriptor (fd) is a small integer that a process uses to name something it can read or write: a file, a pipe, a socket, a terminal. By convention **0 = standard input, 1 = standard output, 2 = standard error**. Programs like `sort` just read fd 0 and write fd 1; they never know where those lead. Redirection works by changing what 0 and 1 point at *before* the program starts.

The kernel keeps three levels:

1. **Per-process fd table:** fd number → pointer to an open file entry. Each process has its own.
2. **System-wide open file table** ("open file description"): the current **offset**, the access mode (read/write) and flags such as `O_APPEND`. Created by each `open()`.
3. **Inode / v-node:** the file itself on disk: size, owner, permissions, where its blocks are.

Consequences interviewers like:

- After `fork`, parent and child fds point to the **same** open file entries, so they **share the offset**. If both write to an inherited file, their output interleaves rather than overwriting.
- Two separate `open()` calls on one file create two entries with independent offsets.
- `exec` keeps the fd table, unless an fd has the close-on-exec flag (`O_CLOEXEC`).
- A process starts with 0, 1 and 2 already open, inherited from the shell that started it, usually all pointing to the terminal.

#### dup vs dup2 (MathWorks asked this)

- **`dup(old)`** returns a **new** fd, the lowest number not in use, pointing to the same open file entry as `old`.
- **`dup2(old, new)`** makes `new` point to the same entry as `old`. If `new` was already open, it is closed first, **atomically**. If `old == new`, nothing happens.
- Why `dup2` for redirection: you need a *specific* number (0 or 1). With `dup` you would have to `close(1)` and rely on `dup` picking 1 as the lowest free number, which another thread could race you for.
- After `dup2(fd, 1)` there are two fds for the file (fd and 1). Your code then `close(fd)`, so only 1 remains. Leaving extra fds open is a leak, and with pipes it causes hangs (below).
- Also know `dup3` (adds `O_CLOEXEC`) and `fcntl(fd, F_DUPFD, n)` (lowest free fd ≥ n).

#### Your redirection, step by step

- **`< file`:** `open(file, O_RDONLY)`, `dup2(fd, 0)`, `close(fd)`.
- **`> file`:** `open(file, O_WRONLY | O_CREAT | O_TRUNC, 0644)`: open for writing, create if missing, empty it if it exists. Then `dup2(fd, 1)`.
- **`>> file`:** same, but `O_APPEND` instead of `O_TRUNC`. With `O_APPEND` the kernel moves the offset to the end **atomically before every write**, so two processes appending to one log never overwrite each other's lines.
- **0644:** permissions for a new file: owner read+write (6), group read (4), others read (4). The real permissions are `mode & ~umask`; with the usual umask 022 the result is still 0644.
- All of it happens in the child after `fork` and before `exec`, so the shell's own fds 0 and 1 are never touched.

Real shells also support `2> file` (fd 2), `2>&1` (`dup2(1, 2)`) and `&> file`. Order matters: `cmd > f 2>&1` sends both to f; `cmd 2>&1 > f` sends errors to the old stdout (the terminal), because redirections are applied left to right. Your shell supports only 0 and 1.

#### Pipes

`pipe(fds)` creates a one-way channel inside the kernel and returns two fds: `fds[0]` to read, `fds[1]` to write. Bytes written to the write end come out of the read end, in order.

- The data lives in a **kernel buffer** (64 KB by default on Linux).
- **Read** from an empty pipe blocks until data arrives. It returns **0 (end of file)** only when the pipe is empty **and every write end, in every process, is closed**.
- **Write** to a full pipe blocks until the reader makes room. This back-pressure is automatic flow control: a fast `cat` cannot run ahead of a slow `grep` by more than the buffer.
- **Write** when no read end is open sends the writer **SIGPIPE** (default action: terminate) or fails with EPIPE. That is why `yes | head -1` ends: `head` exits, and `yes` dies of SIGPIPE on its next write.
- Writes of up to **PIPE_BUF** bytes (4,096 on Linux) are atomic: they never interleave with another writer's.
- A pipe has no name, so it only connects related processes that inherited its fds through `fork`. A **named pipe** (FIFO, `mkfifo`) has a path in the filesystem, so unrelated processes can open it.

#### Why closing unused pipe ends matters (the most common pipeline bug)

In `ls | wc`, `wc` reads until end-of-file. EOF only arrives when **all** write ends are closed. Write ends exist in the parent (it created the pipe) and in every child (inherited through `fork`). If the parent, or `wc` itself, keeps a copy of the write end open, `wc` waits for more input forever and the shell hangs. Your code closes every pipe fd in each child after the `dup2` s, and in the parent after forking all children. That is the correct pattern; say so when asked.

#### Implement the pipe operator (MathWorks asked a senior this)

For `A | B`:

1. `pipe(fd)`.
2. Fork child 1: `dup2(fd[1], 1)`; close `fd[0]` and `fd[1]`; `exec A`.
3. Fork child 2: `dup2(fd[0], 0)`; close `fd[0]` and `fd[1]`; `exec B`.
4. Parent: close `fd[0]` and `fd[1]`; `waitpid` both children.

For n commands you need n − 1 pipes. Stage i reads from pipe i − 1 and writes to pipe i. You create all pipes first, then fork; another valid approach creates each pipe just before forking the stage that needs it, which keeps fewer fds open at once.

All stages **run at the same time**, not one after another. That is the point of a pipeline: `grep` processes lines while `cat` is still reading the file.

#### Other IPC to compare with (often a follow-up)

| Mechanism | Direction and scope | Use |
|---|---|---|
| Pipe | One-way, related processes | Shell pipelines |

| Mechanism |  | Direction and scope |  | Use |  |
|---|---|---|---|---|---|
| FIFO (named pipe) |  | One-way, any process on the machine |  | Simple producer and consumer |  |
| Unix domain socket |  | Two-way, any process on the machine |  | Local servers (Docker, X11) |  |
| Shared memory ( shm_open , mmap ) |  | Two-way, fastest, needs its own locking |  | Large data between processes |  |
| Message queue |  | Discrete messages with priorities |  | Decoupled workers |  |
| Signal |  | A number, no data |  | Notifications (stop, child exited) |  |
| Concept 3: Signals, job control, foreground and background What a signal is A signal is a small asynchronous notification sent to a process: just a number, no data. It is sent by the kernel (a child exited, a bad memory access), by the terminal (you pressed Ctrl+C) or by another process through kill() . Each signal has a disposition: the default action (terminate, terminate with core dump, ignore, stop, continue), ignore, or a handler function you install. The kernel delivers a pending signal when the process next returns from kernel mode to user mode, by pausing the normal flow and running the handler. SIGKILL and SIGSTOP can never be caught, blocked or ignored, so an administrator can always kill or stop anything. |  |  |  |  |  |
| Signal | Number (Linux x86) |  | Sent when |  | Default |
| SIGHUP | 1 |  | Terminal closed |  | Terminate |
| SIGINT | 2 |  | Ctrl+C |  | Terminate |
| SIGQUIT | 3 |  | Ctrl+\ |  | Terminate + core dump |
| SIGKILL | 9 |  | kill -9 |  | Terminate (cannot be caught) |
| SIGSEGV | 11 |  | Invalid memory access |  | Terminate + core dump |

| Signal | Number (Linux x86) | Sent when | Default |
|---|---|---|---|
| SIGPIPE | 13 | Write to a pipe with no reader | Terminate |
| SIGTERM | 15 | kill with no option | Terminate (polite, catchable) |
| SIGCHLD | 17 | A child exited or stopped | Ignore |
| SIGCONT | 18 | fg , bg , kill -CONT | Continue if stopped |
| SIGSTOP | 19 | kill -STOP | Stop (cannot be caught) |
| SIGTSTP | 20 | Ctrl+Z | Stop |
| SIGTTIN / SIGTTOU | 21 / 22 | Background job reads / writes the terminal | Stop |

**Ctrl+D is not a signal.** It tells the terminal driver to end the current read, so a read with nothing typed returns 0 bytes: end of file. Readline then returns NULL and your shell exits cleanly.

#### Signals vs interrupts vs traps (Qualcomm asked this)

- **Hardware interrupt:** a device tells the CPU something happened (key pressed, disk done, timer tick). Asynchronous; the CPU jumps to a kernel interrupt handler.
- **Trap / exception:** caused by the instruction being executed: a system call instruction (a deliberate trap into the kernel), a page fault, divide by zero. Synchronous.
- **Signal:** a software notification from the kernel **to a user process**. Often the kernel's way of passing an interrupt or trap up: you press Ctrl+C (keyboard interrupt) → terminal driver → SIGINT to the process. A bad pointer (page fault the kernel cannot fix) → SIGSEGV.

#### Process groups, sessions and the terminal

- A **process group** is a set of processes treated as one job; its ID (PGID) is usually the PID of its first member. A pipeline `a | b | c` should be one group, so Ctrl+C stops all three at once.
- A **session** is a set of process groups, usually everything started from one login terminal. The terminal is the session's **controlling terminal**.
- Exactly one process group is the terminal's **foreground group**. When you press Ctrl+C, the terminal driver sends SIGINT to **every process in the foreground group**, not to one process.
- A background process that tries to read the terminal gets **SIGTTIN** (and stops), so two programs never fight over your keystrokes. Writing gets **SIGTTOU** only if the terminal has the `tostop` setting on.
- `kill(-pgid, sig)` (negative number) signals a whole group.

#### What your shell does

**Background job (`sleep 100 &`):**

1. Child calls `setpgid(0, 0)`: become leader of a new group whose ID is its own PID. Parent also calls `setpgid(pid, pid)`. Doing it on **both** sides is the textbook pattern: whichever runs first wins, so the group is set before the parent continues *and* before the child execs, whatever the scheduler does.
2. Because the job is not in the terminal's foreground group, Ctrl+C at the terminal does not reach it.
3. The child ignores SIGTTIN, SIGTTOU, SIGTSTP and SIGHUP. Ignored dispositions **survive `exec`** (handlers do not), so the real program keeps ignoring them. Ignoring SIGHUP is what `nohup` does: the job survives the terminal closing.
4. The parent records `[job id] pid` in a `map<int, Job>` and returns to the prompt without waiting.

**Foreground job:** the child stays in the shell's own process group. The parent stores the child's PID in `fg_pid` and calls `waitpid(pid, &status, WUNTRACED)`.

**Ctrl+C:** the shell installed a SIGINT handler, so the shell itself is not killed. The handler calls `kill(fg_pid, SIGINT)`. (Because the child is in the foreground group, the terminal also sends it SIGINT directly; it can receive two, which is harmless.)

**Ctrl+Z:** the SIGTSTP handler forwards SIGTSTP to `fg_pid`. The child stops; `waitpid` returns because of WUNTRACED; `WIFSTOPPED(status)` is true; the shell prints "stopped" and adds the job to the table.

**Child finished:** the kernel sends the shell SIGCHLD; the handler reaps every finished child with `waitpid(-1, WNOHANG)` in a loop.

#### How bash does it (the "how would you improve it?" answer)

1. The shell puts **every** job, foreground or background, in its own process group.
2. For a foreground job, the shell calls **`tcsetpgrp(terminal, pgid)`** to make that group the terminal's foreground group. Ctrl+C and Ctrl+Z then go to the job directly; the shell, in another group, never receives them, so no forwarding handler is needed.
3. The shell **ignores** SIGINT, SIGTSTP, SIGTTOU and SIGTTIN for itself; children reset them to default before `exec`.
4. When the job ends or stops, the shell calls `tcsetpgrp` again to take the terminal back (this is why it ignores SIGTTOU: calling `tcsetpgrp` from the background would otherwise stop it).
5. **`fg %n`:** `tcsetpgrp` to the job's group, `kill(-pgid, SIGCONT)`, then wait for it like any foreground job. **`bg %n`:** just `kill(-pgid, SIGCONT)` and do not wait. **`jobs`:** print the table.

Your shell records stopped jobs but has no `fg` or `bg`, so a job stopped with Ctrl+Z can only be resumed by `kill -CONT <pid>` from somewhere else. Know this, and know the five steps above.

#### Writing signal handlers safely

- **`signal()` vs `sigaction()`:** `signal()` is the old interface; whether the handler stays installed and whether interrupted system calls restart differ between systems. `sigaction()` lets you state it exactly: `SA_RESTART` (restart slow calls like `read` instead of failing with EINTR), `SA_NOCLDSTOP` (no SIGCHLD when a child only stops) and a mask of signals blocked while the handler runs. Use `sigaction` in real code.
- **Async-signal-safety:** a handler can run in the middle of *any* instruction of your main code, including inside `malloc` or inside `cout`. If the handler calls `malloc`, `printf`, `cout` or modifies a `std::map`, it can corrupt their internal state or deadlock on their internal lock. Only functions on the POSIX async-signal-safe list (`write`, `waitpid`, `_exit`, `kill` and others) are allowed. Your SIGCHLD handler prints with `cout` and erases from a `map`, which is unsafe.
- **The standard safe patterns:** the handler only sets a `volatile sig_atomic_t` flag (or writes one byte to a pipe: the self-pipe trick), and the main loop does the real work; or block the signal and read it synchronously with `signalfd` (Linux) or `sigwait`.
- **Blocking signals around critical sections:** `sigprocmask(SIG_BLOCK, {SIGCHLD})` before `fork` and adding the job to the table, then unblock. Otherwise a very short child can exit, and the handler can run, before the parent has even recorded the job.
- **Inheritance:** after `fork` the child has the same handlers; after `exec`, caught signals reset to default (the handler's code no longer exists), ignored signals stay ignored, and the blocked mask is kept.

### Concept 4: Built-ins, files, /proc, the terminal and history

#### What a system call is (always asked alongside "which system calls did you use?")

A user program cannot touch hardware or kernel data. To open a file it calls a C library wrapper (`open()`), which puts the system call number and arguments in registers and executes a special trap instruction (`syscall` on x86-64). The CPU switches from **user mode** to **kernel mode**, jumps to the kernel's entry point, which looks up the handler by number, checks the arguments, does the work, puts the result (or a negative error, which becomes `errno`) in a register, and returns to user mode. Cost: a few hundred nanoseconds, much more than a function call, which is why `ls` reads directories in batches.

System calls in your shell, by feature: `fork`, `execvp` (→ `execve`), `waitpid`, `pipe`, `dup2`, `open`, `close`, `read`, `chdir`, `getcwd`, `kill`, `setpgid`, `getpgid`, `getpid`, `readlink`, `stat` / `lstat`, `getdents` (under `readdir`), `gethostname`. `getpwuid` and `getgrgid` are library calls that read `/etc/passwd` and `/etc/group`.

#### cd and pwd

- `cd` uses **`chdir(path)`** ; `pwd` uses **`getcwd()`** . The current directory is an attribute of each process, stored by the kernel, which is why `cd` must run in the shell itself.
- Your `cd` handles no argument and `~` (go to `$HOME`), `..` (cut the last part of the current path), `-` (previous directory, saved in `prevdir`) and `.`.
- Relative vs absolute: a path not starting with `/` is resolved from the current directory.
- Know: bash's `cd ..` is *logical* by default (it uses the path you typed, so it goes back through a symlink); the system's `..` is *physical*. Because you compute `..` from `getcwd()`, which returns the physical path, yours behaves physically.

#### ls: directories, inodes and stat

- A **directory** is a special file containing a list of (name → inode number) entries. `opendir`, `readdir`, `closedir` read those entries; `readdir` returns names, including the hidden `.` and `..`. `-a` shows names starting with `.`.
- An **inode** holds everything about a file except its name: type, permissions, owner (UID), group (GID), size, timestamps, link count and where its data blocks are.
- **`stat` vs `lstat`:** `stat` follows a symbolic link and describes the target; `lstat` describes the link itself. `ls -l` must use `lstat` so links show as `l`. You do.
- The `-l` columns map to `struct stat`: `st_mode` → type letter and rwx bits (you test each bit with masks like `S_IRUSR`); `st_nlink` → link count; `st_uid` / `st_gid` → names through `getpwuid` / `getgrgid`; `st_size`; `st_mtime` → formatted with `strftime`.
- **"total"** is the sum of `st_blocks`, which counts 512-byte units, divided by 2 to show 1 KB blocks, as GNU `ls` does.
- **Hard link vs symbolic link:** a hard link is a second directory entry pointing to the same inode (same file, link count goes up; cannot cross filesystems or point to directories). A symlink is a small file containing a path (can dangle if the target is deleted, can cross filesystems).
- Options are parsed with `getopt`, the standard argument parser; you reset `optind = 0` so it works again on the next call.

#### search: walking a directory tree

Your `search` does an **iterative depth-first search** with an explicit stack (`vector` used with `push_back` / `pop_back`) instead of recursion, which avoids stack overflow on very deep trees. A queue would make it breadth-first, which finds shallow matches sooner.

Things to know: it uses `stat` to decide whether an entry is a directory, so it **follows symbolic links**; a link pointing to a parent directory makes the search loop forever. Use `lstat` (skip links), or remember visited (device, inode) pairs. Production tools use `nftw()` or `fts`, and `readdir` 's `d_type` field avoids a `stat` call per entry.

#### pinfo and the /proc filesystem

`/proc` is a **pseudo-filesystem**: nothing is stored on disk. When you read `/proc/1234/stat`, the kernel generates the text on the spot from its process table. It is how `ps` and `top` work.

- `/proc/<pid>/stat`: one line of space-separated fields. Field 3 is the **state** letter (R, S, D, T, Z). You read the state, skip 20 fields and read field 24, which is **rss, the resident set size, in pages** (usually 4 KB each), not bytes. Field 23 is vsize, virtual memory in bytes. Field 8 is the terminal's foreground process group.
- `/proc/<pid>/exe`: a symbolic link to the executable; `readlink` gets its path. `/proc/<pid>/status` is the same information in readable `Name: value` form (`VmRSS: 4096 kB`), which is easier to parse safely.
- **RSS vs virtual size:** virtual size is all memory the process has mapped (including untouched and shared libraries); RSS is how much is actually in RAM right now.
- The `+` in real `ps` output means "in the terminal's foreground process group" (compare field 5, the process group, with field 8). Yours adds `+` when the PID is the shell itself.

#### The terminal and Readline

- A terminal normally runs in **canonical (cooked) mode**: the kernel's line discipline buffers what you type, handles Backspace, and only gives the program a full line when you press Enter. It also turns Ctrl+C, Ctrl+Z and Ctrl+\ into signals.
- GNU **Readline** switches the terminal to **non-canonical (raw-ish) mode** with `termios` so it receives every key immediately. That is how it gives you arrow-key editing, Up/Down for history and Tab completion. It restores the old mode before returning the line.
- **History:** `add_history` stores each line; `read_history` / `write_history` load and save `.shell_history` in the shell's start directory; `stifle_history(20)` keeps only the last 20. The `history` command prints the last 10, or `history n`.
- **Tab completion:** you set `rl_attempted_completion_function`. Readline calls your generator repeatedly: `state == 0` on the first call (reset), then again for each next match, until it returns NULL. Each match is returned with `strdup` because Readline frees it. You offer executables from `/bin`, then names in the current directory.

#### Parsing

Your parse goes: add spaces around `<`, `>`, `>>` → split on `;` → split on whitespace (and on `|` for pipelines) → pick out redirect tokens → the rest are `argv`. A real shell has a **lexer** (characters → tokens, aware of quotes and escapes) and a **parser** (tokens → a syntax tree of lists, pipelines, commands and redirections), then performs **expansions** (`$VAR`, `~`, `*` globbing, command substitution) before executing. That structure is the right answer to "how would you support `&&`, `||` or `$(...)` ?": add them to the grammar, not more string searches.

### Design decisions: why A and not B

Answer each the same way: what you chose, why it fits, what it costs, when you would switch.

| Decision | Why you chose it | Alternative | When the alternative wins |
|---|---|---|---|
| fork + execvp | Lets the child set up redirection and process groups between the two calls | posix_spawn , vfork | Very large parent processes, where even copy-on-write page-table copying is costly |
| execvp (searches PATH) | User types ls , not /bin/ls | execve with a full path you resolve yourself | You want to cache PATH lookups, as bash does with its hash table |
| pwd , echo , ls , search run in a child | Redirection and pipes work the same as for any program | Run in the shell, saving and restoring fds 0 and 1 around the call | Built-ins that must change shell state, or to avoid a fork per call |
| cd , exit , history , pinfo in the shell | cd and exit must change the shell itself | None for cd ; history and pinfo could run in a child | To allow history > file |
|  |  |  |  |
|  |  |  |  |
| dup2 for redirection | Puts the file on exactly fd 0 or 1, atomically | close(1) then dup / open (lowest free fd) | Never: this relies on a race-prone side effect |
| All n − 1 pipes created before forking | Simple indexing: stage i uses pipe i − 1 and pipe i | Create each pipe just before its stage | Long pipelines: fewer fds open at once |
| Background jobs in their own process group | Terminal Ctrl+C does not reach them | Same group as the shell | Never for background jobs |
| Forwarding Ctrl+C / Ctrl+Z from shell handlers | Simple; no terminal control calls needed | Each job in its own group + tcsetpgrp (bash) | Pipelines, fg / bg , programs that read the terminal |
| SIGCHLD handler with waitpid(-1, WNOHANG) loop | Reaps background children as soon as they finish | Poll with waitpid(WNOHANG) before each prompt | Simpler and async-signal-safe; bash reports "Done" at the next prompt this way |
| signal() | Short to write | sigaction() | Always in real code: defined behaviour, SA_RESTART , masks |
| GNU Readline | Line editing, history and completion for free | Read raw keys yourself with termios | No external library allowed |
| std::map<int, Job> job table | Job IDs in order, easy to print | Array or list of jobs with states (running, stopped, done) | Implementing jobs , fg , bg |
| Iterative DFS for search | No recursion depth limit | Recursion; BFS with a queue; nftw | BFS for nearest match first; nftw for production |
| Reading /proc/<pid>/stat | Same source ps uses; no extra libraries | /proc/<pid>/status | Easier, labelled parsing; names containing spaces |

### Weak spots and honest answers

I found these by reading your code; I did not run it. Check each against your final version. If an interviewer finds one, name the cause and the fix calmly. Several of them are excellent material for "tell me about a bug" questions.

#### Job control bugs

1. **"[1] Done" probably never prints, and finished jobs stay in the table.** The `SIGCHLD` handler first reaps a child with `waitpid`, then calls `getpgid(pid)` to find its job. But once reaped, that PID no longer exists, so `getpgid` fails (returns -1) and no job ever matches. *Fix:* compare the reaped PID directly with each job's PGID; for a background job they are equal, because the child made itself group leader. This is a great story: "the order of two system calls mattered".
2. **The handler can steal the foreground child.** `waitpid(-1, ...)` in the handler reaps *any* child, including the foreground one the main code is waiting for. If it wins, the main `waitpid` fails with ECHILD and then checks `WIFSTOPPED` on an uninitialised `status`. *Fix:* block SIGCHLD while running a foreground job (`sigprocmask`), or have the handler only reap PIDs that are in the job table.
3. **Ctrl+Z on a pipeline hangs the shell.** The pipeline code waits with plain `wait()`, which does not return for stopped children. The stages stop, and the shell waits forever. *Fix:* `waitpid(..., WUNTRACED)` and treat the pipeline as one job in one process group.
4. **Stopped jobs cannot be resumed:** no `fg`, `bg` or `jobs` command. *Fix:* the bash steps in Concept 3 (`tcsetpgrp` + SIGCONT).
5. **Ctrl+C cannot stop a built-in running in a child,** such as a long `search`. The parent never sets `fg_pid` for built-ins, and the child, which never called `exec`, still runs the shell's own SIGINT handler with `fg_pid = -1`, so it ignores Ctrl+C. *Fix:* in every child, reset SIGINT and SIGTSTP to `SIG_DFL` right after `fork`.
6. **The SIGCHLD handler is not async-signal-safe:** it uses `cout` and erases from a `std::map`. If the signal arrives while the main code is printing or touching the map, the program can corrupt memory or deadlock. *Fix:* set a flag in the handler and do the work before the next prompt.

#### Parsing bugs

7. **Quotes are ignored when deciding on pipes and `;`.** `main` checks the raw string for `|`, so `echo "a|b"` is run as a pipeline; `;` inside quotes also splits. *Fix:* one quote-aware tokenizer used everywhere, producing `|`, `;`, `&`, `<`, `>` as their own tokens.
8. **`&` must be a separate word:** `sleep 5&` is not backgrounded because `preprocess` only spaces out `<` and `>`. Built-ins with `&` still wait, and pipelines cannot be backgrounded.
9. **Crashes on bad input:** `history abc` and `pinfo abc` call `stoi` on text, which throws and kills the shell. A line that is only a redirect, like `> f`, reads `args[0]` of an empty vector. `cd` when `$HOME` is unset passes NULL to a `string`. *Fix:* validate input; catch exceptions at the top of the loop so one bad command never kills the shell.
10. **`echo "hi"` prints the quote marks;** a real shell removes them during parsing.

#### Smaller issues

11. **`pinfo` memory is in pages, not bytes:** field 24 of `/proc/<pid>/stat` is RSS in pages. Multiply by `sysconf(_SC_PAGESIZE)`, or read `VmRSS` from `/proc/<pid>/status`.
12. **`search` follows symbolic links** (it uses `stat`), so a link to a parent folder loops forever.
13. **`cd` sets `prevdir` even when `chdir` fails,** so `cd -` can go to the wrong place; `cd ~/x` is not expanded; the prompt's `~` is the shell's start folder while `cd ~` goes to `$HOME`, which is inconsistent.
14. **Each pipeline stage forks twice** (the stage calls `IO_redir`, which forks again): twice the processes needed.
15. **On `exit`, background jobs keep running** (they ignore SIGHUP). Bash sends SIGHUP to its jobs and warns about stopped jobs.
16. **Tab completion reads only `/bin`,** not every folder in `PATH`.
17. **Not supported:** `2>`, `2>&1`, `&&`, `||`, environment variables, `*` globbing, single quotes and backslash escapes.

#### How to use this list

Do not volunteer all of it. When asked "what would you improve?", lead with 1 (a real, subtle bug with a clean fix), 4 (proper job control with `tcsetpgrp`) and 7 (a real tokenizer and grammar). When asked "what if I press Ctrl+Z on a pipeline?", answer with 3 honestly.

### Question bank

Give the first sentence, then stop and let them pull more. Full explanations are in the concept sections.

#### Opening

1. **Explain your project.** The 2-minute pitch, then offer to draw the loop.
2. **What was hardest?** Signals and job control: getting Ctrl+C and Ctrl+Z to reach the right process and reaping children without zombies.
3. **What did you learn?** That a shell is an ordinary program; that file descriptors are what make redirection and pipes simple; that signals are asynchronous and need careful handlers.

#### Processes

4. **How does a terminal run a command?** Fork, the child execs, the parent waits.
5. **What does fork return?** 0 in the child, the child's PID in the parent, -1 on error.
6. **Is all memory copied on fork?** No, copy-on-write: pages are shared read-only and copied only when written.
7. **What happens to the child's code after exec?** Replaced entirely; PID and open fds stay.
8. **When does exec return?** Only on failure.
9. **Difference between execl, execv, execvp, execve?** List vs array of arguments; `p` searches PATH; `e` passes the environment; all call `execve`.
10. **What is a zombie? How do you find and remove one?** A dead child whose parent has not called `wait`; `ps` shows Z / `<defunct>`; you cannot kill it, you make the parent reap it or kill the parent so init adopts and reaps it.
11. **What is an orphan?** A child whose parent died; init adopts it.
12. **How does your shell avoid zombies?** `waitpid` for foreground jobs; a SIGCHLD handler looping `waitpid(-1, WNOHANG)` for background jobs.
13. **Why loop in the SIGCHLD handler?** Several children can exit while one SIGCHLD is pending, and repeated signals of one type merge into one.
14. **What is WUNTRACED for?** So `waitpid` returns when the child is stopped by Ctrl+Z, instead of hanging.
15. **How many processes does `fork(); fork(); fork();` create?** 8 in total, 7 new.
16. **Why must cd be a built-in?** `chdir` changes only the calling process's directory.
17. **Why do you fork for `pwd` and `ls` if they are built-ins?** So redirection and pipes work exactly as for external programs.

#### File descriptors and pipes

18. **What is a file descriptor?** An index into the process's fd table, pointing to an open file entry with an offset, pointing to an inode.
19. **dup vs dup2?** `dup` gives the lowest free fd; `dup2` makes a chosen fd point to the same open file, closing it first, atomically.
20. **How did you implement `>` ?** In the child: `open` with `O_WRONLY | O_CREAT | O_TRUNC`, `dup2(fd, 1)`, `close(fd)`, then exec.
21. **What does `>>` change?** `O_APPEND`: every write goes atomically to the end.
22. **How did you implement pipes?** n − 1 pipes, n forks, `dup2` the right ends onto 0 and 1, close every pipe fd in every process, parent waits.
23. **Why close unused pipe ends?** The reader only sees end-of-file when every write end is closed; otherwise it waits forever.
24. **What happens if the reader of a pipe exits first?** The writer gets SIGPIPE.
25. **Do pipeline stages run one after another?** No, at the same time; the pipe buffer provides back-pressure.
26. **Pipe vs named pipe?** A FIFO has a path, so unrelated processes can use it.
27. **What is `2>&1` ?** `dup2(1, 2)`: send errors where output goes. Order relative to `>` matters.

#### Signals and job control

28. **What happens when you press Ctrl+C?** The terminal driver sends SIGINT to every process in the terminal's foreground process group.
29. **Why doesn't Ctrl+C kill your shell?** It installs a SIGINT handler, which forwards the signal to the foreground child.
30. **What is Ctrl+D?** Not a signal: end of input, so Readline returns NULL and the shell exits.
31. **How do background jobs work?** Own process group via `setpgid`, so terminal signals do not reach them; the shell does not wait.
32. **Why call setpgid in both parent and child?** To avoid a race: the group must exist before either continues, whichever runs first.
33. **How would you implement fg and bg?** `fg`: give the job the terminal with `tcsetpgrp`, send SIGCONT to its group, wait with WUNTRACED, take the terminal back. `bg`: send SIGCONT only.
34. **Which signals cannot be caught?** SIGKILL and SIGSTOP.
35. **SIGTERM vs SIGKILL?** SIGTERM asks politely and can be caught for clean-up; SIGKILL cannot.
36. **What can you safely do in a signal handler?** Only async-signal-safe calls; set a `sig_atomic_t` flag or `write` to a pipe.
37. **signal() vs sigaction()?** `sigaction` gives defined behaviour, `SA_RESTART` and a mask.
38. **Signal vs interrupt vs trap?** Hardware event to the CPU vs instruction-caused entry to the kernel vs kernel notification to a process.

#### Files, /proc, terminal

39. **Which system calls does ls use?** `opendir` / `readdir` (`getdents`), `lstat`, plus `getpwuid` / `getgrgid` for names.
40. **stat vs lstat?** `lstat` describes a symlink itself; `stat` follows it.
41. **What is an inode?** File metadata and block locations; everything except the name.
42. **Hard link vs soft link?** Same inode vs a file containing a path.
43. **What is /proc?** A pseudo-filesystem the kernel generates on read; it exposes process information.
44. **How does Tab completion work?** Readline puts the terminal in non-canonical mode, sees Tab, and calls your generator until it returns NULL.
45. **What happens during a system call?** Trap instruction, switch to kernel mode, handler by number, return to user mode with a result or `errno`.

#### "What would you improve?"

Three, in this order: proper job control (each job its own group, `tcsetpgrp`, `fg` / `bg` / `jobs`); a real tokenizer and parser (quotes, `&&`, `||`, `2>&1`); safe signal handling (`sigaction`, flag-based SIGCHLD, blocking SIGCHLD around job bookkeeping).

### HR angle and words to avoid

#### HR and managerial questions about this project

- **Individual or team?** An individual assignment; say so.
- **How did you plan it?** Layers, each tested before the next: prompt and parsing → built-ins → fork and exec → redirection → pipes → background jobs and signals → history and completion.
- **A bug you are proud of fixing / still remember:** pick a real one. Good candidates: a pipeline that hung until you closed every unused pipe end; output from a built-in missing because the child exited before flushing (fixed with `cout << flush`).
- **Explain it to a non-technical person (MathWorks HR asked for this):** "A shell is like a restaurant waiter. You give an order in words; the waiter does not cook, it passes the order to the right cook (a program), can chain cooks so one's output feeds the next (a pipe), and can let a long order cook in the background while taking your next one."
- **What would you do differently?** Write a proper tokenizer and grammar first; design job control around process groups and the terminal from the start.

#### Words to use only if you can defend them

| If you say | Expect | Safer wording |
|---|---|---|
| "Full job control" | "Show me fg and bg " | "Background jobs and Ctrl+Z; fg / bg would use tcsetpgrp and SIGCONT" |
| "POSIX compliant" | Quoting, $VAR , && , 2>&1 | "POSIX-style: built on POSIX system calls" |
| "Handles all signals" | Async-signal-safety, the SIGCHLD race | "Handles Ctrl+C, Ctrl+Z and SIGCHLD" |
| "Shows memory in bytes" (in the README) | The /proc stat field is in pages | "Shows resident memory" |
| "No zombies" | The handler's getpgid bug | "Children are reaped by waitpid "; know weak spot 1 |

#### Final checklist

Draw the command loop from memory

Explain fork, exec, wait in one sentence each

Explain `>` and `|` with the exact system calls, in order

Explain why unused pipe ends must be closed

Explain zombies and orphans, and how you reap

Explain Ctrl+C from keyboard to process (terminal → foreground group → handler)

Explain process groups and how `fg` / `bg` would work Answer `dup` vs `dup2`, `stat` vs `lstat`, signal vs interrupt

Re-check weak spots 1 to 5 against your final code
