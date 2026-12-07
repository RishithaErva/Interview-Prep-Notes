[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Java and Python Specifics.pdf](<Java and Python Specifics.pdf>)

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Java and Python Specifics

*MathWorks ("Java: garbage collector, reflection, interning, string pool; Python knowledge"), Oracle, SAP (Java stack, Spring) and Apple (Core Java: `Object` methods, SCP) test the language itself when it's on your resume. OOP concepts common to all languages are in the OOP notes; here are the **language-specific** parts.*

## D.1 Java

### The platform

- **JDK** (compiler `javac`, tools) ⊃ **JRE** (libraries + JVM) ⊃ **JVM** (runs bytecode). Flow: `.java` → `javac` → **bytecode `.class`** → **class loader** → **JVM (interpreter + JIT compiler)** → machine code. "Write once, run anywhere" because bytecode is platform-independent and each OS has its own JVM. **JIT** compiles hot methods to native code at runtime (profile-guided inlining, escape analysis).
- **Class loading:** bootstrap → platform → application loaders with **parent delegation** (a loader first asks its parent), steps: load → link (verify, prepare, resolve) → initialize (static initializers).

### Memory model and garbage collection (MathWorks asked)

- **Runtime areas: Heap** (all objects; shared; **generational**: **Young** = Eden + Survivor S0/S1, **Old/Tenured**), **Stack** (per thread: frames with locals and references), **Metaspace** (class metadata; native memory), **PC register**, native method stack.
- **GC:** reclaims **unreachable** objects (not reachable from **GC roots**: stack locals, static fields, JNI refs). Algorithm basics: **mark → sweep → compact**; **copying** for the young generation. Most objects die young: a **minor GC** copies survivors between S0/S1 and **promotes** long-lived ones to Old after an age threshold; a **major/full GC** collects Old (expensive, stop-the-world pauses). **Collectors:** Serial, Parallel (throughput), **G1** (default; region-based, predictable pauses), **ZGC/Shenandoah** (very low pause, concurrent). `System.gc()` is only a hint; `finalize()` is deprecated (use `try-with-resources` / `Cleaner`). **Reference types:** strong, **soft** (cleared under memory pressure: caches), **weak** (cleared at next GC: `WeakHashMap`), **phantom**.
- **Memory leaks in Java:** objects still *reachable* but no longer needed (static collections, listeners never removed, caches without eviction, ThreadLocals). `OutOfMemoryError` types: heap space, metaspace, GC overhead.

### Strings, wrappers, equality (Apple, Oracle, MathWorks)

```cpp
String a = "hi", b = "hi", c = new String("hi");
a == b;            // true : both refer to the same literal in the STRING CONSTANT POOL
a == c;            // false: `new` creates a separate heap object
a.equals(c);       // true : content equality
a == c.intern();   // true : intern() returns the pooled instance

Integer x = 127, y = 127; x == y;      // true  (Integer cache: -128..127)
Integer p = 128, q = 128; p == q;      // false (different objects); use
```

- **String is immutable** (security, thread safety, hash caching, pool). `StringBuilder` (mutable, not thread-safe, fastest), `StringBuffer` (synchronized). `s += x` in a loop is O(n²): use a builder.
- **Autoboxing/unboxing** converts between primitives and wrappers (can throw `NullPointerException`, costs allocations).
- **`equals` / `hashCode` contract:** equal objects ⇒ equal hash codes; override both together (and `toString`).
- **Java is pass-by-value** (the reference is copied): reassigning a parameter doesn't affect the caller, but mutating the object does.

### Language features that get tested

