[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [C and C++ Programming - Complete Interview Notes.pdf](<C and C++ Programming - Complete Interview Notes.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# C and C++ Programming: Complete Interview Notes

*For Qualcomm, NVIDIA, MathWorks, Oracle, SAP and every "core" role. These companies test the **language itself**: pointers, memory, bits, storage classes, macros, output prediction. Object-oriented C++ (classes, virtual functions, smart pointers) is covered in depth in the OOP notes, so here we focus on the **C/C++ language, memory model and low-level topics**, with cross-references where needed.*

**How to use:** read in order, **type and run every code sample**, and practise the output-prediction exercises. Each unit ends with a "Say it in the interview" line or traps. The last units contain the **PYQs with answers** and **extra expected questions**.

### Table of Contents

1. C vs C++ and the compilation pipeline
2. Data types, sizes, integer and floating-point representation
3. Operators, precedence, undefined behavior
4. Storage classes, scope, linkage, `static`, `extern`, `volatile`, `const`
5. Pointers (basic to advanced)
6. Dynamic memory and 2D arrays
7. `struct`, `union`, `enum`, padding and alignment
8. Preprocessor and macros
9. Bit manipulation (complete toolkit)
10. Strings, C library internals, variadic functions, implementing `printf`
11. Modern C++ essentials, STL, lambdas, namespaces, casts
12. Concurrency in C++
13. Frequently asked coding problems (C/C++ style)
14. PYQs with model answers
15. More expected questions

## UNIT 1: C vs C++ and the Compilation Pipeline

### 1.1 C vs C++

|  | C | C++ |
|---|---|---|
| Paradigm | Procedural | Multi-paradigm (procedural, OOP, generic, functional) |
| Classes, inheritance, polymorphism | No | Yes |
| Function overloading | No | Yes (name mangling) |
| References, templates, namespaces, exceptions | No | Yes |
| Memory | malloc/free | new/delete + smart pointers + RAII |
| I/O | printf/scanf | cout/cin (iostream) |
| Strings | char[] | std::string |
| struct | data only | can have methods, access control |
| Type safety | Weaker (implicit void* conversion) | Stricter |
| bool , nullptr | _Bool (C99), NULL | built-in bool , nullptr |

### 1.2 From source to running program (asked at Qualcomm: "phases of converting a program into an executable")

```
hello.c --[Preprocessor]--> hello.i --[Compiler]--> hello.s --[Assembler]--> hello.o --[Linker]--> a.out --[Loader]--> running process
   gcc -E                      gcc -S                gcc -c              (+ libc.a / libc.so)        (OS: execve)
```

1. **Preprocessing** (`gcc -E hello.c`). A purely **textual** pass:
- Removes comments.
- Expands `#include` (pastes the header file content in).
- Expands `#define` macros, evaluates conditional compilation (`#if/#ifdef/#else/#endif`).
- Handles `#pragma`, `#error`, line markers. No syntax checking happens here. The output is still C source (a `.i` file).
2. **Compilation** (`gcc -S`). Translates the preprocessed C/C++ into **assembly** for the target CPU. Steps: lexical analysis (tokens) → parsing (syntax tree) → semantic analysis (type checking) → intermediate representation → **optimization** (`-O0`... `-O3`: inlining, constant folding, loop unrolling, dead-code elimination) → code generation. Syntax and type errors are reported here.
3. **Assembly** (`gcc -c`). The assembler turns assembly into **machine code** in a **relocatable object file** (`.o`, ELF format), with a symbol table. Calls to functions defined elsewhere stay as **unresolved symbols**.
4. **Linking** (`ld`, invoked by `gcc`). The linker combines object files and libraries:
- **Symbol resolution:** match every use of a symbol (like `printf`) to exactly one definition. Failure gives **"undefined reference"** (a *linker* error) or **"multiple definition"**.
- **Relocation:** assigns final addresses and patches the code.
- **Static linking** (`.a`): library code is copied into the executable (bigger, self-contained). **Dynamic linking** (`.so` / `.dll`): the executable references the shared library, which the **dynamic loader** (`ld.so`) maps at load time or run time (smaller, shared among processes, updatable; but requires the library to be present).
5. **Loading and execution.** The OS (`execve`) maps the ELF segments into a new address space, runs the dynamic linker, sets up the stack with `argc/argv/envp`, and jumps to `_start` (C runtime startup, `crt0`), which initializes things (global constructors in C++) and finally calls `main`. When `main` returns, `exit()` runs destructors of statics and `atexit` handlers.

**Compile-time error vs link-time error vs run-time error:**

- *Compile-time:* syntax, undeclared identifier, type mismatch.
- *Link-time:* undefined reference to a declared-but-never-defined function.
- *Run-time:* segmentation fault, divide by zero, logic bugs.

### 1.3 Declaration vs Definition; Headers; ODR

- **Declaration:** tells the compiler a name exists and its type (`extern int x;`, `int add(int, int);`). Can appear many times.
- **Definition:** allocates storage / provides the body (`int x = 5;`, `int add(int a, int b){...}`). Must appear **exactly once** in the whole program: the **One Definition Rule (ODR)**.
- **Headers (`.h`)** hold declarations; **source files (`.c/.cpp`)** hold definitions.
- **Include guards** prevent a header being included twice in one translation unit:

```
#ifndef MYHEADER_H
#define MYHEADER_H
/* declarations */
#endif          // or simply: #pragma once
```

- `#include <x>` searches system paths; `#include "x"` searches the current directory first.
- **Translation unit:** one `.cpp` file after preprocessing. Each is compiled independently, then linked.

### 1.4 Memory layout of a C program (recap)

Text | Data (initialized globals/statics) | BSS (uninitialized globals/statics, zeroed) | Heap (grows up) | Stack (grows down). See OS notes, Unit 3.2.

## UNIT 2: Data Types, Sizes and Number Representation

### 2.1 Fundamental types and typical sizes

| Type | Typical size (64-bit Linux, LP64) | Notes |
|---|---|---|
| char | 1 byte | sizeof(char) is always 1 by definition; signedness is implementation-defined |
| short | 2 |  |
| int | 4 |  |
| long | 8 (Linux/macOS) / 4 (Windows) |  |
| long long | 8 |  |
| float | 4 | IEEE 754 single |
| double | 8 | IEEE 754 double |
| long double | 16 (x86-64 GCC) |  |
| pointer | 8 (4 on 32-bit) |  |
| bool (C++) | 1 |  |

**"How is the size of a data type decided?"** (NVIDIA question). The **C/C++ standard only guarantees minimums and relations**: `sizeof(char) == 1`, `sizeof(short) ≤ sizeof(int) ≤ sizeof(long) ≤ sizeof(long long)`, `int` ≥ 16 bits, etc. The **actual size** is chosen by the **compiler for the target platform**, based on the **CPU architecture** (word size, natural register width, alignment rules) and the **ABI / data model** of the OS: **ILP32** (int, long, pointer = 32 bits), **LP64** (long and pointer = 64: Linux/macOS), **LLP64** (long = 32, long long and pointer = 64: Windows 64). That's why `long` is 8 bytes on Linux and 4 on Windows. For portable code, use fixed-width types from `<cstdint>`: `int8_t`, `uint32_t`, `int64_t`, and `size_t` for sizes/indices.

**`sizeof`** is a **compile-time operator** (not a function) giving the size in bytes (type `size_t`). For a VLA (C99) it is evaluated at run time. The expression inside `sizeof` is **not evaluated**: `int i = 0; sizeof(i++); // i is still 0`.

```cpp
int arr[10];
sizeof(arr)               // 40  (whole array)
sizeof(arr)/sizeof(arr[0]) // 10  (element count, works only where arr is a real array)
void f(int a[10]) { sizeof(a); }  // 8!  a is a POINTER here (array decay)
```

### 2.2 Integer representation: two's complement

- **Unsigned:** plain binary. `uint8_t` range 0..255. Overflow **wraps modulo 2^n** (well defined).
- **Signed: two's complement.** The most significant bit has weight −2^(n−1). To negate: **invert all bits and add 1**. `int8_t`: −128..127.

    `5 = 00000101`, `-5 = 11111011`.
- Range of n-bit signed: −2^(n−1) .. 2^(n−1) − 1. (`INT_MAX = 2147483647`, `INT_MIN = -2147483648`; note `abs(INT_MIN)` overflows.)
- **Signed overflow is undefined behavior** in C/C++ (the compiler may assume it never happens). Unsigned overflow is fine.
- **Sign extension:** converting a narrower signed value to wider copies the sign bit. **Zero extension** for unsigned.

**Integer promotion and usual arithmetic conversions:**

- `char` / `short` are promoted to `int` before arithmetic.
- Mixed operands convert to the "larger/higher-rank" type; **if one is unsigned and the same rank, the signed is converted to unsigned**.

```cpp
int a = -1; unsigned int b = 1;
if (a < b) puts("yes"); else puts("no");   // prints "no": a becomes 4294967295

unsigned int u = 0;
for (u = 5; u >= 0; u--) ;     // infinite loop: unsigned is always >= 0
```

### 2.3 Floating point: IEEE 754

```
float  (32 bits):  [1 sign | 8 exponent (bias 127) | 23 mantissa (fraction)] double (64 bits):  [1 sign | 11 exponent (bias 1023) | 52 mantissa]
value = (-1)^sign × 1.mantissa × 2^(exponent - bias)
```

- A `float` has about 7 decimal digits of precision; `double` about 15–16.
- Special values: ±0, ±∞, **NaN** (`NaN != NaN` is true), denormals.
- **Many decimals can't be represented exactly in binary** (0.1 is a repeating binary fraction), so:

```
printf("%d", 0.1 + 0.2 == 0.3);   // 0 (false)
// compare with a tolerance:  fabs(a - b) < 1e-9
float f = 0.1f; double d = 0.1;  f == d   // false (different precision)
```

- **"How are int and float stored in memory?"** (MathWorks question). An `int` is stored as **two's complement binary** in 4 bytes. A `float` is stored as **IEEE 754** (sign, biased exponent, mantissa) in 4 bytes. The **same bits mean different values** depending on the type: the bit pattern `0x3F800000` is the integer 1065353216 but the float 1.0. Example: float 5.5 = binary `101.1` = `1.011 × 2^2` → sign 0, exponent 2 + 127 = 129 = `10000001`, mantissa `01100...0` → `0x40B00000`.

**Why is `2.0 == 2` true?** The `int` 2 is converted to `double` 2.0 (usual arithmetic conversion), and 2.0 is exactly representable, so the comparison is true. (Comparing `0.1 == 1/10.0` -style values is risky; comparing small integers is exact.)

### 2.4 Endianness

Order of bytes of a multi-byte value in memory. For `0x12345678`:

- **Little-endian** (x86, ARM usually): lowest byte first: `78 56 34 12`.
- **Big-endian** (network byte order, some older CPUs): `12 34 56 78`.

```cpp
int x = 1;
if (*(char*)&x == 1) puts("little-endian"); else puts("big-endian");
```

Network code converts with `htons/htonl/ntohs/ntohl`.

### 2.5 Other things to know

- **Integer division truncates toward zero:** `-7 / 2 == -3`, and `-7 % 2 == -1` (sign of `%` follows the dividend). Division by zero is undefined (integers).
- **Casting:** `(int)3.9 == 3` (truncation, not rounding). Casting `double` →`int` out of range is UB.
- `char` is an integer type: `'a' + 1 == 98`; `'0' + d` converts a digit to its character.
- `size_t` is unsigned: `size_t n = 0; n - 1` wraps to a huge number.
- Constants: `10` is `int`, `10L` long, `10UL` unsigned long, `3.14` double, `3.14f` float, `'a'` is `int` in C but `char` in C++.

## UNIT 3: Operators, Precedence and Undefined Behavior

### 3.1 Precedence and associativity (highest to lowest, simplified)

| Level | Operators | Associativity |
|---|---|---|
| 1 | () [] . -> postfix ++ -- | left → right |
| 2 | prefix ++ -- , unary + - ! ~ * & , sizeof , casts | right → left |
| 3 | * / % | left → right |
| 4 | + - | left → right |
| 5 | << >> | left → right |
| 6 | < <= > >= | left → right |
| 7 | == != | left → right |
| 8 | & (bitwise AND) | left → right |
| 9 | ^ | left → right |
| 10 | \| | left → right |
| 11 | && | left → right |
| 12 | \|\| | left → right |
| 13 | ?: and assignments = += -= ... | right → left |
| 14 | , | left → right |

**Precedence** says which operator binds tighter; **associativity** says how same-precedence operators group. **Neither defines the order of** ***evaluation*** **of operands.**

### 3.2 Classic traps

```cpp
if (x & 1 == 0)    // WRONG: == binds tighter => x & (1 == 0) => x & 0 => always false
if ((x & 1) == 0)  // correct: parenthesize bitwise ops

int a = 5, b = 5, c = 5;
a = b == c;        // a = (b == c) => 1

*p++      // *(p++): read *p, then advance the pointer
(*p)++    // increment the pointed-to value
```

**Pre vs post increment:** `y = x++` uses the old value; `y = ++x` the new one. Post-increment must save the old value (slightly more work for class types).

**Short-circuit evaluation:** `a && b` skips `b` if `a` is false; `a || b` skips `b` if `a` is true. Used for guards: `if (p && p->x)`. The ternary evaluates only one branch.

**Comma operator:** `int x = (1, 2, 3);` gives 3. **Assignment returns the assigned value:** `if (x = 5)` is always true (a classic bug).

### 3.3 Undefined, unspecified and implementation-defined behavior

- **Undefined behavior (UB):** the standard imposes no requirements: crash, wrong result, or "works" until the optimizer changes. Examples: signed overflow, null/dangling pointer dereference, out-of-bounds access, using an uninitialized variable, modifying a variable twice between sequence points, shifting by ≥ the width, double free, data races.
- **Unspecified:** several valid outcomes, and no need to document which (order of evaluation of function arguments).
- **Implementation-defined:** the compiler must document the choice (`sizeof(int)`, `char` signedness, right-shift of negative numbers).

```cpp
int i = 5;
i = i++ + ++i;            // UB: i modified twice without a sequence point
printf("%d %d", i++, i++); // unspecified order of evaluating arguments (and UB-ish)
int a[3]; a[3] = 1;        // UB: out of bounds
int x = INT_MAX; x + 1;    // UB: signed overflow
```

### 3.4 Output-prediction exercises

```cpp
// 1
int a = 10;
printf("%d %d %d", a, a++, ++a);
// unspecified evaluation order -> don't rely; interviewers want you to SAY it is unspecified/UB.

// 2
int x = 5;
int y = x++ * 2 + x;     // x++ yields 5, then x is 6 (ordering with the later x is unsequenced -> UB in theory)

// 3
int arr[] = {10, 20, 30};
int *p = arr;
printf("%d ", *p++);     // 10   (p now points to 20)
printf("%d ", *p);       // 20
printf("%d ", (*p)++);   // 20   (value becomes 21)
printf("%d ", *p);       // 21
// 4
unsigned char c = 255; c++;   printf("%d", c);   // 0 (wraps)

// 5
char s = 'A'; printf("%c %d", s + 1, s + 1);   // B 66

// 6
printf("%d", 5 / 2);      // 2
```

## UNIT 4: Storage Classes, Scope, Linkage, static , extern , volatile , const

### 4.1 Storage classes

A storage class defines a variable's **lifetime (storage duration), scope and linkage**.

| Storage class | Where stored | Lifetime | Scope / Notes | Default init |
|---|---|---|---|---|
| auto (default for locals) | Stack | Until the block ends | Block | Garbage |
| register | CPU register (a hint; may be ignored) | Block | Block; you can't take its address in C | Garbage |
| static (local) | Data/BSS segment | Whole program | Block (visible only inside the function), but the value persists | 0 |
| static (global/function) | Data/BSS | Whole program | File scope only (internal linkage) | 0 |
| extern | Data/BSS (defined elsewhere) | Whole program | Declares a variable/function defined in another file | 0 |
| global (no keyword) | Data/BSS | Whole program | All files (external linkage) | 0 |
| thread_local (C++11) | Thread-local storage | Thread lifetime | One copy per thread | 0 |

In C++ also: `mutable` (class members modifiable in const methods), `constexpr`.

### 4.2 static in all its forms

1. **Static local variable:** initialized **once** (the first time control reaches it), keeps its value between calls.

```
int counter() { static int n = 0; return ++n; }   // 1, 2, 3, ...
```

In C++11, initialization of a static local is **thread-safe**. 2. **Static global variable / static function: internal linkage**: visible only in that `.c` file (like a private symbol; avoids name clashes between files). 3. **Static data member (C++):** one copy shared by all objects of the class. 4. **Static member function (C++):** no `this`; callable without an object.

**Global vs static global:**

|  | Global | Static global |
|---|---|---|
| Visible in other files (with extern ) | Yes (external linkage) | No (internal linkage) |
| Storage / lifetime / default value | Data/BSS, program lifetime, 0 | Same |

**Where are static variables stored?** In the **data segment** if initialized, otherwise in **BSS**: neither stack nor heap.

### 4.3 extern

`extern` declares a name defined elsewhere (no storage allocated).

```
// file1.c
int count = 10;            // definition
// file2.c
extern int count;          // declaration: refers to file1's variable
void f() { count++; }
```

- `extern "C"` (C++): use C linkage (no name mangling) so C and C++ can interoperate.
- **Static initialization order fiasco:** the order in which globals in *different* files are initialized is **unspecified**; a global that depends on another file's global may use it before it's constructed. Fix: function-local statics (construct on first use).

### 4.4 const

- `const int x = 5;`: read-only variable. Attempting to modify it (even via a cast) is **UB** if it was defined `const`.
- In **C++**, a namespace-scope `const` has **internal linkage** by default (unlike C, where it's external).
- `const` vs `#define`: `const` has a type, a scope, a debugger symbol, and no text-substitution surprises. Prefer `constexpr` in C++.
- Pointer constness (see Unit 5.5): `const int *p`, `int *const p`, `const int *const p`.
- `const` member functions promise not to modify the object.
- Where is a `const` global stored? Typically in `.rodata` (read-only data); a `const` local is on the stack (the compiler may optimize it).
- **`const` doesn't mean the value never changes** (see `volatile`).

### 4.5 volatile (NVIDIA and Qualcomm ask this often)

`volatile` tells the compiler: *"this variable can change at any time **outside the program's visible control**, so every read must actually read from memory and every write must actually happen."* It disables optimizations that cache the value in a register or remove "redundant" accesses.

**Typical uses:**

1. **Memory-mapped hardware registers** (`volatile uint32_t* const STATUS = (uint32_t*)0x40021000;`).
2. A variable modified by an **interrupt service routine** or a **signal handler** (`volatile sig_atomic_t flag`).
3. Variables across `setjmp/longjmp`.
4. (NOT for thread synchronization in standard C/C++: use `std::atomic` /mutexes.)

```
volatile int ready = 0;           // set to 1 by an ISR
while (!ready) { /* wait */ }     // without volatile, the compiler may hoist the load out of the loop => infinite loop
```

**`volatile` does NOT** give atomicity, ordering between threads, or thread safety.

**`const volatile int x`:** the program itself must not write `x` (`const`), but the value can change spontaneously (`volatile`): for example a **read-only hardware status register**. Both qualifiers apply at once; every read goes to memory, and writes are compile errors.

**Can a pointer be volatile? `volatile int *p` vs `int *volatile p` ?** `volatile int *p`: pointer to volatile int (the *data* may change). `int *volatile p`: the *pointer itself* is volatile.

**Can a parameter be volatile? Can a function return volatile?** Yes to both, syntactically.

**Optimizing a snippet (NVIDIA asked):** given code that reads `n` and prints `n*9`, you can replace the multiplication with `(n << 3) + n` (shift + add), though modern compilers already do this strength reduction, so say so: *"I'd write clear code and let `-O2` do it, but mentally it's (n<<3)+n."* Also avoid recomputation in loops, use `const` references, cache `.size()`.

*(Document continues: Unit 5 Pointers onward.)*

## UNIT 5: Pointers (Basic to Advanced)

Pointers are the **single most tested C/C++ topic** at Qualcomm, NVIDIA and MathWorks. Master this unit.

### 5.1 What is a pointer?

A **pointer** is a variable whose value is a **memory address**. Memory is a long row of numbered bytes; a pointer stores one of those numbers.

```cpp
int x = 10;
int *p = &x;      // p holds the address of x

//  Address   Value
//  0x1000    10        <- x
//  0x2000    0x1000    <- p (points to x)

printf("%d", *p);   // 10   (* = dereference: go to the address and read)
```

- `&` = address-of; `*` (in an expression) = dereference. `*` in a declaration means "pointer to".
- A pointer's **type** tells the compiler how many bytes to read on dereference and how big a step is for arithmetic.
- On a 64-bit system every pointer is **8 bytes** regardless of the pointed-to type.

**Why pointers?** (1) Let functions modify caller variables (pass by pointer). (2) Dynamic memory. (3) Efficient passing of large data (no copy). (4) Data structures (linked lists, trees, graphs). (5) Arrays and strings. (6) Callbacks (function pointers). (7) Hardware access (memory-mapped registers).

### 5.2 Pointer states and the classic bugs

| State | Meaning | Danger |
|---|---|---|
| Null pointer | int *p = NULL; / nullptr (points to nothing) | Dereferencing → crash (segfault) |
| Wild (uninitialized) pointer | int *p; (garbage address) | Dereference → UB, may corrupt memory |
| Dangling pointer | Points to memory that was freed or whose scope ended | Use-after-free, silent corruption |
| Void pointer | void *p generic pointer | Can't dereference without a cast |

```cpp
int *f() { int local = 5; return &local; }   // BUG: returns address of a dead stack variable (dangling)

int *p = malloc(sizeof(int));
free(p);
*p = 3;          // BUG: use after free (dangling)
```

**Rule of thumb:** initialize pointers (`= NULL` or a valid address), check `malloc` results, and null them after `free`.

### 5.3 Pointer arithmetic

Adding `n` to a pointer moves it by `n * sizeof(*p)` **bytes**, not `n` bytes.

```cpp
int a[] = {10, 20, 30, 40, 50};
int *p = a;                 // &a[0]
printf("%d", *(p + 2));     // 30  (moves 2 ints = 8 bytes)
printf("%d", *p + 2);       // 12  (dereference first, then add 2 to the VALUE)
printf("%d", p[1]);         // 20  (p[i] is exactly *(p + i))
printf("%ld", &a[4] - &a[1]); // 3  (pointer difference = number of elements)
p++;                        // now points to a[1]
```

**Allowed:** pointer ± integer, pointer − pointer (same array), comparisons. **Not allowed:** pointer + pointer, pointer × / ÷ anything. `void*` arithmetic is not standard (GCC treats it as byte-sized steps). `char*` steps by 1 byte, `double*` by 8.

**Because `p[i]` ≡ `*(p+i)`, you can legally write `i[p]`** (a trick-question favourite).

### 5.4 Arrays and pointers

An **array** is a contiguous block of elements. In most expressions the array name **decays** to a pointer to its first element.

```cpp
int a[5];
// a      -> decays to &a[0]  (type int*)
// &a     -> pointer to the WHOLE array (type int(*)[5])
// a + 1  -> address of a[1] (4 bytes more)   ;   &a + 1 -> address just past the entire array (20 bytes more)
```

|  | Array int a[5] | Pointer int *p |
|---|---|---|
| Is it a variable that can be reassigned? | No ( a = ... is an error; a is not an lvalue you can change) | Yes |
| sizeof | 20 (whole array) | 8 (just the pointer) |
| Storage | The elements themselves | An address |
| &name type | pointer to array | pointer to pointer |

**Arrays decay when passed to functions**, so the callee only gets a pointer and loses the size:

```
void f(int a[10]) { printf("%zu", sizeof(a)); }   // prints 8, NOT 40: `int a[10]` is really `int *a`
```

Pass the length explicitly: `void f(int *a, size_t n)`. In C++ you can pass `int (&a) [10]` or use `std::array` / `std::vector` / `std::span`.

#### Strings: char * vs char[] (very commonly asked)

```
char  s1[] = "hello";   // a modifiable 6-byte array on the stack (copy of the literal)
char *s2   = "hello";   // pointer to a string literal in read-only memory (.rodata)

s1[0] = 'H';            // OK
s2[0] = 'H';            // UNDEFINED BEHAVIOR (usually segmentation fault)
```

Prefer `const char *s2 = "hello";` so the compiler stops the write.

### 5.5 const and pointers (read right-to-left)

```
const int *p;        // pointer to const int:     *p = 1 ✗   p = &y ✓
int const *p;        // same as above
int *const p = &x;   // const pointer to int:      *p = 1 ✓   p = &y ✗
const int *const p;  // const pointer to const int: both ✗
```

Trick: **the `const` applies to whatever is immediately to its left** (or to the right if nothing is on its left). So `const char *c` and `char const *c` are identical: *pointer to a constant char*.

### 5.6 Pointer to pointer

```cpp
int x = 5; int *p = &x; int **pp = &p;
**pp = 9;     // x = 9
```

Uses: modifying a pointer inside a function (`void alloc(int **out) { *out = malloc(40); }`), arrays of strings (`char **argv`), dynamic 2D arrays.

```cpp
// Linked-list insert at head needs a pointer to the head pointer
void push(struct Node **head, int v) {
    struct Node *n = malloc(sizeof *n);
    n->val = v; n->next = *head; *head = n;
}
```

### 5.7 Pointers and 2D arrays

```
int a[3][4];            // 3 rows of 4 ints, stored row-major in ONE contiguous block
// a[i][j] == *(*(a + i) + j)
// a       : type int (*)[4]   (pointer to an array of 4 ints)
// a[i]    : type int[4]  -> decays to int*

int (*p)[4] = a;        // pointer to an array of 4 ints
int *q[4];              // ARRAY of 4 pointers to int (different thing!)
```

The compiler needs the **column size** to compute the address of `a[i][j]` = base + (i×4 + j)×sizeof(int).

### 5.8 void *

A generic pointer: it can hold any object address but **cannot be dereferenced or used in arithmetic** (standard) without casting. `malloc` returns `void*` (in C it converts implicitly; in C++ you must cast). Used for generic containers and callbacks (`qsort`, `memcpy`, `pthread_create`).

```cpp
void swap_generic(void *a, void *b, size_t size) {
    char tmp[size];                        // (or malloc)
    memcpy(tmp, a, size); memcpy(a, b, size); memcpy(b, tmp, size);
}
```

### 5.9 Function pointers

A pointer holding the **address of a function**. Used for callbacks, strategy tables, drivers/ISR vector tables, `qsort`.

```
int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int (*op)(int, int);          // op: pointer to function taking (int,int) returning int
op = add;                     // (or &add: same)
printf("%d", op(2, 3));       // 5   (or (*op)(2,3))

int (*table[2])(int, int) = { add, mul };    // array of function pointers (dispatch table)
printf("%d", table[1](4, 5)); // 20

// callback: qsort
int cmp(const void *a, const void *b) { return *(int*)a - *(int*)b; }   // (beware overflow; use (x>y)-(x<y))
```

How to read `int (*op)(int,int)`: start at the name: " `op` is a pointer (`*op`) to a function (`(...)(int,int)`) returning int". Without the parentheses `int *op(int,int)` would be a *function returning int*\*. In C++, prefer `std::function` or lambdas, or virtual functions. Member-function pointers are different: `void (Foo::*pm)() = &Foo::bar; (obj.*pm) ();`.

### 5.10 Other pointer notes

- **Pointer comparison** is meaningful only within the same array/object.
- **`NULL`** is `0` / `((void*)0)`; **`nullptr`** (C++11) has its own type and avoids overload ambiguity (`f(0)` vs `f(nullptr)`).
- **Aliasing and `restrict` (C99):** `restrict` promises that two pointers don't overlap, so the compiler can optimize (`memcpy` has restrict pointers, `memmove` handles overlap).
- **Pointer to struct:** `p->field` ≡ `(*p).field`.
- **Alignment:** a misaligned pointer access may be slow or crash on some CPUs.
- **Casting between pointer types** (`(char*)&x`) is how you inspect bytes (endianness check). Casting to an incompatible type and dereferencing violates strict aliasing (UB); use `memcpy` or a `union`.
- **Stack vs heap pointers:** don't return pointers to stack objects. A pointer into a `vector` is invalidated when it reallocates.

### 5.11 Output-prediction exercises (with answers)

```cpp
// 1
int a[] = {1, 2, 3, 4, 5};
int *p = a;
printf("%d ", *p++);   // 1   (then p -> a[1])
printf("%d ", *++p);   // 3   (p -> a[2])
printf("%d ", ++*p);   // 4   (a[2] becomes 4)
printf("%d",  *p);     // 4

// 2
char *s = "abc";
printf("%c %c %s", *s, *(s+1), s+1);   // a b bc

// 3
int x = 5, *p = &x, **pp = &p;
**pp += 2;  printf("%d", x);            // 7

// 4
int a[3] = {1,2,3};
printf("%d %d", sizeof(a), sizeof(a+0));       // 12 8  (a+0 is a pointer)
printf("%d", *(&a[1] + 1));                    // 3
printf("%d", (&a)[0][2]);                      // 3

// 5: array decay in function
void f(int a[]) { a[0] = 99; }                 // modifies the caller's array (it's a pointer)

// 6
void g(int *p) { p = malloc(4); *p = 5; }      // caller's pointer NOT changed (pointer passed by value) -> leak
void g2(int **p) { *p = malloc(4); **p = 5; }  // correct way

// 7: string literal
char *s = "hi"; s[0] = 'H';                    // crash: writing to read-only memory

// 8
```

## UNIT 6: Dynamic Memory and 2D Arrays

### 6.1 Heap functions in C

| Function | Behavior |
|---|---|
| void* malloc(size_t n) | Allocates n bytes, uninitialized. Returns NULL on failure. |
| void* calloc(size_t cnt, size_t sz) | Allocates cnt*sz bytes, zero-initialized; checks multiplication overflow. |
| void* realloc(void *p, size_t n) | Resizes a block (may move it; contents preserved up to the smaller size). realloc(NULL, n) ≡ malloc(n) ; realloc(p, 0) is implementation-defined. |
|  |  |
|  |  |
| void free(void *p) | Releases the block. free(NULL) is a safe no-op. |

- `malloc(sizeof(p))` (size of the **pointer**, 8) instead of `sizeof(*p)` or `n * sizeof(int)`.
- Forgetting `+1` for the NUL terminator: `malloc(strlen(s))` should be `strlen(s) + 1`.
- **Double free**, **free of non-heap pointer** (e.g. a pointer into the middle of a block or a stack address), **use after free**, **leak**, **heap overflow** (writing past the block).
- Not casting `malloc` is correct in C but **required in C++**.

**How the heap works** (see OS Unit 8.7): `malloc` manages a free list; small requests come from the heap extended by `brk`, large requests via `mmap`. Each block has a small **header** (size, flags) before the returned pointer, which is how `free(p)` knows the size, and also why writing before/after a block corrupts the allocator.

### 6.2 new / delete in C++

```cpp
int *p = new int(5);        // one int, initialized to 5
int *a = new int[10]();     // 10 ints, zero-initialized with ()
delete p;
delete[] a;                 // arrays need delete[]

int *q = new (std::nothrow) int[1000000000000];  // returns nullptr instead of throwing
new (buffer) Widget();      // placement new: construct an object at an
```

`new` = allocate (`operator new`) + construct; `delete` = destruct + deallocate (`operator delete`). Failure throws `std::bad_alloc`.

### 6.3 Memory leak, and how to detect

```
while (true) { int *p = new int; }     // leak: p is overwritten each iteration; heap grows until OOM
```

- **Leak**: memory still allocated but unreachable (or never freed).
- **Detect: Valgrind** (`valgrind --leak-check=full ./a.out`), **AddressSanitizer** (`- fsanitize=address -g`), `mtrace`.
- **Prevent:** RAII, smart pointers, containers, one clear owner per allocation, matching alloc/free in the same module.

### 6.4 Dangling pointer: handling

Set to `NULL` after `free` / `delete`, don't return addresses of locals, don't keep raw pointers into containers that may reallocate, use `unique_ptr` / `shared_ptr` / `weak_ptr`, and run sanitizers.

### 6.5 Dynamic 2D arrays: three ways (asked by Qualcomm and MathWorks)

**A) Array of row pointers** (each row separately; rows not contiguous):

```cpp
int **a = malloc(rows * sizeof *a);
for (int i = 0; i < rows; i++) a[i] = malloc(cols * sizeof **a);
a[i][j] = 5;
for (int i = 0; i < rows; i++) free(a[i]);
free(a);
```

**B) One contiguous block (the usual "expected" answer):** allocate `rows*cols` ints and index manually. Better cache locality, one `malloc` / `free`.

```cpp
int *a = malloc(rows * cols * sizeof *a);
#define AT(i, j) a[(i) * cols + (j)]
AT(2, 3) = 7;
free(a);
// (C++) new int[rows * cols];  ...  delete[] a;
```

**C) Pointer to array (VLA-style, C99/C++ with fixed `cols`):**

