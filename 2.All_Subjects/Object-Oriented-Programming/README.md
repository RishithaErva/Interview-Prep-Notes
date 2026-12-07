[⬅ Back to all notes](../../README.md)

> 📄 PDF versions: [Object-Oriented Programming - Complete Interview Notes.pdf](<Object-Oriented Programming - Complete Interview Notes.pdf>) · [OOPS_Cpp_Curated_Notes.pdf](<OOPS_Cpp_Curated_Notes.pdf>) (Part 2 below)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Object-Oriented Programming: Complete Interview Notes

*From zero to advanced, taught the way a semester course would. Examples are mainly in **C++** (Qualcomm, NVIDIA and MathWorks test it heavily), with **Java** differences noted where interviewers ask them.*

**How to use these notes:** read the units in order. Each concept has the intuition, the formal definition, code with output, and a **"Say it in the interview"** line. Practise the **output-prediction** questions: MathWorks, Qualcomm and Oracle love them.

### Table of Contents

1. Programming paradigms and why OOP
2. Classes and objects (access, `this`, static, const)
3. Constructors and destructors (copy, move, deep vs shallow, Rule of 3/5/0)
4. Encapsulation
5. Abstraction
6. Inheritance (types, access modes, diamond problem)
7. Polymorphism (overloading, operator overloading, virtual functions, vtable)
8. Abstract classes vs interfaces, `friend`, `static` / `const` / `mutable` recap
9. Memory topics: references vs pointers, `new` / `delete`, smart pointers, RAII, move semantics
10. Java-specific topics
11. SOLID principles
12. Design patterns (Singleton, Factory, Observer, Strategy, Decorator, Builder, Adapter)
13. Low-level design (class diagrams, common LLD problems)
14. Rapid-fire cheat sheet

## UNIT 1: Programming Paradigms and Why OOP

### 1.1 Procedural programming (C)

Program = **functions + data**, kept separate. Data is usually global or passed around.

```cpp
struct Account { int id; double balance; };
void deposit(struct Account *a, double amt) { a->balance += amt; }
```

**Problems as programs grow:** any function can modify any data (accidentally breaking it), no natural way to model real-world things, hard to reuse and maintain, and changing a data structure forces you to change many functions.

### 1.2 Object-Oriented Programming

Program = **objects** that bundle **data (attributes/fields)** and **behavior (methods/functions)** together and interact by sending messages (calling methods).

```cpp
class Account {
private:
    double balance;                  // data hidden inside
public:
    void deposit(double amt) { if (amt > 0) balance += amt; }   // controlled access
    double getBalance() const { return balance; }
};
```

**Why OOP?**

1. **Modularity:** code split into self-contained classes.
2. **Reusability:** inheritance and composition.
3. **Maintainability:** change the internals without breaking users.
4. **Security:** data hiding.
5. **Models the real world** naturally.

**Say it in the interview:** *"OOP organizes software around objects that combine data and behavior. Its four pillars are encapsulation, abstraction, inheritance and polymorphism."*

### 1.3 The Four Pillars at a glance

| Pillar | One-line meaning | Real-world example |
|---|---|---|
| Encapsulation | Bundle data + methods, and hide internals behind a controlled interface | A capsule (medicine): you swallow it without touching the contents. ATM: you press buttons, not touch cash. |
| Abstraction | Show only what an object does, hide how | Car pedal: you press the accelerator; you don't manage fuel injection |
| Inheritance | A new class acquires properties of an existing one (is-a) | Dog is an Animal |
| Polymorphism | One interface, many forms; the same call behaves differently based on the object | speak() on Dog vs Cat |

### 1.4 Class vs Object

- **Class:** a blueprint/template that defines the data and behavior. Takes **no memory** for data members itself (the definition is just a type).
- **Object (instance):** a real entity created from a class. Takes **memory**.

```cpp
class Car { public: string brand; void drive() { cout << brand << "
driving\n"; } };

Car c1;            // object on the STACK
Car* c2 = new Car; // object on the HEAP (pointer on stack)
c1.brand = "BMW"; c1.drive();
c2->brand = "Audi"; c2->drive();
```

#### How big is an object? ( sizeof questions)

- Each object has its own copy of **non-static data members**. **Member functions are shared** (stored once in the code segment).
- **Padding/alignment:** the compiler adds padding so members are aligned.

```
class A { char c; int i; };      // sizeof = 8  (c + 3 padding + i)
class B { int i; char c; };      // sizeof = 8  (i + c + 3 tail padding)
class C { char a; char b; int i;}; // sizeof = 8
class E { };                     // sizeof = 1  (empty class: needs a unique address)
class V { virtual void f(); };   // sizeof = 8 on 64-bit (hidden vptr)
```

- **Static members are not part of the object's size.**

### 1.5 struct vs class in C++

The **only** difference: default access. `struct` members and inheritance are **public** by default; `class` is **private** by default. (In C, a struct cannot contain functions.)

## UNIT 2: Classes and Objects in Depth

### 2.1 Access Specifiers

| Specifier | Accessible from |
|---|---|
| public | Anywhere |
| protected | The class itself, derived classes (and friends) |
| private | Only the class itself (and friends) |

```cpp
class P {
    int a;          // private by default
protected:
    int b;
public:
    int c;
};
int main() { P p; p.c = 1;  /* p.a = 1; p.b = 1;  -> compile errors */ }
```

**Note:** access control is a **compile-time** feature. It's about the *name*, not memory protection (a determined programmer can still hack at the bytes).

### 2.2 The this Pointer

Every non-static member function gets a hidden pointer parameter `this` that points to the object it was called on.

```cpp
class Counter {
    int n;
public:
    Counter(int n) { this->n = n; }       // disambiguate param vs member
    Counter& inc() { n++; return *this; } // enables chaining
};
Counter c(0);
c.inc().inc().inc();   // method chaining
```

- `this` is a **pointer**, with type `Counter* const` in a normal method and `const Counter* const` in a `const` method.
- Static member functions have **no `this`** .
- A member function can legally delete `this` (`delete this;`) only if the object was heap-allocated and you never touch it again.

### 2.3 Static Members

**Static data member:** *one copy shared by all objects* of the class. Lives in the data segment (not in objects). It must be **defined outside the class** (pre-C++17 / unless `inline`).

**Static member function:** belongs to the class, can be called without an object (`Class::f()`), can access **only static members** (no `this`).

```cpp
class Student {
    static int count;          // declaration
public:
    Student()  { count++; }
    ~Student() { count--; }
    static int getCount() { return count; }
};
int Student::count = 0;        // definition (mandatory)

int main() {
    Student a, b;
    cout << Student::getCount();   // 2
```

Static functions cannot be `virtual` and cannot be `const` -qualified (they have no object).

### 2.4 const Everywhere

```cpp
class Point {
    int x, y;
public:
    int getX() const { return x; }      // const member function: cannot modify members
    void setX(int v) { x = v; }
};
const Point p;           // const object: can call ONLY const methods
```

| Declaration | Meaning |
|---|---|
| const int *p or int const *p | pointer to const int: can't change *p , can change p |
| int *const p | const pointer to int: can't change p , can change *p |
| const int *const p | neither can change |
| void f() const | method doesn't modify the object |

Read pointer declarations **right to left**: `int *const p` = "p is a const pointer to int".

**`mutable`:** a member that *can* be modified even in a `const` method (e.g., a cache or a mutex counter).

### 2.5 Inline Functions

Member functions defined inside the class body are implicitly `inline`: a *request* to the compiler to substitute the body at the call site. It saves call overhead but increases code size (code bloat). The compiler may ignore it.

### 2.6 Nested and Local Classes, Namespaces

- **Nested class:** a class declared within another; has access to the outer class's *static* names only (it needs an object for non-static).
- **Namespace:** a scope to avoid name clashes. `using namespace std;` imports everything, which is fine for small programs but **bad in headers** (name pollution).

## UNIT 3: Constructors and Destructors

### 3.1 Constructor

A special member function that **initializes an object** when it's created. Same name as the class, **no return type**, called automatically.

#### Types

```cpp
class Box {
    int w, h;
public:
    Box()               { w = h = 0; }          // 1. Default constructor (no args)
    Box(int w, int h)   { this->w = w; this->h = h; } // 2. Parameterized
    Box(const Box& o)   { w = o.w; h = o.h; }   // 3. Copy constructor
    Box(Box&& o) noexcept { w = o.w; h = o.h; } // 4. Move constructor (C++11)
};
```

**Default constructor rules:** if you write **no** constructor at all, the compiler generates a default one. The moment you write *any* constructor, the compiler **no longer generates** the default one.

#### Constructor Initializer List (VERY common question)

```cpp
class Student {
    const int id;          // const member
    int& ref;              // reference member
    string name;
public:
    Student(int i, int& r, string n) : id(i), ref(r), name(n) { }   // initializer list
};
```

**Why use it?**

1. **Required** for `const` members and **reference** members (they must be initialized at creation, not assigned later).
2. **Required** for members/base classes that have **no default constructor**.
3. **More efficient:** members are *constructed directly* with the value. If you assign in the body, the member is first default-constructed and then assigned (two steps).

**Order of initialization = order of declaration in the class**, *not* the order in the list. A classic bug:

```
class X { int a; int b; public: X(int v) : b(v), a(b) {} };  // a is initialized FIRST (garbage), then b
```

#### Delegating constructor (C++11)

```
Box() : Box(1, 1) { }   // calls the other constructor
```

`explicit`

Prevents implicit conversion via single-argument constructors.

```cpp
class S { public: explicit S(int n) {} };
// S s = 5;   // error with explicit; allowed without it
```

#### = default and = delete

```
Box() = default;                     // ask the compiler to generate it
Box(const Box&) = delete;            // forbid copying (e.g., unique ownership)
```

#### Private constructor

Used in the **Singleton** pattern (only the class can create instances) and for utility classes.

### 3.2 Order of Construction and Destruction

- **Construction:** base class → members (in declaration order) → derived class body.
- **Destruction:** exactly the **reverse**: derived body → members (reverse) → base.
- For local objects: constructed in order of declaration, destroyed in **reverse** order (LIFO).

```cpp
class A { public: A(){cout<<"A ";} ~A(){cout<<"~A ";} };
class B : public A { public: B(){cout<<"B ";} ~B(){cout<<"~B ";} };
int main() { B b; }        // Output: A B ~B ~A
```

### 3.3 Destructor

`~ClassName()`: called automatically when an object is destroyed (goes out of scope, `delete` d, or program ends). Releases resources (memory, file handles, locks).

- **No arguments, no return type → cannot be overloaded.** A class has exactly **one** destructor.
- Can be `virtual`. (Important! See Unit 7.)
- **If you don't write one,** the compiler generates one that destroys members, but it does **not** free raw memory your pointers point to (hence leaks).

**"Is it possible to overload a destructor?"** No. **"Can a constructor be overridden?"** No, constructors aren't inherited, so there is nothing to override. They can be *overloaded*. **"Can a constructor be virtual?"** No: virtual dispatch needs the vptr, and the vptr is set up *by* the constructor, so the object's type must be known at creation. (The idiom for "virtual constructor" is a **Factory/clone() method**.) **"Can a constructor be private?"** Yes (Singleton, factories).

**Calling `exit()` vs destructors:** `exit()` runs destructors of *static/global* objects but not of locals; `abort()` runs none.

### 3.4 Copy Constructor

Creates a new object as a copy of an existing one.

**When is it called?**

1. `Box b2(b1);` or `Box b2 = b1;` (initialization, *not* assignment).
2. Passing an object **by value** to a function.
3. Returning an object **by value** (often elided by the compiler: **RVO/copy elision**, mandatory in some cases in C++17).
4. Throwing/catching by value.

**Why must its parameter be a reference?** If it were pass-by-value (`Box(Box o)`), making the parameter would call the copy constructor, which makes a parameter, which calls... **infinite recursion**. So the signature is `Box(const Box&)`.

If you don't write one, the compiler generates a **member-wise (shallow) copy**.

#### Shallow Copy vs Deep Copy (VERY commonly asked)

```
class Str {
    char* data;
public:
    Str(const char* s) { data = new char[strlen(s)+1]; strcpy(data, s); }
    ~Str() { delete[] data; }
};
Str a("hello");
Str b = a;      // default copy => SHALLOW: b.data == a.data (same pointer!) // At scope end: both destructors delete[] the SAME memory => DOUBLE FREE => crash
SHALLOW COPY                      DEEP COPY
 a.data --\                        a.data --> [hello]
           +--> [hello]            b.data --> [hello]   (separate copy)
 b.data --/
```

**Deep copy** allocates new memory and copies the *contents*:

```cpp
Str(const Str& o) {
    data = new char[strlen(o.data)+1];
    strcpy(data, o.data);
}
```

It is needed whenever a class **owns a resource** (heap memory, file handle, socket).

### 3.5 Copy Assignment Operator

`b = a;` where **both objects already exist** (versus the copy constructor, which creates a *new* object).

```cpp
Str& operator=(const Str& o) {
    if (this == &o) return *this;     // self-assignment check!
    delete[] data;                    // free old resource
    data = new char[strlen(o.data)+1];
    strcpy(data, o.data);
    return *this;                     // enables a = b = c
}
```

Must: handle **self-assignment**, free old resources, deep copy, return `*this` by reference. (Modern approach: **copy-and-swap idiom**, which gives exception safety.)

```cpp
Str b = a;   // copy CONSTRUCTOR (new object)
Str c("x");
c = a;       // copy ASSIGNMENT (existing object)
```

### 3.6 Move Semantics (C++11)

**Problem:** copying a big vector just to throw away the original (a temporary) is wasteful. **Idea: steal** the resources of a temporary (an *rvalue*) instead of copying.

```cpp
Str(Str&& o) noexcept : data(o.data) {   // move constructor
    o.data = nullptr;                    // leave source valid but empty
}
Str& operator=(Str&& o) noexcept {       // move assignment
    if (this != &o) { delete[] data; data = o.data; o.data = nullptr; }
    return *this;
}
```