- **`final`** variable/method/class; **`static`** (class-level; static blocks run once at class load); **initialization order:** static init (parent then child) → instance init blocks/field initializers → constructor (parent first).
- **Exceptions: checked** (`IOException`: must be caught/declared) vs **unchecked** (`RuntimeException`, `Error`). `try/catch/finally`: `finally` runs even after `return` (a `return` in `finally` overrides); **try-with-resources** auto-closes `AutoCloseable`. Custom exceptions; **never swallow exceptions**.
- **Generics:** compile-time type safety; **type erasure** (generic types are erased to `Object` /bounds at runtime, so no `new T()`, no primitives as type arguments, `List<String>` and `List<Integer>` share one class at runtime); **wildcards:** `? extends T` (producer: read-only) and `? super T` (consumer) — **PECS**.
- **Interfaces:** `default`, `static` and `private` methods (Java 8/9); **functional interface** (one abstract method: `Runnable`, `Comparator`, `Function`, `Predicate`) + **lambdas** + **method references**; **records** (immutable data carriers, Java 16), **sealed classes**, **enums** (can have fields/methods), **annotations**, **var** (type inference).
- **Reflection:** inspect/modify classes, methods and fields at runtime (`Class.forName`, `getDeclaredMethods`, `Method.invoke`, `setAccessible`): used by frameworks (Spring, JUnit, serializers); slower and breaks encapsulation. **Serialization** (`Serializable`, `transient`, `serialVersionUID`).
- **Streams (Java 8):** declarative pipelines: `list.stream().filter(x -> x > 0).map(x -> x * 2).collect(Collectors.toList())`; lazy intermediate ops, terminal ops, `parallelStream` (careful), `Optional` to avoid nulls.

### Collections (very commonly asked)

| Class | Internals and complexity |
|---|---|
| ArrayList | Resizable array; get O(1), add amortized O(1), insert/remove middle O(n) |
| LinkedList | Doubly linked list (also a Deque ); get O(n), add/remove at ends O(1) |
| HashMap | Array of buckets; index = (n-1) & hash(key) ; collisions chained; a bucket with ≥ 8 entries becomes a red-black tree (Java 8) → worst case O(log n); load factor 0.75 → resize by doubling and rehash; one null key allowed; not thread-safe |
| LinkedHashMap | HashMap + linked list: insertion/access order (an LRU cache with removeEldestEntry ) |
| TreeMap/TreeSet | Red-black tree: sorted, O(log n), floor/ceiling/subMap |
| HashSet | Backed by a HashMap |
| PriorityQueue | Binary min-heap; offer/poll O(log n) |
| ConcurrentHashMap | Thread-safe (CAS + fine-grained locking per bin); no null keys/values |
| Hashtable , Vector | Legacy synchronized |

- **Fail-fast iterators** throw `ConcurrentModificationException` if the collection changes during iteration (use `Iterator.remove()`). `Comparable` (natural order, `compareTo`) vs `Comparator` (external order). `Arrays.asList` is fixed-size; `List.of` is immutable. `Collections.sort` / `List.sort` use **TimSort** (stable, O(n log n)).

### Concurrency in Java

- Create threads with `Thread` / `Runnable`, **`ExecutorService`** (thread pools: fixed, cached, scheduled), `Callable` + `Future`, **`CompletableFuture`** (async pipelines). **Java 21 virtual threads** make blocking I/O cheap.
- **`synchronized`** (method or block; **monitor lock**; reentrant; also provides visibility), **`volatile`** (visibility + ordering, **not atomicity**), **`wait/notify/notifyAll`** (on the monitor; call inside `synchronized`, check the condition in a `while` loop), **`ReentrantLock`** (tryLock, fairness, `Condition`), `ReadWriteLock`, **atomic classes** (`AtomicInteger`: lock-free via **CAS**), `ConcurrentHashMap`, `BlockingQueue` (producer–consumer), `CountDownLatch`, `Semaphore`, `CyclicBarrier`. **Java Memory Model:** the *happens-before* relation defines visibility (a `volatile` write happens-before subsequent reads; unlock before lock; thread start/join). **Deadlock** conditions as in the OS notes; `jstack` shows it. **Double-checked locking** needs `volatile` (OOP notes Unit 12.1).
- **Daemon vs user threads;** thread states (NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED); `Thread.interrupt()`.

### Java vs C++ (compare table)

|  | Java | C++ |
|---|---|---|
| Memory | Garbage collected, no pointers | Manual/RAII, pointers |
| Compilation | Bytecode + JIT | Native machine code |
| Multiple inheritance | Interfaces only | Yes (classes) |
| Operator overloading | No (except + for strings) | Yes |
| Templates/generics | Generics with type erasure | Templates (compile-time instantiation) |
| Virtual methods | All instance methods virtual by default | Opt-in with virtual |
| Undefined behaviour | Largely avoided (bounds checks, exceptions) | Common |
| Performance/footprint | JIT is fast, GC pauses, larger footprint | Fastest, deterministic |