```cpp
int (*a)[4] = malloc(rows * sizeof *a);   // rows x 4, contiguous, natural a[i][j] syntax
free(a);
```

**Print/initialize with `new` (C++):**

```cpp
int **a = new int*[m];
for (int i = 0; i < m; i++) a[i] = new int[n]();
// ...
for (int i = 0; i < m; i++) delete[] a[i];
delete[] a;
```

When the interviewer says *"just allocate a 1D array of m*n and print in 2D form"\* (it happened!), they want approach **B**. Always **ask about expectations**.

**Copy an entire 2D array from stack to heap:**

```cpp
int stackArr[3][4] = { /* ... */ };
int *heap = malloc(3 * 4 * sizeof *heap);
memcpy(heap, stackArr, sizeof stackArr);   // contiguous, so one memcpy works
// or loop: for i,j: heap[i*4 + j] = stackArr[i][j];
```

(If the heap copy is an array of row pointers, copy row by row.)

## UNIT 7: struct , union , enum , Padding and Alignment

### 7.1 Structures

A `struct` groups different types under one name.

```cpp
struct Student { int id; char name[20]; float cgpa; };
struct Student s = { 1, "Asha", 8.9f };
s.id = 2;                    // member access
struct Student *p = &s;
p->cgpa = 9.0f;              // (*p).cgpa

typedef struct { int x, y; } Point;        // typedef avoids writing `struct`
```