- **lvalue:** has a name and an address (`x`). **rvalue:** temporary (`x + 1`, function return values).
- `Str&&` binds to rvalues. `std::move(x)` just **casts** `x` to an rvalue so the move constructor is chosen (it doesn't move anything itself).
- Mark moves `noexcept` so containers like `vector` use them on reallocation.

**Move vs copy constructor:** copy duplicates (O(n)); move transfers ownership (O(1)) and leaves the source in a valid-but-unspecified (usually empty) state.

### 3.7 Rule of Three / Five / Zero

- **Rule of Three:** if a class needs a custom **destructor**, **copy constructor**, or **copy assignment**, it almost certainly needs **all three** (because it owns a resource).
- **Rule of Five:** C++11 adds the **move constructor** and **move assignment**.
- **Rule of Zero:** *prefer* designs where you write none of them: use `std::string`, `std::vector`, `std::unique_ptr` (RAII members) and let the compiler-generated versions do the right thing.

**Which functions does the compiler generate by default** ("what functions are made when a class is defined?"): default constructor (if no constructor declared), destructor, copy constructor, copy assignment, and (conditionally) move constructor and move assignment. The move operations are *not* generated if you declare a destructor, copy constructor or copy assignment.

### 3.8 Output-Prediction Practice (Constructors)

```cpp
class T {
public:
    T()           { cout << "D "; }
    T(const T&)   { cout << "C "; }
    T& operator=(const T&) { cout << "A "; return *this; }
    ~T()          { cout << "X "; }
};
void f(T t) {}
int main() {
    T a;        // D
    T b = a;    // C   (copy constructor, NOT assignment)
    T c;        // D
    c = a;      // A
    f(a);       // C X  (copy for parameter, destroyed after call)
}               // at end: X X X  (c, b, a)
// Output: D C D A C X X X X
```

*(Document continues: Unit 4 Encapsulation onward.)*

## UNIT 4: Encapsulation

### 4.1 Definition

**Encapsulation** means **bundling data and the methods that operate on it into a single unit (class), and restricting direct access to the data** so it can only be changed through a controlled public interface.

Two parts: (1) **bundling**, and (2) **data hiding** (making fields `private`).

```cpp
class BankAccount {
private:
    double balance;              // hidden
public:
    BankAccount(double b) : balance(b >= 0 ? b : 0) {}
    void deposit(double amt) {
        if (amt <= 0) throw invalid_argument("bad amount");
        balance += amt;
    }
    bool withdraw(double amt) {
        if (amt <= 0 || amt > balance) return false;   // rules enforced in ONE place
        balance -= amt;
        return true;
    }
    double getBalance() const { return balance; }      // read-only access
};
```

If `balance` were public, any code could write `acc.balance = -1000000;`. Encapsulation protects the **invariant** (balance ≥ 0).

### 4.2 Benefits

1. **Protects data integrity** (validation in setters).
2. **Flexibility:** you can change the internal representation without breaking users (store balance in cents instead of dollars; the interface stays the same).
3. **Maintainability and debugging:** one place to look when something modifies the data.
4. **Reduced coupling.**
5. **Read-only / write-only** fields through getters and setters.

### 4.3 Encapsulation vs Abstraction (frequently asked together)

|  | Encapsulation | Abstraction |
|---|---|---|
| Focus | How you protect and bundle data (implementation level) | What the user sees; hides complexity (design level) |
| Solves | Data protection problem | Complexity problem |
| Achieved by | Access specifiers ( private , protected ), classes | Abstract classes, interfaces, function headers |
| Example | A capsule holds the medicine inside | Pressing the car accelerator without knowing the engine |

**One-liner:** *Abstraction hides complexity by exposing only essentials; encapsulation hides data by wrapping it together with the code that manipulates it.* They work together: abstraction is the design idea, encapsulation is one mechanism to realize it.

## UNIT 5: Abstraction

### 5.1 Definition

**Abstraction** means **exposing only the essential features** of an object and **hiding the unnecessary implementation details**. The user sees *what* an object does, not *how*.

**Real-world:** you use `printf()` without knowing how it talks to the OS. You use a TV remote without knowing the electronics. `std::sort(v.begin(), v.end())`: you call it, you don't care whether it's introsort inside.

### 5.2 How to achieve abstraction in C++

1. **Classes with public interface / private implementation** (header file vs `.cpp` file).
2. **Abstract classes** (at least one pure virtual function).
3. **Interfaces** (a class with only pure virtual functions).

```cpp
class Shape {                          // abstraction: what every shape can do
public:
    virtual double area() const = 0;   // pure virtual: no implementation here
    virtual ~Shape() = default;
};
class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14159 * r * r; }   // hidden details
};
class Rect : public Shape {
    double w, h;
public:
    Rect(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
};

void printArea(const Shape& s) { cout << s.area() << "\n"; }  // works for
```

The client code (`printArea`) depends only on the abstraction `Shape`, so new shapes can be added **without changing** `printArea`. This is the **Open/Closed Principle** (Unit 11).

**Data abstraction vs control abstraction:** data abstraction hides how data is represented (a `Stack` hides whether it uses array or linked list). Control abstraction hides sequences of operations behind a function name.

## UNIT 6: Inheritance

### 6.1 Definition

**Inheritance** lets a class (**derived/child/subclass**) **acquire the members of another class** (**base/parent/superclass**), modelling an **"is-a"** relationship. It gives **code reuse** and enables **polymorphism**.

```cpp
class Animal {
protected:
    string name;
public:
    Animal(string n) : name(n) {}
    void eat() { cout << name << " eats\n"; }
};
class Dog : public Animal {            // Dog IS-A Animal
public:
    Dog(string n) : Animal(n) {}       // call the base constructor
    void bark() { cout << name << " barks\n"; }
};
Dog d("Rex"); d.eat(); d.bark();
```

### 6.2 Types of Inheritance

```
Single        Multilevel     Multiple        Hierarchical      Hybrid
  A             A              A   B           A                A
  |             |               \ /           / | \            /   \
  B             B                C           B  C  D          B     C
                |                                              \   /
                C                                               D
```

- **Single:** one base, one derived.
- **Multilevel:** a chain (grandparent → parent → child).
- **Multiple:** a class derives from *two or more* bases (C++ supports it; **Java does not for classes**, only for interfaces).
- **Hierarchical:** many classes derive from one base.
- **Hybrid:** a combination (can cause the diamond problem).

### 6.3 Access Modes of Inheritance

How base-class members appear in the derived class:

| Base member ↓ / Inheritance → | public inheritance | protected inheritance | private inheritance |
|---|---|---|---|
| public | public | protected | private |
| protected | protected | protected | private |
| private | not accessible | not accessible | not accessible |

- **Private members of the base are never directly accessible** in the derived class (they exist in the object, but you can't name them).
- **Public inheritance** = true "is-a" (the standard). **Private inheritance** = "implemented-in-terms-of" (rare; composition is usually better).

### 6.4 Constructors and Destructors in Inheritance

- **Constructors are NOT inherited.** The derived constructor must call a base constructor (explicitly in the initializer list; otherwise the base **default** constructor is called, and if there isn't one, it's a compile error).
- **Order:** Base constructor → Derived constructor. **Destructors:** Derived → Base.

```cpp
class Base { public: Base(int x) { cout << "Base(" << x << ") "; } };
class Derived : public Base {
public:
    Derived() : Base(5) { cout << "Derived "; }   // MUST specify, Base has no default ctor
};
Derived d;     // Output: Base(5) Derived
```

### 6.5 Function Hiding (Name Hiding)

If a derived class declares a function with the **same name** as a base function (even with a different signature), it **hides all base overloads** of that name.

```cpp
class B { public: void f() { cout << "B::f"; } void f(int) { cout << "B::f(int)"; } };
class D : public B { public: void f(double) { cout << "D::f(double)"; } };
D d;
// d.f();     // ERROR: B::f() is hidden
d.B::f();     // OK: explicit scope
// Fix: add `using B::f;` inside D to bring the base overloads in
```

**Overloading vs overriding vs hiding:**

|  | Scope | Signature | virtual needed? | Resolved |
|---|---|---|---|---|
| Overloading | Same class | Same name, different parameters | No | Compile time |
| Overriding | Base vs derived | Same signature | Yes | Run time |
| Hiding | Base vs derived (non-virtual or different signature) | Same name | No | Compile time |

### 6.6 Multiple Inheritance and the Diamond Problem

```
     Person
     /    \
Student  Employee
     \    /
  TeachingAssistant
```

**Problem:** `TeachingAssistant` inherits from both `Student` and `Employee`, and each has its own copy of `Person`. So a `TeachingAssistant` object contains **two `Person` sub-objects**. Accessing `ta.name` is **ambiguous**, and memory is wasted.

```cpp
class A { public: int x; A() { cout << "A "; } };
class B : public A { public: B() { cout << "B "; } };
class C : public A { public: C() { cout << "C "; } };
class D : public B, public C { public: D() { cout << "D "; } };
D d;           // Output: A B A C D   (A is constructed TWICE)
// d.x = 1;    // ERROR: ambiguous (B::A::x or C::A::x?)
d.B::x = 1;    // OK but ugly
```

**Solution: virtual inheritance.** `B` and `C` inherit from `A` **virtually**, so only **one shared `A`** exists.

```cpp
class B : virtual public A { ... };
class C : virtual public A { ... };
class D : public B, public C { ... };
D d;           // Output: A B C D   (A constructed ONCE)
d.x = 1;       // OK, unambiguous
```

- The **most derived class (D)** is responsible for constructing the virtual base `A` (and it is constructed **first**).
- Cost: each object holds a **virtual base pointer (vbptr)**, so there is slight overhead.
- **Java avoids the problem** by disallowing multiple inheritance of classes; interfaces have no state. (Default methods in interfaces: if two defaults clash, the class **must override** them.)

### 6.7 Composition, Aggregation, Association vs Inheritance

| Relationship | Meaning | Lifetime | Example |
|---|---|---|---|
| Inheritance | is-a | tied | Dog is an Animal |
| Composition | has-a, strong ownership | Part dies with whole | House has Rooms |
| Aggregation | has-a, weak ownership | Part can outlive whole | Team has Players |
| Association | uses/knows | independent | Doctor treats Patient |

**"Favor composition over inheritance."** Inheritance creates tight coupling (the derived class depends on the base's internals) and a rigid hierarchy. Composition is more flexible (you can swap the part at runtime). Use inheritance only for a genuine is-a relationship that satisfies the **Liskov Substitution Principle**.

**Classic trap:** a `Square` inheriting from `Rectangle` seems like "is-a", but `setWidth()` on a Square breaks the Rectangle's behavior, which violates LSP.

## UNIT 7: Polymorphism

### 7.1 Definition

**Polymorphism** = *"many forms"*: the same operation or name behaves differently depending on the context or the object type.

| Type | Also called | Resolved | Mechanism |
|---|---|---|---|
| Compile-time | Static binding / early binding | Compiler | Function overloading, operator overloading, templates |
| Run-time | Dynamic binding / late binding | At execution | Virtual functions (overriding) |

### 7.2 Compile-Time Polymorphism

#### A) Function Overloading

Same name, **different parameter lists** (number, type, or order of parameters). The return type alone is **not** enough.

```
int    add(int a, int b)          { return a + b; }
double add(double a, double b)    { return a + b; }
int    add(int a, int b, int c)   { return a + b + c; }
// int add(int,int) vs double add(int,int)  -> ERROR: differ only in return type
```

**How it works: name mangling**: the compiler encodes the parameter types into the symbol name (`_Z3addii`, `_Z3adddd`), so the linker sees distinct names. (`extern "C"` disables mangling for C linkage.)

**Ambiguity example:** `void f(int); void f(double); f(5.5f);` picks `double` (float promotes to double). `f('a')` picks `int` (char promotes to int). `f(10L)` is *ambiguous* (long → int or double both are conversions).

Member functions can also be overloaded on `const` (`void f();` vs `void f() const;`).

#### B) Operator Overloading

Give operators a custom meaning for user-defined types. It is **syntactic sugar** for a function call (`a + b` is `a.operator+(b)`).

```cpp
class Complex {
    double re, im;
public:
    Complex(double r = 0, double i = 0) : re(r), im(i) {}
    Complex operator+(const Complex& o) const { return Complex(re + o.re, im
+ o.im); }
    Complex& operator++()    { ++re; return *this; }                 // PREFIX  ++c
    Complex  operator++(int) { Complex tmp = *this; ++re; return tmp; } // POSTFIX c++ (dummy int)
    bool operator==(const Complex& o) const { return re == o.re && im == o.im; }
    friend ostream& operator<<(ostream& os, const Complex& c) {         // must be non-member
        return os << c.re << "+" << c.im << "i";
    }
};
Complex a(1,2), b(3,4);
cout << a + b;            // 4+6i
```

**Rules:**

- You **cannot overload**: `::` (scope), `.` (member access), `.*`, `?:` (ternary), `sizeof`, `typeid`.
- `=`, `[]`, `()`, `->` **must** be **member** functions.
- `<<` and `>>` for streams must be **non-member** (usually `friend`), because the left operand is `ostream`, not your class.
- You can't invent new operators or change precedence/associativity/number of operands.
- At least one operand must be a user-defined type (can't redefine `int + int`).
- Prefix `++` returns a reference (efficient); postfix returns a copy of the old value (slower).
- Overloading `&&`, `||`, `,` loses short-circuit/ordering guarantees, so avoid it.

**Vector class operator[] example (MathWorks asked to implement a Vector):**

```cpp
class Vec {
    int* a; size_t n;
public:
    Vec(size_t n) : a(new int[n]()), n(n) {}
    ~Vec() { delete[] a; }
    Vec(const Vec& o) : a(new int[o.n]), n(o.n) { copy(o.a, o.a + n, a); }
    Vec& operator=(Vec o) { swap(a, o.a); swap(n, o.n); return *this; }  // copy-and-swap
    int& operator[](size_t i)             { return a[i]; }
    const int& operator[](size_t i) const { return a[i]; }
};
```

#### C) Templates (generic programming)

Write code once for any type; the compiler **generates** a separate version per type used (**instantiation**, resolved at compile time).

```cpp
template <typename T>
T maxOf(T a, T b) { return a > b ? a : b; }

maxOf<int>(3, 7);  maxOf(2.5, 1.5);  maxOf<string>("a", "b");

template <typename T>
class Stack { vector<T> v; public: void push(T x){v.push_back(x);} T pop(){T
```

Template **specialization** gives a special version for a specific type. Downsides: code bloat, long compile errors. (Java generics use **type erasure** instead: one compiled version, with the type info erased at runtime.)

### 7.3 Run-Time Polymorphism: Virtual Functions

**Goal:** call the **right version** of a function based on the *actual object type*, not the pointer type.

**Without `virtual`** (static binding, based on the pointer type):

```cpp
class Base    { public: void show() { cout << "Base\n"; } };
class Derived : public Base { public: void show() { cout << "Derived\n"; } };
Base* p = new Derived;
p->show();         // prints "Base"  (decided at compile time by type of p)
```

**With `virtual`** (dynamic binding):

```cpp
class Base    { public: virtual void show() { cout << "Base\n"; } virtual
~Base() {} };
class Derived : public Base { public: void show() override { cout << "Derived\n"; } };
Base* p = new Derived;
p->show();         // prints "Derived"  (decided at run time by the real object)
delete p;
```

Runtime polymorphism requires: (1) inheritance, (2) a `virtual` function, (3) calling through a **pointer or reference to the base**.

#### override and final (C++11)

- `override`: asks the compiler to **verify** that you really override a virtual function (catches typos and signature mismatches such as a missing `const`).
- `final`: on a function, **can't be overridden further**; on a class, **can't be inherited**.

#### How virtual functions work internally: vtable and vptr (VERY frequently asked)

- For every class with virtual functions, the compiler creates **one static table** of function pointers: the **vtable (virtual table)**, which stores the address of the most-derived version of each virtual function.
- Every **object** of such a class has a hidden pointer, the **vptr**, set by the **constructor** to point to its class's vtable.
- A virtual call `p->show()` compiles to: *follow p to the object → read the vptr → index into the vtable → call that address.* That is **one extra memory indirection** per call (and it prevents inlining).

```
class Base { virtual void f(); virtual void g(); int x; };
class Derived : Base { void f() override; int y; };

 Derived object                 Derived vtable (one per class)
+---------+                    +---------------------+
| vptr  --+------------------> | &Derived::f         |   (overridden)
| x       |                    | &Base::g            |   (inherited)
| y       |                    +---------------------+
+---------+
                                Base vtable
                               +---------------------+
                               | &Base::f            |
                               | &Base::g            |
```

- **vtable:** per *class*, stored once (read-only data). **vptr:** per *object* (adds 8 bytes on 64-bit).
- **Why a constructor can't be virtual:** the vptr is initialized by the constructor itself.
- **Calling a virtual function inside a constructor/destructor** calls the version of the class **currently being constructed/destroyed**, not the derived one, since the derived part doesn't exist yet (or is already gone). This is a classic trap.

#### Pure Virtual Functions and Abstract Classes

```
class Shape { public: virtual double area() const = 0; };   // = 0 makes it PURE
// Shape s;                 // ERROR: cannot instantiate an abstract class
Shape* p = new Circle(2);   // OK: pointers/references to abstract class are fine
```

- A class with **at least one** pure virtual function is **abstract**: it can't be instantiated. A derived class that doesn't override *all* of them is also abstract.
- A pure virtual function **can have a body** (defined outside the class), which derived classes may call via `Base::f()`. A **pure virtual destructor must have a body**.

#### Virtual Destructor (VERY common)

```cpp
class Base { public: ~Base() { cout << "~Base"; } };            // NOT virtual
class Derived : public Base { int* buf = new int[100]; public: ~Derived() {
delete[] buf; cout << "~Derived"; } };
Base* p = new Derived;
delete p;     // calls ONLY ~Base => Derived's destructor never runs => LEAK (undefined behavior)
```

**Rule:** if a class has **any virtual function** (or is meant to be a base class), give it a **virtual destructor**. Then `delete p` calls `~Derived` first and then `~Base`.

#### Object Slicing

```
void show(Base b) { b.f(); }     // pass BY VALUE
Derived d; show(d);               // the Derived part is SLICED OFF; b is a pure Base => Base::f
```

Polymorphism needs **pointers or references**. Passing by value copies only the Base part.

#### Covariant return types

An overriding function may return a *more derived pointer/reference* than the base declares (`Base* clone()` overridden as `Derived* clone()`).

#### More Rules and Traps

- **Static member functions can't be virtual.** (No `this`, no object.)
- **Virtual functions can be private** and still be overridden (the Non-Virtual Interface idiom).
- **Default arguments are bound statically** (by the pointer type), not dynamically.
- **Friend functions can't be virtual** (not members).
- **Inline virtual:** can be inlined only when the compiler knows the exact type at compile time.
- A **template** member function can't be virtual.

#### Output Prediction Practice (Polymorphism)

```cpp
// Q1
class A { public: void f() { cout << "A::f "; } virtual void g() { cout << "A::g "; } };
class B : public A { public: void f() { cout << "B::f "; } void g() { cout << "B::g "; } };
A* p = new B;
p->f(); p->g();
// Output: A::f B::g     (f is non-virtual: static; g is virtual: dynamic)
```

```cpp
// Q2: default argument trap
class A { public: virtual void f(int x = 10) { cout << "A " << x; } };
class B : public A { public: void f(int x = 20) { cout << "B " << x; } };
A* p = new B; p->f();
// Output: B 10    (B::f is called, but the default arg comes from A, the static type)
```

```cpp
// Q3: virtual call in constructor
class A { public: A() { init(); } virtual void init() { cout << "A::init"; }
};
class B : public A { public: void init() override { cout << "B::init"; } };
B b;
// Output: A::init   (B part not built yet; vptr currently points to A's vtable)
// Q4: one object, both messages (Oracle asked this)
class A { public: virtual void method() { cout << "abc"; } };
class B : public A { public: void method() override { cout << "xyz";
A::method(); } };
B b; b.method();    // prints xyz then abc : call the base version explicitly with A::method()
```

```cpp
// Q5: slicing
class A { public: virtual void who() { cout << "A"; } };
class B : public A { public: void who() override { cout << "B"; } };
void byValue(A a) { a.who(); }   void byRef(A& a) { a.who(); }
B b; byValue(b); byRef(b);
// Output: A B
```

**Say it in the interview:** *"Compile-time polymorphism is resolved by the compiler through overloading and templates. Runtime polymorphism uses virtual functions: each class has a vtable of function pointers, each object has a vptr to it, and a call through a base pointer is dispatched via that table at run time."*

## UNIT 8: Abstract Class vs Interface, friend , and Related

### 8.1 Abstract Class vs Interface

|  | Abstract class | Interface |
|---|---|---|
| C++ | A class with ≥ 1 pure virtual function; may also have data members and normal methods | A class with only pure virtual functions (no data) (by convention) |
| Java | abstract class : can have fields, constructors, concrete methods; a class can extend only one | interface : methods are public abstract by default (Java 8+: default and static methods too); fields are public static final ; a class can implement many |
| Purpose | Shared base behavior + a contract ("is-a", partial implementation) | A pure capability/contract ("can-do", e.g. Comparable , Runnable ) |
| Multiple inheritance | Not in Java | Yes |

**When to use which:** use an **abstract class** when related classes share code or state. Use an **interface** to define a capability that unrelated classes can offer.

### 8.2 friend

A `friend` function or class is **allowed to access the private/protected members** of another class. Declared inside the class granting access.

```cpp
class Box {
    int secret = 42;
    friend void peek(const Box&);      // friend function
    friend class Inspector;            // friend class
};
void peek(const Box& b) { cout << b.secret; }
```

- **Not** a member of the class; has no `this`.
- **Not inherited, not transitive, not mutual**: if A is a friend of B, B is *not* automatically a friend of A. A friend of the base is not a friend of the derived.
- Typical uses: `operator<<`, tightly coupled helper classes.
- It **weakens encapsulation**, so use it sparingly.

### 8.3 Pointer to Base vs Derived (type compatibility)

- A **base pointer can point to a derived object** (upcasting: safe and implicit).
- A derived pointer cannot point to a base object without a cast (`static_cast` / `dynamic_cast`: downcasting).
- `dynamic_cast<Derived*>(basePtr)` checks the real type at run time (needs RTTI and a polymorphic base); returns `nullptr` for pointers on failure (throws `bad_cast` for references).

### 8.4 C++ Casts

`static_cast` (compile-time checked conversions), `dynamic_cast` (safe polymorphic downcast), `const_cast` (add/remove const), `reinterpret_cast` (raw bit reinterpretation, dangerous). Prefer these over C-style `(T)x`.

*(Document continues: Unit 9 Memory topics, Unit 10 Java, Unit 11 SOLID, Unit 12 Design Patterns, Unit 13 LLD, Unit 14 Cheat Sheet.)*

## UNIT 9: Memory Topics in C++ (Heavily Tested at Qualcomm, NVIDIA, MathWorks)

### 9.1 References vs Pointers

```cpp
int x = 10;
int* p = &x;     // pointer: holds an address
int& r = x;      // reference: another NAME for x
```

|  | Pointer | Reference |
|---|---|---|
| Can be null | Yes ( nullptr ) | No (must refer to a valid object) |
| Can be reassigned | Yes | No, bound once at initialization |
| Must be initialized | No | Yes |
| Syntax | *p , p-> | Use like the variable |
| Arithmetic | Yes | No |
| Size | Own storage (8 bytes) | Usually implemented as a pointer, but sizeof(r) = sizeof of the referred type |

- **Pass by value** copies; **by pointer** can be null/reassigned; **by reference** is no-copy, safe and clean; **by const reference** is the default for large read-only parameters.
- Returning a reference/pointer to a **local variable** is a bug (**dangling**): the local dies when the function returns.

### 9.2 new / delete vs malloc / free

|  | new / delete | malloc / free |
|---|---|---|
| Kind | Operator | Library function (C) |
| Calls constructor/destructor | Yes | No (raw bytes only) |
| Returns | Typed pointer | void* (needs cast in C++) |
| Size | Computed automatically | You pass bytes |
| On failure | Throws std::bad_alloc | Returns NULL |
| Arrays | new[] / delete[] | malloc(n * sizeof(T)) |
| Can be overloaded | Yes | No |

**Always pair:** `new` ↔ `delete`, `new[]` ↔ `delete[]`, `malloc` ↔ `free`. Mixing them is **undefined behavior**. `delete[]` is needed so every element's destructor runs.

**Memory bugs vocabulary (asked at NVIDIA):**

- **Memory leak:** allocated, never freed. Example: `while(1){ int* p = new int; }` (the pointer is lost each iteration).
- **Dangling pointer:** points to memory that's been freed or gone out of scope (use-after-free, returning address of a local). **Fix:** set to `nullptr` after `delete`; use smart pointers.
- **Double free:** freeing twice → heap corruption.
- **Wild pointer:** uninitialized pointer.
- **Buffer overflow:** writing beyond an array.
- Tools: **Valgrind**, **AddressSanitizer** (`-fsanitize=address`).

### 9.3 RAII (Resource Acquisition Is Initialization)

**Idea:** tie a resource's lifetime to an object's lifetime. Acquire in the **constructor**, release in the **destructor**. Because destructors run automatically on scope exit, **even when an exception is thrown**, resources can't leak.

```cpp
class FileGuard {
    FILE* f;
public:
    FileGuard(const char* n) : f(fopen(n, "r")) { if (!f) throw
runtime_error("open"); }
    ~FileGuard() { if (f) fclose(f); }
    FileGuard(const FileGuard&) = delete;            // not copyable
    FileGuard& operator=(const FileGuard&) = delete;
};
// std::lock_guard<std::mutex> is RAII for a mutex; std::unique_ptr is RAII for memory.
```

### 9.4 Smart Pointers (explain everything: asked at Qualcomm)

Wrappers that own a raw pointer and **automatically `delete` it** (RAII). Header: `<memory>`.

#### unique_ptr : exclusive ownership

- Exactly **one** owner. **Cannot be copied, only moved.** Zero overhead (same size as a raw pointer).

```cpp
auto p = make_unique<Box>(3, 4);
// auto q = p;             // ERROR: copy deleted
auto q = std::move(p);     // ownership transferred; p is now nullptr
```

#### shared_ptr : shared ownership (reference counting)

- Many owners. A **control block** stores the **reference count** (atomic increments, so the *count* is thread-safe, but the *object* isn't). The object is destroyed when the count hits 0.

```
auto a = make_shared<Box>(1, 2);   // count = 1
auto b = a;                         // count = 2
b.reset();                          // count = 1
// a goes out of scope -> count 0 -> Box destroyed
```

- Use `make_shared` (one allocation for object + control block, exception-safe).
- **Cyclic reference problem:** two objects holding `shared_ptr` to each other keep each other's count ≥ 1 forever → **leak**.

#### weak_ptr : non-owning observer

- Doesn't increase the count. Break cycles by making one direction `weak_ptr`. To use it, call `lock()`, which returns a `shared_ptr` (empty if the object is gone).

```
struct Node { shared_ptr<Node> next; weak_ptr<Node> prev; };   // prev is weak: no cycle leak
```

|  | unique_ptr | shared_ptr | weak_ptr |
|---|---|---|---|
| Ownership | Sole | Shared | None |
| Copyable | No (movable) | Yes | Yes |
| Overhead | None | Control block + atomic counter | Control block access |
| Use for | Default choice | Genuinely shared objects | Back-pointers, caches, breaking cycles |

`auto_ptr` was the deprecated (C++98) predecessor of `unique_ptr` (removed in C++17).

**Raw pointer vs smart pointer:** raw pointers don't convey ownership and need manual cleanup. Smart pointers make ownership explicit and prevent leaks, double frees and dangling deletes.

### 9.5 Exception Handling

```cpp
try {
    if (b == 0) throw runtime_error("divide by zero");
    cout << a / b;
} catch (const runtime_error& e) {       // catch by const reference (avoid slicing + copy)
    cerr << e.what();
} catch (...) { /* catch anything */ }
```

- **Stack unwinding:** when an exception is thrown, the runtime destroys local objects (calling destructors) while going up the call stack until it finds a matching `catch`. This is why RAII works.
- **Never throw from a destructor** (if it happens during unwinding, `std::terminate` is called).
- `noexcept` promises a function won't throw.
- Catch derived exceptions **before** base ones.
- **Java:** *checked* exceptions (`IOException`) must be declared or caught; *unchecked* (`RuntimeException`, `Error`) need not.

### 9.6 STL Quick Internals (frequently asked)

- **`vector`:** dynamic array; contiguous; `push_back` is **amortized O(1)** (capacity grows geometrically, typically ×2, copying/moving elements on growth). Reallocation **invalidates iterators/pointers**.
- **`map` / `set`: balanced BST (red-black tree)**; keys sorted; O(log n).
- **`unordered_map` / `unordered_set`: hash table** with chaining; average O(1), worst O(n); unsorted.
- **`list`:** doubly linked list; **`deque`:** chunked array with O(1) push at both ends; **`priority_queue`:** binary heap; **`stack` / `queue`:** adapters.

## UNIT 10: Java-Specific OOP Topics

### 10.1 JDK, JRE, JVM

- **JVM:** executes bytecode (platform specific, giving "write once, run anywhere"). **JRE:** JVM + libraries. **JDK:** JRE + compiler (`javac`) and tools.
- Flow: `.java` → `javac` → `.class` (bytecode) → JVM (interpreter + **JIT compiler**) → machine code.

### 10.2 == vs equals() , and hashCode()

```cpp
String a = new String("hi"), b = new String("hi");
a == b          // false: different objects (compares references) a.equals(b)     // true : compares contents
```

**Contract:** if `a.equals(b)` then `a.hashCode() == b.hashCode()`. If you override `equals`, you **must** override `hashCode` or `HashMap` / `HashSet` break.

### 10.3 String Constant Pool (SCP), immutability

```
String s1 = "hello";             // goes into the String pool
String s2 = "hello";             // reuses the pooled object
String s3 = new String("hello"); // new object on the heap
s1 == s2        // true
s1 == s3        // false
s1 == s3.intern()  // true: intern() returns the pooled copy
```

**Why is `String` immutable?** Thread safety, safe use as `HashMap` keys (hash can be cached), security (class names, file paths, DB URLs can't be altered), and it makes the string pool possible. Use `StringBuilder` (fast, not thread-safe) or `StringBuffer` (synchronized) for mutation.

### 10.4 Printing an object's properties (Apple question)

```cpp
class Student {
    int rollNumber; String name;
    @Override public String toString() { return rollNumber + " " + name; }
}
System.out.println(new Student());   // calls toString(); default prints ClassName@hashcode
```

**`Object` class methods:** `toString`, `equals`, `hashCode`, `clone`, `getClass`, `finalize` (deprecated), `wait` / `notify` / `notifyAll`.

### 10.5 final , finally , finalize

- `final` variable → constant; `final` method → can't override; `final` class → can't extend (`String`).
- `finally` → block that runs after try/catch (cleanup).
- `finalize()` → called by GC before collecting (deprecated; don't use).

### 10.6 Polymorphism rules in Java

- **All instance methods are virtual by default** (use `final` to prevent). Overloading = compile time; overriding = run time.
- **Static methods are hidden, not overridden**; **fields are not polymorphic** (resolved by reference type).
- Overriding rules: same signature, return type same or covariant, access can't be *more restrictive*, can't throw broader *checked* exceptions.
- `super` calls parent method/constructor; `this()` / `super()` must be the first statement in a constructor.
- **Java is always pass-by-value** (for objects, the *reference* is copied).
- No operator overloading (except `+` for strings), no multiple class inheritance, no pointers, no destructors (use GC and `try-with-resources` / `AutoCloseable`).

### 10.7 Garbage Collection and Reflection

- **GC** automatically frees unreachable objects. Heap is **generational** (Young: Eden + Survivors, Old, plus Metaspace). Most objects die young (minor GC); long-lived ones are promoted. Algorithms: Serial, Parallel, G1, ZGC. `System.gc()` is only a hint.
- A memory **leak** in Java = holding references that are no longer needed (static collections, listeners).
- **Reflection:** inspect and modify classes, methods and fields at runtime (`Class.forName`, `getDeclaredMethods`, `Method.invoke`). Used by frameworks (Spring, JUnit); slower and breaks encapsulation.

### 10.8 Abstract class vs Interface (Java 8+) recap

Interfaces now allow `default` and `static` methods. Use an interface for a contract; an abstract class for shared state and code.

## UNIT 11: SOLID Principles

Five design guidelines that make OOP code **maintainable, flexible and testable**.

### S: Single Responsibility Principle

*A class should have only one reason to change.*

```cpp
// BAD: one class does business logic + persistence + printing
class Invoice { double calc(); void saveToDb(); void print(); };
// GOOD: split responsibilities
class Invoice {...};  class InvoiceRepository {...};  class InvoicePrinter
{...};
```

### O: Open/Closed Principle

*Open for extension, closed for modification.* Add new behavior by adding new code (new subclass), not editing tested code.

```cpp
// BAD: adding a shape means editing this function (if/else chain)
double area(Shape* s) { if (s->type == CIRCLE) ...; else if (s->type == RECT)
...; }
// GOOD: use polymorphism. New shape = new class implementing area(); nothing else changes.
```

### L: Liskov Substitution Principle

*Objects of a subclass must be usable wherever the base class is expected, without breaking correctness.* The Rectangle/Square problem violates it. Signs of violation: a subclass throws "not supported", or strengthens preconditions.

### I: Interface Segregation Principle

*Many small, specific interfaces are better than one fat interface.* Don't force a `Robot` class to implement `eat()` just because `Worker` has it. Split into `Workable` and `Eatable`.

### D: Dependency Inversion Principle

*High-level modules should depend on abstractions, not on concrete low-level classes.*

```cpp
// BAD: tightly coupled
class Notifier { EmailSender sender; };
// GOOD: depend on an abstraction, inject the dependency
class MessageSender { public: virtual void send(const string&) = 0; virtual
~MessageSender() = default; };
class Notifier { MessageSender& sender; public: Notifier(MessageSender& s) :
sender(s) {} };
```

**Dependency Injection (DI)** is the technique of passing dependencies in (constructor injection), which also makes unit testing with mocks easy.

Other principles: **DRY** (Don't Repeat Yourself), **KISS**, **YAGNI**, **Law of Demeter** (talk only to your immediate friends), **high cohesion, low coupling**.

## UNIT 12: Design Patterns

Reusable solutions to commonly occurring design problems (Gang of Four). Three families: **Creational** (object creation), **Structural** (composition of classes), **Behavioral** (communication).

### 12.1 Singleton (Creational): MOST ASKED

**Intent:** exactly **one instance** of a class, with a global access point (logger, config, connection pool).

```cpp
class Logger {
    Logger() {}                                   // private constructor public:
    Logger(const Logger&) = delete;               // no copies
    Logger& operator=(const Logger&) = delete;
    static Logger& getInstance() {
        static Logger instance;                   // Meyers singleton: thread-safe since C++11
        return instance;
    }
    void log(const string& m) { cout << m << "\n"; }
};
Logger::getInstance().log("hello");
```

**Java (thread-safe, double-checked locking):**

```cpp
class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) instance = new Singleton();
            }
        }
        return instance;
    }
}
```

`volatile` prevents instruction reordering that could expose a half-constructed object. Alternatives: enum singleton, static holder idiom. **Drawbacks:** global state, hard to unit-test, hidden dependencies, concurrency care needed.

### 12.2 Factory (Creational)

**Intent:** create objects without exposing the creation logic; the client asks for a *type* and gets an object behind an interface.

```cpp
class Shape { public: virtual void draw() = 0; virtual ~Shape() = default; };
class Circle : public Shape { public: void draw() override { cout << "Circle"; } };
class Square : public Shape { public: void draw() override { cout << "Square"; } };

unique_ptr<Shape> makeShape(const string& t) {
    if (t == "circle") return make_unique<Circle>();
    if (t == "square") return make_unique<Square>();
    return nullptr;
```

This is also the answer to *"virtual constructor"* (a factory or `clone()` method). **Abstract Factory** = a factory of related factories.

### 12.3 Builder (Creational)

Build a complex object step by step, avoiding "telescoping constructors".

```cpp
Pizza p = new Pizza.Builder().size(12).cheese(true).pepperoni(true).build();
```

### 12.4 Observer (Behavioral): asked at Oracle

**Intent:** one-to-many dependency. When the **Subject** changes state, all registered **Observers** are notified automatically (publish–subscribe). Used in event systems, GUI listeners, notifications, stock tickers.

```cpp
class Observer { public: virtual void update(const string& msg) = 0; virtual
~Observer() = default; };

class Subject {
    vector<Observer*> obs;
public:
    void attach(Observer* o) { obs.push_back(o); }
    void detach(Observer* o) { obs.erase(remove(obs.begin(), obs.end(), o), obs.end()); }
    void notify(const string& m) { for (auto* o : obs) o->update(m); }
};

class EmailUser : public Observer { public: void update(const string& m)
override { cout << "Email: " << m << "\n"; } };
class SmsUser   : public Observer { public: void update(const string& m)
override { cout << "SMS: "   << m << "\n"; } };
```

**Without Observer:** the subject would have to know every concrete subscriber (tight coupling) or subscribers would poll continuously (wasteful and not scalable). Adding a new notification type means editing the subject. **With Observer,** coupling is loose: add or remove subscribers at runtime.

### 12.5 Strategy (Behavioral)

**Intent:** define a family of algorithms, encapsulate each, make them **interchangeable at runtime**. Removes big `if/else` or `switch` chains. (It also answers the MathWorks Stack question: *"signal a warning near the limit without modifying the main code"*: inject a strategy.)

```cpp
class PaymentStrategy { public: virtual void pay(int amt) = 0; virtual
~PaymentStrategy() = default; };
class CardPay : public PaymentStrategy { public: void pay(int a) override {
cout << "Card " << a; } };
class UpiPay  : public PaymentStrategy { public: void pay(int a) override {
cout << "UPI "  << a; } };

class Checkout {
    PaymentStrategy* strategy;
public:
    Checkout(PaymentStrategy* s) : strategy(s) {}
    void setStrategy(PaymentStrategy* s) { strategy = s; }
    void pay(int amt) { strategy->pay(amt); }
```

### 12.6 Decorator (Structural)

**Intent: add behavior to an object dynamically** by wrapping it, without changing its class or creating a subclass explosion. Example (Oracle): notifications via SMS, Email, Slack *combined*.

```cpp
class Notifier { public: virtual void send(const string& m) { cout << "Base:
" << m << "\n"; } virtual ~Notifier() = default; };
class NotifierDecorator : public Notifier {
protected: Notifier* wrapped;
public: NotifierDecorator(Notifier* n) : wrapped(n) {}
        void send(const string& m) override { wrapped->send(m); }
};
class SmsDecorator : public NotifierDecorator {
public: using NotifierDecorator::NotifierDecorator;
        void send(const string& m) override { NotifierDecorator::send(m);
cout << "SMS: " << m << "\n"; }
};
class EmailDecorator : public NotifierDecorator {
public: using NotifierDecorator::NotifierDecorator;
        void send(const string& m) override { NotifierDecorator::send(m);
cout << "Email: " << m << "\n"; }
};
Notifier base;
SmsDecorator sms(&base);
EmailDecorator both(&sms);     // Email wraps SMS wraps Base
both.send("hi");               // Base, SMS, Email all fire
```

Java's `BufferedReader(new FileReader(...))` is a decorator.

### 12.7 Adapter (Structural)

Converts one interface into another that clients expect (like a power plug adapter).

```cpp
class OldPrinter { public: void printText(const string& s) { cout << s; } };
class Printer { public: virtual void print(const string&) = 0; virtual
~Printer() = default; };
class PrinterAdapter : public Printer {
    OldPrinter& old;
public: PrinterAdapter(OldPrinter& o) : old(o) {}
        void print(const string& s) override { old.printText(s); }
};
```

### 12.8 Other Patterns to Recognize

**Facade** (simple interface over a complex subsystem), **Proxy** (placeholder controlling access: lazy loading, access control), **Command** (encapsulate a request as an object: undo/redo), **State** (behavior changes with internal state: vending machine, elevator), **Iterator**, **Template Method** (skeleton algorithm with overridable steps), **Chain of Responsibility**, **Composite** (tree of objects treated uniformly).

| Pattern | One-line trigger |
|---|---|
| Singleton | "Only one instance" |
| Factory | "Create without knowing the concrete class" |
| Observer | "Notify many when one changes" |
| Strategy | "Swap algorithms at runtime" |
| Decorator | "Add features by wrapping" |
| Adapter | "Make incompatible interfaces work together" |
| State | "Behavior depends on state" |

## UNIT 13: Low-Level Design (LLD)

SAP, Oracle, Typeface, Qualcomm and Google all ask: *"Design a parking lot / library / zoo / elevator / rate limiter / text editor."* Interviewers want a **clean class design**, sensible relationships, and extensibility, not frantic coding.

### 13.1 A Reliable Approach (5 steps)

1. **Clarify requirements** (ask questions, state assumptions): what must it do? scale? concurrency?
2. **Identify entities (nouns)** → classes; **actions (verbs)** → methods.
3. **Define relationships:** inheritance (is-a), composition/aggregation (has-a), association.
4. **Draw the class diagram** (attributes, methods, relationships).
5. **Walk through use cases**, then code the core classes; apply SOLID and patterns where natural.

### 13.2 UML Class Diagram Notation

```
+---------------------+
|      Account        |   <- class name
+---------------------+
| - balance : double  |   <- attributes   (+ public, - private, # protected) | - id : int          |
+---------------------+
| + deposit(amt)      |   <- methods
| + getBalance()      |
+---------------------+
```

| Relationship | Notation | Meaning |
|---|---|---|
| Inheritance | hollow triangle arrow ▷ | is-a |
| Implementation | dashed line + hollow triangle | class implements interface |
| Composition | filled diamond ◆ | strong has-a (part dies with whole) |
| Aggregation | hollow diamond ◇ | weak has-a |
| Association | plain line / arrow | uses, knows |
| Dependency | dashed arrow | temporarily uses |

Multiplicities: `1`, `0..1`, `*`, `1..*`.

### 13.3 Worked Example: Parking Lot

**Requirements:** multiple floors, spots of types (compact/large/motorbike), vehicles of types, entry issues a ticket, exit computes the fee.

**Entities:** `ParkingLot`, `Floor`, `Spot`, `Vehicle` (Car, Bike, Truck), `Ticket`, `PaymentStrategy` / `FeeCalculator`, `Gate`.

```
ParkingLot 1 <>---* Floor 1 <>---* Spot
Vehicle <|-- Car, Bike, Truck
Ticket --> Vehicle, Spot       FeeStrategy <|-- HourlyFee, FlatFee
```

```cpp
enum class VehicleType { BIKE, CAR, TRUCK };

class Vehicle {
public:
    string plate; VehicleType type;
    Vehicle(string p, VehicleType t) : plate(p), type(t) {}
};

class Spot {
    int id; VehicleType allowed; bool free = true;
public:
    Spot(int i, VehicleType t) : id(i), allowed(t) {}
    bool canFit(const Vehicle& v) const { return free && v.type == allowed; }
    void park()  { free = false; }
    void leave() { free = true; }
    int getId() const { return id; }
};

struct Ticket { string plate; int spotId; time_t entry; };

class FeeStrategy { public: virtual double fee(time_t in, time_t out) = 0;
virtual ~FeeStrategy() = default; };
class HourlyFee : public FeeStrategy {
public: double fee(time_t in, time_t out) override { return
ceil(difftime(out, in) / 3600.0) * 20; }
};

class ParkingLot {
    vector<Spot> spots; unique_ptr<FeeStrategy> feeStrategy;
    mutex m;                                       // thread safety for concurrent gates
public:
    ParkingLot(vector<Spot> s, unique_ptr<FeeStrategy> f) : spots(move(s)), feeStrategy(move(f)) {}
    optional<Ticket> enter(const Vehicle& v) {
        lock_guard<mutex> g(m);
        for (auto& s : spots) if (s.canFit(v)) { s.park(); return
Ticket{v.plate, s.getId(), time(nullptr)}; }
        return nullopt;                            // lot full
    }
    double exit(const Ticket& t) {
```

Where the principles show: **Strategy** for pricing (OCP: add a new pricing without editing `ParkingLot`), **SRP** (each class one job), **encapsulation** (`free` is private), and a **mutex** for concurrency.

### 13.4 Other Frequently Asked LLD Problems: What to Model

| Problem | Key classes and ideas |
|---|---|
| Library Management | Book (title, author, unique ISBN, genres), Member , Librarian , Loan , Catalog with search; fines via Strategy |
| Zoo (SAP) | Animal → Herbivore , Carnivore ; Person → Visitor , Worker → Caregiver , Vet , Staff . feed() is declared virtual in Animal and overridden (herbivores eat grass, carnivores eat meat), so the caregiver calls animal->feed() polymorphically |
| Elevator | Elevator , Request , Controller , State pattern (Idle, MovingUp, MovingDown, DoorOpen), scheduling strategy (SCAN-like) |
| Rate Limiter | Per-user queue of timestamps (sliding window). Strategy per user tier (premium 50, normal 20 per window); see below |
| Text editor / Google Docs | Document , Paragraph , Character , Cursor ; Command pattern for undo/redo; Observer for collaboration |
| Sudoku / Chess / Snake-Ladder / Tic-Tac-Toe | Board , Cell , Piece (polymorphic move() rules), Player , Game , rule validation |
| Expiring map | Hash map + expiry timestamps (min-heap or queue); mutex /read-write lock; lazy + background eviction |
| Task scheduler (Apple) | Priority tasks run immediately; regular tasks in FIFO: a deque/priority queue; Task base class |

#### Rate Limiter (asked at Typeface and Google)

```cpp
class RateLimiter {
    unordered_map<string, queue<long long>> hits;    // userId -> timestamps
    int limit; long long windowMs; mutex m;
public:
    RateLimiter(int limit, long long w) : limit(limit), windowMs(w) {}
    bool allow(const string& user, long long nowMs) {
        lock_guard<mutex> g(m);
        auto& q = hits[user];
        while (!q.empty() && nowMs - q.front() >= windowMs) q.pop();   // drop expired
        if ((int)q.size() >= limit) return false;
        q.push(nowMs);
        return true;
    }
};
```

**Scaling to tiers:** make `limit` come from a `TierPolicy` (Strategy). For many servers use a shared store (Redis) or a token-bucket algorithm.

## UNIT 14: Rapid-Fire Cheat Sheet

**One-line definitions**

- **Encapsulation:** bundle data + methods and hide data behind a public interface.
- **Abstraction:** expose *what*, hide *how*.
- **Inheritance:** a class reuses another's members (is-a).
- **Polymorphism:** one interface, many forms (overloading/templates at compile time; virtual functions at run time).
- **vtable/vptr:** per-class table of virtual function addresses / per-object hidden pointer to it.
- **Pure virtual function:** `= 0`; makes a class abstract.
- **Virtual destructor:** needed so `delete basePtr` runs the derived destructor.
- **Deep copy:** copies the pointed-to data; **shallow copy:** copies only the pointer.
- **Rule of 3/5/0:** manage destructor/copy/move together, or manage nothing.
- **RAII:** resource lifetime tied to object lifetime.
- **Diamond problem:** two copies of a shared base; solved with virtual inheritance.

**Quick-fire answers**

- Can a constructor be virtual? **No.** Private? **Yes.** Overloaded? **Yes.** Overridden/inherited? **No.**
- Can a destructor be overloaded? **No.** Virtual? **Yes (should be, in a base class).**
- Static function virtual? **No.** `friend` virtual? **No.** Inherited friend? **No.**
- `sizeof(empty class)` = **1**. Class with a virtual function = adds **8 bytes** (vptr).
- `struct` vs `class`: default access only.
- Overloading **compile time**; overriding **run time**.
- Constructor order: **base → derived**; destructor: **derived → base**.
- Members are initialized in **declaration order**, not initializer-list order.
- Default arguments: **static binding**.
- Copy constructor param must be a **reference**.
- `delete` for `new`, `delete[]` for `new[]`.
- `unique_ptr`: sole owner, move-only. `shared_ptr`: ref-counted. `weak_ptr`: breaks cycles.
- Java: no multiple class inheritance, pass-by-value always, `String` immutable, `equals` / `hashCode` contract.

**How to answer any OOP question**

1. Define it in one line.
2. Give a 5–10 line code example (or a real-world analogy).
3. State the benefit/problem it solves.
4. Mention the gotcha (the trap interviewers like).
5. Tie it to your own project: *"In my project I used the Strategy pattern for …"*

**Output-prediction checklist:** is the function `virtual` ? Is the call through a pointer/reference or by value (slicing)? What are the *static* vs *dynamic* types? Are default arguments involved? Is the call inside a constructor? Does the derived class *hide* rather than override? Count constructor/copy/destructor calls carefully.

*End of the Object-Oriented Programming notes.*

## UNIT 15: Previous-Year Questions (PYQs) With Model Answers

*These are the OOP questions your seniors were actually asked, with answers you can say out loud. Each answer follows the pattern: **definition → how/why → example → gotcha**. Practise saying them in 45–90 seconds.*

### A. Pillars and Basics

**Q1. What is OOP, and why do we need it? What are classes and objects?** OOP organizes software around **objects**, which bundle data (attributes) and behavior (methods). We need it because procedural code separates data from functions, so any function can corrupt any data, and large programs become hard to maintain. OOP gives modularity, reuse (inheritance), data protection (encapsulation) and extensibility (polymorphism). A **class** is a blueprint (a type) that defines data and behavior; an **object** is a concrete instance that occupies memory. *Example:* `Car` is a class; `Car c1("BMW")` is an object.

**Q2. Explain the 4 pillars with real-life examples in code.**

- **Encapsulation:** data hidden behind methods. `BankAccount` keeps `balance` private; `withdraw()` enforces `amt <= balance`.
- **Abstraction:** expose *what*, hide *how*. `Shape` has `virtual double area() = 0`; clients call `area()` without caring about the formula.
- **Inheritance:** `Dog : public Animal` reuses `eat()` (is-a relationship).
- **Polymorphism:** `Animal* a = new Dog; a->speak();` calls `Dog::speak` at run time via the vtable.

```cpp
class Animal { public: virtual void speak() { cout << "..."; } virtual
~Animal() = default; };
class Dog : public Animal { public: void speak() override { cout << "Woof"; }
};
class Cat : public Animal { public: void speak() override { cout << "Meow"; }
};
void talk(Animal& a) { a.speak(); }   // one interface, many behaviors
```

**Q3. Encapsulation vs abstraction?** Encapsulation is about **protecting data** by wrapping it with the code that uses it and restricting access (`private`). It works at the **implementation** level. Abstraction is about **hiding complexity** and showing only essential features, at the **design** level (abstract classes, interfaces). Analogy: a capsule (encapsulation) vs pressing the accelerator without knowing the engine (abstraction).

**Q4. `struct` vs `class` in C++. Size of an empty class?** The only difference is default access: `struct` is public (members and inheritance), `class` is private. The size of an empty class is **1 byte**, because every object must have a unique address; the compiler adds a dummy byte. (Empty Base Optimization can remove it when the empty class is a base.)

**Q5. Advantages of OOP over procedural programming?** Data hiding (security), code reuse through inheritance, easier maintenance through modularity, better real-world modelling, extensibility through polymorphism (adding a new type without editing existing code), and easier team development and testing. Trade-offs: more memory/CPU overhead (vptr, indirection) and a steeper learning curve; procedural code is simpler for small or performance-critical tasks.

### B. Constructors and Destructors

**Q6. What functions does the compiler generate by default?** If you declare none: the **default constructor**, **destructor**, **copy constructor**, **copy assignment operator**, and (C++11) the **move constructor** and **move assignment**. Rules: declaring *any* constructor suppresses the default constructor; declaring a destructor, copy constructor or copy assignment suppresses the implicit **move** operations. The generated copy is member-wise (shallow), so it is wrong for classes that own raw pointers.

**Q7. Can a constructor be virtual / overridden / private? Why not virtual? Workaround?**

- **Virtual: no.** Virtual dispatch uses the object's vptr, but the vptr is set up *by the constructor*, and the caller must already know the exact type to construct it.
- **Overridden: no** (constructors aren't inherited), but they can be **overloaded**.
- **Private: yes**, used in Singleton and factory classes.
- **Workaround (virtual constructor idiom):** a **factory method** or a virtual `clone()`: `virtual Shape* clone() const { return new Circle(*this); }`.

**Q8. Can a destructor be overloaded?** No. A destructor takes no parameters and has no return type, so there is only one signature, and it is called automatically. A class has exactly one destructor. It *can* be virtual (and should be, in a base class).

**Q9. Copy constructor: what, why a reference, when called?** It creates a new object as a copy of an existing one: `Box(const Box& other)`. The parameter must be a **reference** because passing by value would need to copy the argument, which calls the copy constructor again, causing **infinite recursion**. It is called when: initializing from another object (`Box b2 = b1;`), passing/returning by value (unless elided), and throwing/catching by value.

**Q10. Shallow vs deep copy: when does it crash? Write the deep copy.** Shallow copy duplicates the **pointer**, so both objects share the same heap block. When both destructors run, they `delete` the same memory: **double free → crash/undefined behavior**; also changes via one object show in the other. Deep copy allocates a new block and copies the contents:

```cpp
class Str {
    char* d;
public:
    Str(const char* s) { d = new char[strlen(s)+1]; strcpy(d, s); }
    Str(const Str& o)  { d = new char[strlen(o.d)+1]; strcpy(d, o.d); }   // deep copy
    ~Str() { delete[] d; }
};
```

**Q11. Need for a default constructor? Initializer list, and when mandatory?** A default constructor lets you create objects without arguments: arrays `Box a[10]`, containers (`vector<Box> v(5)`), and derived classes whose base needs default construction. The **initializer list** (`Student(int i) : id(i), name("x") {}`) initializes members directly instead of assigning in the body. It is **mandatory** for `const` members, **reference** members, base classes and members **without a default constructor**. It is also faster (no default-construct-then-assign). Members are initialized in **declaration order**, not list order.

**Q12. Overload `=`; move semantics; Rule of 3/5/0?**

```cpp
Str& operator=(const Str& o) {
    if (this == &o) return *this;       // 1. self-assignment check
    char* tmp = new char[strlen(o.d)+1]; // 2. allocate first (exception safety)
    strcpy(tmp, o.d);
    delete[] d;                          // 3. free old resource
    d = tmp;
    return *this;                        // 4. return *this to allow chaining
}
```

**Move semantics** transfer (steal) resources from a temporary (rvalue) instead of copying: `Str(Str&& o) noexcept : d(o.d) { o.d = nullptr; }`. **Rule of 3:** if you need a custom destructor, copy constructor or copy assignment, you need all three. **Rule of 5** adds move constructor and move assignment. **Rule of 0:** use RAII members (`string`, `vector`, `unique_ptr`) and write none.

### C. Inheritance

**Q13. Types of inheritance; access specifiers in public/protected/private inheritance?** Types: single, multilevel, multiple, hierarchical, hybrid. Under **public** inheritance, public stays public and protected stays protected. Under **protected** inheritance, both public and protected become protected. Under **private** inheritance, both become private. **Private members are never accessible** in the derived class in any mode. Public inheritance models is-a.

**Q14. Diamond problem and virtual inheritance?** When `D` inherits from `B` and `C`, which both inherit from `A`, a `D` object contains **two copies of `A`** , so `d.x` is ambiguous and `A` 's constructor runs twice (output `A B A C D`). With `class B : virtual public A` and `class C : virtual public A`, there is **one shared `A`** (output `A B C D`). The most-derived class (`D`) constructs the virtual base, **first**. Cost: an extra vbptr and indirection. Java avoids it by not allowing multiple class inheritance.

**Q15. Order of constructor/destructor calls?** Construction: **base → members (declaration order) → derived body**. Destruction is the exact reverse: **derived → members → base**. With multiple bases, they are built in the order they're listed in the class declaration; virtual bases first.

**Q16. Composition vs inheritance?** Prefer **composition** (has-a) unless there is a true is-a relationship that satisfies the **Liskov Substitution Principle**. Inheritance creates tight coupling and fragile hierarchies (e.g., `Square : Rectangle` breaks LSP). Composition is flexible: parts can be swapped at runtime and tested independently. Use inheritance for polymorphic interfaces and genuine specialization.

### D. Polymorphism

**Q17. Compile-time vs runtime polymorphism; overloading vs overriding vs hiding?**

- **Compile-time (static):** resolved by the compiler: function/operator overloading, templates.
- **Runtime (dynamic):** resolved at execution through virtual functions (vtable).
- **Overloading:** same name, different parameters, same scope. **Overriding:** same signature in derived class, base function `virtual`, resolved at run time. **Hiding:** derived declares the same name (non-virtual or different signature), hiding *all* base overloads of that name (fix with `using Base::f`).

**Q18. How do virtual functions work internally?** Each class with virtual functions has one **vtable**: an array of function pointers to its most-derived implementations. Each object stores a hidden **vptr** to its class's vtable, set by the constructor. A call `p->f()` does: load `p->vptr`, index the vtable at the slot for `f`, jump to that address. Cost: one extra indirection per call, inlining is blocked, +8 bytes per object. (Draw: object → vptr → vtable → `&Derived::f`, `&Base::g`.)

**Q19. Pure virtual function and abstract class? Can it have a body?** `virtual void f() = 0;` declares a function with no required implementation in the base; a class with at least one is **abstract** and can't be instantiated, though pointers/references to it are fine. Derived classes must override all pure virtuals to be concrete. **Yes, a pure virtual function can have a body** (defined outside the class; callable as `Base::f()`), and a **pure virtual destructor must** have a body.

**Q20. Why virtual destructors? What if it isn't virtual?** With `Base* p = new Derived; delete p;`, if `~Base` isn't virtual, only `~Base` runs. `~Derived` is skipped, so Derived's resources leak, and the behavior is formally **undefined**. A virtual destructor makes `delete p` call `~Derived` then `~Base`. **Rule:** any class meant to be a base class (or with any virtual function) gets a virtual destructor.

**Q21. Runtime vs compile-time polymorphism for an I/O-bound process: time, space, trade-offs, when to use which?** An I/O-bound process spends most of its time **waiting on I/O (milliseconds)**, so the CPU cost of either mechanism is negligible.

- *Compile-time (templates/overloading):* **zero dispatch cost**, the compiler can inline and optimize; but **code bloat** (a separate instantiation per type) → more space and instruction-cache pressure; the type must be known at compile time.
- *Runtime (virtual):* a few nanoseconds per call (vtable indirection, no inlining) and 8 bytes per object, but **one copy of code** and the flexibility to choose behavior at run time (plugins, heterogeneous collections). **Conclusion:** for I/O-bound work, prefer **runtime polymorphism** for flexibility and smaller binaries because the dispatch overhead disappears behind I/O latency. Use compile-time polymorphism in **CPU-bound hot loops** (numeric code, STL algorithms) where inlining matters.

**Q22. Object slicing?** Assigning or passing a derived object **by value** to a base-type variable copies only the base part; the derived members and its vtable identity are lost, so virtual calls resolve to the base. Avoid it by passing **pointers or references**.

**Q23. Output questions.** (a) **`B 10`** . `B::f` runs (virtual dispatch), but default arguments are bound **statically** by the pointer's type (`A`), so `x = 10`. (b) **`A::init`** . While `A` 's constructor runs, the object is only an `A` (the vptr points to A's vtable), so the base version is called. Never call virtual functions from constructors/destructors. (c) Call the base version explicitly from the derived method:

```cpp
class B : public A { public: void method() override { cout << "xyz";
A::method(); } };  // C++
```

In Java: `super.method();`.

**Q24. Friend; can virtual be static; can friend be virtual?** A **friend** function/class can access another class's private and protected members (declared with `friend` inside the class). It isn't a member, isn't inherited, isn't mutual and isn't transitive. **Static functions can't be virtual** (no `this`, no object, no vptr). **Friends can't be virtual** because they aren't members.

**Q25. Operators that can't be overloaded; `operator<<`; prefix vs postfix `++` ?** Can't overload: `::`, `.`, `.*`, `?:`, `sizeof`, `typeid`. `=`, `[]`, `()`, `->` must be members.

```
friend ostream& operator<<(ostream& os, const Complex& c) { return os << c.re << "+" << c.im << "i"; }  // non-member
Complex& operator++()    { ++re; return *this; }                       // prefix
Complex  operator++(int) { Complex t = *this; ++re; return t; }       // postfix (dummy int); returns OLD value
```

Prefix is more efficient (no temporary copy).

### E. Memory and C++ Specifics

**Q26. Smart pointers: all types and use.** They wrap raw pointers using RAII so memory is freed automatically.

- **`unique_ptr`:** sole owner, not copyable but movable, zero overhead. Default choice. Create with `make_unique<T>()`.
- **`shared_ptr`:** shared ownership via an atomic **reference count** in a control block; the object is destroyed when the count hits 0. Use `make_shared`. Problem: **cyclic references** leak.
- **`weak_ptr`:** non-owning observer; doesn't change the count; `lock()` gives a `shared_ptr` or empty. Breaks cycles (e.g., child → parent back-pointer).
- (`auto_ptr`: deprecated/removed.) Custom deleters are supported.

**Q27. `new/delete` vs `malloc/free`; dangling pointer, leak, double free?** `new` calls the constructor, returns a typed pointer, throws `bad_alloc` on failure, and is an overloadable operator; `malloc` returns `void*` raw bytes, returns `NULL` on failure, and is a C library function. Pair `new` ↔`delete`, `new[]` ↔`delete[]`, `malloc` ↔`free`.

- **Leak:** allocated, never freed. **Dangling pointer:** points to freed/out-of-scope memory (e.g., returning the address of a local). **Double free:** freeing twice (heap corruption).
- **Prevent:** RAII/smart pointers, set pointers to `nullptr` after `delete`, tools (Valgrind, AddressSanitizer).

**Q28. Pointer vs reference; `const char *c` vs `char const *c`; `const volatile int` ?** A reference is an alias that must be initialized, can't be null and can't be reseated; a pointer can be null, reassigned and has arithmetic. **`const char *c` and `char const *c` mean the same:** pointer to a constant char (can't change `*c`, can change `c`). **`char *const c`** is a constant pointer (can't change `c`). **`const volatile int x`:** your code can't write it (`const`), but it may change outside the program's control (`volatile`: e.g. a read-only hardware status register), so every read must go to memory.

**Q29. Implement a Vector class.**

```cpp
template <typename T>
class Vector {
    T* data = nullptr; size_t sz = 0, cap = 0;
    void grow() {
        size_t nc = cap ? cap * 2 : 1;
        T* nd = new T[nc];
        for (size_t i = 0; i < sz; i++) nd[i] = std::move(data[i]);
        delete[] data; data = nd; cap = nc;
    }
public:
    Vector() = default;
    Vector(const Vector& o) : data(new T[o.cap]), sz(o.sz), cap(o.cap) { for
(size_t i = 0; i < sz; i++) data[i] = o.data[i]; }
    Vector& operator=(Vector o) { swap(data, o.data); swap(sz, o.sz);
swap(cap, o.cap); return *this; }
    ~Vector() { delete[] data; }
    void push_back(const T& v) { if (sz == cap) grow(); data[sz++] = v; }
// amortized O(1)
    void pop_back() { if (sz) --sz; }
    void erase(size_t i) { for (size_t j = i; j + 1 < sz; j++) data[j] = std::move(data[j+1]); --sz; }  // O(n)
    T& operator[](size_t i) { return data[i]; }
    size_t size() const { return sz; }
};
```

Mention: Rule of 3, amortized O(1) `push_back` via geometric growth, iterator invalidation on reallocation.

**Q30. Macros and their scope?** A macro is a **preprocessor text substitution** (`#define SQ(x) ((x)*(x))`), done *before* compilation with **no type checking and no scoping**. Its scope runs from the `#define` line to `#undef` or the end of the file, **regardless of blocks or functions**, so a macro defined inside a function body is still visible after the function ends. Pitfalls: missing parentheses and double evaluation (`SQ(i++)`). Prefer `constexpr`, `inline` functions and `enum` in C++.

### F. Java

**Q31. Print a Student's properties with `println(s)` ? `==` vs `equals()` ? `hashCode` contract?** Override `toString()`: `@Override public String toString() { return rollNumber + " " + name; }`. `println` calls `toString()`; the default prints `ClassName@hash`. `==` compares **references** (for objects); `equals()` compares **logical content** (if overridden). **Contract:** equal objects must have equal hash codes. If you override `equals`, override `hashCode` too, or `HashMap` / `HashSet` lookups break.

**Q32. String Constant Pool; why is String immutable?** Literals (`"hi"`) are stored in a pool and reused, so `"hi" == "hi"` is true, while `new String("hi")` creates a separate heap object (`intern()` returns the pooled one). String is immutable for **security** (paths, URLs), **thread safety**, **hash caching** (safe as `HashMap` keys), and to enable the pool.

**Q33. Garbage collection, reflection; why no multiple inheritance in Java? GC** automatically reclaims objects with no live references; the heap is **generational** (young objects die quickly: minor GC; survivors are promoted to old gen). **Reflection** inspects and modifies classes, methods and fields at runtime (frameworks use it) at the cost of speed and encapsulation. Java disallows multiple class inheritance to avoid the **diamond problem** and complexity, but allows multiple *interfaces*.

### G. Design Patterns and LLD

**Q34. Observer pattern: diagram, pseudocode, problems without it?**

```
+-----------+ 1     * +-------------+
|  Subject  |<>------>|  Observer   | (interface: update())
| attach()  |         +------^------+
| detach()  |                |
| notify()  |       EmailUser   SmsUser
+-----------+
```

`notify()` loops over the registered observers calling `update(msg)`. **Without it:** the subject must know every concrete subscriber (tight coupling) or subscribers must **poll** (wasteful); adding a notifier means modifying the subject (violates OCP), and scalability suffers. With it, subscribers can be added and removed at runtime.

**Q35. Multiple notification types (SMS, Email, Slack): which pattern? Decorator**: wrap a base `Notifier` with `SmsDecorator`, `EmailDecorator`, `SlackDecorator`, each calling the wrapped notifier then adding its own behavior (`new Slack(new Email(new Base))`). No subclass explosion for combinations. Alternative: keep Observer and make each channel an observer. See Unit 12.6.

**Q36. Thread-safe Singleton?** C++11: **Meyers singleton**, `static Logger& get() { static Logger inst; return inst; }`, with a private constructor and deleted copy operations (thread-safe because static local initialization is synchronized by the standard). Java: **double-checked locking** with a `volatile` instance field (`volatile` stops reordering that could expose a half-built object), or an enum singleton.

**Q37. Design a zoo.**

```
Animal <|-- Herbivore, Carnivore      Person <|-- Visitor, Worker
Worker <|-- Caregiver, Vet, Staff     Zoo 1 <>--* Enclosure 1 <>--* Animal
```

```cpp
class Animal { public: virtual void feed(Food& f) = 0; virtual ~Animal() = default; };
class Herbivore : public Animal { public: void feed(Food& f) override { if
(f.type != GRASS) throw invalid_argument("herbivore eats grass"); /*eat*/ }
};
class Carnivore : public Animal { public: void feed(Food& f) override { if
(f.type != MEAT) throw invalid_argument("carnivore eats meat"); /*eat*/ } };
class Caregiver : public Worker { public: void feedAnimal(Animal& a, Food& f)
{ a.feed(f); } };
```

**Where is `feed()` ?** Declared in `Animal` (abstract) and implemented in the subclasses (**overriding**), so the restrictions (herbivores eat only grass, carnivores only meat) live with the animal. `Caregiver` just calls it polymorphically. The concept: **runtime polymorphism / method overriding**, with abstraction.

**Q38. Library management system.** Entities: `Book` (title, author, `const string isbn`, `vector<string> genres`), `BookCopy` (id, status), `Member`, `Librarian`, `Loan` (member, copy, dates), `Catalog` (search by title/author/genre via `unordered_map<isbn, Book>` and indexes). Key points: ISBN uniqueness (map key), a `Book` vs `BookCopy` split (many copies per title), fines via **Strategy**, notifications via **Observer**, concurrency with a lock per copy. State the assumptions first.

**Q39. Parking lot / expiring map / rate limiter (premium 50, normal 20)?** See Unit 13. **Rate limiter:** `unordered_map<userId, queue<timestamp>>`; on each request, pop timestamps older than the window, reject if the size ≥ the user's limit, otherwise push. Limits come from a `TierPolicy` (Strategy) so new tiers need no code change; guard with a mutex (or per-user locks / sharding); for scale, move to Redis or token-bucket. **Expiring map:** hash map from key → (value, expiry) plus a min-heap by expiry; lazy deletion on `get` plus a background cleaner; a reader-writer lock for throughput.

**Q40. SOLID with one example each.**

- **S**: `Invoice` should not also save to the DB and print: split into three classes.
- **O**: add a new `Shape` subclass instead of editing an `if/else` area function.
- **L**: a `Square` that breaks `Rectangle` 's `setWidth` behavior violates LSP; a derived class must be usable anywhere the base is.
- **I**: don't force `Robot` to implement `eat()`; split `Workable` and `Eatable`.
- **D**: `Notifier` depends on a `MessageSender` interface injected through the constructor, not on `EmailSender` directly.

*(Next: additional expected questions.)*

## UNIT 16: More Expected Questions (Likely to Be Asked) With Answers

*These come from the same companies' patterns but weren't in your seniors' lists. Interviewers often ask them as follow-ups.*

**E1. Abstract class vs interface?** An abstract class can hold state, constructors and concrete methods plus at least one pure virtual/abstract method; a class can extend only one (in Java). An interface is a pure contract (no state in C++ by convention; in Java only constants, with `default` / `static` methods since Java 8); a class can implement many. Use an abstract class for shared code among related types, an interface for a capability that unrelated types can offer.

**E2. Can we create an object of an abstract class? Can we have a constructor in one?** No object can be instantiated directly, but pointers/references to it are fine, and it **can** have constructors (invoked by derived classes through the initializer list). It can also have data members and non-virtual methods.

**E3. What is the `this` pointer? Is it available in static functions?** A hidden pointer to the current object, passed as the first argument to every non-static member function. Used to disambiguate names, return `*this` for chaining, and pass the object elsewhere. **Not available in static functions** (they belong to the class, not an object).

**E4. Can a static member function access non-static members?** Not directly, since there is no `this`. It can only access static members, unless you pass it an object explicitly (`static void f(Box& b) { b.x = 1; }`).

**E5. What is a `const` member function? What is `mutable` ?** `int get() const` promises not to modify the object's members (so it can be called on const objects); `this` becomes `const T*`. `mutable` members can still be modified inside const functions (caches, mutex, access counters).

**E6. Static binding vs dynamic binding?** Static (early) binding: the function call is resolved at **compile time** from the static type (non-virtual, overloaded, templates, operators). Dynamic (late) binding: resolved at **run time** from the object's actual type through the vtable (virtual functions called via pointer/reference).

**E7. What is RTTI and `dynamic_cast` ?** Run-Time Type Information lets the program discover an object's real type (`typeid`, `dynamic_cast`). `dynamic_cast<Derived*> (basePtr)` performs a checked downcast on a **polymorphic** class (needs at least one virtual function) and returns `nullptr` if the cast is invalid (throws `bad_cast` for references). Using many `dynamic_cast` s is often a design smell: prefer virtual functions.

**E8. Inline functions: advantages and disadvantages?** The compiler may replace the call with the function body, removing call overhead and enabling optimization. Downsides: larger binary (code bloat, worse instruction cache), longer compile times, can't inline recursion or virtual calls (unless the type is known), and `inline` is only a hint. Putting definitions in headers requires `inline` to avoid ODR (multiple definition) violations.

**E9. Can you overload `main` ? Can you overload on return type?** No overloading by **return type alone** (the call `f(5)` doesn't tell the compiler which return type you want). `main` cannot be overloaded by users in C++ (it has special handling) and cannot be called recursively in C++ (it's allowed in C).

**E10. What is name mangling? What does `extern "C"` do?** C++ encodes the function name plus parameter types into a unique symbol (`_Z3addii`) so overloads get distinct linker names. `extern "C"` turns mangling off so C code (and C-linkage libraries) can call/link the function.

**E11. What are lvalues and rvalues? What does `std::move` do?** An **lvalue** has a name and persistent address (`x`); an **rvalue** is a temporary (`x + 1`, a function's return value). `std::move(x)` doesn't move anything: it **casts** `x` to an rvalue reference so that a move constructor/assignment can be chosen. After a move, the source is left valid but unspecified; don't use its value.

**E12. What is copy elision / RVO?** The compiler constructs a returned (or temporary) object **directly in the caller's memory**, skipping the copy/move. **Mandatory in C++17** when returning a prvalue (`return T();`); NRVO (named) is optional but common. So never write `return std::move(local);`: it blocks elision.

**E13. Pass by value vs reference vs pointer: when to use which?** By **const reference** for large read-only inputs (no copy). By **reference** for in/out params. By **pointer** when null is meaningful or you reassign it. By **value** for small types (int) or when you need your own copy (and then `std::move` into a member).

**E14. What is a template? Templates vs macros? What is specialization?** Templates generate type-safe code per type at compile time (`template<typename T> T max(T a, T b)`). Unlike macros, they are type checked, scoped, and evaluate arguments once. **Specialization** provides a custom implementation for a specific type (`template<> const char* max(const char*, const char*)`). Cost: code bloat and cryptic errors. Java generics instead use **type erasure** (single bytecode, no primitives as type args).

**E15. Is it safe to throw an exception from a constructor? From a destructor?** From a **constructor**: yes. It is the standard way to signal failure; fully constructed members and bases are destroyed, but the object's own destructor does **not** run, so wrap resources in RAII members to avoid leaks. From a **destructor**: no. If it happens during stack unwinding, `std::terminate` is called; destructors are `noexcept` by default.

**E16. What happens if a pure virtual function is called from a constructor?** The base-class version is invoked (the object is still of the base type). If it has no definition, you get a **link error or a runtime "pure virtual function called" crash**.

**E17. Association vs aggregation vs composition?** *Association:* "uses" (Doctor–Patient). *Aggregation:* has-a with a weak life-cycle bond (Team has Players; players survive the team). *Composition:* has-a with strong ownership (House has Rooms; rooms die with the house). In C++, composition is a member object; aggregation is a pointer/reference.

**E18. What is Dependency Injection and why is it useful?** Instead of a class creating its dependencies (`new EmailSender`), they are **passed in** (constructor, setter, interface). Benefits: loose coupling, easy **mocking in unit tests**, swappable implementations. It implements the Dependency Inversion Principle.

**E19. Factory vs Abstract Factory?** A **Factory (method)** creates one kind of product based on input. An **Abstract Factory** creates **families of related products** (e.g., `GuiFactory` producing `Button` and `Checkbox` for Windows vs Mac) behind interfaces.

**E20. Strategy vs State pattern?** Both delegate behavior to an object. **Strategy:** the *client* picks an interchangeable algorithm (sorting, payment). **State:** the object changes its own behavior as its *internal state* changes, and states typically trigger transitions (traffic light, vending machine, elevator).

**E21. Singleton vs a static class?** A singleton is a real object: it can implement interfaces, be passed around, lazily initialized, mocked. A static class (only static members) can't be polymorphic or injected. Singleton downsides: global state, hidden dependencies, test difficulty, thread-safety concerns.

**E22. How can you create an object only on the heap / only on the stack? Heap only:** make the destructor private/protected (and provide a `destroy()` method). **Stack only:** make `operator new` private (or delete it). **No instances:** private constructor, or an abstract class.

**E23. What is the difference between `delete` and `delete[]` ? What if you mismatch?** `delete` destroys one object; `delete[]` destroys every element of an array (calls each destructor and knows the array length via a hidden cookie). Mismatching is **undefined behavior** (leaks, crashes).

**E24. What are multiple vptrs? How are vtables handled in multiple inheritance?** With multiple inheritance of polymorphic bases, an object has **one vptr per polymorphic base subobject**, each pointing to the matching vtable portion. Casting to a base pointer adjusts the address by an offset to the right subobject, and virtual calls may go through small adjuster thunks.

**E25. Java: how do you achieve multiple inheritance? What about default-method conflicts?** By **implementing multiple interfaces**. If two interfaces provide the same `default` method, the class **must override** it (it can pick one via `InterfaceName.super.method()`).

**E26. Java: can you override a static or private method? Is a field polymorphic?** No. **Static methods are hidden** (resolved by the reference type); **private methods aren't inherited**; **fields are not polymorphic** (resolved by the reference's declared type, not the object). Only instance non-private non-final methods are overridden.

**E27. Java: rules for overriding?** Same name and parameter list; return type same or **covariant**; the access modifier cannot be **more restrictive**; cannot throw broader **checked** exceptions; can't override `final`, `static` or `private` methods; use `@Override` to catch mistakes.

**E28. Java: how do you create an immutable class?** Declare the class `final`, make all fields `private final`, no setters, initialize through the constructor, make **defensive copies** of mutable inputs and in getters. (`String`, `Integer` are immutable.) Benefits: thread safety, safe hash keys, cacheable.

**E29. Java: functional interface, lambda, marker interface?** A **functional interface** has exactly one abstract method (`Runnable`, `Comparator`), and a **lambda** is a concise implementation of it (`(a, b) -> a - b`). A **marker interface** has no methods and just tags a class (`Serializable`, `Cloneable`). In C++, a lambda is an anonymous function object: `[&](int x){ return x * k; }`.

**E30. Generics (Java) vs templates (C++)?** Templates: instantiated per type at compile time (full specialization, work with primitives and non-type parameters, code bloat). Generics: **type erasure**, one version of the bytecode, type checks at compile time only, cannot use primitives as type arguments, no `new T()`.

**E31. Why is `delete this` risky? When is it allowed?** It is legal only if the object was allocated with `new`, and you must never touch `this` or members afterwards (and nobody else may use the object). It's used in reference-counted or self-managing objects.

Otherwise avoid it.

**E32. What is the difference between `shared_ptr` and a raw pointer in a class hierarchy with virtual destructors?** A `shared_ptr<Base> p = make_shared<Derived>()` remembers the **actual type's deleter** at creation, so it destroys the Derived correctly even if `~Base` is non-virtual. A `unique_ptr<Base>` does not, so a virtual destructor is still required.

**E33. Quick check: what does this print?**

```cpp
class A { public: A() { cout << "A "; } virtual ~A() { cout << "~A "; } };
class B : public A { public: B() { cout << "B "; } ~B() { cout << "~B "; } };
int main() { A* p = new B; delete p; }
// Output: A B ~B ~A   (virtual destructor makes the full chain run)
// Without `virtual` on ~A, output: A B ~A   (and Derived is never cleaned up: UB)
```

**E34. What are the pitfalls of operator overloading?** Surprising semantics, breaking expectations (an `operator+` that mutates), losing short-circuit behavior with `&&` / `||`, ambiguous implicit conversions, and tricky member vs non-member choices. Rule: overload only when the meaning is obvious, keep related operators consistent (`==` with `!=`, `<`).

**E35. "Tell me about a time you used OOP in your project."** Use this shape: **Problem** (e.g., supporting several file-transfer strategies in your P2P project) → **Design** (an abstract `PieceSelectionStrategy` with `RarestFirst` and `Sequential` implementations → Strategy pattern) →**Why OOP helped** (add strategies without touching the downloader: Open/Closed) → **Result/trade-off**. Rehearse one such story per project.

*End of the Object-Oriented Programming notes, PYQs, and expected questions.*

---

## Part 2: OOP in C++ — Curated Tutorial Notes (#20 to #58)

> 📄 PDF version: [OOPS_Cpp_Curated_Notes.pdf](<OOPS_Cpp_Curated_Notes.pdf>)

*Notes: tutorials #20 to #58*

*Your original notes are in the same order you gave them. Grey boxes marked Extra, Correction or Revision are my additions.*

#### #20 Object Oriented Programming in C++

Why OOP? Procedural vs Object-Oriented, basic concepts and benefits

*In this series of tutorials we visualize object-oriented programming in C++. In the last lecture we discussed function overloading in C++.*

##### Why Object-Oriented Programming?

- C++ was designed with the main intention of adding object-oriented programming to the C language.
- As the size of a program increases, its readability, maintainability and bug-free nature decrease.
- This was the major problem with languages like C, which relied on functions or procedures (hence the

    name procedural programming language).
- As a result, the possibility of not addressing the problem adequately was high.
- Also, data was almost neglected and data security was easily compromised.
- Using classes solves this problem by modelling the program as a real-world scenario.

##### Procedure Oriented Programming vs Object-Oriented Programming

| Procedure Oriented Programming (POP) | Object-Oriented Programming (OOP) |
|---|---|
| Consists of writing a set of instructions for the computer to follow | Works on the concept of classes and objects |
| Main focus is on functions and not on the flow of data | A class is a template to create objects |
| Functions can use either local or global data | Treats data as a critical element |
| Data moves openly from function to function | Decomposes the problem into objects and builds data and functions around the objects |

##### Basic Concepts in Object-Oriented Programming

- **Classes** - basic template for creating objects
- **Objects** - basic run-time entities
- **Data Abstraction & Encapsulation** - wrapping data and functions into a single unit
- **Inheritance** - properties of one class can be inherited into others
- **Polymorphism** - ability to take more than one form
- **Dynamic Binding** - the code which will execute is not known until the program runs
- **Message Passing** - message (information) call format

##### Benefits of Object-Oriented Programming

- Better code reusability using objects and inheritance
- The principle of data hiding helps build secure systems
- Multiple objects can co-exist without any interference
- Software complexity can be easily managed

**Extra: The four pillars of OOP (easy analogy)**

Most textbooks and interviews group OOP into four pillars. Think of a **car**:

- **Encapsulation** - the engine internals are sealed inside the car; you only use the pedals and steering wheel (public interface).
- **Abstraction** - you know what pressing the accelerator does, not how fuel injection works.
- **Inheritance** - a SportsCar is a Car and automatically gets wheels, engine and brakes, then adds its own features.
- **Polymorphism** - the same action `drive()` behaves differently for a Truck, a Bike or a Bus.

#### #21 Classes, Public and Private Access Modifiers

C++ Tutorials for Beginners #21

*In this tutorial, we discuss classes, public and private access modifiers in C++.*

##### Why use classes instead of structures

Classes and structures are somewhat the same but still have some differences. For example, we cannot hide data in structures, which means that everything is public and can be accessed easily. This is a major drawback because structures cannot be used where data security is a major concern. Another drawback of structures is that we cannot add functions in them.

##### Classes in C++

Classes are user-defined data types and are a template for creating objects. Classes consist of variables and functions which are also called **class members**.

##### Public Access Modifier in C++

All the variables and functions declared under the public access modifier are available to everyone. They can be accessed both inside and outside the class. The dot (`.`) operator is used to access public data members directly.

##### Private Access Modifier in C++

All the variables and functions declared under a private access modifier can only be used inside the class. They cannot be used by any object or function outside the class.

An example program to demonstrate classes and public/private access modifiers is shown in Code Snippet 1.

```cpp
class Employee
{
    private:
        int a, b, c;
    public:
        int d, e;
        void setData(int a1, int b1, int c1); // Declaration
        void getData(){
            cout<<"The value of a is "<<a<<endl;
            cout<<"The value of b is "<<b<<endl;
            cout<<"The value of c is "<<c<<endl;
            cout<<"The value of d is "<<d<<endl;
            cout<<"The value of e is "<<e<<endl;
        }
};

void Employee :: setData(int a1, int b1, int c1){
    a = a1;
    b = b1;
    c = c1;
```

*Code Snippet 1: Class Program*

As shown in Code Snippet 1: (1) we created an “Employee” class; (2) three integer variables a, b and c were declared under the private access modifier; (3) two integer variables d and e were declared under the public access modifier; (4) the `setData` function was declared; (5) the `getData` function was defined and prints the values of all the variables; (6) `setData` was defined outside the class using the **scope resolution operator** (`::`). `setData` is used to assign values to the private members of the class.

An example to create the object of the class and use its members is shown in Code Snippet 2.

```
int main(){
    Employee harry;
    // harry.a = 134; --> This will throw an error as a is private
    harry.d = 34;
    harry.e = 89;
    harry.setData(1,2,4);
    harry.getData();
    return 0;
}
```

*Code Snippet 2: Creating Object Example*

As shown in Code Snippet 2: (1) we created an object “harry” of the class Employee; (2) we assigned values to d and e, which are public members. If we try to assign values to the private members, the compiler will throw an error; (3) we passed values to `setData` and finally called `getData`, which prints the values of all the variables.

***Output***

```
The value of a is 1
The value of b is 2
The value of c is 4
The value of d is 34
The value of e is 89
```

**Extra: struct vs class in C++**

In C++ the **only technical difference** is the default access: members of a `struct` are **public** by default, members of a `class` are **private** by default. Everything else (methods, constructors, inheritance) works in both. Convention: use `struct` for plain data bundles, `class` for objects with behaviour.

Tip: always keep **data private** and expose it through public functions (getters/setters). This is called encapsulation.

**Extra: Declaring a function inside vs outside the class**

A function written inside the class body is implicitly **inline**. A function that is only declared inside and defined outside needs `ClassName :: functionName` so the compiler knows which class it belongs to.

#### #22 OOPs Recap & Nesting of Member Functions

C++ Tutorials for Beginners #22

*In this tutorial, we discuss the nesting of member functions in C++.*

##### Object-Oriented Programming Recap

- Stroustrup initially named the C++ language “C with classes” because C++ was almost the same as C,

    with the new concept of classes added.
- Classes are an extension of structures in C.
- Structures had limitations: members are public and there are no methods.
- Classes have additional features over structures: they can have methods and properties.
- Classes can make some members public and some private.
- In C++, objects can be declared along with the class declaration (see Code Snippet 1).
- (Structures in C++ are typedef-ed.) Note: `harry.salary = 8` makes no sense if salary is private.

```cpp
class Employee{
    // Class definition
} harry, rohan, lovish;
```

*Code Snippet 1: Declaring Objects with Class Declaration*

##### Nesting of Member Functions

If one member function is called inside another member function of the same class, it is called **nesting of member functions**. A program to demonstrate this is shown below.

```cpp
class binary
{
private:
    string s;
    void chk_bin(void);

public:
    void read(void);
    void ones_compliment(void);
    void display(void);
```

*Code Snippet 2: Binary Class*

We created a `binary` class with a string `s` and a void function `chk_bin` as private members, and `read`, `ones_compliment` and `display` as public members. Their definitions follow.

```cpp
void binary::read(void)
{
    cout << "Enter a binary number" << endl;
    cin >> s;
}
```

*Code Snippet 3: Read Function*

`read` takes input from the user at runtime.

```cpp
void binary::chk_bin(void)
{
    for (int i = 0; i < s.length(); i++)
    {
        if (s.at(i) != '0' && s.at(i) != '1')
        {
            cout << "Incorrect binary format" << endl;
            exit(0);
        }
    }
}
```

*Code Snippet 4: Check Binary Function*

The `for` loop runs till the length of the string and the `if` inside checks whether the string contains any character other than 1 and 0. If it does, the function prints “Incorrect binary format”.

```cpp
void binary::ones_compliment(void)
{
    chk_bin();                       // <-- nesting of member functions
    for (int i = 0; i < s.length(); i++)
    {
        if (s.at(i) == '0')
            s.at(i) = '1';
        else
            s.at(i) = '0';
    }
}
```

*Code Snippet 5: One's Complement*

Inside `ones_compliment`, the `chk_bin` function is called: this is nesting of a member function. The loop then replaces 0 with 1 and 1 with 0.

```cpp
void binary::display(void)
{
    cout<<"Displaying your binary number"<<endl;
    for (int i = 0; i < s.length(); i++)
    {
        cout << s.at(i);
    }
    cout<<endl;
}
```

*Code Snippet 6: Display Function*

```cpp
int main()
{
    binary b;
    b.read();
    // b.chk_bin();   // not allowed: chk_bin is private
    b.display();
    b.ones_compliment();
    b.display();

    return 0;
```

*Code Snippet 7: Main Function*

We created an object `b` of type `binary` and called `read`, `display`, `ones_compliment` and `display`. The main thing to note is that `chk_bin` is **private**, so it cannot be accessed through the object directly. It can only be used inside the class or by a member function of the class.

**Extra: Required headers**

This program needs `#include <iostream>`, `#include <string>` and `using namespace std;`. (`exit(0)` also needs `<cstdlib>` on some compilers.)

**Extra: Why make helper functions private?**

`chk_bin` is an internal helper. Making it private means outside code cannot misuse it, and you can change how it works later without breaking anyone's code.

#### #23 Objects Memory Allocation & Arrays in Classes

C++ Tutorials for Beginners #23

##### Objects Memory Allocation in C++

The way memory is allocated to the variables and functions of a class is different, even though both belong to the same class.

- Memory is allocated to the **variables** of the class only when the **object is created**. No memory is

    allocated when the class is merely declared.
- Variables can hold different values for different objects, so **every object has its own copy** of all the

    variables of the class.
- Memory for **functions** is allocated **only once**, when the class is declared. Objects don’t have individual

    copies of functions; **one copy is shared** among all objects.

| Member type | Memory allocated | Copies |
|---|---|---|
| Data members (non-static) | When an object is created | One per object |
| Member functions | Once, when the class is defined | One, shared by all objects |

##### Arrays in Classes

Arrays store multiple values of the same type in sequential order. Instead of making many separate variables, one array can hold them all. An example of using arrays in a class:

```cpp
class Shop
{
    int itemId[100];
    int itemPrice[100];
    int counter;

public:
    void initCounter(void) { counter = 0; }
    void setPrice(void);
    void displayPrice(void);
```

*Code Snippet 1: Shop Class*

The Shop class has `itemId[100]`, `itemPrice[100]` (integer arrays) and `counter` as private members, and `initCounter`, `setPrice`, `displayPrice` as public members.

```cpp
void Shop ::setPrice(void)
{
    cout << "Enter Id of your item no " << counter + 1 << endl;
    cin >> itemId[counter];
    cout << "Enter Price of your item" << endl;
    cin >> itemPrice[counter];
    counter++;
}
```

*Code Snippet 2: Set Price Function*

`setPrice` takes `itemId` and `itemPrice` from the user at runtime. The counter is incremented by one each time it runs.

```cpp
void Shop ::displayPrice(void)
{
    for (int i = 0; i < counter; i++)
    {
        cout << "The Price of item with Id " << itemId[i] << " is " << itemPrice[i] << endl;
    }
}
```

*Code Snippet 3: Display Price Function*

```cpp
int main()
{
    Shop dukaan;
    dukaan.initCounter();
    dukaan.setPrice();
    dukaan.setPrice();
    dukaan.setPrice();
    dukaan.displayPrice();
    return 0;
}
```

*Code Snippet 4: Main Function*

We created an object `dukaan` of type Shop, called `initCounter`, then called `setPrice` three times (loops can also be used to call a function multiple times) and finally `displayPrice`. For item 1 we entered ID 1001 and price 12; item 2: 1002 and 23; item 3: 1003 and 34.

***Output***

```
The Price of item with Id 1001 is 12
The Price of item with Id 1002 is 23
The Price of item with Id 1003 is 34
```

**Extra: Remember to initialise**

Local objects don't zero their data automatically. That is why `initCounter()` is needed here. In a few chapters (Constructors) you will see how a constructor does this job automatically. Also note there is no check for more than 100 items; real code should guard against it.

#### #24 Static Data Members & Methods

C++ Tutorials for Beginners #24

##### Static Data Members in C++

When a static data member is created, there is only a **single copy** of it, shared between all the objects of the class. As discussed in the previous lecture, non-static data members get an individual copy for every object.

##### Static Methods in C++

Static methods are independent of any particular object. Static methods can **only access static data members and other static methods**. They are called using the **scope resolution operator** with the class name.

```cpp
class Employee
{
    int id;
    static int count;

public:
    void setData(void)
    {
        cout << "Enter the id" << endl;
        cin >> id;
        count++;
    }
    void getData(void)
    {
        cout << "The id of this employee is " << id
             << " and this is employee number " << count << endl;
    }

    static void getCount(void){
        // cout<<id; // throws an error
        cout<<"The value of count is "<<count<<endl;
```

*Code Snippet 1: Employee Class*

- `id` (non-static) and `count` (static) are private members.
- `setData` takes `id` from the user and increments `count` each time it runs.
- `getData` prints `id` and `count`.
- `getCount` is static: if it tries to touch a non-static member (like `id`), the compiler throws an error.

```cpp
// Count is the static data member of class Employee
int Employee::count; // Default value is 0

int main()
{
    Employee harry, rohan, lovish;
    // harry.id = 1;
    // harry.count = 1; // cannot do this as id and count are private

    harry.setData();
    harry.getData();
    Employee::getCount();

    rohan.setData();
    rohan.getData();
    Employee::getCount();

    lovish.setData();
```

*Code Snippet 2: main Program*

- The static variable `count` is defined outside the class; its default value is 0.
- Objects `harry`, `rohan` and `lovish` are created.
- For each object, `setData` and `getData` are called through the object, while `getCount` is called with the

    class name and scope resolution operator because it is a static method.

Example run: for `harry` we entered ID 1, for `rohan` ID 2, for `lovish` ID 3. The output shows each ID and the running count of employees.

***Output***

```
The id of this employee is 1 and this is employee number 1
The value of count is 1
The id of this employee is 2 and this is employee number 2
The value of count is 2
The id of this employee is 3 and this is employee number 3
The value of count is 3
```

**Correction: Static methods and objects**

The notes say static methods are “independent of any object and class”. More precisely: a static method belongs to the **class itself**, not to any one object, so it has no `this` pointer. It is normally called as `ClassName::method()`, though C++ also allows `obj.method()`.

**Extra: Why the definition outside the class?**

A static data member is only declared inside the class. It must be **defined once** outside (`int Employee::count;`) so that memory is actually reserved for it. This is a very common beginner error.

#### #25 Array of Objects & Passing Objects as Function Arguments

C++ Tutorials for Beginners #25

##### Array of Objects in C++

An array of objects is declared the same way as an array of any other data type; its elements are objects of a class. Using an array is more convenient than creating many objects individually.

```cpp
class Employee
{
    int id;
    int salary;

public:
    void setId(void)
    {
        salary = 122;
        cout << "Enter the id of employee" << endl;
        cin >> id;
    }

    void getId(void)
    {
        cout << "The id of this employee is " << id << endl;
```

*Code Snippet 1: Employee Class*

`setId` assigns 122 to `salary` and takes `id` from the user. `getId` prints the `id`.

```cpp
int main()
{
    // Employee harry, rohan, lovish, shruti;
    // harry.setId();
    // harry.getId();
    Employee fb[4];
    for (int i = 0; i < 4; i++)
    {
        fb[i].setId();
        fb[i].getId();
    }

    return 0;
```

*Code Snippet 2: main program*

We created an array `fb` of size 4 of type Employee. A `for` loop runs `setId` and `getId` for each element. As you input an ID for an employee, the program prints that employee’s ID.

##### Passing Objects as Function Arguments

Objects can be passed as function arguments. This is useful when we want to assign values using the objects that were passed in.

```cpp
class complex{
    int a;
    int b;

    public:
        void setData(int v1, int v2){
            a = v1;
            b = v2;
        }

        void setDataBySum(complex o1, complex o2){
            a = o1.a + o2.a;
            b = o1.b + o2.b;
        }

        void printNumber(){
```

*Code Snippet 3: Complex Class*

- `setData` assigns values to the private members `a` and `b`.
- `setDataBySum` adds the values of two objects and assigns the result to `a` and `b`.
- `printNumber` prints `a` and `b`.

```cpp
int main(){
    complex c1, c2, c3;
    c1.setData(1, 2);
    c1.printNumber();

    c2.setData(3, 4);
    c2.printNumber();

    c3.setDataBySum(c1, c2);
    c3.printNumber();
```

*Code Snippet 4: main program 2*

***Output***

```
Your complex number is 1 + 2i
Your complex number is 3 + 4i
Your complex number is 4 + 6i
```

**Extra: Pass by value vs pass by reference**

Here `o1` and `o2` are **copies** of `c1` and `c2` (pass by value), which invokes the copy constructor (see #34). For big objects it is more efficient to write `complex &o1` or `const complex &o1`. The function can still read `o1.a` because it is a member of the same class.

#### #26 Friend Functions in C++

C++ Tutorials for Beginners #26

Friend functions are functions that have the right to access the **private** data members of a class even though they are not defined inside the class. It is necessary to write the **prototype** of the friend function inside the class. Note that writing the prototype with the `friend` keyword does **not** make the function a member of the class.

```cpp
class Complex{
    int a, b;
    friend Complex sumComplex(Complex o1, Complex o2);
    public:
        void setNumber(int n1, int n2){
            a = n1;
            b = n2;
        }

        // Above 'friend' line means that the non-member function sumComplex
        // is allowed to do anything with my private parts (members)
        void printNumber(){
            cout<<"Your number is "<<a<<" + "<<b<<"i"<<endl;
        }
};

Complex sumComplex(Complex o1, Complex o2){
    Complex o3;
    o3.setNumber((o1.a + o2.a), (o1.b + o2.b));
```

*Code Snippet 1: Complex Class*

The Complex class has private `a`, `b`, public `setNumber`, `printNumber`, and the friend prototype of `sumComplex`. Inside `sumComplex`, an object `o3` is created and `setNumber` is called with the sum of the corresponding parts of `o1` and `o2`.

```cpp
int main(){
    Complex c1, c2, sum;
    c1.setNumber(1, 4);
    c1.printNumber();

    c2.setNumber(5, 8);
    c2.printNumber();

    sum = sumComplex(c1, c2);
    sum.printNumber();
```

*Code Snippet 2: main Program*

***Output***

```
Your number is 1 + 4i
Your number is 5 + 8i
Your number is 6 + 12i
```

##### Properties of Friend Function

- Not in the scope of the class.
- Since it is not in the scope of the class, it cannot be called from the object of that class, e.g.

    `c1.sumComplex()` is invalid.
- A friend function can be invoked without the help of any object.
- Usually contains objects as arguments.
- Can be declared in the public or private section of the class; it makes no difference.
- It cannot access the members directly by their names; it needs `object_name.member_name` to access

    any member.

**Extra: Real-life analogy**

Private data is like your house. A friend is someone you hand the key to. They are not part of your family (class), but they can enter. Use friends sparingly: too many weakens encapsulation.

#### #27 Friend Classes & Member Friend Functions

C++ Tutorials for Beginners #27

##### Member Friend Functions in C++

A friend function has access to the private members of the class in which it is declared as a friend. Here, individual **member functions of another class** are made friends. Only those specific functions get the access.

```cpp
class Complex
{
    int a, b;
    // Individually declaring functions as friends
    friend int Calculator ::sumRealComplex(Complex, Complex);
    friend int Calculator ::sumCompComplex(Complex, Complex);

public:
    void setNumber(int n1, int n2)
    {
        a = n1;
        b = n2;
    }

    void printNumber()
    {
        cout << "Your number is " << a << " + " << b << "i" << endl;
```

*Code Snippet 1: Friend function example (Complex class)*

`sumRealComplex` and `sumCompComplex` are member functions of Calculator that are friends of Complex, so they can access all private members of Complex.

##### Friend Classes in C++

A friend class has permission to access the private members of the class in which it is declared as a friend. If a class is made a friend of another class, it can access **all** private members of that class.

```cpp
// Forward declaration
class Complex;

class Calculator
{
public:
    int add(int a, int b)
    {
        return (a + b);
    }

    int sumRealComplex(Complex, Complex);
```

*Code Snippet 2: Calculator Class*

`Complex` is declared at the top: this is called a **forward declaration**. It tells the compiler that this class is defined somewhere further down in the code. Calculator has three public member functions: `add`, `sumRealComplex` and `sumCompComplex`.

```cpp
class Complex
{
    int a, b;
    // Individually declaring functions as friends
    // friend int Calculator ::sumRealComplex(Complex, Complex);
    // friend int Calculator ::sumCompComplex(Complex, Complex);

    // Aliter: Declaring the entire Calculator class as friend
    friend class Calculator;

public:
    void setNumber(int n1, int n2)
    {
        a = n1;
        b = n2;
    }

    void printNumber()
    {
        cout << "Your number is " << a << " + " << b << "i" << endl;
    }
};

int Calculator ::sumRealComplex(Complex o1, Complex o2)
{
    return (o1.a + o2.a);
}
```

*Code Snippet 3: Complex Class*

Complex has private `a`, `b` and public `setNumber`, `printNumber`. At the end, `sumRealComplex` adds the real parts and `sumCompComplex` adds the imaginary parts.

```cpp
int main()
{
    Complex o1, o2;
    o1.setNumber(1, 4);
    o2.setNumber(5, 7);
    Calculator calc;
    int res = calc.sumRealComplex(o1, o2);
    cout << "The sum of real part of o1 and o2 is " << res << endl;
    int resc = calc.sumCompComplex(o1, o2);
    cout << "The sum of complex part of o1 and o2 is " << resc << endl;
    return 0;
}
```

*Code Snippet 4: Main Program*

***Output***

```
The sum of real part of o1 and o2 is 6
The sum of complex part of o1 and o2 is 11
```

**Extra: Friend rules to remember**

- Friendship is **not mutual**: if A makes B a friend, A cannot automatically touch B's private data.
- Friendship is **not inherited** and **not transitive** (a friend of my friend is not my friend).
- Either list individual functions as friends, or make the whole class a friend with `friend class Calculator;`.

#### #28 More on Friend Functions (Examples)

C++ Tutorials for Beginners #28

As discussed, friend functions can access the private data members of other classes. Here are two more examples.

##### Friend Function Example 1

```cpp
class Y;

class X{
    int data;
    public:
        void setValue(int value){
            data = value;
        }
    friend void add(X, Y);
};

class Y{
    int num;
    public:
        void setValue(int value){
            num = value;
        }
    friend void add(X, Y);
};
```

*Code Snippet 1: Friend Function Example 1*

- Class `Y` is forward-declared so the compiler knows it exists.
- Class `X` has private `data` and public `setValue`; `add` is declared as its friend.
- Class `Y` has private `num` and public `setValue`; `add` is also its friend.
- `add` is defined to sum the private data of an `X` object and a `Y` object and print it.

```cpp
int main(){
    X a1;
    a1.setValue(3);

    Y b1;
    b1.setValue(15);

    add(a1, b1);
```

*Code Snippet 2: Main Program*

Output: the sum of both values, which is **18**.

##### Friend Function Example 2 (swapping)

```cpp
class c2;

class c1{
    int val1;
    friend void exchange(c1 & , c2 &);
    public:
        void indata(int a){
            val1 = a;
        }

        void display(void){
            cout<< val1 <<endl;
        }
};

class c2{
    int val2;
    friend void exchange(c1 &, c2 &);
    public:
        void indata(int a){
            val2 = a;
        }

        void display(void){
            cout<< val2 <<endl;
        }
};
```

*Code Snippet 3: Friend Function Example 2*

- `c2` is forward-declared at the top.
- `c1` has private `val1`, public `indata` (sets it) and `display` (prints it), and declares the friend `exchange`

    taking **references** to `c1` and `c2`.
- `c2` is similar, with private `val2`.
- `exchange` swaps the two private values using a temporary variable.

```cpp
int main(){
    c1 oc1;
    c2 oc2;

    oc1.indata(34);
    oc2.indata(67);
    exchange(oc1, oc2);

    cout<<"The value of c1 after exchanging becomes: ";
    oc1.display();
    cout<<"The value of c2 after exchanging becomes: ";
    oc2.display();
```

*Code Snippet 4: Main program*

***Output***

```
The value of c1 after exchanging becomes: 67
The value of c2 after exchanging becomes: 34
```

**Extra: Why references in Example 2?**

`exchange(c1 &x, c2 &y)` receives the **original objects** (not copies), so the swap really changes `oc1` and `oc2`. In Example 1 (`add`) copies are fine because nothing needs to be modified.

#### #29 Constructors in C++

C++ Tutorials for Beginners #29

A **constructor** is a special member function with the **same name as the class**. It has no return type. Constructors are used to initialize the objects of their class and are **automatically invoked whenever an object is created**.

##### Important Characteristics of Constructors

- A constructor should be declared in the public section of the class
- They are automatically invoked whenever the object is created
- They cannot return values and do not have return types
- They can have default arguments
- We cannot refer to their address `#include <iostream>`

```
using namespace std;

class Complex
{
    int a, b;

public:
    // Creating a Constructor
    // Constructor is a special member function with the same name as the class.
    // It is used to initialize the objects of its class
    // It is automatically invoked whenever an object is created

    Complex(void); // Constructor declaration

    void printNumber()
    {
        cout << "Your number is " << a << " + " << b << "i" << endl;
    }
};

Complex ::Complex(void) // ----> This is a default constructor as it takes no parameters
```

*Code Snippet 1: Constructor Example Program*

The default constructor assigns values to `a` and `b`. Whenever a new object is created this constructor runs, and if no parameters are passed it is called a **default constructor**.

```cpp
int main()
{
    Complex c1, c2, c3;
    c1.printNumber();
    c2.printNumber();
    c3.printNumber();

    return 0;
```

*Code Snippet 2: Main Program*

When the objects `c1`, `c2` and `c3` are created, the constructor runs for each object and assigns the values. So every `printNumber()` call prints the values assigned by the constructor.

***Output***

```
Your number is 10 + 0i
Your number is 10 + 0i
Your number is 10 + 0i
```

**Extra: What if you don't write a constructor?**

The compiler supplies an invisible **default constructor** that does nothing useful (built-in members stay uninitialised/garbage). As soon as you write any constructor yourself, the compiler stops supplying that default one.

#### #30 Parameterized and Default Constructors

C++ Tutorials for Beginners #30

**Parameterized constructors** take one or more parameters. **Default constructors** take no parameters. Constructors are written in the public section and have no return type.

##### Parameterized Constructor - Example 1

```
#include<iostream>
using namespace std;

class Complex
{
    int a, b;

public:
    Complex(int, int); // Constructor declaration

    void printNumber()
    {
        cout << "Your number is " << a << " + " << b << "i" << endl;
    }
};

Complex ::Complex(int x, int y) // ----> parameterized constructor: takes 2 parameters
```

*Code Snippet 1: Parameterized Constructor Example Program 1*

```cpp
int main(){
    // Implicit call
    Complex a(4, 6);
    a.printNumber();

    // Explicit call
    Complex b = Complex(5, 7);
    b.printNumber();
```

*Code Snippet 2: Main Program*

- The constructor is called **implicitly** for object `a` with values 4 and 6.
- The constructor is called **explicitly** for object `b` with values 5 and 7.

***Output***

```
Your number is 4 + 6i
Your number is 5 + 7i
```

##### Parameterized Constructor - Example 2

```cpp
#include<iostream>
using namespace std;

class Point{
    int x, y;
    public:
        Point(int a, int b){
            x = a;
            y = b;
        }

        void displayPoint(){
            cout<<"The point is ("<<x<<", "<<y<<")"<<endl;
```

*Code Snippet 3: Parameterized Constructor Example Program 2*

```cpp
int main(){
    Point p(1, 1);
    p.displayPoint();

    Point q(4, 6);
    q.displayPoint();
    return 0;
```

*Code Snippet 4: Main Program*

***Output***

```
The point is (1, 1)
The point is (4, 6)
```

**Extra: Implicit vs explicit call**

`Complex a(4, 6);` is the short, normal style. `Complex b = Complex(5, 7);` builds a temporary object and initialises `b` from it. Both give the same result here.

#### #31 Constructor Overloading

C++ Tutorials for Beginners #31

**Constructor overloading** means one class can have **multiple constructors with different parameters**. The compiler automatically runs the constructor that matches the arguments. For example, if a class has constructors taking 0, 1 and 2 arguments, passing 1 argument runs the one-argument constructor.

```cpp
#include <iostream>
using namespace std;

class Complex
{
    int a, b;

public:
    Complex(){
        a = 0;
        b = 0;
    }

    Complex(int x, int y)
    {
        a = x;
        b = y;
    }

    Complex(int x){
        a = x;
        b = 0;
    }
```

*Code Snippet 1: Constructor Overloading Program Example*

- Default constructor (no parameters): sets both to 0.
- Two-parameter constructor: sets `a` and `b`.
- One-parameter constructor: sets `a` and keeps `b` = 0.

```cpp
int main()
{
    Complex c1(4, 6);   // runs the 2-parameter constructor
    c1.printNumber();

    Complex c2(5);      // runs the 1-parameter constructor
    c2.printNumber();

    Complex c3;         // runs the default constructor
    c3.printNumber();
```

*Code Snippet 2: Main Program*

***Output***

```
Your number is 4 + 6i
Your number is 5 + 0i
Your number is 0 + 0i
```

**Extra: Overloading rule**

Overloaded constructors must differ in the **number or types of parameters** (the return type does not count, and constructors have none anyway). The same idea applies to normal function overloading.

#### #32 Constructors With Default Arguments

C++ Tutorials for Beginners #32

Default arguments of a constructor are provided in the constructor **declaration**. If values are not provided when calling the constructor, the defaults are used automatically.

```cpp
#include<iostream>
using namespace std;

class Simple{
    int data1;
    int data2;
    int data3;

    public:
        Simple(int a, int b=9, int c=8){
            data1 = a;
            data2 = b;
            data3 = c;
        }

        void printData();
};
```

*Code Snippet 1: Constructor with Default Arguments Program Example*

The constructor takes three parameters and assigns them to `data1`, `data2` and `data3`. The values 9 and 8 are the default values for `b` and `c`.

```cpp
int main(){
    Simple s(12, 13);
    s.printData();
    return 0;
}
```

*Code Snippet 2: Main Program*

Here `s(12, 13)` passes values for `a` and `b` only, so `c` takes its default value automatically.

***Output***

```
The value of data1, data2 and data3 is 12, 13 and 8
```

The constructor assigned 12 and 13 to the first two variables, but no value was passed for the third, so it used the default value 8.

**Correction: Default arguments go from the right**

Only the **rightmost** parameters can have defaults. `Simple(int a, int b=9, int c=8)` is valid; `Simple(int a=1, int b, int c)` is not. Also, don't combine this with a separate no-argument constructor in a way that makes a call ambiguous.

#### #33 Dynamic Initialization of Objects Using Constructors

C++ Tutorials for Beginners #33

**Dynamic initialization** means the object is initialized at **run time** (values come from the user while the program runs). Using constructors for this is helpful when the data comes in different formats.

```cpp
#include<iostream>
using namespace std;

class BankDeposit{
    int principal;
    int years;
    float interestRate;
    float returnValue;

    public:
        BankDeposit(){}
        BankDeposit(int p, int y, float r); // r can be a value like 0.04
        BankDeposit(int p, int y, int r);   // r can be a value like 14
```

*Code Snippet 1: Dynamic Initialization of Objects using Constructor Example*

```cpp
BankDeposit :: BankDeposit(int p, int y, float r)
{
    principal = p;
    years = y;
    interestRate = r;
    returnValue = principal;
    for (int i = 0; i < y; i++)
    {
        returnValue = returnValue * (1+interestRate);
    }
}

BankDeposit :: BankDeposit(int p, int y, int r)
{
    principal = p;
    years = y;
    interestRate = float(r)/100;
    returnValue = principal;
    for (int i = 0; i < y; i++)
    {
        returnValue = returnValue * (1+interestRate);
    }
}

void BankDeposit :: show(){
    cout<<endl<<"Principal amount was "<<principal
        << ". Return value after "<<years
```

*Code Snippet 2: Definition of Constructors and Function*

- The **float** constructor stores `r` directly as `interestRate` (e.g. 0.05). A loop then repeatedly multiplies

    `returnValue` by (1 + interestRate) for each year.
- The **int** constructor converts `r` to float and divides by 100 (e.g. 5 becomes 0.05), then does the same

    loop.
- `show` prints the principal, number of years and the return value.

```cpp
int main(){
    BankDeposit bd1, bd2, bd3;
    int p, y;
    float r;
    int R;

    cout<<"Enter the value of p y and r"<<endl;
    cin>>p>>y>>r;
    bd1 = BankDeposit(p, y, r);
    bd1.show();

    cout<<"Enter the value of p y and R"<<endl;
    cin>>p>>y>>R;
    bd2 = BankDeposit(p, y, R);
    bd2.show();
```

*Code Snippet 3: Main Program*

- Objects `bd1`, `bd2`, `bd3` are created (using the default constructor).
- Values for `p`, `y`, and float `r` are read at run time; the **float** constructor runs for `bd1`.
- Then `p`, `y` and int `R` are read; the **int** constructor runs for `bd2`.

***Output***

```
Enter the value of p y and r
100 1 0.05
Principal amount was 100. Return value after 1 years is 105

Enter the value of p y and R
100 1 5
```

The first time 100, 1 and 0.05 are entered and the return value is 105; the second time 100, 1 and 5 are entered and it is again 105. The compiler figures out, by looking at the data type, which constructor to run.

#### #34 Copy Constructor

C++ Tutorials for Beginners #34

A **copy constructor** creates a copy of another object. If we want one object to resemble another, we use a copy constructor. If no copy constructor is written, the compiler supplies its own.

```cpp
#include<iostream>
using namespace std;

class Number{
    int a;
    public:
        Number(){
            a = 0;
        }

        Number(int num){
            a = num;
        }
        // When no copy constructor is found, compiler supplies its own copy constructor
        Number(Number &obj){
            cout<<"Copy constructor called!!!"<<endl;
            a = obj.a;
        }

        void display(){
```

*Code Snippet 1: Copy Constructor Example Program*

- Default constructor: sets `a` to 0.
- Parameterized constructor: sets `a` to `num`.
- Copy constructor: takes a **reference to an object of its own class** and copies `a` from it.
- `display` prints `a`.

```cpp
int main(){
    Number x, y, z(45), z2;
    x.display();
    y.display();
    z.display();

    Number z1(z); // Copy constructor invoked
    z1.display();

    z2 = z; // Copy constructor NOT called (z2 already exists)
    z2.display();

    Number z3 = z; // Copy constructor invoked (z3 is being created)
    z3.display();
```

*Code Snippet 2: Main Program*

- `Number z1(z);` - copy constructor invoked, `z` is passed to `z1`.
- `z2 = z;` - **not** a copy constructor call, because `z2` was already created; it is plain assignment.
- `Number z3 = z;` - copy constructor **is** invoked, because `z3` is being created in that statement.

***Output*** `The number for this object is 0`

```
The number for this object is 0
The number for this object is 45
Copy constructor called!!!
The number for this object is 45
The number for this object is 45
Copy constructor called!!!
The number for this object is 45
```

**Extra: Why the parameter is a reference (&)**

If a copy constructor took its argument by value, copying the argument would need the copy constructor... which would recurse forever. That is why it must be `Number(Number &obj)` (usually `const Number &obj`).

**Extra: Shallow vs deep copy**

The compiler's default copy constructor copies each member as-is (a **shallow** copy). That is fine for plain `int`s, but if the class holds a raw pointer (from `new`), both objects would point to the **same memory**. In such classes write your own copy constructor to make a **deep copy**.

#### #35 Destructor in C++

C++ Tutorials for Beginners #35

A **destructor** is a function that is called when the object is **destroyed**. A destructor never takes an argument and never returns a value. Its name is the class name preceded by a tilde (`~`).

```cpp
#include<iostream>
using namespace std;

// Destructor never takes an argument nor does it return any value
int count=0;

class num{
    public:
        num(){
            count++;
            cout<<"This is the time when constructor is called for object number "<<count<<endl;
        }

        ~num(){
            cout<<"This is the time when my destructor is called for object number "<<count<<endl;
```

*Code Snippet 1: Destructor Example Program*

- A global variable `count` is initialised to 0.
- The constructor increments `count` and prints it. It runs every time a new object is created.
- The destructor prints `count` and then decrements it. It runs every time an object is destroyed.

```cpp
int main(){
    cout<<"We are inside our main function"<<endl;
    cout<<"Creating first object n1"<<endl;
    num n1;
    {
        cout<<"Entering this block"<<endl;
        cout<<"Creating two more objects"<<endl;
        num n2, n3;
        cout<<"Exiting this block"<<endl;
    }
    cout<<"Back to main"<<endl;
    return 0;
}
```

*Code Snippet 2: Main Program*

- `n1` is created: the constructor runs.
- Inside the inner block, `n2` and `n3` are created: the constructor runs for both. When the block ends, the

    destructor runs for both.
- When the program ends, the destructor for `n1` runs.

***Output***

```
We are inside our main function
Creating first object n1
This is the time when constructor is called for object number 1
Entering this block
Creating two more objects
This is the time when constructor is called for object number 2
This is the time when constructor is called for object number 3
Exiting this block
This is the time when my destructor is called for object number 3
This is the time when my destructor is called for object number 2
Back to main
This is the time when my destructor is called for object number 1
```

**Extra: Destruction order**

Objects are destroyed in the **reverse order** of creation (last created, first destroyed). That is why `n3` is destroyed before `n2` in the output. Destructors are typically used to release resources, e.g. `delete` memory that the constructor allocated with `new`.

#### #36 Inheritance & Its Different Types

C++ Tutorials for Beginners #36

In this tutorial, we discuss inheritance in C++.

##### Inheritance in C++ - an Overview

- Reusability is a very important feature of OOP
- In C++ we can reuse a class and add additional features to it
- Reusing classes saves time and money
- Reusing already tested and debugged classes saves the effort of developing and debugging the same

    thing again

##### What is Inheritance in C++?

- The concept of reusability in C++ is supported using inheritance
- We can reuse the properties of an existing class by inheriting it
- The existing class is called a **base class**
- The new class which is inherited from the base class is called a **derived class**
- There are different types of inheritance in C++

##### Forms of Inheritance in C++

- Single Inheritance
- Multiple Inheritance
- Hierarchical Inheritance
- Multilevel Inheritance
- Hybrid Inheritance

##### Single Inheritance

A derived class is inherited from **only one** base class. Example: classes “employee” and “programmer”. If “programmer” is inherited from “employee”, the programmer class can now use the functionalities of the employee class.

##### Multiple Inheritance

One derived class is inherited from **more than one** base class. Example: “employee”, “assistant” and “programmer”. If “programmer” is inherited from both “employee” and “assistant”, it can use the functionalities of both.

##### Hierarchical Inheritance

**Several derived classes** are inherited from a **single base class**. Example: “employee”, “manager” and “programmer”. If “programmer” and “manager” are both inherited from “employee”, both can use the functionalities of the employee class.

##### Multilevel Inheritance

One derived class is inherited from **another derived class**. Example: “animal”, “mammal” and “cow”. “mammal” is inherited from “animal” and “cow” from “mammal”, so mammal can use animal’s functionality and cow can use mammal’s functionality (and, through it, animal’s too).

##### Hybrid Inheritance

A **combination of multiple and multilevel** (or other types of) inheritance. A class is derived from two classes as in multiple inheritance, but one of the parent classes is itself derived from another. Example: “animal”, “mammal”, “bird” and “bat”. “mammal” and “bird” are inherited from “animal”, and “bat” is inherited from both “mammal” and “bird”.

| Type | Structure | Example |
|---|---|---|
| Single | A -> B | employee -> programmer |
| Multiple | A, B -> C | employee, assistant -> programmer |
| Hierarchical | A -> B, A -> C | employee -> manager, programmer |
| Multilevel | A -> B -> C | animal -> mammal -> cow |
| Hybrid | A -> B, A -> C, B and C -> D | animal -> mammal, bird -> bat |

**Extra: The “is-a” test** Use inheritance only when the sentence “Derived **is a** Base” is true (a Programmer is an Employee). If it is only “has a” (a Car has an Engine), use a member object instead (composition).

#### #37 Inheritance Syntax & Visibility Mode

C++ Tutorials for Beginners #37

Inheritance is the process of inheriting the attributes of a base class by a derived class. The syntax is:

```cpp
// Derived Class syntax
class {{derived-class-name}} : {{visibility-mode}} {{base-class-name}}
{
    class members/methods/etc...
};
```

*Code Snippet 1: Derived Class syntax*

- After the `class` keyword write the derived class name, then a `:` sign.
- After `:` write the visibility mode and then the base class name.

##### Note

- **Default visibility mode is private**
- **Public visibility mode**: public members of the base class become public members of the derived class
- **Private visibility mode**: public members of the base class become private members of the derived class
- **Private members are never inherited** (not accessible in the derived class)

```cpp
#include <iostream>
using namespace std;

// Base Class
class Employee
{
public:
    int id;
    float salary;
    Employee(int inpId)
    {
        id = inpId;
        salary = 34.0;
    }
    Employee() {}
};

// Creating a Programmer class derived from Employee Base class
class Programmer : public Employee
{
public:
    int languageCode;
    Programmer(int inpId)
    {
        id = inpId;
        languageCode = 9;
    }
    void getData(){
        cout<<id<<endl;
```

*Code Snippet 2: Inheritance Example Program*

- `Employee` has public `id` and `salary`, a parameterized constructor (sets `id`, and `salary` to 34) and a

    default constructor.
- `Programmer` inherits `Employee` with visibility mode **public**, adds public `languageCode`, a

    parameterized constructor, and `getData`, which prints `id`.

```cpp
int main()
{
    Employee harry(1), rohan(2);
    cout << harry.salary << endl;
    cout << rohan.salary << endl;
    Programmer skillF(10);
    cout << skillF.languageCode<<endl;
    cout << skillF.id<<endl;
    skillF.getData();
    return 0;
}
```

*Code Snippet 3: Main Program*

***Output***

```
34
34
9
10
10
```

**Extra: Why** `Employee() {}` **is needed**

When `Programmer`'s constructor runs, the base `Employee` part is constructed first. Since `Programmer(int)` doesn't mention which `Employee` constructor to use, C++ calls the **default** `Employee()`. Without it the code would not compile. (See #46 for how to call a specific base constructor.)

#### #38 Single Inheritance Deep Dive

C++ Tutorials for Beginners #38

**Single inheritance**: a derived class inherits from only one base class. For example, if “programmer” inherits from “employee”, the programmer class can now use the functionalities of employee.

```cpp
class Base
{
    int data1; // private by default and is not inheritable
public:
    int data2;
    void setData();
    int getData1();
    int getData2();
};

void Base ::setData(void)
{
    data1 = 10;
    data2 = 20;
}

int Base::getData1()
{
    return data1;
}

int Base::getData2()
```

*Code Snippet 1: Base Class*

- `Base` has private `data1` and public `data2`.
- `setData` assigns 10 and 20; `getData1` / `getData2` return the values.

```cpp
class Derived : public Base
{ // Class is being derived publicly
    int data3;

public:
    void process();
    void display();
};

void Derived ::process()
{
    data3 = data2 * getData1();
}

void Derived ::display()
{
    cout << "Value of data 1 is " << getData1() << endl;
```

*Code Snippet 2: Derived Class*

- `Derived` inherits `Base` publicly and has private `data3`.
- `process` multiplies `data2` and `data1` and stores the result in `data3`. (It uses `getData1()` because

    `data1` is private in the base.)
- `display` prints `data1`, `data2` and `data3`.

```cpp
int main()
{
    Derived der;
    der.setData();
    der.process();
    der.display();

    return 0;
```

*Code Snippet 3: Main Program*

***Output***

```
Value of data 1 is 10
Value of data 2 is 20
Value of data 3 is 200
```

#### #39 Protected Access Modifier

C++ Tutorials for Beginners #39

A **protected** member is similar to a private member, but it **can be accessed in the derived class**, whereas private members cannot. The table below shows how access changes when a class is derived publicly, privately or protectedly.

| Base class member | Public Derivation | Private Derivation | Protected Derivation |
|---|---|---|---|
| Private members | Not Inherited | Not Inherited | Not Inherited |
| Protected members | Protected | Private | Protected |
| Public members | Public | Private | Protected |

- Public mode: private members are not inherited; protected stay protected (usable in child); public stay

    public (usable inside and outside).
- Private mode: private members are not inherited; protected and public members become **private** in the

    child (not accessible from further derived classes or outside).
- Protected mode: private members are not inherited; protected and public members both become

    **protected** in the child.

```cpp
#include<iostream>
using namespace std;

class Base{
    protected:
        int a;
    private:
        int b;
};

class Derived: protected Base{

};

int main(){
    Base b;
```

*Code Snippet 1: Protected Access Modifier Example Program*

`Base` has protected `a` and private `b`. `Derived` inherits `Base` in **protected** mode. Trying to print `d.a` from `main` throws an error because `a` is protected in both classes; it can only be accessed inside the derived class (or its member functions), not from outside.

**Extra: Quick access comparison**

Where each kind of member can be accessed:

- Inside the same class: all three **yes**
- Inside a derived class: private **no**, protected **yes**, public **yes**
- Outside (via object): private **no**, protected **no**, public **yes**

**Correction: “Not inherited”**

Technically private members of a base class **are** part of the derived object (they take memory), but the derived class has **no access** to them by name. That's what the notes mean by “not inherited”.

#### #40 Multilevel Inheritance Deep Dive

C++ Tutorials for Beginners #40

**Multilevel inheritance**: one derived class is inherited from another derived class. Example: “animal”, “mammal” and “cow”. “mammal” inherits “animal” and “cow” inherits “mammal”. Below, the chain is Student -> Exam -> Result.

```cpp
#include <iostream>
using namespace std;

class Student
{
protected:
    int roll_number;

public:
    void set_roll_number(int);
    void get_roll_number(void);
};

void Student ::set_roll_number(int r)
{
    roll_number = r;
}
```

*Code Snippet 1: Student Class*

`Student` has a protected `roll_number` and public `set_roll_number` / `get_roll_number`.

```cpp
class Exam : public Student
{
protected:
    float maths;
    float physics;

public:
    void set_marks(float, float);
    void get_marks(void);
};

void Exam ::set_marks(float m1, float m2)
{
    maths = m1;
    physics = m2;
}

void Exam ::get_marks()
{
```

*Code Snippet 2: Exam Class*

`Exam` inherits `Student` in public mode, has protected `maths` and `physics`, and public `set_marks` / `get_marks`.

```cpp
class Result : public Exam
{
    float percentage;

public:
    void display_results()
    {
        get_roll_number();
        get_marks();
        cout << "Your result is " << (maths + physics) / 2 << "%" << endl;
    }
```

*Code Snippet 3: Result Class*

`Result` inherits `Exam` in public mode. `display_results` calls `get_roll_number` and `get_marks`, then averages `maths` and `physics` (sum divided by 2) to print the percentage. Since `Exam` inherits `Student` and `Result` inherits `Exam`, this is multilevel inheritance.

```cpp
int main()
{
    Result harry;
    harry.set_roll_number(420);
    harry.set_marks(94.0, 90.0);
    harry.display_results();
    return 0;
}
```

*Code Snippet 4: Main Program*

***Output***

```
The roll number is 420
The marks obtained in maths are: 94
The marks obtained in physics are: 90
Your result is 92%
```

**Extra: Why** `protected` **here?**

`Result` needs to read `maths` and `physics` directly. If they were private in `Exam`, `Result` could not touch them. Protected gives derived classes access while still hiding the data from the outside world.

#### #41 Multiple Inheritance Deep Dive

C++ Tutorials for Beginners #41

**Multiple inheritance**: one derived class is inherited from more than one base class. Example: “employee”, “assistant” and “programmer”. The syntax:

```cpp
// class DerivedC: visibility-mode base1, visibility-mode base2
// {
//      Class body of class "DerivedC"
// };
```

*Code Snippet 1: Multiple inheritance syntax*

- After the `class` keyword write the derived class name and a `:` sign.
- Write the visibility mode and the first base class, then a comma, then the visibility mode and the next base

    class.

```cpp
class Base1{
protected:
    int base1int;

public:
    void set_base1int(int a)
    {
        base1int = a;
    }
};

class Base2{
protected:
    int base2int;

public:
    void set_base2int(int a)
    {
        base2int = a;
    }
};

class Base3{
protected:
    int base3int;

public:
```

*Code Snippet 2: Base Classes*

Each base class has a protected integer and a public setter for it.

```cpp
class Derived : public Base1, public Base2, public Base3
{
    public:
        void show(){
            cout << "The value of Base1 is " << base1int<<endl;
            cout << "The value of Base2 is " << base2int<<endl;
            cout << "The value of Base3 is " << base3int<<endl;
            cout << "The sum of these values is " << base1int + base2int + base3int << endl;
        }
};
```

*Code Snippet 3: Derived Class*

`Derived` inherits `Base1`, `Base2` and `Base3` in public mode. `show` prints the three values and their sum.

```cpp
int main()
{
    Derived harry;
    harry.set_base1int(25);
    harry.set_base2int(5);
    harry.set_base3int(15);
    harry.show();

    return 0;
```

*Code Snippet 4: Main Program*

***Output***

```
The value of Base1 is 25
The value of Base2 is 5
The value of Base3 is 15
The sum of these values is 45
```

#### #42 Exercise on C++ Inheritance

C++ Tutorials for Beginners #42

We have discussed inheritance and its types and seen them in example programs. Here is an exercise to solve yourself (the solution is in #47).

##### Questions

You have to create 2 classes:

1 **SimpleCalculator** - takes input of 2 numbers using a utility function and performs +, -, \*, / and displays

the results using another function.

2 **ScientificCalculator** - takes input of 2 numbers using a utility function and performs any four scientific

operations of your choice and displays the results using another function.

3 Create another class **HybridCalculator** and inherit it using these 2 classes.

Also answer these questions:

- What type of inheritance are you using?
- Which mode of inheritance are you using?
- Create an object of HybridCalculator and display results of the simple and scientific calculator.
- How is code reusability implemented?

```cpp
// tut42.cpp (starter code from the video)
#include<iostream>
using namespace std;
/*
Create 2 classes:
    1. SimpleCalculator - Takes input of 2 numbers using a utility function and performs +, -, *, /
       and displays the results using another function.
    2. ScientificCalculator - Takes input of 2 numbers using a utility function and performs any
       four scientific operations of your choice and displays the results using another function.

    Create another class HybridCalculator and inherit it using these 2 classes:
    Q1. What type of Inheritance are you using?
    Q2. Which mode of Inheritance are you using?
    Q3. Create an object of HybridCalculator and display results of the simple and scientific calculator.
    Q4. How is code reusability implemented?
*/
int main(){
```

#### #43 Ambiguity Resolution in Inheritance

C++ Tutorials for Beginners #43

**Ambiguity** in inheritance arises when a class is derived from two or more base classes that have functions with the **same name**. The derived class gets confused about which one to call. To solve this, the **scope resolution operator** `::` is used.

##### Example 1: same function name in two base classes

```cpp
class Base1{
    public:
        void greet(){
            cout<<"How are you?"<<endl;
        }
};

class Base2{
    public:
        void greet()
        {
            cout << "Kaise ho?" << endl;
        }
};

class Derived : public Base1, public Base2{
    int a;
    public:
    void greet(){
        Base2 :: greet();
```

*Code Snippet 1: Ambiguity Resolution in Inheritance - Example 1*

`Base1::greet` prints “How are you?” and `Base2::greet` prints “Kaise ho?”. `Derived` defines its own `greet`, which runs `Base2`’s `greet` using the scope resolution operator to tell the compiler which one to run; otherwise it would cause ambiguity.

```cpp
int main(){
    // Ambiguity 1
    Base1 base1obj;
    Base2 base2obj;
    base1obj.greet();
    base2obj.greet();
    Derived d;
    d.greet();

    return 0;
```

*Code Snippet 2: Main program 1*

***Output***

```
How are you?
Kaise ho?
Kaise ho?
```

##### Example 2: same function name in base and derived class

```cpp
class B{
    public:
        void say(){
            cout<<"Hello world"<<endl;
        }
};

class D: public B{
    int a;
    // D's new say() method will override base class's say() method
    public:
        void say()
        {
            cout << "Hello my beautiful people" << endl;
        }
```

*Code Snippet 3: Ambiguity Resolution in Inheritance - Example 2*

Both `B` and `D` have `say`. When `D` calls `say`, its own version **overrides** the base class version, because the compiler by default runs the method written in the object’s own class. If `say` were not present in `D`, the compiler would run the method of `B`.

```cpp
int main(){
    // Ambiguity 2
    B b;
    b.say();

    D d;
    d.say();
```

*Code Snippet 4: Main Program 2*

***Output***

```
Hello world
Hello my beautiful people
```

**Extra: Calling the base version explicitly** Even when `D` overrides `say()`, you can still call the base version with `d.B::say();`. Without a `Derived::greet()` in Example 1, `d.greet()` would be a compile error (“ambiguous”), but `d.Base1::greet()` or `d.Base2::greet()` would work.

**Correction: Overriding vs hiding**

In Example 2 the derived `say()` actually **hides** the base `say()` because it is not `virtual`. True run-time **overriding** needs the `virtual` keyword (see #56).

#### #44 Virtual Base Class

C++ Tutorials for Beginners #44

A **virtual base class** is used in multiple inheritance to prevent ambiguity between multiple instances (the “diamond problem”). Suppose class **A** exists, classes **B** and **C** are derived from A, and then class **D** is derived from both B and C.

- Class A is the parent of both B and C.
- B and C are both parents of D.
- The data members and member functions of A are inherited **twice** into D (once through B and once

    through C).

So when D tries to access a member of A, it causes ambiguity and the compiler throws an error. To solve it we make A a **virtual base class** using the `virtual` keyword. When a class is virtual, **only one copy** of its data members and member functions is passed down and shared by all classes that inherit it.

```cpp
#include <iostream>
using namespace std;
class A {
public:
    void say()
    {
        cout << "Hello world"<<endl;
    }
};
class B : public virtual A {
};
class C : public virtual A {
};
class D : public B, public C {
};
```

*Code Snippet 1: Virtual Base Class Syntax Example Code*

**Extra: Diamond diagram**

A

/ \

B C (B and C inherit A with 'virtual')

\ /

D (D has only ONE copy of A)

**Extra: Where does** `virtual` **go?**

The keyword goes on the **intermediate** classes (B and C), where they inherit from A: `class B : public virtual A`. It is not placed on D.

#### #45 Code Example Demonstrating Virtual Base Class

C++ Tutorials for Beginners #45

Suppose we have a class **Student** and two classes **Test** and **Sports** derived from it. Then **Result** is derived from both Test and Sports. Student’s data and functions would be inherited twice into Result, so accessing them would be ambiguous and the compiler would throw an error. Making Student a virtual base class gives only one shared copy.

```cpp
#include<iostream>
using namespace std;

class Student{
    protected:
        int roll_no;
    public:
        void set_number(int a){
            roll_no = a;
        }
        void print_number(void){
            cout<<"Your roll no is "<< roll_no<<endl;
        }
};

class Test : virtual public Student{
    protected:
        float maths, physics;
    public:
        void set_marks(float m1, float m2){
            maths = m1;
            physics = m2;
        }

        void print_marks(void){
            cout << "You result is here: "<<endl
                 << "Maths: "<< maths<<endl
                 << "Physics: "<< physics<<endl;
        }
};

class Sports : virtual public Student{
    protected:
        float score;
    public:
        void set_score(float sc){
            score = sc;
        }

        void print_score(void){
            cout<<"Your PT score is "<<score<<endl;
        }
};

class Result : public Test, public Sports{
    private:
        float total;
    public:
        void display(void){
```

*Code Snippet 1: Virtual Base Class Example Program*

- **Student** has protected `roll_no` and functions `set_number` / `print_number`.
- **Test** inherits the virtual base class Student; it has protected `maths`, `physics` and `set_marks` /

    `print_marks`.
- **Sports** inherits the virtual base class Student; it has protected `score` and `set_score` / `print_score`.
- **Result** inherits Test and Sports. `display` adds `maths + physics + score` into `total`, calls

    `print_number`, `print_marks`, `print_score`, and prints `total`.

```cpp
int main(){
    Result harry;
    harry.set_number(4200);
    harry.set_marks(78.9, 99.5);
    harry.set_score(9);
    harry.display();
    return 0;
}
```

*Code Snippet 2: Main Program*

There is no ambiguity because Student is a virtual base class. If we remove the `virtual` keyword, the compiler throws an error.

***Output***

```
Your roll no is 4200
You result is here:
Maths: 78.9
Physics: 99.5
Your PT score is 9
Your total score is: 187.4
```

**Correction: Correction in the original snippet**

The original notes showed `class Test : public Student` and `class Sports : public Student`, but the explanation (and the video code) uses the **virtual** keyword. The code above has `virtual` added; without it, `print_number()` in `Result` is ambiguous and will not compile. The notes also mention 48.9 once; the code uses 78.9.

#### #46 Constructors in Derived Class

C++ Tutorials for Beginners #46

##### Constructors in Derived Class in C++

- We can use constructors in derived classes in C++.
- If the base class constructor does not have any arguments, there is no need for a constructor in the

    derived class.
- If the base class constructor has one or more arguments, the derived class must pass arguments to the

    base class constructor.
- If both base and derived classes have constructors, the **base class constructor is executed first**.

##### Constructors in Multiple Inheritance

- In multiple inheritance, base classes are constructed **in the order in which they appear in the class**

    **declaration**. If class C inherits A and B (in that order), A's constructor runs first. If B is written before A,

    B's constructor runs first.
- In multilevel inheritance, constructors execute in the **order of inheritance**. If B inherits A and C inherits B:

    A() first, then B(), then C().

##### Special Syntax

- C++ supports a special syntax for passing arguments to multiple base classes.
- The constructor of the derived class receives all the arguments at once and passes them on to the

    respective base classes.
- The body of the derived constructor runs after the base constructors have finished executing.

```
Derived-Constructor(arg1, arg2, arg3, ...) : Base1-Constructor(arg1, arg2), Base2-Constructor(arg3, arg4)
{
    // body of the derived constructor
}
```

*Syntax Example*

##### Special Case of Virtual Base Class

- The constructors for **virtual base classes** are invoked **before** non-virtual base classes.
- If there are multiple virtual base classes, they are invoked in the order declared.
- Any non-virtual base classes are then constructed before the derived class constructor is executed.

**Revision: Constructor order cheat-sheet**

- Virtual bases first (in declared order)
- Then non-virtual bases (in the order written in the class declaration, not the order in the init list)
- Then members of the derived class
- Finally the body of the derived constructor

Destructors run in the exact **reverse** order.

#### #47 Solution to Exercise on C++ Inheritance

C++ Tutorials for Beginners #47

The exercise from #42 was to make three classes: SimpleCalculator, ScientificCalculator and HybridCalculator. Here is the solution.

```cpp
#include <iostream>
#include <cmath>      // needed for cos, sin, exp, tan
using namespace std;

class SimpleCalculator {
    int a, b;
    public:
        void getDataSimple()
        {
            cout<<"Enter the value of a"<<endl;
            cin>>a;
            cout<<"Enter the value of b"<<endl;
            cin>>b;
        }

        void performOperationsSimple(){
            cout<<"The value of a + b is: "<<a + b<<endl;
            cout<<"The value of a - b is: "<<a - b<<endl;
            cout<<"The value of a * b is: "<<a * b<<endl;
            cout<<"The value of a / b is: "<<a / b<<endl;
```

*Code snippet 1: Simple Calculator Class*

- Private data members `a` and `b`.
- `getDataSimple` takes two numbers as input.
- `performOperationsSimple` performs +, -, \*, /.

```cpp
class ScientificCalculator{
    int a, b;

    public:
        void getDataScientific()
        {
            cout << "Enter the value of a" << endl;
            cin >> a;
            cout << "Enter the value of b" << endl;
            cin >> b;
        }

        void performOperationsScientific()
        {
            cout << "The value of cos(a) is: " << cos(a) << endl;
            cout << "The value of sin(a) is: " << sin(a) << endl;
            cout << "The value of exp(a) is: " << exp(a) << endl;
            cout << "The value of tan(a) is: " << tan(a) << endl;
```

*Code Snippet 2: Scientific Calculator Class*

- Private data members `a` and `b`.
- `getDataScientific` takes two numbers as input.
- `performOperationsScientific` performs cos, sin, exp, tan.

```
class HybridCalculator : public SimpleCalculator, public ScientificCalculator{
```

*Code Snippet 3: Hybrid Calculator Class*

`HybridCalculator` inherits both `SimpleCalculator` and `ScientificCalculator`.

```cpp
int main()
{
    HybridCalculator calc;
    calc.getDataScientific();
    calc.performOperationsScientific();
    calc.getDataSimple();
    calc.performOperationsSimple();

    return 0;
```

*Code Snippet 4: Main Program*

We create an object `calc` of `HybridCalculator` and call the four functions through it.

##### Answers

- **Q1. What type of inheritance are you using?** Multiple inheritance.
- **Q2. Which mode of inheritance are you using?** `public SimpleCalculator, public`

    `ScientificCalculator` (public mode for both).
- **Q4. How is code reusability implemented?** `HybridCalculator` has an empty body but still gets all

    the functions of both parent classes. We reused their code without rewriting it.

**Extra: Edge cases to watch**

`a / b` with integers fails (undefined behaviour) when `b` is 0, and it truncates decimals (7 / 2 = 3). Also, `getDataSimple` and `getDataScientific` have different names on purpose: if both were `getData`, `calc.getData()` would be ambiguous (see #43).

#### #48 Code Example: Constructors in Derived Class

C++ Tutorials for Beginners #48

Three cases clarify the order in which constructors execute:

```cpp
/*
Case1:
class B: public A{
   // Order of execution of constructor -> first A() then B()
};

Case2:
class A: public B, public C{
    // Order of execution of constructor -> B() then C() and A()
};

Case3:
class A: public B, virtual public C{
    // Order of execution of constructor -> C() then B() and A()
```

*Code Snippet 1: Constructors Execution Example Cases*

- **Case 1:** B inherits A: A()'s constructor runs first, then B().
- **Case 2:** A inherits B and C: B() first, then C(), then A().
- **Case 3:** A inherits B and **virtual** C: C() runs first because it is virtual and given higher priority, then B(),

    then A().

```cpp
class Base1{
    int data1;
    public:
        Base1(int i){
            data1 = i;
            cout<<"Base1 class constructor called"<<endl;
        }
        void printDataBase1(void){
            cout<<"The value of data1 is "<<data1<<endl;
        }
};

class Base2{
    int data2;

    public:
        Base2(int i){
            data2 = i;
            cout << "Base2 class constructor called" << endl;
        }
        void printDataBase2(void){
            cout << "The value of data2 is " << data2 << endl;
        }
};

class Derived: public Base2, public Base1{
    int derived1, derived2;
    public:
        Derived(int a, int b, int c, int d) : Base2(b), Base1(a)
        {
            derived1 = c;
            derived2 = d;
            cout<< "Derived class constructor called"<<endl;
        }
        void printDataDerived(void)
        {
            cout << "The value of derived1 is " << derived1 << endl;
```

*Code Snippet 2: Constructors in Derived Class Example Program*

`Derived` passes values to the `Base1` and `Base2` constructors and assigns `derived1` and `derived2`. The constructors execute in the order in which the classes are **inherited**: `Base2` is listed first, so `Base2`’s constructor runs first.

```cpp
int main(){
    Derived harry(1, 2, 3, 4);
    harry.printDataBase1();
    harry.printDataBase2();
    harry.printDataDerived();
    return 0;
}
```

*Code Snippet 3: Main Program*

***Output***

```
Base2 class constructor called
Base1 class constructor called
Derived class constructor called
The value of data1 is 1
The value of data2 is 2
The value of derived1 is 3
The value of derived2 is 4
```

**Extra: Common trap**

In `Derived(...) : Base2(b), Base1(a)` the init list is written Base2 then Base1, and the inheritance list is also Base2 then Base1, so they happen to match. If they differed, the **inheritance list** order wins, not the init list order.

#### #49 Initialization List in Constructors

C++ Tutorials for Beginners #49

The **initialization list** is another way of initializing the data members of a class. Syntax:

```cpp
/*
Syntax for initialization list in constructor:
constructor (argument-list) : initialization-section
{
    assignment + other code;
}
*/
```

*Code Snippet 1: Initialization list in Constructors Syntax*

- The constructor is written first, then a colon and the initialization section.
- In the initialization section, data members are initialized.

```cpp
class Test
{
    int a;
    int b;

public:
    Test(int i, int j) : a(i), b(j)
    {
        cout << "Constructor executed"<<endl;
        cout << "Value of a is "<<a<<endl;
        cout << "Value of b is "<<b<<endl;
    }
};

int main()
{
    Test t(4, 6);
```

*Code Snippet 2: Initialization list in Constructors Example Program 1*

***Output***

```
Constructor executed
Value of a is 4
Value of b is 6
```

##### Main Points

Members are initialized in the order in which they are **declared in the class** (here `a` first, then `b`). So this version is a problem, because `a` is initialized first using `b`, which does not have a value yet (the compiler may throw an error or warn):

```
Test(int i, int j) : b(j), a(i+b)
```

*Code Snippet 3: Initialization list in Constructors Example 1 (problem)*

But this version works, because `a` is initialized first and `b` can then use the value of `a`:

```
Test(int i, int j) : a(i), b(a + j)
```

*Code Snippet 4: Initialization list in Constructors Example 2 (works)*

**Extra: Why use an initialization list?**

- It is **required** for `const` members, reference members and base classes/members that have no default constructor.
- It is more efficient for class-type members, because they are constructed directly with the right value instead of being default-constructed and then assigned.
- Remember: order of initialization = order of **declaration** in the class, not the order you write in the list.

#### #50 Revisiting Pointers: new and delete Keywords

C++ Tutorials for Beginners #50

**Pointers** are variables that store addresses. They are created using `*`.

```cpp
#include<iostream>
using namespace std;

int main(){
    // Basic Example
    int a = 4;
    int* ptr = &a;
    cout<<"The value of a is "<<*(ptr)<<endl;
```

*Code Snippet 1: Pointer Example Program 1*

- Integer `a` is created with the value 4.
- Integer pointer `ptr` stores the address of `a`.
- `*(ptr)` prints the value at that address.

***Output***

```
The value of a is 4
```

##### New Keyword

```cpp
#include<iostream>
using namespace std;

int main(){

    float *p = new float(40.78);
    cout << "The value at address p is " << *(p) << endl;
```

*Code Snippet 2: Pointer Example Program 2*

A float pointer `p` is created, a float with value 40.78 is **dynamically created** with `new`, and its address is assigned to `p`.

***Output***

```
The value at address p is 40.78
```

```cpp
#include<iostream>
using namespace std;

int main(){

    int *arr = new int[3];
    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;
    cout << "The value of arr[0] is " << arr[0] << endl;
    cout << "The value of arr[1] is " << arr[1] << endl;
    cout << "The value of arr[2] is " << arr[2] << endl;
```

*Code Snippet 3: Pointer Example Program 3*

An integer pointer `arr` points to a dynamically created array of size 3. Values 10, 20 and 30 are assigned to indexes 0, 1 and 2 and printed.

***Output***

```
The value of arr[0] is 10
The value of arr[1] is 20
The value of arr[2] is 30
```

##### Delete Keyword

```cpp
#include<iostream>
using namespace std;

int main(){

    int *arr = new int[3];
    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;
    delete[] arr;
    cout << "The value of arr[0] is " << arr[0] << endl;
    cout << "The value of arr[1] is " << arr[1] << endl;
    cout << "The value of arr[2] is " << arr[2] << endl;
```

*Code Snippet 4: Pointer Example Program 4*

Here `delete[]` is used before printing, so the space used by the array is freed and we get **garbage values** instead of 10, 20 and 30.

**Correction: Don't read after delete**

Reading memory after `delete[]` is **undefined behaviour**: you may see garbage, the old values, or the program may crash. The example is only meant to show that the memory has been released. In real code, never use a pointer after delete (set it to `nullptr` afterwards).

**Revision: new / delete pairs**

- `new` -> `delete` (single object)
- `new[]` -> `delete[]` (array)
- Forgetting `delete` causes a **memory leak**; mixing `delete` with `new[]` is a bug.

#### #51 Pointers to Objects and Arrow Operator

C++ Tutorials for Beginners #51

Pointers store addresses of variables like int, float, double, etc., but a pointer can also store the **address of an object**.

```cpp
#include<iostream>
using namespace std;

class Complex{
    int real, imaginary;
    public:
        void getData(){
            cout<<"The real part is "<< real<<endl;
            cout<<"The imaginary part is "<< imaginary<<endl;
        }

        void setData(int a, int b){
            real = a;
            imaginary = b;
        }
};
int main(){
    Complex *ptr = new Complex;
    (*ptr).setData(1, 54);   // is exactly the same as ptr->setData(1, 54);
    (*ptr).getData();        // is as good as ptr->getData();
```

*Code Snippet 1: Pointer to objects Example Program 1*

- `Complex` has private `real`, `imaginary` and public `getData`, `setData`.
- In `main`, an object is created dynamically using `new` and its address is stored in `ptr`.
- `(*ptr).setData(1, 54)` and `(*ptr).getData()` call the member functions through the pointer.

    The result is the same as with an object, because the pointer points to that object.

***Output***

```
The real part is 1
The imaginary part is 54
```

##### Arrow Operator in C++

```cpp
int main(){
    Complex *ptr = new Complex;
    ptr->setData(1, 54);
    ptr->getData();

    // Array of Objects
    Complex *ptr1 = new Complex[4];
    ptr1->setData(1, 4);
    ptr1->getData();
    return 0;
```

*Code Snippet 2: Pointer to Objects with Arrow Operator Example Program 2*

- `ptr->setData(1, 54)` uses the **arrow operator** `->` instead of `(*ptr).`; the result is identical.
- `ptr1` points to a dynamically created **array of 4 objects**. `ptr1->setData(1, 4)` acts on the first object

    of the array.

***Output***

```
The real part is 1
The imaginary part is 54
The real part is 1
The imaginary part is 4
```

**Extra: Dot vs arrow**

- `object.member` when you have the object itself
- `pointer->member` when you have a pointer to the object. It is shorthand for `(*pointer).member`

Free dynamically allocated objects with `delete ptr;` and arrays with `delete[] ptr1;`.

#### #52 Array of Objects Using Pointers

C++ Tutorials for Beginners #52

An **array of objects** is an array whose every element is an object of a class. Here a pointer stores the address of the array.

```cpp
#include<iostream>
using namespace std;

class ShopItem
{
    int id;
    float price;
    public:
        void setData(int a, float b){
            id = a;
            price = b;
        }
        void getData(void){
            cout<<"Code of this item is "<< id<<endl;
            cout<<"Price of this item is "<<price<<endl;
        }
```

*Code Snippet 1: Array of Objects Using Pointers Example Program*

`ShopItem` has private `id` and `price`. `setData` assigns them, `getData` prints them.

```cpp
int main(){
    int size = 3;
    ShopItem *ptr = new ShopItem [size];
    ShopItem *ptrTemp = ptr;
    int p, i;
    float q;
    for (i = 0; i < size; i++)
    {
        cout<<"Enter Id and price of item "<< i+1<<endl;
        cin>>p>>q;
        // (*ptr).setData(p, q);
        ptr->setData(p, q);
        ptr++;
    }

    for (i = 0; i < size; i++)
    {
        cout<<"Item number: "<<i+1<<endl;
        ptrTemp->getData();
        ptrTemp++;
    }
```

*Code Snippet 2: Main Program*

- `size` is 3; an array of 3 `ShopItem` objects is created dynamically and its address is stored in `ptr`.
- `ptr` is copied into another pointer `ptrTemp` (so we keep the starting address).
- The first loop reads the id and price from the user and calls `setData` through `ptr`; then `ptr` is

    **incremented**, so the next iteration works on the next object. Without the increment, every call would use

    the same (first) object.
- The second loop prints each item with `getData` through `ptrTemp`, incrementing `ptrTemp` the same way.

**Extra: Pointer arithmetic on objects**

`ptr++` does not add 1 byte: it moves the pointer by `sizeof(ShopItem)` bytes, i.e. to the next object in the array. After the first loop, `ptr` has moved past the end, which is why the original address was saved in `ptrTemp`. At the end you should call `delete[]` on the **original** start address (e.g. keep another pointer for that).

#### #53 this Pointer in C++

C++ Tutorials for Beginners #53

`this` is a keyword that is an **implicit pointer**. It points to the **object that calls the member function**.

```cpp
#include<iostream>
using namespace std;
class A{
    int a;
    public:
        void setData(int a){
            this->a = a;
        }

        void getData(){
            cout<<"The value of a is "<<a<<endl;
        }
};

int main(){
    A a;
    a.setData(4);
    a.getData();
```

*Code Snippet 1 & 2: this Pointer Example Program*

- `setData(int a)` has a parameter with the **same name** as the data member. `this->a = a;` means

    “the `a` of the calling object = the parameter `a`”.
- Since one copy of a member function is shared between all objects, `this` is how the function knows

    which object invoked it.

***Output***

```
The value of a is 4
```

`this` can also be used to **return a reference to the invoking object**:

```cpp
class A{
    int a;
    public:
         A & setData(int a){
            this->a = a;
            return *this;
        }

        void getData(){
            cout<<"The value of a is "<<a<<endl;
        }
};

int main(){
    A a;
    a.setData(4).getData();
```

*Code Snippet 3: Return Reference to Invoking Object Example Program*

- `setData` returns a reference to the object using `*this`.
- In `main`, a single object makes a **chain of function calls**: `setData(4)` returns the object itself, on which

    `getData()` is then called, so we don't need a separate statement.

**Extra: Function chaining**

This is the same idea behind `cout << a << b << c;` where each `<<` returns `cout` so the next one can continue. You can also chain: `obj.setX(1).setY(2).setZ(3);`.

#### #54 Polymorphism in C++

C++ Tutorials for Beginners #54

“Poly” means several and “morphism” means form. So polymorphism is something that has several forms, or **one name and multiple forms**. There are two types:

- Compile-time polymorphism
- Run-time polymorphism

##### Compile Time Polymorphism

In compile-time polymorphism it is already known which function will run. It is also called **early binding**: the function call is bound at compile time. There are two kinds:

1. **Function Overloading** - a feature that lets us create more than one function with the same name but with different parameters. The compiler already knows which function to execute for each call.
2. **Operator Overloading** - a feature that lets us define operators for specific tasks. For example, we can overload `+` to add two strings. This is also compile-time polymorphism, because the compiler knows at compile time which operator definition performs the task.

##### Run Time Polymorphism

In run-time polymorphism the compiler doesn't know in advance what will happen at run time. It is also called **late binding**. It is considered slower because function calls are decided at run time. It is achieved using **virtual functions**.

3. **Virtual Function** - a function in the parent class that is redefined in the child class. The `virtual` keyword is used to declare a virtual function.

|  | Compile-time (early binding) | Run-time (late binding) |
|---|---|---|
| Decided | While compiling | While the program runs |
| Achieved by | Function overloading, operator overloading | Virtual functions (overriding) |
| Speed | Faster | Slightly slower |

**Correction: Refined definition of virtual function**

A virtual function is a member function declared with `virtual` in the **base** class that derived classes may **override**. Calling it through a base-class pointer/reference runs the version of the **actual object's** class. (The next chapters show this in action.)

**Extra: Example: function overloading**

`int add(int a, int b)` and `double add(double a, double b)` share one name. The compiler picks the right one from the argument types, at compile time.

#### #55 Pointers to Derived Classes

C++ Tutorials for Beginners #55

In C++ a pointer can point to either a base class object or a derived class object.

```cpp
#include<iostream>
using namespace std;
class BaseClass{
    public:
        int var_base;
        void display(){
            cout<<"Displaying Base class variable var_base "<<var_base<<endl;
        }
};

class DerivedClass : public BaseClass{
    public:
        int var_derived;
        void display(){
            cout<<"Displaying Base class variable var_base "<<var_base<<endl;
            cout<<"Displaying Derived class variable var_derived "<<var_derived<<endl;
        }
```

*Code Snippet 1: Pointer to Derived Class Program Example*

`BaseClass` has `var_base` and `display`. `DerivedClass` inherits it, adds `var_derived`, and has its own `display` which prints both variables.

```cpp
int main(){
    BaseClass * base_class_pointer;
    BaseClass obj_base;
    DerivedClass obj_derived;
    base_class_pointer = &obj_derived; // Pointing base class pointer to derived class

    base_class_pointer->var_base = 34;
    // base_class_pointer->var_derived= 134; // Will throw an error
    base_class_pointer->display();

    base_class_pointer->var_base = 3400;
    base_class_pointer->display();

    DerivedClass * derived_class_pointer;
    derived_class_pointer = &obj_derived;
    derived_class_pointer->var_base = 9448;
    derived_class_pointer->var_derived = 98;
```

*Code Snippet 2: Main Program*

- A **base class pointer** points to the **derived class object** `obj_derived`.
- Through it we can set `var_base` (34, then 3400), but **not** `var_derived` (the compiler throws an error),

    because a base pointer only knows the base class members.
- `display()` called through the base pointer runs the **base class** `display` (default behaviour without

    `virtual`).
- A **derived class pointer** pointing to `obj_derived` can set both `var_base` (9448) and `var_derived`

    (98), and its `display` runs the **derived class** `display`.

***Output***

```
Displaying Base class variable var_base 34
Displaying Base class variable var_base 3400
Displaying Base class variable var_base 9448
Displaying Derived class variable var_derived 98
```

**Extra: Rule of thumb**

What you can access depends on the **type of the pointer**, not on the object it points to. Base pointer -> only base members. That is exactly the problem that `virtual` functions solve for function calls (next chapter).

#### #56 Virtual Functions in C++

C++ Tutorials for Beginners #56

A member function in the base class declared with the `virtual` keyword is called a **virtual function**. It can be redefined (overridden) in the derived class.

```cpp
#include<iostream>
using namespace std;

class BaseClass{
    public:
        int var_base=1;
        virtual void display(){
            cout<<"1 Displaying Base class variable var_base "<<var_base<<endl;
        }
};

class DerivedClass : public BaseClass{
    public:
        int var_derived=2;
        void display(){
            cout<<"2 Displaying Base class variable var_base "<<var_base<<endl;
            cout<<"2 Displaying Derived class variable var_derived "<<var_derived<<endl;
        }
};

int main(){
    BaseClass * base_class_pointer;
    BaseClass obj_base;
    DerivedClass obj_derived;
```

*Code Snippet 1 & 2: Virtual Function Example Program*

- `BaseClass` has `var_base = 1` and a **virtual** `display`.
- `DerivedClass` has `var_derived = 2` and its own `display` printing both variables.
- The base pointer points to the derived object, and `display()` is called through it.

If we did **not** use `virtual`, the compiler would still call the **base** class `display` (default behaviour, as seen in #55), even though the pointer points to a derived object. Because the base `display` is virtual, the call through the base pointer runs the **derived class** `display`, since the pointer points to the derived object.

***Output*** `2 Displaying Base class variable var_base 1`

```
2 Displaying Derived class variable var_derived 2
```

**Extra: How does it work? (vtable)**

Classes with virtual functions get a hidden table of function addresses (the **vtable**). Each object carries a hidden pointer to its class's table. At run time the call looks up the right function there. That lookup is the small cost of late binding.

**Extra: Always make the destructor virtual in a base class**

If you delete a derived object through a base pointer (`Base *p = new Derived; delete p;`) and the base destructor is **not** virtual, the derived destructor will not run: a classic leak.

Fix: `virtual ~Base() {}`.

#### #57 Virtual Functions Example + Creation Rules

C++ Tutorials for Beginners #57

We have seen how virtual functions implement run-time polymorphism. Here is a fuller example.

```cpp
class CWH{
    protected:
        string title;
        float rating;
    public:
        CWH(string s, float r){
            title =  s;
            rating = r;
        }
        virtual void display(){}
};
```

*Code Snippet 1: Code with Harry Class*

`CWH` has protected `title` (string) and `rating` (float), a parameterized constructor and a virtual `display` that does nothing.

```cpp
class CWHVideo: public CWH
{
    float videoLength;
    public:
        CWHVideo(string s, float r, float vl): CWH(s, r){
            videoLength = vl;
        }
        void display(){
            cout<<"This is an amazing video with title "<<title<<endl;
            cout<<"Ratings: "<<rating<<" out of 5 stars"<<endl;
            cout<<"Length of this video is: "<<videoLength<<" minutes"<<endl;
        }
};
```

*Code Snippet 2: Code with Harry Video Class*

`CWHVideo` inherits `CWH`. Its constructor takes `s`, `r`, `vl`, passes `s` and `r` to the base constructor, and stores `vl` in `videoLength`. Its `display` prints title, rating and length.

```cpp
class CWHText: public CWH
{
    int words;
    public:
        CWHText(string s, float r, int wc): CWH(s, r){
            words = wc;
        }
        void display(){
            cout<<"This is an amazing text tutorial with title "<<title<<endl;
            cout<<"Ratings of this text tutorial: "<<rating<<" out of 5 stars"<<endl;
            cout<<"No of words in this text tutorial is: "<<words<<" words"<<endl;
        }
};
```

*Code Snippet 3: Code with Harry Text Class*

`CWHText` works the same way, storing `words` and printing title, rating and word count.

```cpp
int main(){
    string title;
    float rating, vlen;
    int words;

    // for Code With Harry Video
    title = "Django tutorial";
    vlen = 4.56;
    rating = 4.89;
    CWHVideo djVideo(title, rating, vlen);

    // for Code With Harry Text
    title = "Django tutorial Text";
    words = 433;
    rating = 4.19;
    CWHText djText(title, rating, words);

    CWH* tuts[2];
    tuts[0] = &djVideo;
    tuts[1] = &djText;
```

*Code Snippet 4: Main Program*

- Two objects are created: `djVideo` (video) and `djText` (text).
- An array `tuts` of two **base-class pointers** holds their addresses.
- `tuts[0]->display()` and `tuts[1]->display()` each run the display of the **actual object** (video,

    then text), because `display` is virtual. Without `virtual`, the base class's (empty) `display` would run.

***Output***

```
This is an amazing video with title Django tutorial
Ratings: 4.89 out of 5 stars
Length of this video is: 4.56 minutes
This is an amazing text tutorial with title Django tutorial Text
Ratings of this text tutorial: 4.19 out of 5 stars
No of words in this text tutorial is: 433 words
```

##### Rules for virtual functions

- They cannot be static
- They are accessed by object pointers
- Virtual functions can be a friend of another class
- A virtual function in the base class might not be used
- If a virtual function is defined in a base class, there is no necessity of redefining it in the derived class

**Extra: Why can't a virtual function be static?**

A static function belongs to the class and has no `this` object, so there is no “actual object” to decide which version to run. Virtual dispatch needs an object.

**Extra: Takeaway**

One loop over `CWH* tuts[]` can handle videos, text, and any future type of tutorial. That is the real power of polymorphism: **write code once for the base type, behave correctly for every derived type**.

#### #58 Abstract Base Class & Pure Virtual Functions

C++ Tutorials for Beginners #58

##### Pure Virtual Functions in C++

A **pure virtual function** is a function that does not perform any operation in the base class and is declared by assigning **0** to it. Pure virtual functions are declared in abstract classes.

##### Abstract Base Class in C++

An **abstract base class** is a class that has **at least one pure virtual function**. Classes inheriting from it **must override** the pure virtual function; otherwise the compiler throws an error.

```cpp
class CWH{
    protected:
        string title;
        float rating;
    public:
        CWH(string s, float r){
            title =  s;
            rating = r;
        }
        virtual void display()=0;   // pure virtual function
};
```

*Code Snippet 1: Code with Harry Class (abstract)*

Because `display` is a pure virtual function, it is compulsory to redefine it in the derived classes.

```cpp
class CWHVideo: public CWH
{
    float videoLength;
    public:
        CWHVideo(string s, float r, float vl): CWH(s, r){
            videoLength = vl;
        }
        void display(){
            cout<<"This is an amazing video with title "<<title<<endl;
            cout<<"Ratings: "<<rating<<" out of 5 stars"<<endl;
            cout<<"Length of this video is: "<<videoLength<<" minutes"<<endl;
        }
};

class CWHText: public CWH
{
    int words;
    public:
        CWHText(string s, float r, int wc): CWH(s, r){
            words = wc;
        }
        void display(){
            cout<<"This is an amazing text tutorial with title "<<title<<endl;
            cout<<"Ratings of this text tutorial: "<<rating<<" out of 5 stars"<<endl;
            cout<<"No of words in this text tutorial is: "<<words<<" words"<<endl;
        }
```

*Code Snippets 2 & 3: Video and Text classes (both override display)*

```cpp
int main(){
    string title;
    float rating, vlen;
    int words;

    // for Code With Harry Video
    title = "Django tutorial";
    vlen = 4.56;
    rating = 4.89;
    CWHVideo djVideo(title, rating, vlen);

    // for Code With Harry Text
    title = "Django tutorial Text";
    words = 433;
    rating = 4.19;
    CWHText djText(title, rating, words);

    CWH* tuts[2];
    tuts[0] = &djVideo;
    tuts[1] = &djText;
```

*Code Snippet 4: Main Program*

If we don’t override the pure virtual function in a derived class, the compiler throws an error. When both classes override it, the output is the same as in #57.

**Extra: Abstract classes can't be instantiated**

`CWH obj("x", 3);` is an **error** because CWH is abstract. You can still use pointers/references of type `CWH*` / `CWH&` to hold derived objects (as `tuts[]` does).

An abstract class acts like a **contract** or interface: “every derived class must provide `display()`”. C++ has no separate `interface` keyword; a class with only pure virtual functions plays that role.

#### Revision Summary & Comparisons

Extra material added for quick revision

##### Access of members (private / protected / public)

| Accessible from | private | protected | public |
|---|---|---|---|
| Same class | Yes | Yes | Yes |
| Friend function / class | Yes | Yes | Yes |
| Derived class | No | Yes | Yes |
| Outside (object) | No | No | Yes |

##### Function overloading vs overriding vs hiding

|  | Overloading | Overriding | Hiding |
|---|---|---|---|
| Where | Same class (or scope) | Base + derived | Base + derived |
| Signature | Different parameters | Same signature | Same name |
| virtual needed? | No | Yes | No |
| Bound at | Compile time | Run time | Compile time |

##### Constructor vs destructor

|  | Constructor | Destructor |
|---|---|---|
| Name | ClassName() | ~ClassName() |
| Parameters | Can have (overloading, defaults) | None |
| Return type | None | None |
| How many | Many (overloaded) | Only one |
| Called | When object is created | When object is destroyed |
| Order | Base first, then derived | Derived first, then base (reverse) |

##### Types of inheritance at a glance

| Type | Meaning |
|---|---|
| Single | One base, one derived |
| Multiple | Many bases, one derived (watch for ambiguity) |
| Multilevel | Chain: grandparent -> parent -> child |
| Hierarchical | One base, many derived |
| Hybrid | Mix of the above (use virtual base to avoid the diamond problem) |

##### Special members and keywords

| Concept | One-line idea |
|---|---|
| static member | One shared copy for the whole class; static functions only touch static data |
| friend | Non-member (function/class) granted access to private data |
| this | Pointer to the object that called the member function |
| initialization list | Ctor(args) : a(x), b(y) { }, initializes members in declaration order |
| copy constructor | Class(Class &obj), builds a new object from an existing one |
| virtual function | Run-time polymorphism via base pointer/reference |
| pure virtual (=0) | Makes the class abstract; derived classes must override |
| virtual base class | Only one shared copy of the base in a diamond |

**Revision: Top mistakes to avoid**

- Forgetting to define a static data member outside the class.
- Forgetting `virtual` on the base function (base version runs through a base pointer).
- Non-virtual destructor in a base class used polymorphically.
- Using a pointer after `delete`; mismatching `new[]` / `delete`.
- Taking the copy constructor argument by value instead of by reference.
- Assuming the init-list order controls initialization order (declaration order does).
- Calling an ambiguous function in multiple inheritance without `Base::`.

**Revision: Practice ideas**

- Write a `Student` class with a static counter, parameterized + copy constructors and a destructor that prints a message.
- Build a `Shape` abstract class (pure virtual `area()`), derive `Circle` and `Rectangle`, and loop over an array of `Shape*`.
- Draw the diamond (A, B, C, D) and add/remove `virtual` to watch the compiler error appear and disappear.


---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 The four pillars on one picture: a cricket system (Apple: "make a small cricket system using the 4 OOP pillars")

```
                       <<abstract>> Player                       ABSTRACTION: Player exposes play()
                    - name, jerseyNo        (private)            without saying how
                    - runs, wickets         (private)            ENCAPSULATION: fields private,
                    + getRuns(), addRuns(r)  (validated)          changed only via methods
                    + play() = 0            (pure virtual)
                            ^
          INHERITANCE       |  "is-a"
          +-----------------+------------------+
          |                 |                  |
       Batsman           Bowler           AllRounder            POLYMORPHISM: team loop calls
       play(): bat()     play(): bowl()   play(): bat()+bowl()  p->play(); the right version runs
                                                                at runtime (virtual dispatch)
   Team "has-a" 11 Player*  (composition/aggregation)      Match has two Teams, Scoreboard
```
```cpp
class Player {                         // abstraction + encapsulation
    std::string name_; int runs_ = 0;
public:
    explicit Player(std::string n) : name_(std::move(n)) {}
    virtual ~Player() = default;       // virtual destructor: deleting via base pointer is safe
    void addRuns(int r) { if (r >= 0 && r <= 6) runs_ += r; }   // invariant protected
    int runs() const { return runs_; }
    virtual void play() = 0;           // pure virtual -> Player is abstract
};
class Batsman : public Player {        // inheritance
public: using Player::Player; void play() override { addRuns(4); }
};
class Bowler : public Player {
public: using Player::Player; void play() override { /* bowl an over */ }
};
// polymorphism
std::vector<std::unique_ptr<Player>> team;
team.push_back(std::make_unique<Batsman>("Kohli"));
team.push_back(std::make_unique<Bowler>("Bumrah"));
for (auto& p : team) p->play();
```

### V.2 How virtual functions work: vptr and vtable (Mathworks, Qualcomm)

```
 Base* p = new Derived;                     Derived's vtable (one per class, in .rodata)
 +-------------------+                      +---------------------------+
 | vptr  ------------+--------------------->| &Derived::~Derived        |
 | Base members      |                      | &Derived::speak  (override)|
 | Derived members   |                      | &Base::walk      (inherited)|
 +-------------------+                      +---------------------------+
 p->speak()  ==>  (*(p->vptr)[1])(p)     one extra indirection; cannot be inlined usually
```
- The **vptr** is set by each constructor (base constructor sets it to Base's vtable, then Derived's constructor overwrites it). That is why **a virtual call inside a constructor/destructor calls the current class's version**, and why **constructors cannot be virtual** (the object/vptr doesn't exist yet; the type must be known to construct). Use a *virtual clone()* / factory for "virtual construction".
- **Virtual destructor:** required when deleting a derived object through a base pointer; otherwise only the base destructor runs (leak/UB).
- **Compile-time vs runtime polymorphism (and the "I/O-bound" question, Qualcomm):** overloading/templates are resolved at compile time (no runtime cost, can inline, but code bloat for templates and fixed at compile time); virtual functions cost one indirect call + vptr per object (8 bytes) + a vtable per class, but allow choosing behaviour at runtime (plugins, heterogeneous containers). For an **I/O-bound** process the virtual-call overhead (nanoseconds) is negligible compared with I/O waits (micro-to-milliseconds), so choose runtime polymorphism for flexibility; prefer compile-time polymorphism in tight CPU-bound loops.

### V.3 The diamond problem (Qualcomm, Mathworks)

```
            Device                   without virtual inheritance: Printer and Scanner
           /      \                  each contain their OWN Device sub-object ->
      Printer    Scanner             Copier has two copies; copier.id is AMBIGUOUS
           \      /
            Copier                   class Printer : virtual public Device
                                     class Scanner : virtual public Device -> ONE shared Device;
                                     the most-derived class (Copier) constructs it
```
Java avoids it by allowing only single class inheritance (multiple *interfaces*; default-method conflicts must be overridden explicitly).

### V.4 Which constructs can be virtual / overloaded / overridden? (Qualcomm "permutations" question)

| | Overload? | Override (virtual)? | Pure virtual? |
|---|---|---|---|
| Constructor | yes (many signatures) | **no** (cannot be virtual) | no |
| Destructor | **no** (only one, no params) | yes (and should be in a base class) | yes (`virtual ~B() = 0;` but must still provide a body) |
| Normal member function | yes | yes | yes (makes the class abstract) |
| Static member function | yes | no (no `this`, no vptr) | no |
| Data member ("can a variable be virtual?") | n/a | **no**: only functions are virtual | no |
| Operator | yes (operator overloading) | yes if declared virtual | yes |

### V.5 Design patterns as class diagrams (SAP, Typeface, Flipkart)

```
OBSERVER (notifications)                         DECORATOR (add SMS/Email/Slack without subclass explosion)
+-------------------+     observers   +--------------+      <<interface>> Notifier { send(msg) }
| Subject           |---------------->| <<interface>>|            ^                 ^
| attach(o)         |  1          *   | Observer     |   BasicNotifier      NotifierDecorator ----wraps---> Notifier
| detach(o)         |                 | update(evt)  |                        ^          ^
| notify(): for each|                 +--------------+                 SMSDecorator  EmailDecorator
|   o->update(evt)  |                   ^         ^                    send(): wrapped->send(m); sendSMS(m)
+-------------------+          EmailObserver  PushObserver     new SMSDecorator(new EmailDecorator(new Basic()))

STRATEGY (swap algorithm at runtime)             SINGLETON (one instance)
Context --has--> <<interface>> Strategy          class Logger { public: static Logger& get() {
                 execute()                             static Logger inst;   // thread-safe since C++11
          ^             ^                              return inst; }
   ConcreteA        ConcreteB                      private: Logger() = default;
e.g. Stack + WarningPolicy: warn at 90% full        Logger(const Logger&) = delete; };
     without modifying Stack code (open/closed)
```
- **Observer without the pattern?** The subject must know and call every concrete consumer → tight coupling, edits for every new consumer, poor scalability. With it: publish once, subscribers register themselves (e.g. notifications, event buses, MVC views).
- **Stack warning before limit without modifying the main code (Mathworks):** inject a `CapacityListener`/`Strategy` into the stack (or decorate the stack) that is called on every push; the warning logic lives outside the stack class (Open/Closed Principle).

### V.6 LLD class diagrams for the classic questions

```
ZOO (SAP)                                   GOOGLE DOCS / WORD (Typeface)
          Animal (abstract)                  Document 1---* Page 1---* Paragraph 1---* Run(text, Style)
     + eat(Food) = 0   + feed()              Paragraph: alignment (LEFT|RIGHT|CENTER|JUSTIFY)
        /           \                        Style: font, size, bold, italic (FLYWEIGHT: shared objects)
 Herbivore           Carnivore               Editor --uses--> Command (insert/delete/format) -> undo/redo
 eat(Food f):        eat(Food f):              stacks (COMMAND pattern); Renderer (STRATEGY per output);
  only Grass          only Meat              Collaborators (OBSERVER), CRDT/OT for concurrent edits
 Person (abstract) <- Visitor, Worker(abstract) <- Caregiver, Vet, Staff
 feed() is defined once in Animal (TEMPLATE METHOD), eat() is OVERRIDDEN per subclass;
 Caregiver.feed(Animal&) -> animal.eat(food): wrong food -> exception/validation
```
```cpp
// "justify" feature (Typeface): full-justify words into lines of width W
std::vector<std::string> justify(const std::vector<std::string>& words, int W) {
    std::vector<std::string> out; size_t i = 0;
    while (i < words.size()) {
        size_t j = i; int len = 0;
        while (j < words.size() && len + (int)words[j].size() + (int)(j - i) <= W) len += words[j++].size();
        int gaps = j - i - 1, spaces = W - len; std::string line;
        bool last = (j == words.size());
        for (size_t k = i; k < j; ++k) {
            line += words[k];
            if (k + 1 < j) {
                int s = last ? 1 : spaces / gaps + ((int)(k - i) < spaces % gaps ? 1 : 0);
                line += std::string(s, ' ');
            }
        }
        line += std::string(W - line.size(), ' ');    // last line / single word: left-justified
        out.push_back(line); i = j;
    }
    return out;
}
```

### V.7 SOLID in one table

| Principle | Meaning | Smell it prevents |
|---|---|---|
| **S**ingle responsibility | one reason to change per class | "God class" doing UI + DB + logic |
| **O**pen/closed | extend by adding code, not editing | `if (type == ...)` chains everywhere |
| **L**iskov substitution | subclasses usable wherever the base is | Square extends Rectangle breaking setWidth |
| **I**nterface segregation | small, focused interfaces | clients forced to implement unused methods |
| **D**ependency inversion | depend on abstractions, inject them | high-level code `new`-ing concrete classes |

## ➕ Gaps Filled: Seniors' Questions

- **Scope resolution operator `::` (Apple):** accesses a name in a specific scope: define member functions outside the class (`void Employee::setData(...)`), access globals hidden by locals (`::x`), static members (`Counter::count`), namespaces (`std::vector`), base-class versions of overridden functions (`Base::speak()`), nested types/enums.
- **Can a constructor be overridden?** No: constructors are not inherited (C++11 `using Base::Base;` only forwards them) and cannot be virtual; they can be **overloaded**. **Can a destructor be overloaded?** No: exactly one destructor, no parameters.
- **Need for a default constructor:** arrays/containers of objects (`new T[n]`, `vector<T>(n)`), members of other classes without explicit init, generic code/templates, deserialization frameworks. Defining any constructor suppresses the implicit default; restore with `= default`.
- **Friend class/function:** given access to private/protected members of the class that declares it friendship (e.g. `operator<<` for printing, tightly coupled helper classes). Friendship is not inherited, not mutual, not transitive; use sparingly (breaks encapsulation).
- **Print both "abc" and "xyz" with a single object (Oracle):** in `B::method()` call `super.method()` (Java) / `A::method()` (C++) before printing "xyz"; one `B` object prints both.
- **OOP vs procedural (SAP):** procedural = functions operating on shared data (top-down; C); OOP = objects bundling data + behaviour (bottom-up). Advantages of OOP: encapsulation/data hiding, reuse through inheritance/composition, polymorphism for extensibility, closer modelling of real-world entities, easier maintenance of large codebases. Procedural can be simpler and faster for small or performance-critical code.
- **Abstract class vs interface:** abstract class can have state, constructors and implemented methods (is-a with shared code); interface is a pure contract (C++: class with only pure virtual functions; Java: `interface`, with default methods since Java 8; a class can implement many interfaces).
- **Static functions in output questions:** no `this`, can only access static members, cannot be virtual or const, called as `Class::f()`; static data members are shared by all objects and defined once outside the class (pre-C++17).

---

## 📘 Additions: Remaining Concepts

*Added so that every concept from the MCQ-practice notes is covered here too.*

### P.1 Basics

- **Abstract data type (ADT):** a type defined by its operations and their behaviour, not its implementation (Stack: push/pop/peek; could be an array or a linked list). Classes are how OOP languages implement ADTs.
- **Fully encapsulated class:** all data members private, accessed only through public methods (getters/setters with validation). **Encapsulation** = data and methods **bundled** together + access control.
- **Object lifecycle:** declaration → allocation (stack or heap / `new`) → construction (constructor, initializer list) → use → destruction (destructor at scope end / `delete` in C++; garbage collection + finalization/`Cleaner` in Java) → memory reclaimed.
- **Method signature = name + parameter types (and order); it excludes the return type**, so you can't overload on return type alone.
- **Access modifiers:** C++: public, protected, private (default private for `class`, public for `struct`). Java: public, protected (package + subclasses), **default (package-private)** (no keyword: same package only), private.
- **Package / namespace / module:** groups related classes and prevents name clashes (Java `package com.x;` + `import`; C++ `namespace`; Python modules/packages).
- **Association vs aggregation vs composition:** association = "uses/knows" (Teacher–Student); aggregation = weak "has-a", parts can exist independently (Department has Professors, hollow diamond); **composition is stronger than aggregation**: the part's lifetime depends on the whole (House has Rooms, filled diamond).

### P.2 Inheritance and polymorphism extras

- **Abstraction mechanisms:** abstract classes, interfaces, pure virtual functions, encapsulated modules; abstraction hides *what is unnecessary*, encapsulation hides *how it is stored*.
- **Types of inheritance:** single, multiple (C++ only for classes), multilevel, hierarchical, hybrid. Java: multiple inheritance only through interfaces.
- **Upcasting** (derived → base: implicit, safe) vs **downcasting** (base → derived: explicit; C++ `dynamic_cast` returns nullptr/throws on the wrong type; **Java throws `ClassCastException`**; check with `instanceof`).
- **Method hiding:** static methods aren't overridden but hidden (the reference type decides). In C++ a derived function with the same name hides all base overloads (bring them back with `using Base::f;`). A non-virtual function called through a base pointer runs the **parent's version**.
- **Covariant return types:** an override may return a more derived type.
- **Object slicing (C++):** assigning a derived object to a base *object* (not pointer/reference) slices off the derived part and loses virtual behaviour.

### P.3 Advanced and Java-specific concepts

- **Exceptions in Java:** `Throwable` → `Error` (OutOfMemoryError, StackOverflowError: don't catch) and `Exception` → **checked** (must be declared/caught at compile time: `IOException`, `SQLException`) vs **unchecked** (`RuntimeException` subclasses: `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArithmeticException`, `ClassCastException`). `try`/`catch`/`finally` (finally runs even after `return`, except on `System.exit`), try-with-resources, `throw` vs `throws`, custom exceptions. C++: exceptions are all unchecked, `noexcept`, RAII for cleanup, never throw from destructors.
- **Inner / nested classes (Java):** static nested class (no outer instance needed), inner (non-static) class (has a reference to the outer object), local class (inside a method), anonymous class (inline implementation, e.g. listeners; largely replaced by lambdas).
- **Packages:** namespaces + access control + folder structure; `java.lang` is imported automatically.
- **Varargs:** `void sum(int... nums)` treated as an array; must be the last parameter; C++ uses variadic templates or `std::initializer_list`.
- **Platform independence (Java):** source compiles to bytecode that runs on any JVM ("write once, run anywhere"); the JVM itself is platform-specific. C++ is compiled to native code per platform.
- **Copying:** the default copy constructor/assignment does **default memberwise (shallow) copy**; Java `clone()` is shallow by default (override for deep copy) and copy constructors are preferred.
- **`this` / `super`, `final`** (Java: final variable = constant, final method = can't override, final class = can't extend), **`static` blocks**, **`instanceof`**, **interfaces with default and static methods (Java 8+)**, **sealed classes** (Java 17), **records** (immutable data carriers).

### P.4 SOLID, patterns and UML extras

- **D: Dependency Inversion Principle (DIP):** high-level modules depend on abstractions, not concrete classes. **Dependency Injection (DI)** is a technique to implement DIP/IoC: dependencies are passed in (constructor/setter injection or a container like Spring) instead of being created inside. **Inversion of Control (IoC):** the framework calls your code.
- **Gang of Four (GoF): 23 patterns in 3 categories:**
  - *Creational:* Singleton, Factory Method, Abstract Factory, Builder, Prototype (**cloning** existing objects).
  - *Structural:* Adapter (convert one interface to another), Bridge, Composite (tree of part–whole), Decorator, Facade (simple front for a subsystem), Flyweight (share fine-grained objects), **Proxy** (a **stand-in** controlling access: lazy loading, protection, remote).
  - *Behavioral:* Observer, Strategy, Command, Iterator, State, Template Method, Chain of Responsibility, Mediator, Memento, Visitor, Interpreter.
- **Singleton variants:** **eager** (instance created at class load: simple, thread-safe, wastes memory if unused), lazy with double-checked locking (`volatile` instance in Java), **Bill Pugh / holder class** (a static inner holder class created on first access: lazy and thread-safe without locks), enum singleton (Java: safest). **Singletons can be broken by reflection, serialization, cloning** → guard the constructor, implement `readResolve()`, override `clone()` to throw; or use an enum.
- **MVC (architectural pattern):** Model (data + business logic), View (presentation), Controller (handles input, updates the model) → **separation of concerns**; variants MVP, MVVM.
- **UML class-diagram relationships:** association (line), aggregation (hollow diamond), composition (filled diamond), **inheritance/generalization** (hollow triangle arrow, solid line), **realization/implements interface** (hollow triangle, dashed line), dependency (dashed arrow). **Multiplicity:** `1`, `0..1`, `*`/`0..*`, `1..*`. Visibility: `+` public, `-` private, `#` protected, `~` package.
- **Other principles:** DRY, KISS, YAGNI, composition over inheritance, Law of Demeter (talk only to immediate friends), high cohesion / low coupling.

### P.5 Tricky output facts

- Constructors run base → derived; destructors derived → base. Member objects are constructed in declaration order (not initializer-list order).
- A virtual call inside a constructor calls the current class's version; default arguments of virtual functions are taken from the **static** type.
- Java: `String` `==` compares references; `"a" + 1 + 2` = "a12" but `1 + 2 + "a"` = "3a"; integer caching for −128..127 (`Integer a = 127, b = 127; a == b` is true, for 128 it's false); array index out of range → `ArrayIndexOutOfBoundsException` and the `finally` block still runs; static methods can't use `this`; a private method can't be overridden.