### Java output-prediction traps

```java
System.out.println(1 + 2 + "3");    // "33"   (left to right: 3 then "3")
System.out.println("1" + 2 + 3);    // "123"
System.out.println(0.1 + 0.2 == 0.3); // false (floating point)
char c = 'a'; c++; System.out.println(c);  // b
int i = 5; i = i++ + ++i;          // 5 + 7 = 12
static int f() { try { return 1; } finally { System.out.println("F"); } }
// prints F, returns 1
obj.m(null);  // with overloads m(Object) and m(String): the MOST SPECIFIC applies -> m(String)
```

- **Static methods are hidden, not overridden; fields aren't polymorphic** (OOP notes Unit 10). A constructor can't be overridden. `super()` / `this()` must be the first statement. `==` on objects compares references. Integer overflow wraps silently. `char + int` is `int`.
- **Spring/Spring Boot basics (SAP/Oracle teams): IoC container** creates and wires beans; **dependency injection** (constructor injection preferred); annotations

```
@Component/@Service/@Repository/@RestController/@Autowired/@Transactional
```

; REST controllers (`@GetMapping`); JPA/Hibernate ORM (entities, lazy loading, the **N+1 problem**); profiles/config; **Maven/Gradle** builds; JUnit/Mockito testing.

## D.2 Python

### Core model

- **Interpreted, dynamically typed, garbage-collected**; the reference implementation **CPython** compiles source to **bytecode** run by a VM. **Everything is an object**; variables are **names bound to objects** (references).
- **Mutable** (`list`, `dict`, `set`, user objects) vs **immutable** (`int`, `float`, `str`, `tuple`, `frozenset`, `bytes`). `is` compares **identity**, `==` compares **value**. Small integers (-5..256) and some strings are cached, so `a is b` can be surprisingly True; never use `is` for value comparison (only for `None`).

```python
def add(item, bucket=[]):     # TRAP: the default list is created ONCE at function definition and shared by all calls
    bucket.append(item); return bucket
add(1); add(2)                # [1, 2]  (use bucket=None and create inside)

a = [1, 2, [3]]; b = a.copy(); b[2].append(4); a   # [1, 2, [3, 4]] : shallow copy shares inner objects
import copy; c = copy.deepcopy(a)                  # independent copy
funcs = [lambda: i for i in range(3)]; [f() for f in funcs]   # [2, 2, 2] :
```

### Data structures and complexity

| Structure | Notes / complexity |
|---|---|
| list | Dynamic array: index O(1), append amortized O(1), insert(0, x) / pop(0) O(n), x in list O(n), sort O(n log n) (Timsort, stable) |
| tuple | Immutable, hashable (if its items are), lighter than lists |
| dict | Hash table, average O(1); insertion-ordered since 3.7; keys must be hashable |
| set | Hash set, O(1) membership; union ` |
| collections.deque | O(1) at both ends (use for queues; list.pop(0) is O(n)) |
| heapq | Min-heap on a list ( heappush/heappop ; for a max-heap push negatives) |
| Counter , defaultdict , OrderedDict , namedtuple | Convenience containers |
| bisect | Binary search on sorted lists |

- **Comprehensions:** `[x*x for x in nums if x % 2 == 0]`, dict/set comprehensions; **slicing** `a[::-1]`, `a[1:-1]`; **unpacking** `a, *rest = items`; `enumerate`, `zip`, `sorted(key=..., reverse=True)`, `any/all`, `itertools` (`permutations`, `combinations`, `product`, `accumulate`), `functools` (`lru_cache`, `reduce`).

### Functions, generators, decorators, context managers

```cpp
def gen(n):                      # GENERATOR: lazy, remembers state, O(1) memory
    for i in range(n): yield i * i
sum(x for x in gen(10**6))       # generator expression

def timer(fn):                   # DECORATOR: a function that wraps another function
    import time, functools
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        t = time.perf_counter(); r = fn(*args, **kwargs);
print(time.perf_counter() - t); return r
    return wrapper