- Structs are **copied by value** on assignment and when passed/returned (copying all bytes), so pass large structs by pointer/const-reference.
- A struct can't contain itself but can contain a **pointer to itself** (linked list node):

```cpp
struct Node { int val; struct Node *next; };
```

- **Flexible array member (C99):** `struct Buf { size_t len; char data[]; };` allocated with `malloc(sizeof(struct Buf) + n)`.
- In **C++**, `struct` is a class with default-public members.

### 7.2 Memory layout: padding and alignment (asked at Qualcomm: "struct space requirements")

CPUs read memory most efficiently when a value of size *k* is stored at an address divisible by *k* (**alignment**). So the compiler inserts **padding** bytes.

**Rules:**

1. Each member is placed at an offset that is a **multiple of its own alignment** (usually its size).
2. The struct's total size is rounded up to a **multiple of the largest member's alignment** (tail padding), so arrays of structs stay aligned.

```
struct A { char a; int b; char c; };      // a@0, pad 3, b@4, c@8, pad 3  => sizeof = 12
struct B { int b; char a; char c; };      // b@0, a@4, c@5, pad 2         => sizeof = 8
struct C { char a; double d; char c; };   // a@0, pad 7, d@8, c@16, pad 7  => sizeof = 24
struct D { double d; char a; char c; };   // d@0, a@8, c@9, pad 6          => sizeof = 16
struct E { char a; short s; char c; };    // a@0, pad 1, s@2, c@4, pad 1   => sizeof = 6
```

**Tip:** order members from **largest to smallest** alignment to minimize padding (B is smaller than A with the same members).

- `#pragma pack(1)` or `__attribute__((packed))` removes padding (smaller, but **misaligned access is slow or crashes** on some CPUs; used for network packets and file formats).
- `offsetof(struct A, c)` (from `<stddef.h>`) gives a member's byte offset.
- **Empty struct:** size 0 in GNU C, size 1 in C++.

### 7.3 Unions

All members **share the same memory**; the size is that of the **largest member** (plus alignment padding). Only one member holds a valid value at a time.

```cpp
union U { int i; float f; char c[4]; };
union U u;
u.f = 1.0f;
printf("%x", u.i);       // 3f800000 : reinterprets the float's bits (type punning)
sizeof(union U) == 4
```

**Uses:** saving memory, **type punning** (inspecting float bits, checking endianness: `union { int i; char c; } t = {1}; t.c == 1` means little-endian), **variant types / tagged unions** (a `struct` with a `type` tag + `union` of payloads), hardware register overlays, protocol parsing.

|  | struct | union |
|---|---|---|
| Memory | Sum of members (+padding) | Max of members |
| Members | All coexist | One at a time |
| Writing one member | Doesn't affect others | Overwrites the others |
| Use | Group related data | Save memory / reinterpret bits |

(Reading a member other than the last written is allowed in C as type punning but is technically UB in C++; use `memcpy` / `std::bit_cast`.)

### 7.4 Enums and bit-fields

```
enum Color { RED, GREEN = 5, BLUE };    // RED=0, GREEN=5, BLUE=6
enum class Level { LOW, HIGH };         // C++11 scoped enum: Level::LOW, no implicit int conversion

struct Flags { unsigned ready : 1; unsigned mode : 3; unsigned : 4; };   //
```

Bit-field layout (order, packing across units) is **implementation-defined**, so don't use them for portable binary formats.

### 7.5 typedef vs #define

`typedef` creates a real **type alias** (understood by the compiler, respects scope); `#define` does textual substitution. `typedef char* PCHAR; PCHAR a, b;` makes both pointers; `#define PCHAR char*` then `PCHAR a, b;` makes only `a` a pointer.

## UNIT 8: The Preprocessor and Macros

### 8.1 Directives

`#include`, `#define` / `#undef`, `#if/#ifdef/#ifndef/#elif/#else/#endif`, `#error`, `#pragma`, `#line`. The preprocessor works on **text** before compilation (see Unit 1.2).

### 8.2 Object-like and function-like macros

```
#define PI 3.14159                   // object-like
#define SQUARE(x) ((x) * (x))        // function-like: ALWAYS parenthesize params and the whole body
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```

**Pitfalls (classic interview questions):**

```
#define SQ(x) x*x
SQ(2+3)       // expands to 2+3*2+3 = 11, not 25

#define SQ2(x) ((x)*(x))
int i = 3; SQ2(i++)   // expands to ((i++)*(i++)): i modified twice => UB (double evaluation)
```

**`do { ... } while (0)` idiom:** makes a multi-statement macro behave like a single statement:

```
#define SWAP(a, b) do { int t = (a); (a) = (b); (b) = t; } while (0)
if (x) SWAP(p, q); else ...    // works correctly
```

### 8.3 # and ## operators

```
#define STR(x) #x                // stringizing: STR(hello) -> "hello" #define CAT(a, b) a##b           // token pasting: CAT(var, 1) -> var1 #define LOG(fmt, ...) printf("[%s:%d] " fmt "\n", __FILE__, __LINE__, ##__VA_ARGS__)   // variadic macro
```

Predefined: `__FILE__`, `__LINE__`, `__func__`, `__DATE__`, `__TIME__`, `__cplusplus`.

### 8.4 Conditional compilation

```cpp
#ifdef DEBUG
    printf("x=%d\n", x);
#endif
#if defined(__linux__)
   /* Linux-specific */
#elif defined(_WIN32)
   /* Windows-specific */
#endif
```

Used for platform differences, debug builds, include guards (Unit 1.3).

### 8.5 Scope of a macro (asked at Qualcomm, multiple times)

**A macro has NO block scope.** It is active from the line of `#define` to the matching `#undef` or the end of the file, **regardless of braces, functions or blocks**, because the preprocessor doesn't understand C syntax.

```
void f() {
#define LIMIT 100          // defined INSIDE a function...
    int a = LIMIT;         // OK
}
void g() {
    int b = LIMIT;         // ...still valid here (after the #define line)! => yes, it compiles
}
#undef LIMIT               // ends the scope
```

- **Q: "Will it compile if I define a macro inside a function?" Yes**, you can define a macro anywhere in the program.
- **Q: "From where does it take effect / what's its scope?"** From the point of definition (line order in the translation unit) to `#undef` or end of file; it is **not** limited to the function. Macros used *before* their `#define` line are not expanded.
- Macros are **not** namespaced or typed, so they can collide with identifiers (`#define max ...` breaks `std::max`; `windows.h` defines `min/max`).

### 8.6 Macro vs inline function vs const / constexpr / enum

|  | Macro | inline function | const / constexpr | const / | const | expr |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |
| Type checking | None | Yes | Yes |  |  |  |
| Evaluates args | Multiple times (side effects!) | Once | n/a |  |  |  |
| Debuggable | Poorly (expanded text) | Yes | Yes |  |  |  |
| Scope | None (file) | Normal | Normal |  |  |  |
| Speed | No call overhead | Compiler inlines | Compile-time constant |  |  |  |

|  | Macro | inline function | const / constexpr |
|---|---|---|---|
| Good for | Conditional compilation, stringizing, include guards, token pasting, logging with __LINE__ | Small functions | Constants |

**Prefer `constexpr`, `inline` and templates in C++.**

### 8.7 Handy macros you may be asked to write

```
#define ARRAY_SIZE(a)   (sizeof(a) / sizeof((a)[0]))
#define SET_BIT(x, p)   ((x) |=  (1U << (p)))
#define CLEAR_BIT(x, p) ((x) &= ~(1U << (p)))      // "clear the p-th bit of number x using a macro"
#define TOGGLE_BIT(x,p) ((x) ^=  (1U << (p)))
#define CHECK_BIT(x, p) (((x) >> (p)) & 1U)
#define MY_SIZEOF(var)  ((char*)(&(var) + 1) - (char*)&(var))        // sizeof for a variable, pointer-arithmetic trick
#define MY_SIZEOF_T(T)  ((size_t)((T*)0 + 1))                         // sizeof for a type (address of the "next" element from 0)
#define OFFSETOF(type, m) ((size_t)&(((type*)0)->m))
#define CONTAINER_OF(ptr, type, m) ((type*)((char*)(ptr) - OFFSETOF(type, m)))   // used heavily in the Linux kernel
```

**How `MY_SIZEOF` works:** `&var + 1` advances a pointer-to-the-variable by one *whole object*; casting both addresses to `char*` and subtracting gives the object's size in bytes. (Interviewers asking to "implement `sizeof()` from scratch" want exactly this.)

*(Document continues: Unit 9 Bit Manipulation onward.)*

## UNIT 9: Bit Manipulation (Complete Toolkit)

Qualcomm and NVIDIA **always** ask bit manipulation. Use **unsigned** types so that shifts are well defined.

### 9.1 Operators

| Op | Name | Example ( a=1100 , b=1010 ) |
|---|---|---|
| & | AND | a & b = 1000 |
| \| | OR | a \| b = 1110 |
| ^ | XOR | a ^ b = 0110 |
| ~ | NOT (flip all bits) | ~a = ...0011 |
| << | Left shift (×2 per shift) | a << 1 = 11000 |
| >> | Right shift (÷2 per shift) | a >> 1 = 0110 |

- **Shifting by ≥ the type width, or by a negative amount, is undefined behavior.** Left-shifting a signed value into the sign bit is UB. Right-shifting a **negative signed** value is implementation-defined (usually arithmetic shift: the sign bit is replicated). Right shift of **unsigned** is a logical shift (zeros come in).
- `x << k` ≡ `x * 2^k`; `x >> k` ≡ `x / 2^k` (for non-negative values).
- XOR facts: `x ^ x = 0`, `x ^ 0 = x`, XOR is commutative and associative.

### 9.2 The four basic operations (position p counts from 0 at the LSB)

```
x |=  (1U << p);        // SET the p-th bit
x &= ~(1U << p);        // CLEAR the p-th bit
x ^=  (1U << p);        // TOGGLE the p-th bit
int b = (x >> p) & 1U;  // CHECK / read the p-th bit

// update bit p to value v (0 or 1)
```

As macros (the Qualcomm "clear the p-th bit of number k using a macro" question): see Unit 8.7.

### 9.3 Famous one-liners

```
x & 1                         // odd? (1 = odd, 0 = even). Even/odd WITHOUT / % + -.
x & (x - 1)                   // clears the LOWEST set bit
x & -x                        // isolates the lowest set bit (two's complement)
(x & (x - 1)) == 0 && x != 0  // x is a power of two
x & (x - 1) == 0 ...          // careful: precedence! Write ((x & (x - 1)) == 0)
~x + 1  ==  -x               // two's complement negation
(x ^ y) < 0                   // true if x and y have opposite signs
x >> 31                       // sign mask for 32-bit int (arithmetic shift): -1 if negative, else 0
```

### 9.4 Counting set bits (popcount)

```
// 1) naive: O(bits)
int count = 0; while (n) { count += n & 1; n >>= 1; }

// 2) Brian Kernighan: O(number of set bits). Each iteration clears the lowest set bit.
int count = 0; while (n) { n &= (n - 1); count++; }

// 3) Lookup table: precompute counts for 0..255, add 4 lookups for a 32-bit value: O(1)
```

**Parity** (odd/even number of 1s): XOR-fold: `n ^= n >> 16; n ^= n >> 8; n ^= n >> 4;`

```cpp
n ^= n >> 2; n ^= n >> 1; parity = n & 1;
```

### 9.5 Setting, clearing and extracting a range of bits [i, j] (inclusive)

```cpp
unsigned mask = ((j - i + 1 == 32) ? ~0u : ((1u << (j - i + 1)) - 1)) << i;
// ones in positions i..j

x |=  mask;              // SET bits i..j  (asked at Qualcomm twice)
x &= ~mask;              // CLEAR bits i..j
unsigned field = (x & mask) >> i;     // EXTRACT bits i..j
```

Explanation: `(1u << k) - 1` makes `k` low ones (e.g. k=3 → `0b111`); shifting by `i` moves them to positions i..i+k−1. The special case avoids shifting by 32 (UB).

**Example:** set bits 3 to 5 of `x = 0b00000001`: mask = `((1<<3)-1)<<3 = 0b111000` → `x | mask = 0b00111001`.

### 9.6 Swapping two bits at positions p1 , p2

```cpp
unsigned swapBits(unsigned x, int p1, int p2) {
    if (((x >> p1) & 1) != ((x >> p2) & 1))      // only if they differ
        x ^= (1u << p1) | (1u << p2);            // flipping both swaps them
    return x;
}
```

If the two bits are equal, swapping changes nothing. If they differ, toggling both swaps them.

### 9.7 Reversing bits

```cpp
// (a) Reverse all 32 bits
unsigned reverse32(unsigned n) { unsigned r = 0; for (int i = 0; i < 32; i++)
{ r = (r << 1) | (n & 1); n >>= 1; } return r; }

// (b) Reverse only the significant bits: 13 (1101) -> 1011 = 11  (Qualcomm question)
unsigned reverseMin(unsigned n) { unsigned r = 0; while (n) { r = (r << 1) |
(n & 1); n >>= 1; } return r; }

// (c) Faster: swap halves in log steps
n = (n >> 16) | (n << 16);
n = ((n & 0xFF00FF00u) >> 8) | ((n & 0x00FF00FFu) << 8);
n = ((n & 0xF0F0F0F0u) >> 4) | ((n & 0x0F0F0F0Fu) << 4);
```

### 9.8 Next higher number with the same count of set bits (Qualcomm question)

```cpp
unsigned nextSameBits(unsigned x) {          // "snoob"
    unsigned rightOne   = x & -x;            // lowest set bit
    unsigned nextHigher = x + rightOne;      // ripple the lowest block of ones up by one position
    unsigned pattern    = x ^ nextHigher;    // changed bits
    pattern = (pattern >> 2) / rightOne;     // move the leftover ones to the far right
    return nextHigher | pattern;
}
// x = 6 (0110) -> rightOne = 2, nextHigher = 8 (1000), pattern = (1110 >> 2)/2 = 1 -> 1001 = 9. ✓
```

Intuition: find the rightmost block of 1s, move its top bit one place left, and push the remaining ones of that block to the right end.

### 9.9 Swapping and comparing without temporaries or relational operators

**Swap two numbers without a temp variable:**

```
a ^= b; b ^= a; a ^= b;           // XOR swap
a = a + b; b = a - b; a = a - b;  // add/sub swap
```

**Edge cases (interviewers ask!):**

1. **Integer overflow** in the add/sub version (`a + b` overflows for signed ints = UB). Use `unsigned` (wraps and still works) or the XOR version.
2. **Same object:** `swap(&x, &x)` with the XOR version sets `x` to **0** (`x ^= x`). Guard with `if (&a != &b)`.
3. Pointer aliasing, and it isn't faster than a temp on modern compilers; it is mainly a puzzle.

**Greater of two numbers without relational operators:**

```cpp
int maxNoCompare(int a, int b) {
    long long diff = (long long)a - b;         // widen first to avoid overflow
    int isNeg = (int)((diff >> 63) & 1);       // 1 if a < b, else 0
    return a * (1 - isNeg) + b * isNeg;
}
```

(Alternative using arithmetic: `max = (a + b + abs(a - b)) / 2`, again watch overflow.)

**Even/odd without `%`, `/`, `+`, `-`:** `x & 1`, or `((x >> 1) << 1) == x` means even. Other classic: `abs` without branching: `int m = x >> 31; (x ^ m) - m;`.

### 9.10 Other classic problems

- **Single non-duplicate** (others appear twice): XOR everything.
- **Missing number 0..n:** XOR indices with values.
- **Two non-repeating numbers:** XOR all → `s`; split by the lowest set bit of `s`.
- **Power of two / four:** `x>0 && !(x&(x-1))` (and `(x & 0x55555555)` for four).
- **Subsets using a mask:** for `mask = 0 .. (1<<n) - 1`, bit `i` says if element `i` is included.
- **Gray code:** `g = n ^ (n >> 1)`.
- **Endianness check** (Unit 2.4); `htonl` implementations use shifts and masks.
- **Bit fields/registers:** `REG = (REG & ~MASK) | (value << SHIFT);` is the standard embedded read-modify-write.

#### Count pairs whose numbers share at least one digit (Qualcomm hard question)

Idea: map each number to a **10-bit mask of its digits**; two numbers share a digit iff their masks AND to non-zero. There are only 1024 masks, so count frequencies and combine them.

```cpp
long long countPairs(const vector<int>& a) {
    long long freq[1024] = {0};
    for (int x : a) { x = abs(x); int m = 0; do { m |= 1 << (x % 10); x /= 10; } while (x); freq[m]++; }
    long long ans = 0;
    for (int i = 1; i < 1024; i++)
        for (int j = i; j < 1024; j++)
            if (i & j) ans += (i == j) ? freq[i] * (freq[i] - 1) / 2 :
freq[i] * freq[j];
    return ans;       // O(n * digits + 1024^2/2)
}
```

## UNIT 10: Strings, C Library Internals, Variadic Functions, Implementing printf

### 10.1 C strings

A C string is a `char` array ended by a **NUL** byte `'\0'`. `"hi"` occupies 3 bytes. `strlen` counts until NUL (excluding it); `sizeof` gives the array size.