@timer
def work(): ...
```

`*args` (positional tuple) and `**kwargs` (keyword dict); closures capture variables by reference; `lambda` for small anonymous functions; first-class functions.

### OOP in Python

- `class A: def __init__(self, x): self.x = x` (constructor), `self` explicit. **Dunder methods:** `__str__` (user-friendly), `__repr__` (developer/debug), `__eq__`, `__lt__`, `__len__`, `__getitem__`, `__iter__/__next__`, `__enter__/__exit__`, `__call__`. **Inheritance:** `class B(A): super().__init__(x)`; **multiple inheritance** resolved by **MRO (C3 linearization)** (`B.__mro__`), which solves the diamond problem predictably.
- `@property` (computed attributes/getters-setters), `@staticmethod` (no `self`), `@classmethod` (receives `cls`: alternative constructors), `abc.ABC` + `@abstractmethod` (abstract classes). **Duck typing:** "if it walks like a duck...": no interfaces needed. Naming `_protected`, `__private` (name-mangled) are conventions, not enforcement. `@dataclass` generates boilerplate. Everything is public by default; no method overloading (use default args/ `*args`), operator overloading via dunders.

### The GIL, concurrency and memory (MathWorks, Meltwater)

- **GIL (Global Interpreter Lock):** in CPython only **one thread executes Python bytecode at a time**, which protects the interpreter's reference counts. **Effect:** threads don't speed up **CPU-bound** code, but they work well for **I/O-bound** code (the GIL is released while waiting). For CPU-bound parallelism use **`multiprocessing`** (separate processes), native extensions (NumPy releases the GIL), or Cython/Numba; for high-concurrency I/O use **`asyncio`** (`async/await`, event loop) or thread pools. Python 3.13 has an optional free-threaded build.
- **Memory management: reference counting** (an object is freed when its count hits 0) plus a **cyclic garbage collector** for reference cycles; `gc` module; `__slots__` reduces per-object memory; `weakref`.
- **Performance tips:** use built-ins and comprehensions, avoid string `+=` in loops (`''.join`), local variable lookups, `set` / `dict` for membership, `lru_cache`, vectorize with NumPy, profile with `cProfile`.

### Python for ML/data (quick reference)

- **NumPy:** `ndarray`, **vectorization** (no Python loops), **broadcasting** (shapes align from the right; dimensions of size 1 stretch), slicing/views vs copies, `axis` arguments (`a.sum(axis=0)` sums down columns), `np.dot/@`, boolean masks.
- **pandas:** `DataFrame/Series`, `df[df.col > 5]`, `groupby().agg()`, `merge/join`, `pivot_table`, `apply`, handling NaN (`dropna/fillna`), `read_csv`.
- **PyTorch:** tensors (GPU `.to(device)`), **autograd** (`requires_grad`, `loss.backward()` computes gradients), `nn.Module` (define `__init__` layers + `forward`), the **training loop:** `optimizer.zero_grad(); loss = criterion(model(x), y); loss.backward(); optimizer.step()`; `model.train()` vs `model.eval()` + `torch.no_grad()`.

### Python quick Q&A

- **Difference between list and tuple?** Mutable vs immutable; tuples are hashable (dict keys) and slightly faster.
- **How does a dict work?** Hash table with open addressing; keys hashed; average O(1); resizes; ordered by insertion.
- **Deep vs shallow copy?** Shallow copies the container only; deep copies nested objects recursively.
- **What are decorators / generators / iterators?** See above (wrappers; lazy producers with `yield`; objects with `__iter__` / `__next__`).
- **`__str__` vs `__repr__` ?** Readable vs unambiguous (debug) representation.
- **What is the GIL and how to bypass it?** See above.
- **`is` vs `==` ?** Identity vs equality.
- **`*args` and `**kwargs` ?** Variable positional and keyword arguments.
- **How do you manage dependencies?** Virtual environments (`venv`), `pip`, `requirements.txt`, `poetry` / `conda`.
- **Python vs C++ for DSA?** Python is shorter to write but slower (watch time limits; recursion limit 1000: `sys.setrecursionlimit`); use `collections.deque` and `heapq`.

---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 JVM architecture (Oracle, Mathworks)

```
 Student.java --javac--> Student.class (bytecode)
                              |
 +---------------------------- JVM ----------------------------------+
 | Class Loader subsystem: Bootstrap -> Platform -> Application       |
 |   load -> link (verify, prepare, resolve) -> initialize (static{}) |
 +--------------------------------------------------------------------+
 | Runtime data areas                                                 |
 |  Method Area / Metaspace: class metadata, static vars, constants   |  shared
 |  HEAP: objects + arrays  [ Young: Eden | S0 | S1 ] [ Old/Tenured ]  |  shared, GC'd
 |        String Constant Pool lives in the heap (Java 7+)            |
 |  per thread: JVM STACK (frames: locals, operand stack), PC register,|
 |              native method stack                                   |
 +--------------------------------------------------------------------+
 | Execution engine: Interpreter + JIT compiler (hot code -> native)  |
 |                   + Garbage Collector                              |
 +--------------------------------------------------------------------+
 | JNI -> native libraries                                            |