| Function | Does | Gotchas |
|---|---|---|
| strlen(s) | length (O(n)) | Don't call in a loop condition |
| strcpy(d, s) | copy including NUL | No bounds check → buffer overflow |
| strncpy(d, s, n) | copy at most n | May not NUL-terminate; pads with zeros |
| strcat , strncat | append | d must have room |
| strcmp(a, b) | <0, 0, >0 | Not == (that compares pointers) |
| memcpy(d, s, n) | copy bytes | Undefined if regions overlap |
| memmove(d, s, n) | copy bytes | Handles overlap |
| memset(p, v, n) | fill bytes | Sets bytes, not ints ( memset(a, 1, ...) isn't 1 per int) |
| snprintf(buf, n, ...) | safe formatted write | Prefer over sprintf ; never use gets |

**Implement them (typical):**

```cpp
size_t my_strlen(const char *s) { const char *p = s; while (*p) p++; return p
- s; }

char *my_strcpy(char *d, const char *s) { char *r = d; while ((*d++ = *s++))
; return r; }

int my_strcmp(const char *a, const char *b) {
    while (*a && *a == *b) { a++; b++; }
    return (unsigned char)*a - (unsigned char)*b;
}

void *my_memmove(void *dst, const void *src, size_t n) {
    unsigned char *d = dst; const unsigned char *s = src;
    if (d < s) while (n--) *d++ = *s++;          // copy forward
    else       { d += n; s += n; while (n--) *--d = *--s; }   // copy backward to avoid overwriting
    return dst;
}

int my_atoi(const char *s) {                      // NVIDIA asked: focus on implementation and error handling
    while (isspace((unsigned char)*s)) s++;       // 1. skip whitespace
    int sign = 1; if (*s == '+' || *s == '-') { if (*s == '-') sign = -1;
s++; }   // 2. sign
    long long r = 0;
    while (isdigit((unsigned char)*s)) {          // 3. digits; stop at first non-digit
        r = r * 10 + (*s - '0');
        if (sign * r > INT_MAX) return INT_MAX;   // 4. overflow clamp
        if (sign * r < INT_MIN) return INT_MIN;
```

Atoi edge cases to mention: null pointer, empty string, leading spaces, multiple signs, non-digit characters, overflow/underflow, `INT_MIN`.

### 10.2 printf essentials

- Format specifiers: `%d` int, `%u` unsigned, `%ld` long, `%lld` long long, `%zu` size_t, `%f` double, `%c` char, `%s` string, `%p` pointer, `%x` hex, `%o` octal, `%%` literal.
- **A mismatched specifier is UB** (`printf("%d", 3.5)` prints garbage).
- `printf` returns the number of characters printed; `scanf` returns the number of items read.
- **Buffering:** `stdout` is **line-buffered** on a terminal and **fully buffered** when redirected to a file/pipe, so output may appear late or be lost if the program crashes; use `fflush(stdout)` or `stderr` (unbuffered).
- `printf("%s", NULL)` is UB. `printf` with a user-controlled format string is a **format-string vulnerability**.

### 10.3 Variadic functions ( <stdarg.h> )

```cpp
#include <stdarg.h>
int sum(int count, ...) {
    va_list ap;
    va_start(ap, count);               // start after the last named parameter
    int total = 0;
    for (int i = 0; i < count; i++) total += va_arg(ap, int);   // fetch next argument of the given type
    va_end(ap);
    return total;
}
sum(3, 10, 20, 30);   // 60
```

The callee cannot know the number or types of extra arguments, so the caller must communicate them (count, sentinel, or format string). Arguments undergo **default promotions**: `float` →`double`, `char/short` →`int` (so fetch `int`, not `char`).

### 10.4 Implement printf using system calls (NVIDIA question)

`printf` formats text into a buffer and then calls the **`write(1, buf, len)`** system call (fd 1 = stdout).

```cpp
#include <unistd.h>
#include <stdarg.h>

static int utoa_base(unsigned long long v, int base, char *out) {      // returns length
    char tmp[24]; int n = 0;
    do { int d = v % base; tmp[n++] = d < 10 ? '0' + d : 'a' + d - 10; v /= base; } while (v);
    for (int i = 0; i < n; i++) out[i] = tmp[n - 1 - i];
    return n;
}

int my_printf(const char *fmt, ...) {
    char out[1024]; int len = 0;                    // buffer: one write() call instead of one per character
    va_list ap; va_start(ap, fmt);
    for (; *fmt && len < 1000; fmt++) {             // (production code flushes when the buffer fills)
        if (*fmt != '%') { out[len++] = *fmt; continue; }
        switch (*++fmt) {
        case 'c': out[len++] = (char)va_arg(ap, int); break;
        case 's': { const char *s = va_arg(ap, const char *); if (!s) s = "
(null)"; while (*s && len < 1000) out[len++] = *s++; break; }
        case 'd': { int v = va_arg(ap, int); unsigned u = v;
                    if (v < 0) { out[len++] = '-'; u = -(unsigned)v; }   // unsigned negate handles INT_MIN
                    len += utoa_base(u, 10, out + len); break; }
        case 'u': len += utoa_base(va_arg(ap, unsigned), 10, out + len);
break;
        case 'x': len += utoa_base(va_arg(ap, unsigned), 16, out + len);
break;
        case '%': out[len++] = '%'; break;
        default:  out[len++] = '%'; out[len++] = *fmt; break;
        }
    }
    va_end(ap);
```

Mention: add `%ld/%lld/%p`, width/padding flags, buffer flushing, and error handling (`write` may write fewer bytes than requested).

### 10.5 C++ strings

`std::string` manages its own memory, knows its length (O(1) `size()`), supports `+`, comparison, `find`, `substr`. **SSO (small string optimization)** stores short strings (about ≤15 characters) inside the object without heap allocation. `c_str()` returns a `const char*` (valid until the string is modified). `std::string_view` (C++17) is a non-owning view (no copy; don't let it outlive the data).

## UNIT 11: Modern C++ Essentials and the STL

(For classes, virtual functions, smart pointers and move semantics see the OOP notes, Units 3, 7, 9.)

### 11.1 Must-know modern features

| Feature | Example / meaning |
|---|---|
| auto | auto it = v.begin(); type deduced from the initializer |
| Range-for | for (const auto& x : v) ... |

| Feature | Example / meaning |  |
|---|---|---|
| nullptr | typed null pointer constant |  |
| enum class | scoped, strongly typed enums |  |
| constexpr | compile-time evaluation: constexpr int sq(int x){ return x*x; } | constexpr int |
| Uniform / brace init | vector<int> v{1,2,3}; (narrowing conversions are rejected) |  |
| Structured bindings | auto [a, b] = pair; for (auto& [k, v] : map) |  |
| std::optional , std::variant , std::string_view | C++17 |  |
| override , final , = default , = delete , noexcept | C++11 |  |
| static_assert | compile-time check |  |
| std::array<T,N> | fixed-size, no decay, .size() |  |
| std::move , rvalue refs, smart pointers | see OOP notes |  |

### 11.2 Lambdas (MathWorks asked "what are lambda functions, why use them?")

A **lambda** is an **anonymous function object** defined in place: `[capture](params) -> ret { body }`.

```cpp
int k = 10;
auto add = [k](int x) { return x + k; };          // capture k BY VALUE (copy)
auto inc = [&k]() { k++; };                       // capture k BY REFERENCE
auto all = [=]() { return k; };                   // capture everything by value;  [&] everything by reference
auto mut = [k]() mutable { k++; return k; };      // by-value captures are const unless `mutable`

vector<int> v = {5, 2, 9, 1};
sort(v.begin(), v.end(), [](int a, int b) { return a > b; });     // custom comparator, inline
```

**Why:** concise callbacks/comparators without writing a named function or functor class; they can **capture local state**; the compiler turns them into a unique class with `operator()` (so they're inlinable and zero-overhead). Store them in `auto` or `std::function<int(int)>` (type-erased, a bit slower). Beware of capturing references that outlive their referents (dangling).

### 11.3 Namespaces and using namespace std (MathWorks asked)

A **namespace** groups names to **avoid collisions** (`std::vector`, `mylib::vector`). `using namespace std;` imports *every* std name into the current scope: fine in small examples/competitive coding, but **bad in headers and large projects** because it pollutes the global namespace and can silently cause ambiguities (`std::count` vs your own `count`). Prefer `std::vector` or targeted `using std::vector;`. **`cout` / `cin`** live in `<iostream>`; `<cstdio>` is the C++ version of `<stdio.h>` (names in `std::` and possibly global).

### 11.4 STL containers (complexities)

| Container | Structure | Access | Insert/erase | Notes |
|---|---|---|---|---|
| vector | dynamic array | O(1) | end: amortized O(1); middle O(n) | Contiguous, cache friendly; reallocation invalidates iterators |
| array | fixed array | O(1) | n/a | Stack-allocated |
| deque | chunked array | O(1) | both ends O(1) |  |
| list | doubly linked | O(n) | O(1) given iterator | Poor cache behavior |
| forward_list | singly linked | O(n) | O(1) |  |
| map / set | red-black tree | O(log n) | O(log n) | Sorted by key |
| unordered_map / unordered_set | hash table | avg O(1), worst O(n) | avg O(1) | Unordered; needs a hash |
| priority_queue | binary heap | top O(1) | push/pop O(log n) | Max-heap by default |
| stack , queue | adapters over deque |  |  |  |

**Idioms:** `v.reserve(n)` avoids reallocations; `emplace_back(args)` constructs in place (vs `push_back(obj)` copies/moves); **erase–remove idiom:** `v.erase(remove(v.begin(), v.end(), x), v.end());`; `lower_bound/upper_bound` on sorted ranges (binary search); `sort` is O(n log n) (introsort); `map[k]` **inserts** a default value if absent (use `find` / `count` / `at`); `unordered_map` with a custom key needs `hash` and `==`.

**Iterator invalidation:** `vector` insert/erase/reallocate invalidates iterators at/after the point (or all, on reallocation); `list` / `map` iterators stay valid except for erased elements.

### 11.5 Exceptions and casts (recap)

See OOP notes 9.5 and 8.4. Mind **RAII** so exceptions don't leak, and never throw from destructors.

## UNIT 12: Concurrency in C++

(The OS concepts: processes vs threads, race conditions, mutex vs semaphore, deadlock, condition variables, are in the OS notes Units 4, 6 and 7.)

### 12.1 std::thread

```cpp
#include <thread>
void work(int id, int& out) { out = id * 2; }
int main() {
    int r = 0;
    std::thread t(work, 21, std::ref(r));   // std::ref to pass by reference (args are copied by default)
    t.join();                               // wait; or t.detach() to run independently
    // A std::thread destroyed while still joinable calls std::terminate!
}
// compile: g++ -std=c++17 -pthread file.cpp
```

### 12.2 Mutexes and locks (RAII)

```cpp
std::mutex m;
int counter = 0;
void inc() { for (int i = 0; i < 100000; i++) { std::lock_guard<std::mutex> g(m); counter++; } }   // unlocks automatically (even on exceptions)

std::unique_lock<std::mutex> lk(m);       // flexible: can unlock/lock, needed for condition variables
std::scoped_lock lock(m1, m2);            // C++17: locks several mutexes
```

Avoid deadlock: consistent lock ordering or `scoped_lock`. Use `std::shared_mutex` for readers/writer.

### 12.3 Condition variable: print 1–100 alternately with two threads (asked at Qualcomm)

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>

std::mutex m; std::condition_variable cv;
int n = 1; const int MAX = 100;

void printer(bool wantOdd) {
    while (true) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&] { return n > MAX || ((n % 2 == 1) == wantOdd); });
// predicate protects against spurious wakeups
        if (n > MAX) break;
        std::cout << n++ << "\n";
        cv.notify_all();
    }
    cv.notify_all();                       // wake the other thread so it can exit
}
```

The interviewer's follow-up ("why aren't they interleaved without the condition variable?") has the answer: without it each thread loops independently, and the OS scheduler decides the order, so output is unordered; the condition variable enforces the **turn**.

### 12.4 Producer–consumer: a thread-safe blocking queue

```cpp
template <typename T>
class BlockingQueue {
    std::queue<T> q; std::mutex m; std::condition_variable notEmpty, notFull;
size_t cap;
public:
    explicit BlockingQueue(size_t c) : cap(c) {}
    void push(T v) {
        std::unique_lock<std::mutex> lk(m);
        notFull.wait(lk, [&] { return q.size() < cap; });
        q.push(std::move(v));
        notEmpty.notify_one();
    }
    T pop() {
        std::unique_lock<std::mutex> lk(m);
        notEmpty.wait(lk, [&] { return !q.empty(); });
        T v = std::move(q.front()); q.pop();
        notFull.notify_one();
        return v;
    }
};
```

This is the heart of a **thread pool** (workers `pop()` tasks).

### 12.5 Atomics, futures, thread-local

- **`std::atomic<int> c{0}; c++;`** : lock-free atomic read-modify-write for simple counters/flags. Memory orders (`memory_order_relaxed/acquire/release/seq_cst`) control visibility/ordering (default `seq_cst` is safest).
- **`volatile` is NOT `atomic`** : `volatile` doesn't prevent data races or reordering between threads.
- **Spinlock with `std::atomic_flag`:** `while`

```cpp
(flag.test_and_set(std::memory_order_acquire)) ; ...
```

`flag.clear(std::memory_order_release);`.

- **`std::async` / `std::future` / `std::promise`:** run work asynchronously and fetch the result (`auto f = std::async(std::launch::async, fn); f.get();`).
- **`thread_local`:** one instance per thread.
- A **data race** (two threads access the same memory, at least one writes, no synchronization) is **undefined behavior**.

*(Document continues: Unit 13 Coding Problems, Unit 14 PYQs with answers, Unit 15 expected questions.)*

## UNIT 13: Frequently Asked Coding Problems (C/C++ Style)

Core-role interviews are often on **pen and paper or Notepad** with **no compiler**: write clean, compilable code in one pass, handle edge cases, state complexity, and **dry-run** one example.

### 13.1 Linked list class with constructor, copy control and basic operations (Qualcomm, SAP)

```cpp
class LinkedList {
    struct Node { int val; Node* next; explicit Node(int v) : val(v), next(nullptr) {} };
    Node *head = nullptr, *tail = nullptr; size_t sz = 0;
public:
    LinkedList() = default;
    LinkedList(std::initializer_list<int> init) { for (int x : init)
pushBack(x); }
    LinkedList(const LinkedList& o) { for (Node* p = o.head; p; p = p->next) pushBack(p->val); }   // deep copy
    LinkedList& operator=(LinkedList o) { std::swap(head, o.head);
std::swap(tail, o.tail); std::swap(sz, o.sz); return *this; }
    ~LinkedList() { while (head) { Node* t = head; head = head->next; delete
t; } }

    void pushFront(int v) { Node* n = new Node(v); n->next = head; head = n;
if (!tail) tail = n; sz++; }
    void pushBack(int v)  { Node* n = new Node(v); if (tail) tail->next = n;
else head = n; tail = n; sz++; }
    bool remove(int v) {                                   // remove first occurrence
        Node *prev = nullptr, *cur = head;
        while (cur && cur->val != v) { prev = cur; cur = cur->next; }
        if (!cur) return false;
        if (prev) prev->next = cur->next; else head = cur->next;
        if (cur == tail) tail = prev;
        delete cur; sz--; return true;
    }
    void reverse() {                                       // iterative, O(n) time, O(1) space
        Node *prev = nullptr, *cur = head; tail = head;
        while (cur) { Node* nx = cur->next; cur->next = prev; prev = cur; cur
= nx; }
        head = prev;
    }
    size_t size() const { return sz; }
```

### 13.2 Delete a node when only a pointer to it is given (NVIDIA)

You can't reach the previous node, so **copy the next node into this one and delete the next**. It fails for the **tail** node (state that limitation).

```cpp
void deleteNode(Node* node) {
    if (!node || !node->next) return;      // cannot delete the last node this way
    Node* nx = node->next;
    node->val = nx->val;
    node->next = nx->next;
    delete nx;
}
```

### 13.3 Middle node of a doubly linked list (NVIDIA)

```cpp
DNode* middle(DNode* head) {               // O(n), O(1) space
    DNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next;
}
    return slow;                           // for an even count this returns the second middle
}
// Using both ends of a DLL: move `left` forward and `right` backward until they meet or cross.
```

### 13.4 Min/Max stack with O(1) getMin / getMax (SAP, MathWorks)

```cpp
class MinMaxStack {
    std::vector<std::array<int,3>> st;     // {value, minSoFar, maxSoFar}
public:
    void push(int x) {
        if (st.empty()) st.push_back({x, x, x});
        else st.push_back({x, std::min(x, st.back()[1]), std::max(x, st.back()[2])});
    }
    void pop()      { st.pop_back(); }
    int  top() const    { return st.back()[0]; }
    int  getMin() const { return st.back()[1]; }
    int  getMax() const { return st.back()[2]; }
};
```

Each entry remembers the min/max of everything below it, so pop automatically restores the previous min/max. (Private/public split matters: "stack private, functions public".)

### 13.5 Stack using two queues (Qualcomm)

```cpp
class StackQ {
    std::queue<int> q1, q2;
public:
    void push(int x) {                     // O(n) push, O(1) pop
        q2.push(x);
        while (!q1.empty()) { q2.push(q1.front()); q1.pop(); }
        std::swap(q1, q2);                 // q1 front is always the newest element
    }
    int pop() { int v = q1.front(); q1.pop(); return v; }
    int top() const { return q1.front(); }
    bool empty() const { return q1.empty(); }
};
```

(A single queue also works: after `push(x)`, rotate the previous `n` elements behind it.)

### 13.6 Move zeros (NVIDIA)

```cpp
void moveZerosToEnd(std::vector<int>& a) {           // stable, O(n), O(1) space, one pass
    size_t w = 0;
    for (size_t r = 0; r < a.size(); r++) if (a[r] != 0) std::swap(a[w++], a[r]);
}
void moveZerosToFront(std::vector<int>& a) {         // the NVIDIA variation: mirror it, scanning from the end
    int w = (int)a.size() - 1;
    for (int r = (int)a.size() - 1; r >= 0; r--) if (a[r] != 0)
std::swap(a[w--], a[r]);
}
```

### 13.7 Rotate an N×N matrix 90° clockwise in place (Qualcomm)

```cpp
void rotate(std::vector<std::vector<int>>& m) {      // transpose, then reverse each row
    int n = m.size();
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++)
std::swap(m[i][j], m[j][i]);
    for (auto& row : m) std::reverse(row.begin(), row.end());
}
```

O(n²) time, O(1) extra space. (Anticlockwise: reverse rows first, then transpose.)

### 13.8 Delete the Kth node from the end (Qualcomm) — two pointers, K may exceed N

```cpp
Node* removeKthFromEnd(Node* head, int k) {
    Node dummy(0); dummy.next = head;
    Node *fast = &dummy, *slow = &dummy;
    for (int i = 0; i < k; i++) { fast = fast->next; if (!fast) return head;
}   // k > length: nothing to remove
    while (fast->next) { fast = fast->next; slow = slow->next; }
    Node* del = slow->next; slow->next = del->next; delete del;
    return dummy.next;
}
```

The **dummy head** removes the special case of deleting the head.

### 13.9 Vector (dynamic array) in C from scratch (MathWorks)

```cpp
typedef struct { int *data; size_t size, cap; } Vector;