```
**Garbage collection:** objects unreachable from GC roots (stack references, statics, JNI refs) are collected. **Generational hypothesis:** most objects die young → minor GC on Eden (copying survivors to S0/S1), objects surviving several cycles are promoted to Old → major/full GC (mark-sweep-compact). Collectors: Serial, Parallel, **G1** (default, region-based, pause targets), ZGC/Shenandoah (sub-ms pauses). `System.gc()` is only a hint; `finalize()` is deprecated (use try-with-resources/Cleaner).

### V.2 String constant pool and interning (Ashish, Qualcomm)

```
 String a = "hi";            heap
 String b = "hi";            +---------------- String pool ----+
 String c = new String("hi");|   "hi"  <---- a, b               |
 String d = c.intern();      +---------------------------------+
                             "hi" (separate object) <---- c
 a == b  -> true   (same pooled object)        a == c -> false   d == a -> true (intern returns pooled)
 a.equals(c) -> true  (content comparison: always use equals for strings)
```
Strings are **immutable** (safe to share in the pool, thread-safe, cacheable hashCode, secure as map keys/class names). Use `StringBuilder` for repeated concatenation.

### V.3 HashMap internals

```
 table (array of buckets, default 16, load factor 0.75 -> resize ×2 at 12 entries)
 index = (hash ^ (hash >>> 16)) & (n - 1)
 [0] -> null
 [1] -> Node(k1) -> Node(k9)            chain; when a bucket has > 8 nodes (and table ≥ 64)
 [2] -> TreeNode (red-black tree)       it becomes a red-black tree: worst case O(log n)
 put: hash -> bucket -> equals() to find existing key -> replace or append
```
**equals/hashCode contract:** equal objects must have equal hash codes (otherwise lookups fail). `HashMap` allows one null key, not thread-safe; `Hashtable` synchronized (legacy); `ConcurrentHashMap` (fine-grained locking/CAS); `LinkedHashMap` keeps insertion/access order (easy LRU with `removeEldestEntry`); `TreeMap` sorted (red-black tree).

### V.4 JavaScript event loop and Node.js architecture (Mathworks, Aryan)

```
  Call stack (single thread runs JS)          Web APIs / libuv thread pool (C++)
  ┌───────────────┐   setTimeout, fs.read,    ┌──────────────────────────────┐
  │ main()        │ ─ fetch, crypto ─────────>│ timers, OS async I/O (epoll), │
  └───────────────┘                           │ thread pool (fs, dns, zlib)   │
         ^                                    └──────────────┬───────────────┘
         │ when the stack is EMPTY:                          │ callback ready
         │ 1. run ALL microtasks (Promise.then, queueMicrotask, process.nextTick first in Node)
         │ 2. take ONE macrotask (timers -> I/O callbacks -> setImmediate -> close) and run it
         └──────────────── Event loop ───────────────────────┘
```
**Is JavaScript single-threaded?** The JS execution (one call stack per realm) is single-threaded, so no data races on JS objects; but the runtime is multi-threaded underneath (libuv thread pool, OS async I/O, browser threads), and true parallelism is available through **Web Workers / worker_threads**. Node.js is great for I/O-bound concurrent servers (non-blocking I/O), poor for CPU-heavy work on the main thread (it blocks the loop).
```js
console.log('A'); setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C')); console.log('D');
// A D C B   (sync first, then microtasks, then the timer macrotask)
```

### V.5 Python object model and the GIL

```
 a = [1, 2]        names are references to objects; objects carry type + refcount
 b = a             a ──┐
                   b ──┴──> list object [1, 2]  (refcount 2)   b.append(3) changes "a" too
 Memory: reference counting (immediate free at 0) + cyclic garbage collector (generations 0/1/2)
 GIL: only one thread executes Python bytecode at a time in CPython ->
      threads help I/O-bound work (GIL released during I/O); CPU-bound -> multiprocessing,
      C extensions/NumPy (release the GIL), or the free-threaded CPython 3.13+ build
```

## ➕ Gaps Filled: Seniors' Questions

- **Print object properties with `System.out.println(s)` (Ashish, Apple):** override `toString()` in `Student`:
```java
@Override
public String toString() { return "Student{rollNumber=" + rollNumber + ", name='" + name + "'}"; }
```
`println` calls `String.valueOf(obj)` → `obj.toString()`; the default `Object.toString()` returns `ClassName@hexHashCode`.
- **Object class methods:** `toString()`, `equals()`, `hashCode()`, `getClass()`, `clone()` (protected; needs `Cloneable`), `finalize()` (deprecated), `wait()`, `notify()`, `notifyAll()` (monitor methods for thread coordination).
- **Reflection (Qualcomm):** inspecting/modifying classes, methods and fields at runtime (`Class.forName`, `getDeclaredMethods`, `setAccessible`), used by frameworks (Spring DI, JUnit, ORMs, serializers); costs: slower, breaks encapsulation, less compile-time safety.
- **Immutability in Java:** `final` class, `private final` fields, no setters, defensive copies of mutable fields; examples `String`, wrapper classes, `List.of(...)`.
- **Python lists vs tuples vs dicts (Qualcomm GenAI):** list = mutable dynamic array (O(1) amortized append, O(n) insert at front); tuple = immutable (hashable if elements are → dict keys, slightly faster, fixed records); dict = hash table, insertion-ordered (3.7+), O(1) average get/set; set = hash set. `is` (identity) vs `==` (equality); mutable default argument trap `def f(x=[])`.
- **Linked list class in Python with a constructor taking a list + reverse (Mathworks):**
```python
class Node:
    def __init__(self, val, nxt=None):
        self.val, self.next = val, nxt

class LinkedList:
    def __init__(self, values=None):
        self.head = None
        for v in reversed(values or []):     # build by prepending: O(n)
            self.head = Node(v, self.head)

    def reverse(self):                       # iterative, O(n) time, O(1) space
        prev, cur = None, self.head
        while cur:
            cur.next, prev, cur = prev, cur, cur.next
        self.head = prev

    def reverse_recursive(self):
        def rec(node):
            if node is None or node.next is None:
                return node
            new_head = rec(node.next)
            node.next.next = node
            node.next = None
            return new_head
        self.head = rec(self.head)

    def __iter__(self):
        cur = self.head
        while cur:
            yield cur.val
            cur = cur.next

    def __repr__(self):
        return " -> ".join(map(str, self)) or "empty"
```
- **Graph class with labelled relations (Meltwater):**
```python
from collections import defaultdict
class Graph:
    def __init__(self):
        self.adj = defaultdict(dict)          # node -> {neighbor: relation}
    def add_node(self, u):
        self.adj[u]                           # touching creates the entry
    def add_edge(self, u, v, relation):       # g.add_edge(1, 2, "knows")
        self.adj[u][v] = relation; self.adj[v]
    def remove_edge(self, u, v):
        self.adj[u].pop(v, None)
    def remove_node(self, u):
        self.adj.pop(u, None)
        for nbrs in self.adj.values():
            nbrs.pop(u, None)
    def neighbors(self, u, relation=None):
        return [v for v, r in self.adj[u].items() if relation is None or r == relation]
```