void vec_init(Vector *v) { v->data = NULL; v->size = v->cap = 0; }
int  vec_push_back(Vector *v, int x) {
    if (v->size == v->cap) {
        size_t nc = v->cap ? v->cap * 2 : 4;
        int *tmp = realloc(v->data, nc * sizeof *tmp);          // never assign realloc's result straight to data
        if (!tmp) return -1;
        v->data = tmp; v->cap = nc;
    }
    v->data[v->size++] = x; return 0;
}
void vec_pop_back(Vector *v) { if (v->size) v->size--; }
int  vec_erase(Vector *v, size_t i) {
    if (i >= v->size) return -1;
    memmove(&v->data[i], &v->data[i + 1], (v->size - i - 1) * sizeof *v-
>data);   // overlapping move => memmove
    v->size--; return 0;
}
void vec_free(Vector *v) { free(v->data); v->data = NULL; v->size = v->cap =
```

### 13.10 Kth smallest with Quickselect (MathWorks): average O(n)

```cpp
int quickselect(std::vector<int>& a, int k) {          // k is 0-based
    int lo = 0, hi = (int)a.size() - 1;
    while (lo <= hi) {
        int pivot = a[lo + rand() % (hi - lo + 1)], i = lo, j = hi;
        while (i <= j) {                                // Hoare-style partition
            while (a[i] < pivot) i++;
            while (a[j] > pivot) j--;
            if (i <= j) std::swap(a[i++], a[j--]);
        }
        if (k <= j) hi = j; else if (k >= i) lo = i; else return a[k];
    }
    return a[k];
}
```

Random pivot avoids the O(n²) worst case on sorted input. Alternative: `std::nth_element`, or a size-k heap in O(n log k).

### 13.11 Other items to rehearse

- **Implement `sizeof`** with a macro (Unit 8.7).
- **Implement `atoi`, `strlen`, `strcpy`, `memmove`, `printf`** (Unit 10).
- **Pipe operator** (OS Unit 3.9), **bit toolkit** (Unit 9), **thread-safe queue / odd-even printing** (Unit 12).
- **Singleton, smart pointer (`unique_ptr` / `shared_ptr` from scratch)**: see the OOP notes. A `shared_ptr` needs a heap-allocated **reference counter** shared by all copies, incremented on copy and decremented in the destructor (delete the object at 0).

## UNIT 14: Previous-Year Questions With Model Answers (C / C++ Topics)

**Q1. What is `volatile` ? What does `const volatile int` mean? When can ignoring `volatile` crash an embedded program?** `volatile` forces every access to go to memory because the value can change outside the program's control (hardware registers, ISRs, signal handlers). `const volatile int` = read-only for your code, but may change externally (a hardware status register). **Crash/hang scenario:** a main loop `while (!flag);` where an ISR sets `flag`: without `volatile` the compiler hoists the load out of the loop and the loop never ends; likewise, repeated writes to a hardware register (e.g. start-then-clear a peripheral) may be "optimized" away. `volatile` is not atomic or thread-safe. (Unit 4.5)

**Q2. Given code that reads `n` and prints `n * 9`, optimize it.** `n * 9 = (n << 3) + n`: strength reduction (shift and add are cheaper than multiply on some CPUs); compilers already do this with `-O2`. Other improvements: avoid repeated I/O, use `scanf` return checks, use `unsigned` to avoid overflow UB, and remove redundant work in loops. Stating that the compiler already optimizes it, while showing you know the trick, is the best answer.

**Q3. Delete a node given only a pointer to that node. Print Fibonacci up to n.** (Unit 13.2.) Fibonacci: iterative `a=0,b=1; while (a <= n) { print(a); t=a+b; a=b; b=t; }`, O(n) time, O(1) space (watch overflow for large `n`; use `unsigned long long`).

**Q4. How is the size of a data type decided in C/C++?** The standard fixes only `sizeof(char)==1` and minimum ranges/relative ordering. The compiler chooses the sizes for the **target architecture and ABI** (word size, register width, alignment, and the OS data model: ILP32, LP64 on Linux, LLP64 on Windows). So `long` is 8 bytes on 64-bit Linux and 4 on 64-bit Windows; pointers are 4 or 8 bytes. Use `<cstdint>` fixed-width types for portability. (Unit 2.1) **Q5. Implement `printf` using system calls; a DP and a bit-manipulation question without built-ins.** Format into a buffer with `va_list` and call `write(1, buf, len)` (Unit 10.4). Bit questions: use the toolkit in Unit 9 (popcount via Kernighan, swap bits, range masks) instead of `__builtin_*`. For DP, state the recurrence and base cases first, then code bottom-up and give complexity.

**Q6. `struct` vs `union`; global vs static variable; `const char *c` vs `char const *c`.** `struct` members have separate memory (size = sum + padding); `union` members share one block (size = largest), only one valid at a time. A **global** has external linkage (visible to other files with `extern`); a **static global** has internal linkage (this file only); both live in data/BSS for the program's lifetime and default to 0. `const char *c` and `char const *c` are **identical**: pointer to a constant char (can't modify `*c`; can repoint `c`). `char *const c` is the constant pointer. (Units 4, 5, 7)

**Q7. `malloc` vs `calloc` vs `realloc`; problem with `ptr = realloc(ptr, n)`.** `malloc(n)`: uninitialized bytes. `calloc(cnt, sz)`: zeroed, overflow-checked. `realloc(p, n)`: resize, may move, preserves data. If `realloc` fails it returns `NULL` while the original block is still allocated, so `ptr = realloc(ptr, n)` **loses the only pointer → leak**. Use a temporary. (Unit 6.1)

**Q8. Smart pointers; can a constructor be virtual; output of a base/derived pair where the function isn't virtual; XOR swap; write a deadlocking program.** Smart pointers: OOP Q26. Constructor virtual: **no** (vptr isn't set up before construction; use a factory/ `clone()`). Non-virtual function output: with `Base* p = new Derived; p->f();` the **Base** version runs (static binding); a virtual `f` runs Derived's. XOR swap: `a ^= b; b ^= a; a ^= b;` (breaks if both are the same object). Deadlock program: OS Q26.

**Q9. Middle node of a doubly linked list; dangling pointer and how to handle it; memory leak in `while(1){ int *p = new int; }`.** Middle: slow/fast pointers, or walk from both ends until they meet (Unit 13.3). Dangling pointer: points to freed or out-of-scope memory; handle by nulling after `delete`, never returning addresses of locals, using smart pointers. Leak loop: every iteration allocates an `int` and **loses the pointer**; the heap grows until `bad_alloc` /OOM-kill; fix with `delete p` or RAII (`unique_ptr` / `make_unique`).

**Q10. Explain everything you know about smart pointers (7–8 minute answer). Macros: how do they work? Does a macro defined inside a function compile? From where does it take effect, what is its scope?** Smart pointers: structure the answer as *problem* (raw-pointer leaks, double frees, dangling) → *RAII* → `unique_ptr` (ownership, move-only, deleters, `make_unique`) → `shared_ptr` (control block, atomic counts, `make_shared`, aliasing constructor, thread safety of the count but not the object, cyclic leak) → `weak_ptr` (`lock()`, breaking cycles, caches/observers) → `enable_shared_from_this` → custom deleters/arrays → `auto_ptr` removal → performance cost. Macros: text substitution by the preprocessor; **yes it compiles**; effective from the `#define` line **to `#undef` or end of file, ignoring blocks/functions**, no type checking. (Unit 8.5; OOP Unit 9.4)

**Q11. Given a range [i, j], set bits i..j of an integer. Count pairs in an array sharing at least one digit.** Mask `m = ((1u << (j-i+1)) - 1) << i` (special-case width 32), then `x |= m`. Pairs: 10-bit digit masks + frequency table + AND test over 1024×1024 masks. (Units 9.5, 9.10)

**Q12. Pure virtual function? Can a variable be virtual? Where are static variables stored? Compilation/execution stages? `2.0 == 2` ? Macro inside a function?** Pure virtual: `virtual void f() = 0;` makes the class abstract. **A variable cannot be virtual** (only member functions and base classes can). Static variables: data/BSS segment. Stages: preprocess → compile → assemble → link → load → execute (Unit 1.2). `2.0 == 2` is **true** (int promoted to double; 2.0 is exactly representable). Macro inside a function: legal, scope to end of file or `#undef`.

**Q13. Which exceptions can happen, including OS-level ones? What happens in the preprocessing phase? Compiler optimizations?** *C++ exceptions:* `std::bad_alloc`, `out_of_range`, `invalid_argument`, `runtime_error`, `bad_cast`. *Hardware faults turned into signals:* `SIGSEGV` (invalid memory), `SIGFPE` (divide by zero), `SIGBUS` (misaligned access), `SIGILL`, `SIGABRT` (`abort()` / `assert`). *OS errors returned via `errno`:* `ENOMEM`, `EACCES`, `ENOENT`, `EINTR`, `EMFILE` /fd exhaustion, `EAGAIN`. *System-level:* stack overflow, OOM-killer, page fault crashes, deadlocks. **Preprocessing:** strips comments, expands `#include`, macros, conditional compilation. **Optimizations:** inlining, constant folding/propagation, dead-code elimination, common-subexpression elimination, loop unrolling/invariant code motion, strength reduction, register allocation, vectorization, instruction scheduling; `volatile` stops the compiler from removing or reordering accesses to that variable.

**Q14. Next higher number with the same number of set bits; reverse a binary number (13 → 11); set range; swap bits; set/clear/toggle.** Units 9.2, 9.5–9.8: `snoob` algorithm; reverse loop `r = (r<<1)|(n&1)`; masks; XOR-swap of differing bits.

**Q15. Rotate a 2D matrix; allocate, initialize and print a 2D array with `new`.** Transpose + reverse rows (13.7). For `new`: ask the interviewer; the 1D-array-of- `m*n` approach is often expected (6.5): `int* a = new int[m*n]; a[i*n + j]`; free with `delete[]`.

**Q16. Greater of two without relational operators; clear the pth bit using a macro; swap two numbers without a variable and find edge cases; implement a linked list class.** Unit 9.9 (difference sign bit with a wider type), Unit 8.7 `#define CLEAR_BIT(x,p) ((x) &= ~ (1U << (p)))`, swap edge cases (overflow with add/sub, same address with XOR), Unit 13.1.

**Q17. Implement `sizeof()` from scratch; stack from two queues.** `#define MY_SIZEOF(v) ((char*)(&(v) + 1) - (char*)&(v))` and `#define MY_SIZEOF_T(T) ((size_t)((T*)0 + 1))`; 13.5.

**Q18. Size of `int` and the reasoning; storage classes; data bus vs control bus; pointers.** `int` is typically 4 bytes because it matches the natural word/register granularity of 32-bit-and-up CPUs and gives ±2 billion range; the standard only guarantees ≥ 16 bits. Storage classes: Unit 4.1. **Address bus:** carries the address; its width sets the maximum addressable memory (n lines → 2^n locations). **Data bus:** carries data; its width is how many bits move per transfer. **Control bus:** carries signals such as read/write, clock, interrupt request, bus grant/ready. Wider data bus → more bandwidth; wider address bus → more memory.

**Q19. `struct` in C and its memory requirement; x32 vs x64; bus width; swap two values in as many ways as you know; what if the values are different types?** Struct size = members + padding (Unit 7.2; give the `char/int/char` = 12 vs reordered = 8 example). **x32 vs x64:** 32-bit pointers/ `size_t` and a 4 GB address space vs 64-bit pointers (48 bits used in practice, 256 TB), more general-purpose registers (16 vs 8) and a register-based calling convention in x64, `long` 8 bytes under LP64, a bit higher memory use because pointers double. **Ways to swap:** (1) temp variable, (2) XOR, (3) add/subtract, (4) multiply/divide (fails for 0 and overflows), (5) pointers/ `std::swap` / `std::exchange`, (6) `memcpy` -based generic swap, (7) one-liner tricks like `a = (a + b) - (b = a)` (UB-prone, don't). **Different types** (`int` and `float`): arithmetic/XOR tricks don't make sense; swapping values means a temp of the appropriate type with conversions (information may be lost), or you can only swap if you treat the raw bytes as the same size using `memcpy` /a union (type punning), which changes the meaning of the values.

**Q20. MathWorks C/C++ items.**

- *Vector in C:* Unit 13.9. *Copy a 2D array from stack to heap:* 6.5 (`memcpy` for a contiguous block).
- *Operator precedence/associativity output questions:* Unit 3 (`x & 1 == 0`, `*p++`, `a = b == c`).
- *Void pointers:* generic pointer, no dereference without a cast (Unit 5.8). *Function pointers:* Unit 5.9.
- *Why `namespace std` ?* Names are grouped to avoid clashes; `using namespace std` is convenient but pollutes scope (Unit 11.3). *Lambdas:* 11.2.
- *Default functions, `=` overload, destructor overload, can a constructor be overridden, friend class:* OOP Units 3 and 8 (destructors can't be overloaded; constructors can't be overridden or virtual).
- *Difference between compile time and run time:* **Compile time** = translating source to machine code (syntax/type errors, templates, `constexpr`, overload resolution, macros). **Run time** = while the program executes (input-dependent behaviour, virtual dispatch, dynamic allocation, exceptions, segfaults).
- *Smart-pointer implementation:* a class template holding `T*` (and, for shared, a `size_t*` counter), copy ctor increments, destructor decrements and deletes at zero, `operator*` / `->`, move semantics.
- *Factorial in C:* iterative `unsigned long long f = 1; for (int i = 2; i <= n; i++) f *= i;` (or recursive with base case; mention overflow beyond 20!).

## UNIT 15: More Expected Questions With Answers

**E1. `strcpy` vs `memcpy` vs `memmove` ?** `strcpy` copies until `'\0'` (can overflow); `memcpy` copies `n` bytes and is undefined for overlapping regions; `memmove` handles overlap by choosing copy direction.

**E2. `int a[5]; sizeof(a)` vs passing it to a function?** `sizeof(a)` is 20 in the declaring scope but **8 inside a function** (array decays to a pointer). Pass the length separately.

**E3. Difference between `NULL`, `nullptr`, `0`, `'\0'`, `""` ?** `NULL` is a null pointer macro (0 in C++), `nullptr` is a typed null pointer constant (prefer; avoids `f(int)` / `f(char*)` ambiguity), `0` is an int, `'\0'` is the NUL character (value 0), `""` is a one-byte string literal containing just NUL.

**E4. What is a segmentation fault and common causes?** The MMU/OS detects an invalid memory access: null/wild/dangling dereference, out-of-bounds, writing a string literal, stack overflow from deep recursion, using freed memory. The kernel sends `SIGSEGV`; debug with `gdb`, core dumps, AddressSanitizer.

**E5. Stack vs heap, and stack overflow?** Stack: automatic frames, fast, limited (often 8 MB). Heap: manual, flexible, slower, fragmentation. Overflow: infinite recursion or huge local arrays exceed the stack.

**E6. What does `static` do on a function? On a class member?** Function: internal linkage (file-private). Class member: one shared copy / no `this`.

**E7. `#define` vs `const` vs `enum` vs `constexpr` ?** Macro: no type/scope. `const`: typed, scoped, runtime or compile-time value. `enum`: integral constants. `constexpr`: guaranteed compile-time (usable in array sizes, templates).

**E8. How do you detect memory leaks?** Valgrind `--leak-check=full`, AddressSanitizer/LeakSanitizer, `mtrace`, static analyzers; design with RAII.

**E9. What is undefined behavior? Give examples.** Behavior with no requirements from the standard: signed overflow, null dereference, out-of-bounds, uninitialized read, modifying a variable twice without a sequence point, data races, double free. The compiler may assume UB never happens and optimize accordingly.

**E10. Why is `printf("%d", 5/2.0)` wrong?** `5/2.0` is a `double` but `%d` expects `int`: UB (garbage). Use `%f`.

**E11. What is `restrict` ?** A C99 promise that a pointer is the only way to access the object during its scope, enabling optimization (`memcpy` vs `memmove`).

**E12. Explain endianness and how to detect it.** Byte order in memory (little-endian: LSB at lowest address). Cast `&x` to `char*` and read the first byte (Unit 2.4).

**E13. How do you avoid struct padding, and why not always?** `#pragma pack` / `packed` or reorder members; but unaligned access can be slow or fault on some CPUs, so only use for wire/file formats.

**E14. What is a function pointer used for? Write a callback.** Unit 5.9 (`qsort` comparator, dispatch tables, driver/ISR vector tables).

**E15. `new` fails: what happens?** Throws `std::bad_alloc` (or returns `nullptr` with `std::nothrow`). `malloc` returns `NULL`: always check.

**E16. What does `explicit` do? What does `mutable` do?** `explicit` blocks implicit conversions through a constructor; `mutable` lets a member change in a `const` method.

**E17. What is name mangling / `extern "C"` ?** C++ encodes parameter types into symbol names to support overloading; `extern "C"` disables it for C interoperability.

**E18. What is the difference between `struct` padding and `union` size?** Struct pads each member to alignment and rounds the total; a union's size is the largest member rounded to the strictest alignment.

**E19. What are `inline` functions and when might they hurt?** Replace call with body (no call overhead) but increase code size and instruction-cache pressure; compilers decide, `inline` is a hint (and also relaxes ODR in headers).

**E20. How would you prepare for a C++ round?** Write and run: pointers & output questions, bit tricks, linked-list/stack/queue implementations, copy control (Rule of 3/5), virtual functions, smart pointers, lambdas, STL complexities, and think aloud with clear edge cases.

*End of the C and C++ notes, PYQs and expected questions.*

---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 Memory layout of a process (Apple, Qualcomm, Mathworks)

```
 high address
 +---------------------------+
 | kernel space              |  not accessible from user mode
 +---------------------------+
 | command-line args, env    |
 +---------------------------+
 | STACK  (grows down)       |  local variables, function params, return addresses,
 |   v                       |  saved registers; one stack per thread; ~8 MB default
 |                           |
 |   (free / mmap region:    |  shared libraries, mmap'd files, thread stacks
 |    shared libs)           |
 |   ^                       |
 | HEAP   (grows up)         |  malloc/new; managed by the allocator (brk/mmap)
 +---------------------------+
 | .bss                      |  uninitialized / zero-initialized globals and statics
 +---------------------------+
 | .data                     |  initialized globals and statics (static locals live HERE,
 |                           |  not on the stack or heap)
 +---------------------------+
 | .rodata                   |  string literals, const globals
 +---------------------------+
 | .text (code)              |  machine instructions, read-only + executable
 +---------------------------+
 low address
```

### V.2 From source to running program (Qualcomm, Sai Kiran: "stages of compilation and execution")

```
 main.c --[PREPROCESSOR cpp]--> main.i --[COMPILER cc1]--> main.s --[ASSEMBLER as]--> main.o
          #include expanded         C -> assembly,               assembly -> machine code,
          #define macros replaced   optimizations (-O2)          relocatable object + symbol table
          #if/#ifdef resolved
          comments removed
                                                             main.o + libc.so + util.o
                                                                       |
                                                              [LINKER ld] resolves symbols,
                                                              relocates addresses -> a.out (ELF)
                                                                       |
                                       [LOADER (execve)] maps segments into memory, dynamic linker
                                       loads shared libs -> _start -> main() -> exit()
```
`gcc -E` (stop after preprocessing), `-S` (assembly), `-c` (object), then link. **Macros are handled only by the preprocessor** (text substitution before compilation; no type checking, no scope in the C sense).

### V.3 Macro scope (Qualcomm: "#define inside a function: does it compile? where does it take effect?")

```c
void f() {
    #define SIZE 10        // legal: the preprocessor does not know about functions
    int a[SIZE];
}
void g() {
    int b[SIZE];           // ALSO works: a macro is visible from its #define line to the
}                          // end of the translation unit (file), or until #undef SIZE
```
Pitfalls: `#define SQ(x) x*x` → `SQ(a+1)` = `a+1*a+1`; always parenthesize `#define SQ(x) ((x)*(x))`; arguments evaluated twice (`SQ(i++)`); prefer `constexpr`/`inline` functions in C++.

### V.4 Function call stack frame

```
   caller's frame
 +---------------------+
 | arguments (beyond   |
 |  registers)         |
 | return address      |  <- pushed by CALL
 | saved frame pointer |  <- rbp of caller
 | saved registers     |
 | local variables     |
 | ...                 |  <- rsp (stack pointer)
 +---------------------+
   grows downward; returning pops the frame -> pointers to locals become DANGLING
```

### V.5 Struct padding and alignment (Qualcomm: "struct space requirements")

```c
struct A { char c; int i; char d; };   // 1 + 3(pad) + 4 + 1 + 3(pad) = 12 bytes
struct B { int i; char c; char d; };   // 4 + 1 + 1 + 2(pad)          =  8 bytes
```
```
 A: | c |pad|pad|pad| i | i | i | i | d |pad|pad|pad|
 B: | i | i | i | i | c | d |pad|pad|
```
Each member is aligned to its own size; the struct's size is a multiple of its largest member's alignment. Order members largest-first to save space; `#pragma pack(1)` removes padding (slower/unaligned access). A **union** is as large as its largest member (members share memory).

### V.6 Why is `int` 4 bytes? (NVIDIA, Qualcomm: "how is the size of a data type decided?")

The C standard only fixes minimums (`char` ≥ 8 bits, `short`/`int` ≥ 16, `long` ≥ 32, `long long` ≥ 64) and `sizeof(char) == 1`. Actual sizes are chosen by the **compiler for a target ABI** (CPU word size, register width, OS conventions): ILP32 (32-bit: int/long/pointer = 4), **LP64** (Linux/macOS 64-bit: int 4, long 8, pointer 8), LLP64 (Windows 64-bit: int 4, long 4, pointer 8). `int` stays 4 bytes on 64-bit systems for compatibility and because 32-bit arithmetic is efficient. Use `<stdint.h>` (`int32_t`, `uint64_t`) when size matters.
**x32 vs x64:** 32-bit CPUs have 32-bit registers and (usually) 4 GB virtual address space; 64-bit have 64-bit registers, more registers (x86-64 has 16 GPRs), larger address space, and pass arguments in registers.

### V.7 Smart pointers and the shared_ptr control block (Qualcomm, NVIDIA, Mathworks)

```
 shared_ptr<T> p1 ---+           +------------------------------+
                     +---------->| control block                |
 shared_ptr<T> p2 ---+           |  strong count = 2            |   when strong -> 0: delete object
                     |           |  weak count   = 1            |   when weak -> 0 too: free block
 weak_ptr<T>  w  ----------------|  deleter, allocator          |
                     |           +------------------------------+
                     +---------->[ T object ]
 make_shared<T>() allocates object + control block in ONE allocation
```
- **unique_ptr:** sole ownership, zero overhead, move-only (`std::move`), custom deleters; default choice.
- **shared_ptr:** reference-counted shared ownership (atomic count → thread-safe count, not thread-safe object).
- **weak_ptr:** non-owning observer; `lock()` gives a shared_ptr if still alive; breaks **reference cycles** (parent ↔ child).
- `auto_ptr` is removed (C++17). Never create two shared_ptrs from the same raw pointer (double delete); use `enable_shared_from_this` to get a shared_ptr to `this`.

```cpp
// minimal unique_ptr (Mathworks: "can you implement a smart pointer?")
template <typename T>
class UniquePtr {
    T* p_;
public:
    explicit UniquePtr(T* p = nullptr) : p_(p) {}
    ~UniquePtr() { delete p_; }
    UniquePtr(const UniquePtr&) = delete;                 // no copying
    UniquePtr& operator=(const UniquePtr&) = delete;
    UniquePtr(UniquePtr&& o) noexcept : p_(o.p_) { o.p_ = nullptr; }   // move
    UniquePtr& operator=(UniquePtr&& o) noexcept {
        if (this != &o) { delete p_; p_ = o.p_; o.p_ = nullptr; }
        return *this;
    }
    T& operator*() const { return *p_; }
    T* operator->() const { return p_; }
    T* get() const { return p_; }
};
```

## ➕ Gaps Filled: Seniors' Questions

### G.1 Copy vs move, shallow vs deep copy, Rule of 3/5/0 (Qualcomm, Mathworks)

```cpp
class Buffer {
    size_t n_; int* data_;
public:
    Buffer(size_t n) : n_(n), data_(new int[n]{}) {}
    ~Buffer() { delete[] data_; }                                   // 1. destructor
    Buffer(const Buffer& o) : n_(o.n_), data_(new int[o.n_]) {      // 2. copy ctor: DEEP copy
        std::copy(o.data_, o.data_ + n_, data_);
    }
    Buffer& operator=(const Buffer& o) {                            // 3. copy assignment
        if (this != &o) { Buffer tmp(o); std::swap(n_, tmp.n_); std::swap(data_, tmp.data_); }
        return *this;                                               // copy-and-swap: exception safe
    }
    Buffer(Buffer&& o) noexcept : n_(o.n_), data_(o.data_) {        // 4. move ctor: STEAL
        o.n_ = 0; o.data_ = nullptr;
    }
    Buffer& operator=(Buffer&& o) noexcept {                        // 5. move assignment
        if (this != &o) { delete[] data_; n_ = o.n_; data_ = o.data_; o.n_ = 0; o.data_ = nullptr; }
        return *this;
    }
};
```
- **Shallow copy** (compiler default) copies the pointer → two objects own the same memory → double free / aliasing bugs. **Deep copy** allocates new memory and copies contents.
- **Move** transfers resources from an rvalue (temporary or `std::move`d object) in O(1) and leaves the source valid-but-empty.
- **Rule of three:** if you need a custom destructor, copy constructor or copy assignment, you probably need all three. **Rule of five:** add move constructor and move assignment. **Rule of zero:** use RAII members (`vector`, `unique_ptr`) and write none of them.
- **Functions generated by default for a class (Mathworks):** default constructor (if no other constructor), destructor, copy constructor, copy assignment, move constructor, move assignment (the moves only if no user-declared copy/destructor).

### G.2 Implement a vector in C (Qualcomm)

```c
#include <stdlib.h>
#include <string.h>
typedef struct { int *data; size_t size, cap; } Vector;

int vec_init(Vector *v) { v->size = 0; v->cap = 4; v->data = malloc(v->cap * sizeof(int)); return v->data != NULL; }
void vec_free(Vector *v) { free(v->data); v->data = NULL; v->size = v->cap = 0; }

int vec_push_back(Vector *v, int x) {
    if (v->size == v->cap) {                               // grow geometrically: amortized O(1)
        size_t ncap = v->cap * 2;
        int *nd = realloc(v->data, ncap * sizeof(int));    // never assign realloc to v->data directly:
        if (!nd) return 0;                                 // on failure it returns NULL and the old
        v->data = nd; v->cap = ncap;                       // block would be leaked
    }
    v->data[v->size++] = x;
    return 1;
}
int vec_pop_back(Vector *v, int *out) {
    if (v->size == 0) return 0;
    *out = v->data[--v->size];
    return 1;
}
int vec_erase(Vector *v, size_t idx) {                     // O(n): shift left
    if (idx >= v->size) return 0;
    memmove(&v->data[idx], &v->data[idx + 1], (v->size - idx - 1) * sizeof(int));
    v->size--;
    return 1;
}
```
*`ptr = realloc(ptr, n)` problem (NVIDIA):* if realloc fails it returns NULL and you lose the only pointer to the old block → memory leak. Use a temporary as above.

### G.3 Two threads printing odd/even in order (Qualcomm, Sai Kiran)

```cpp
#include <condition_variable>
#include <mutex>
#include <thread>
#include <iostream>
std::mutex m; std::condition_variable cv; int cur = 1; const int N = 100;

void printer(int parity) {                      // parity 1 = odd thread, 0 = even thread
    while (true) {
        std::unique_lock<std::mutex> lk(m);
        cv.wait(lk, [&]{ return cur > N || cur % 2 == parity; });   // predicate avoids spurious wakeups
        if (cur > N) { cv.notify_all(); return; }
        std::cout << cur << '\n';
        ++cur;
        cv.notify_all();
    }
}
int main() { std::thread a(printer, 1), b(printer, 0); a.join(); b.join(); }
```
Why `notify_all` after the end condition: the other thread must wake up to see `cur > N` and exit. **pthread equivalent:** `pthread_mutex_lock`, `pthread_cond_wait(&cv, &m)` in a `while` loop, `pthread_cond_broadcast`, `pthread_join` (waits for a thread to finish and collects its return value, like `waitpid` for processes).

### G.4 A program that deadlocks (NVIDIA "write it in HackerRank")

```cpp
std::mutex A, B;
void t1() { std::lock_guard<std::mutex> a(A); std::this_thread::sleep_for(std::chrono::milliseconds(10));
            std::lock_guard<std::mutex> b(B); }      // holds A, waits for B
void t2() { std::lock_guard<std::mutex> b(B); std::this_thread::sleep_for(std::chrono::milliseconds(10));
            std::lock_guard<std::mutex> a(A); }      // holds B, waits for A  -> circular wait
// Fix: always lock in the same global order, or std::scoped_lock both(A, B);  (deadlock-avoiding)
```

### G.5 Bit tricks asked by Qualcomm, Oracle, NVIDIA

```c
#define SET_BIT(n, p)    ((n) |=  (1u << (p)))
#define CLEAR_BIT(n, p)  ((n) &= ~(1u << (p)))      /* "clear the pth bit using a macro only" */
#define TOGGLE_BIT(n, p) ((n) ^=  (1u << (p)))
#define CHECK_BIT(n, p)  (((n) >> (p)) & 1u)

/* set bits i..j (inclusive): mask of (j-i+1) ones shifted to i (assume j-i+1 < 32) */
unsigned set_range(unsigned n, int i, int j) { unsigned mask = ((1u << (j - i + 1)) - 1) << i; return n | mask; }

/* swap bits at positions p and q */
unsigned swap_bits(unsigned n, int p, int q) {
    if (((n >> p) & 1u) != ((n >> q) & 1u)) n ^= (1u << p) | (1u << q);   /* flip both only if different */
    return n;
}
/* max of two ints without relational operators (assume no overflow in a - b) */
int max_no_cmp(int a, int b) { int d = a - b; int k = (d >> 31) & 1; return a - k * d; }   /* k = 1 if a < b */

/* even/odd without %, /, +, - */
int is_even(int x) { return !(x & 1); }    /* others: x>>1<<1 == x ; lookup via (x & 1) ; bitset */

/* swap without a temporary: XOR or arithmetic */
void swap_xor(int *a, int *b) { if (a != b) { *a ^= *b; *b ^= *a; *a ^= *b; } }   /* same address -> would zero */
/* arithmetic a = a + b; b = a - b; a = a - b;  -> OVERFLOW risk for large values (edge case asked)
   different types (int, double)? XOR only works on integers of the same size; use a temp or memcpy */

/* next higher number with the same number of set bits (snoob) */
unsigned next_same_popcount(unsigned x) {
    unsigned smallest = x & -x, ripple = x + smallest, ones = x ^ ripple;
    ones = (ones >> 2) / smallest;
    return ripple | ones;
}
/* reverse the significant bits: 13 (1101) -> 11 (1011) */
unsigned reverse_bits_sig(unsigned n) { unsigned r = 0; while (n) { r = (r << 1) | (n & 1); n >>= 1; } return r; }
/* n * 9 optimized (NVIDIA): (n << 3) + n */
```

### G.6 Implement sizeof without sizeof (Qualcomm)

```c
#define MY_SIZEOF(var)  ((char *)(&(var) + 1) - (char *)(&(var)))
/* pointer arithmetic: &var + 1 moves forward by exactly one object of var's type */
#define MY_SIZEOF_TYPE(T) ((size_t)((T *)0 + 1))   /* classic trick; technically UB, explain as such */
```

### G.7 Output-question traps

- `if (2.0 == 2)` → **true**: the int is converted to double. But `0.1 + 0.2 == 0.3` is **false** (binary floating point); `float f = 0.1; f == 0.1` is false (float vs double precision). Compare with an epsilon.
- `const char *p` / `char const *p`: pointer to const char (can't modify `*p`, can move `p`); `char * const p`: const pointer (can modify `*p`, can't reassign `p`); `const char * const p`: both.
- **`const volatile int`** (NVIDIA): e.g. a read-only hardware status register: `const` means *your code* may not write it; `volatile` means *it can change outside the program* (hardware/ISR), so every read must really access memory. Both together are legal and common in embedded code.
- **Real-life crash without `volatile` (Qualcomm GenAI):** `while (!flag_set_by_isr) {}` compiled with -O2: the compiler hoists the load out of the loop → infinite loop even after the ISR sets the flag; similarly polling a memory-mapped UART status register. (`volatile` is not a substitute for atomics/locks in multithreaded code.)
- **Global vs static (NVIDIA):** both live in `.data/.bss` for the whole program; a global has external linkage (visible to other files via `extern`); a `static` global has internal linkage (file-local); a `static` local keeps its value across calls but is only visible inside its function.
- **Storage classes:** `auto`, `register`, `static`, `extern` (+ `thread_local` in C11/C++11).
- **Lambda functions (Mathworks):** anonymous function objects `[capture](params) -> ret { body }`; captures by value `[=]`/`[x]` or reference `[&]`/`[&x]`; used for comparators, callbacks, STL algorithms. **Why `using namespace std`?** Brings `std::` names into scope for convenience; avoid it in headers (name collisions).
- **2-D array dynamically (Mathworks, Qualcomm):** `int *a = new int[m * n]; a[i * n + j] = ...;` (one contiguous block, cache friendly) or `int **a = new int*[m]; for i: a[i] = new int[n];` (row pointers; must free each row). Copy a 2-D stack array to the heap with `malloc(m * n * sizeof(int))` + `memcpy`.

### G.8 Imperative vs declarative programming (Apple: the one question a senior couldn't answer)

**Imperative** = *how*: step-by-step statements that change program state (C, C++, Java loops: `for (i...) if (a[i] > 0) sum += a[i];`). Includes procedural and object-oriented styles. **Declarative** = *what*: describe the desired result and let the system decide how (SQL `SELECT SUM(x) FROM t WHERE x > 0`, HTML, regex, Prolog, functional style like `sum(filter(...))`, React UI). Declarative code is shorter and easier to optimize/parallelize by the engine; imperative gives fine control over performance and memory.

---

## 📘 Additions: Remaining C Concepts and Traps

*Added so that every concept from the MCQ-practice notes is covered here too.*

### C.1 Basics and operators

- **Type modifiers:** `signed`, `unsigned`, `short`, `long`; qualifiers `const`, `volatile`, `restrict`. **`char` signedness and `long` size are platform-dependent** (char may be signed or unsigned; long is 4 bytes on Windows, 8 on 64-bit Linux).
- **Assigning to a smaller type** truncates (keeps low-order bits): `char c = 300;` → 44 on 8-bit char; signed overflow is **undefined behaviour**, unsigned wraps around modulo 2ⁿ.
- **Integer promotion:** `char`/`short` become `int` in expressions; mixed signed/unsigned converts signed to unsigned (`-1 < 1u` is **false**).
- **`=` vs `==`:** `if (x = 5)` assigns and is always true. Write `if (5 == x)` (Yoda style) to make the typo a compile error.
- **Chained comparison:** `1 < 2 < 3` → `(1 < 2) < 3` → `1 < 3` → 1, but `3 > 2 > 1` → `1 > 1` → 0.
- **Sequence points / undefined behaviour:** `i = i++ + ++i;`, `a[i] = i++;`, `printf("%d %d", i++, i++);` are undefined (unsequenced modifications).
- **Short-circuit:** `&&` stops at the first false, `||` at the first true. Operators with a defined evaluation order: (a) `&&` (b) `?:` (c) `,` (d) `||`; the assignment `=` does not sequence its operands (C).
- **Precedence memory aid:** unary > multiplicative > additive > shift > relational > equality > bitwise AND > XOR > OR > logical AND > logical OR > ternary > assignment > comma. Assignment and unary operators are right-associative.
- **Function prototype:** declares the return type and parameter types so calls can be type-checked; in old C a missing prototype implies `int f()`.
- **Scope:** an inner variable **shadows** the outer one of the same name in its block.
- **`scanf` returns the number of items successfully read** (or EOF); `printf` returns the number of characters printed. **`gets` is removed** (no bounds check: buffer overflow); use `fgets(buf, size, stdin)` (keeps the `'\n'`).
- **`switch` cases must be constant, distinct integer expressions**; missing `break` falls through.
- **Rounding:** integer division truncates toward zero (`-7/2 == -3`, `-7 % 2 == -1`); `round()` goes to the nearest, halves away from zero.

### C.2 Pointers

- **`a` vs `&a` for `int a[5]`:** both print the same address, but `a` decays to `int*` (a + 1 advances 4 bytes) while `&a` is `int (*)[5]` (&a + 1 advances 20 bytes). `sizeof(a)` = 20 but `sizeof(p)` for a pointer = 8.
- **Pointer subtraction:** gives the number of **elements** between two pointers into the same array (`ptrdiff_t`), not bytes.
- **2-D arrays and pointer notation:** `a[i][j] == *(*(a + i) + j)`; `int a[3][4]`: `a` is `int (*)[4]`, `a + 1` skips a whole row (16 bytes).
- **Double / multi-level pointers:** `int **pp = &p;` used to modify a caller's pointer (e.g. inserting at the head of a linked list), arrays of strings (`char **argv`), dynamic 2-D arrays.
- **Returning a local's address** is a dangling pointer (the stack frame is gone): return heap memory, a static, or let the caller pass a buffer.
- **Decode declarations with the right-left (spiral) rule:** start at the name, go right, then left, repeating:
  - `int *p[10]` → p is an array of 10 pointers to int
  - `int (*p)[10]` → p is a pointer to an array of 10 ints
  - `int (*f)(int)` → f is a pointer to a function taking int returning int
  - `int *f(int)` → f is a function returning a pointer to int
  - `int (*arr[5])(void)` → array of 5 pointers to functions returning int
  - `char *(*(*x)())[10]` → x is a pointer to a function returning a pointer to an array of 10 pointers to char
- **Pointer applications interviewers ask you to code:** swap via pointers (**pass-by-reference emulation**), string functions (`strlen`, `strcpy`, `strcmp`, reverse), linked lists, dynamic arrays, function pointers for callbacks (`qsort` comparator), **dispatch tables / state machines** (array of function pointers indexed by command/state).
- **Tools for pointer bugs:** Valgrind (leaks, invalid reads/writes), AddressSanitizer (`-fsanitize=address`), gdb.

### C.3 Arrays, strings and dynamic memory

- **Indexing starts at 0 and C does NO bounds checking**: out-of-bounds access is undefined behaviour. **Partial initialization zero-fills the rest** (`int a[5] = {1};` → 1,0,0,0,0). **Designated initializers (C99):** `int a[5] = {[2] = 7};`, `struct P p = {.y = 2, .x = 1};`. **Variable-length arrays (VLA, C99):** `int a[n];` on the stack (optional in C11; risky for large n).
- **Strings:** a `char` array terminated by `'\0'`. `'a'` is a char constant (type `int` in C!) while `"a"` is a 2-byte string (`'a','\0'`). `char s[] = "hi"` is a modifiable array; `char *s = "hi"` points to a read-only literal (modifying it is UB). `sizeof("hi") == 3`, `strlen("hi") == 2`.
- **Pitfalls:** `strcpy` into a too-small buffer = buffer overflow; **`strncpy` may not null-terminate** (when the source is ≥ n); prefer `snprintf`/`strlcpy`. Use `memmove` (overlap-safe) instead of `memcpy` when regions overlap.
- **Dynamic memory:** `malloc` (uninitialized), `calloc` (zeroed, n × size, overflow-checked), `realloc` (may move the block; see G.2), `free`. **Freeing a non-heap or interior pointer = UB**; double free = UB; `free(NULL)` is a no-op. Always check for NULL. Memory leak = losing the last pointer to an allocation.
- **Self-referential struct:** `struct Node { int data; struct Node *next; };` (contains a pointer to its own type; it can't contain itself by value).
- The stack grows downward and the heap **upward** on most systems.

### C.4 Structs, unions, preprocessor and misc

- **Structs:** assignment does a **shallow memberwise copy** (pointers are copied, not what they point to). You **can't compare structs with `==`**, and `memcmp` is unreliable because padding bytes are indeterminate: compare member by member. Nested structs and designated init (C99) are allowed. **Reordering members (largest first) reduces padding.**
- **Bit-fields:** `struct { unsigned int ready : 1; unsigned int mode : 3; } flags;` pack fields into specified **bit widths** (registers, protocol headers); **a bit-field's address can't be taken**, and layout/order is implementation-defined.
- **Unions:** all members share the same memory; size = largest member (+ padding); used for variant types, type punning, and saving memory in embedded code.
- **enum:** named integer constants (start at 0, increment by 1 unless set); scope is the **enclosing scope** in C.
- **typedef vs #define:** `typedef char* PTR; PTR a, b;` makes both pointers; `#define PTR char*` → `char* a, b;` makes only `a` a pointer.
- **Preprocessor:** `#include`, `#define`, conditional compilation (`#if`, `#ifdef`, `#ifndef`, `#elif`, `#endif`: include guards), `#undef`, `#pragma`, `#error`. **Stringize `#`:** `#define STR(x) #x` → `STR(hello)` = `"hello"`. **Token pasting `##`:** `#define CAT(a,b) a##b` → `CAT(var,1)` = `var1`. **Multi-line macros:** end lines with `\`, wrap statements in `do { ... } while (0)` so they behave like one statement after `if`. Predefined: `__FILE__`, `__LINE__`, `__DATE__`, `__func__`. A macro definition has **no semicolon**.
- **Recursion:** **needs a base case; each call adds a stack frame** (deep recursion → stack overflow). `main` **can be called recursively in C but not in C++**.
- **Keywords:** C has 32 classic keywords (auto, break, case, char, const, continue, default, do, double, else, enum, extern, float, for, goto, if, int, long, register, return, short, signed, sizeof, static, struct, switch, typedef, union, unsigned, void, volatile, while) + C99/C11 additions (`inline`, `restrict`, `_Bool`, ...). **`main`, `printf` are not keywords.** `sizeof` is an operator, evaluated at compile time (except for VLAs).
- **Program termination:** `return` from main ≈ `exit()` which **flushes stdio buffers** and runs `atexit` handlers; **`_exit()`/`abort()` may not flush** (output can be lost).
- **Classic infinite loop:** `for (size_t i = n-1; i >= 0; i--)` never ends because `size_t` is unsigned (i ≥ 0 is always true; 0 − 1 wraps to a huge value).
- **File handling (brief):** `FILE *fp = fopen("a.txt", "r");` modes: `"r"` read (file must exist), `"w"` write (truncate/create), **`"a"` appends**, `"r+"`/`"w+"`/`"a+"` read+write, add `"b"` for binary. Functions: `fprintf/fscanf`, `fgets/fputs`, `fgetc/fputc`, `fread/fwrite`, `fseek/ftell/rewind`, `fclose`. **`feof` becomes true only after a read fails**, so `while (!feof(fp))` loops once too often; loop on the read function's return value instead.

### C.5 Sizes and values cheat sheet (64-bit Linux, LP64)

| Type | Size | Range / note |
|---|---|---|
| char | 1 | −128..127 (signed) or 0..255 |
| short | 2 | −32768..32767 |
| int | 4 | −2³¹..2³¹−1 (≈ ±2.1 × 10⁹) |
| long | 8 | (4 on Windows) |
| long long | 8 | ≈ ±9.2 × 10¹⁸ |
| float | 4 | ~7 significant digits |
| double | 8 | ~15–16 significant digits |
| pointer | 8 | any data pointer |
| `sizeof('a')` | 4 in C, 1 in C++ | char literals are int in C |
