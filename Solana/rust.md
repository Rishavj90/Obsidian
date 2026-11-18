# Rust: Detailed Notes

> Targets stable Rust, 2021 edition. Check `rustc --version` and the [Rust Reference](https://doc.rust-lang.org/reference/) for version-specific details.

---

## 1. What Rust is

Rust is a compiled, statically typed systems language that guarantees memory safety **without a garbage collector**. Safety is enforced at compile time by the ownership system.

| Property | Meaning |
|----------|---------|
| Memory safe | No dangling pointers, use-after-free, or double free in safe code |
| Data-race free | Enforced by the type system (`Send` and `Sync`) |
| Zero-cost abstractions | Iterators, generics, traits compile to code as fast as hand-written loops |
| No null | Absence is modeled with `Option<T>` |
| No exceptions | Failure is modeled with `Result<T, E>` and `panic!` |
| Expression-oriented | Most constructs (`if`, `match`, blocks) return values |

````mermaid
flowchart TD
    A[Source .rs] --> B[Parser and macro expansion]
    B --> C[HIR and type checking]
    C --> D[Borrow checker on MIR]
    D --> E[Monomorphization<br/>and optimization]
    E --> F[LLVM]
    F --> G[Native binary]
    D -- violation --> X[/Compile error/]
    C -- type mismatch --> X
````

---

## 2. Toolchain and Cargo

| Tool | Role |
|------|------|
| `rustup` | Installs and manages toolchains (stable, beta, nightly) |
| `rustc` | The compiler |
| `cargo` | Build system, package manager, test runner |
| `clippy` | Linter (`cargo clippy`) |
| `rustfmt` | Formatter (`cargo fmt`) |
| `rust-analyzer` | Language server for editors |

````bash
cargo new hello            # binary crate
cargo new mylib --lib      # library crate
cargo build                # debug build
cargo build --release      # optimized build
cargo run                  # build and run
cargo check                # type-check only, fast
cargo test                 # run tests
cargo doc --open           # build and open docs
cargo add serde            # add a dependency
````

````mermaid
flowchart TD
    A[cargo new name] --> B[Cargo.toml and src/main.rs]
    B --> C[Edit code]
    C --> D{cargo check<br/>passes?}
    D -- No --> C
    D -- Yes --> E[cargo test]
    E --> F{Tests pass?}
    F -- No --> C
    F -- Yes --> G[cargo build --release]
    G --> H[target/release/name]
````

Project layout:

````text
my_app/
├── Cargo.toml          # manifest: name, version, dependencies
├── Cargo.lock          # exact resolved versions (commit for binaries)
├── src/
│   ├── main.rs         # binary entrypoint
│   ├── lib.rs          # library root (optional)
│   └── bin/            # extra binaries
├── tests/              # integration tests
├── benches/            # benchmarks
├── examples/           # runnable examples
└── target/             # build output (git-ignored)
````

````toml
[package]
name = "my_app"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = { version = "1", features = ["derive"] }

[dev-dependencies]
pretty_assertions = "1"

[profile.release]
opt-level = 3
lto = true
````

---

## 3. Basics: variables and types

### Variables

Bindings are **immutable by default**.

````rust
fn main() {
    let x = 5;              // immutable
    let mut y = 10;         // mutable
    y += 1;

    const MAX: u32 = 100;   // compile-time constant, type required
    static GREETING: &str = "hi"; // fixed address, 'static lifetime

    let x = x * 2;          // shadowing: a new binding, may change type
    let x = x.to_string();  // now a String
    println!("{x} {y} {MAX} {GREETING}");
}
````

### Scalar types

| Category | Types |
|----------|-------|
| Signed integers | `i8 i16 i32 i64 i128 isize` |
| Unsigned integers | `u8 u16 u32 u64 u128 usize` |
| Floats | `f32 f64` |
| Boolean | `bool` |
| Character | `char` (4 bytes, a Unicode scalar value) |

Integer overflow panics in debug builds and wraps in release, unless you opt in to explicit behavior:

````rust
let a: u8 = 250;
let b = a.wrapping_add(10);           // 4
let c = a.checked_add(10);            // None
let d = a.saturating_add(10);         // 255
let (e, overflowed) = a.overflowing_add(10); // (4, true)
````

### Compound types

````rust
let tup: (i32, f64, char) = (1, 2.0, 'z');
let (a, b, c) = tup;          // destructuring
let first = tup.0;

let arr: [i32; 3] = [1, 2, 3];   // fixed size, on the stack
let zeros = [0u8; 16];           // 16 zeros
let slice: &[i32] = &arr[1..];   // view into contiguous data
````

### Functions

````rust
fn add(a: i32, b: i32) -> i32 {
    a + b                  // no semicolon: this is the return value
}

fn early(n: i32) -> i32 {
    if n < 0 {
        return 0;          // explicit early return
    }
    n
}
````

> A trailing semicolon turns an expression into a statement that returns `()`. This is a very common beginner error.

---

## 4. Control flow

````rust
// if is an expression
let label = if score > 90 { "A" } else { "B" };

// loop, with a break value
let mut n = 0;
let result = loop {
    n += 1;
    if n == 10 { break n * 2; }
};

// while
while n > 0 { n -= 1; }

// for over any iterator
for i in 0..5 { /* 0..=4 */ }
for (i, item) in vec.iter().enumerate() { /* ... */ }

// labeled breaks
'outer: for i in 0..10 {
    for j in 0..10 {
        if i * j > 20 { break 'outer; }
    }
}

// if let / let else / while let
if let Some(v) = maybe { println!("{v}"); }

let Some(v) = maybe else { return; };

while let Some(top) = stack.pop() { /* ... */ }
````

````mermaid
flowchart TD
    A{Need to repeat?} -- Known iterator or range --> B[for]
    A -- Until a condition --> C[while]
    A -- Until explicit break --> D[loop]
    A -- Only care about one pattern --> E[if let / while let]
    A -- Branch on many patterns --> F[match]
````

---

## 5. Ownership

Three rules:

1. Every value has exactly **one owner**.
2. There can be only one owner at a time.
3. When the owner goes out of scope, the value is **dropped**.

````rust
let s1 = String::from("hello");
let s2 = s1;            // MOVE: s1 is no longer valid
// println!("{s1}");    // error[E0382]: borrow of moved value

let s3 = s2.clone();    // explicit deep copy
let n1 = 5;
let n2 = n1;            // Copy: both remain valid
````

### Move vs Copy

````mermaid
flowchart TD
    A[Assign or pass a value] --> B{Type implements Copy?}
    B -- Yes --> C[Bitwise copy<br/>original still usable]
    B -- No --> D[Move<br/>original invalidated]
    D --> E{Need to keep using it?}
    E -- Yes, cheap read --> F[Pass a reference]
    E -- Yes, need own copy --> G[.clone]
    E -- No --> H[Let it move]
````

`Copy` types are those that are trivially duplicable: integers, floats, `bool`, `char`, tuples and arrays of `Copy` types, shared references `&T`. Types that own heap data (`String`, `Vec`, `Box`) are **not** `Copy`.

### Ownership and functions

````rust
fn takes(s: String) {          // s moves in
    println!("{s}");
}                              // s dropped here

fn gives() -> String {
    String::from("hi")         // ownership moves out to caller
}

fn main() {
    let s = gives();
    takes(s);
    // s is unusable here
}
````

### Drop

````rust
struct Guard(&'static str);

impl Drop for Guard {
    fn drop(&mut self) {
        println!("dropping {}", self.0);
    }
}

fn main() {
    let _a = Guard("a");
    let _b = Guard("b");
}   // prints "dropping b" then "dropping a" (reverse declaration order)
````

This is RAII: files, locks, and sockets are released when their owners go out of scope.

````mermaid
flowchart TD
    A[let x = value] --> B[x owns value]
    B --> C{x moved?}
    C -- Yes --> D[New owner responsible]
    C -- No --> E[Scope ends]
    D --> E
    E --> F[drop runs once<br/>memory freed]
````

---

## 6. Borrowing and references

References let you use a value without taking ownership.

| Kind | Syntax | Rules |
|------|--------|-------|
| Shared | `&T` | Many allowed at once; read-only |
| Exclusive | `&mut T` | Exactly one; no shared refs concurrently |

**The core rule:** at any moment you may have either any number of `&T` **or** exactly one `&mut T`, and references must always be valid.

````rust
fn len(s: &String) -> usize { s.len() }

fn push_world(s: &mut String) { s.push_str(" world"); }

fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;                 // fine: many shared
    println!("{r1} {r2}");       // last use of r1, r2

    let r3 = &mut s;             // fine: shared refs no longer used (NLL)
    push_world(r3);
}
````

````rust
let mut v = vec![1, 2, 3];
let first = &v[0];
v.push(4);                 // error[E0502]: cannot borrow as mutable
println!("{first}");       // because `first` is still used afterwards
````

`v.push` may reallocate, which would leave `first` dangling. The borrow checker prevents it.

````mermaid
flowchart TD
    A[Want to access a value] --> B{Need to modify it?}
    B -- No --> C["Take a shared reference"]
    B -- Yes --> D["Take an exclusive reference"]
    C --> E{Any live exclusive ref?}
    E -- Yes --> X[/Error/]
    E -- No --> OK1[Allowed]
    D --> F{Any other live ref?}
    F -- Yes --> X
    F -- No --> OK2[Allowed]
````

### Slices

````rust
let s = String::from("hello world");
let hello: &str = &s[0..5];
let nums = [1, 2, 3, 4];
let mid: &[i32] = &nums[1..3];
````

Prefer `&str` over `&String` and `&[T]` over `&Vec<T>` in function parameters. They accept more argument types.

### Non-lexical lifetimes (NLL)

A borrow lasts until its **last use**, not until the end of the scope. That's why many programs that look conflicting compile fine.

---

## 7. Lifetimes

Lifetimes are names for how long references remain valid. They are **checked, not changed**: annotations describe relationships so the compiler can verify them.

````rust
// Without 'a the compiler cannot tell which input the output borrows from
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
````

The returned reference lives no longer than the **shorter** of the two inputs.

````rust
let outer = String::from("long");
let result;
{
    let inner = String::from("short");
    result = longest(&outer, &inner);
}   // inner dropped here
// println!("{result}");   // error[E0597]: `inner` does not live long enough
````

### Lifetimes in structs

````rust
struct Excerpt<'a> {
    part: &'a str,     // struct cannot outlive the string it borrows
}

impl<'a> Excerpt<'a> {
    fn first_word(&self) -> &str {   // elided: tied to &self
        self.part.split(' ').next().unwrap_or("")
    }
}
````

### Elision rules

When omitted, the compiler applies:

1. Each reference parameter gets its own lifetime.
2. If there is exactly one input lifetime, it is assigned to all outputs.
3. If one input is `&self` or `&mut self`, its lifetime is assigned to all outputs.

````mermaid
flowchart TD
    A[Function returns a reference] --> B{Exactly one input lifetime?}
    B -- Yes --> C[Output uses it, no annotation needed]
    B -- No --> D{Method with &self?}
    D -- Yes --> E[Output uses self lifetime]
    D -- No --> F[You must annotate explicitly]
````

`'static` means valid for the whole program: string literals, and owned data with no borrowed references (as in `T: 'static` bounds).

---

## 8. Structs, enums, pattern matching

### Structs

````rust
#[derive(Debug, Clone, PartialEq)]
struct User {
    name: String,
    age: u32,
    active: bool,
}

struct Meters(f64);        // tuple struct (newtype pattern)
struct Marker;             // unit struct

impl User {
    // associated function (no self), like a constructor
    fn new(name: &str, age: u32) -> Self {
        Self { name: name.to_string(), age, active: true }
    }

    // methods
    fn greet(&self) -> String { format!("Hi, {}", self.name) }
    fn birthday(&mut self)   { self.age += 1; }
    fn into_name(self) -> String { self.name }   // consumes self
}

let mut u = User::new("Ada", 36);
u.birthday();
let u2 = User { name: "Bob".into(), ..u.clone() };  // struct update syntax
````

| Receiver | Meaning |
|----------|---------|
| `self` | Takes ownership; value consumed |
| `&self` | Read-only borrow |
| `&mut self` | Mutable borrow |

### Enums

Enums are **sum types**: each variant can carry different data.

````rust
enum Shape {
    Circle { radius: f64 },
    Rect { w: f64, h: f64 },
    Point,
}

enum Option<T> { Some(T), None }          // in the prelude
enum Result<T, E> { Ok(T), Err(E) }       // in the prelude
````

### Pattern matching

`match` must be **exhaustive**.

````rust
fn area(s: &Shape) -> f64 {
    match s {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rect { w, h }     => w * h,
        Shape::Point             => 0.0,
    }
}

match n {
    0              => println!("zero"),
    1 | 2          => println!("one or two"),
    3..=9          => println!("small"),
    x if x < 0     => println!("negative"),
    other          => println!("big: {other}"),
}

// Binding with @, nested destructuring
match msg {
    Some(id @ 1..=100) => println!("low id {id}"),
    Some(id)           => println!("id {id}"),
    None               => {}
}
````

````mermaid
flowchart TD
    A[match value] --> B{First arm matches?}
    B -- Yes --> C{Guard present?}
    C -- No --> R[Run arm]
    C -- Yes and true --> R
    C -- Guard false --> D
    B -- No --> D{Next arm}
    D --> B
    D -- No arms left --> X[/Compile error: non-exhaustive/]
````

---

## 9. Error handling

Two categories:

| Kind | Mechanism | Use when |
|------|-----------|----------|
| Recoverable | `Result<T, E>` | I/O failure, bad input, anything the caller might handle |
| Unrecoverable | `panic!` | Bug, violated invariant |

````rust
use std::fs;
use std::io;

fn read_name(path: &str) -> Result<String, io::Error> {
    let text = fs::read_to_string(path)?;   // ? returns early on Err
    Ok(text.trim().to_string())
}

match read_name("name.txt") {
    Ok(n)  => println!("{n}"),
    Err(e) => eprintln!("failed: {e}"),
}
````

### The `?` operator

On `Err(e)` it returns `Err(From::from(e))` from the current function, so error types convert automatically if a `From` impl exists. On `None` (in functions returning `Option`) it returns `None`.

### Custom errors

````rust
use std::fmt;

#[derive(Debug)]
enum AppError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
    Invalid(String),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(e)      => write!(f, "io: {e}"),
            AppError::Parse(e)   => write!(f, "parse: {e}"),
            AppError::Invalid(s) => write!(f, "invalid: {s}"),
        }
    }
}

impl std::error::Error for AppError {}

impl From<std::io::Error> for AppError {
    fn from(e: std::io::Error) -> Self { AppError::Io(e) }
}
impl From<std::num::ParseIntError> for AppError {
    fn from(e: std::num::ParseIntError) -> Self { AppError::Parse(e) }
}

fn load(path: &str) -> Result<i32, AppError> {
    let s = std::fs::read_to_string(path)?;   // io::Error converts
    let n: i32 = s.trim().parse()?;           // ParseIntError converts
    if n < 0 { return Err(AppError::Invalid("negative".into())); }
    Ok(n)
}
````

Common crates: `thiserror` (derive error enums for libraries), `anyhow` (ergonomic `anyhow::Result` for applications).

### Useful combinators

````rust
let v: Option<i32> = Some(3);
v.map(|x| x * 2);                  // Some(6)
v.and_then(|x| x.checked_sub(5));  // Option chaining
v.unwrap_or(0);
v.unwrap_or_default();
v.ok_or("missing");                // Option -> Result
res.map_err(|e| AppError::Io(e));  // change error type
res.unwrap_or_else(|e| { eprintln!("{e}"); 0 });
````

````mermaid
flowchart TD
    A[Operation can fail] --> B{Is it a bug or<br/>broken invariant?}
    B -- Yes --> C[panic! / assert! / unreachable!]
    B -- No --> D{Caller can reasonably handle it?}
    D -- No, in app main --> E[Result with anyhow]
    D -- Yes --> F{Library or application?}
    F -- Library --> G[Result with custom enum<br/>thiserror]
    F -- Application --> E
    G --> H[Use ? to propagate]
    E --> H
````

> Avoid `.unwrap()` in production paths. Use `.expect("reason")` where a failure truly is a bug, so the panic message explains why.

---

## 10. Generics and traits

### Generics

````rust
fn largest<T: PartialOrd + Copy>(items: &[T]) -> T {
    let mut m = items[0];
    for &i in items { if i > m { m = i; } }
    m
}

struct Pair<T> { a: T, b: T }

impl<T: std::fmt::Display + PartialOrd> Pair<T> {
    fn show_max(&self) {
        if self.a >= self.b { println!("{}", self.a) } else { println!("{}", self.b) }
    }
}
````

Generics are **monomorphized**: the compiler generates a specialized copy per concrete type. This costs binary size but no runtime overhead.

### Traits

A trait defines shared behavior, similar to interfaces.

````rust
trait Summary {
    fn author(&self) -> String;                       // required
    fn summarize(&self) -> String {                   // default impl
        format!("(Read more from {}...)", self.author())
    }
}

struct Post { by: String }

impl Summary for Post {
    fn author(&self) -> String { self.by.clone() }
}
````

### Using traits

````rust
// Static dispatch: monomorphized, fast, one concrete type per call
fn notify(item: &impl Summary) { println!("{}", item.summarize()); }
fn notify2<T: Summary>(item: &T) { /* same thing */ }

// where clauses for readability
fn complex<T, U>(t: &T, u: &U) -> String
where
    T: Summary + Clone,
    U: std::fmt::Debug,
{ format!("{:?}", u) }

// Return an unnamed type implementing a trait
fn make() -> impl Iterator<Item = u32> { (1..5).map(|x| x * x) }

// Dynamic dispatch: trait object, vtable lookup, heterogeneous collections
fn all(items: &[Box<dyn Summary>]) {
    for i in items { println!("{}", i.summarize()); }
}
````

````mermaid
flowchart TD
    A[Need polymorphism] --> B{Types known at compile time<br/>and one per use site?}
    B -- Yes --> C["Generics or impl Trait<br/>static dispatch"]
    B -- No, mixed types at runtime --> D["dyn Trait behind pointer<br/>dynamic dispatch"]
    C --> E[Faster, larger binary]
    D --> F[Vtable call, smaller binary,<br/>object safety required]
````

### Important standard traits

| Trait | Purpose |
|-------|---------|
| `Debug` / `Display` | `{:?}` and `{}` formatting |
| `Clone` / `Copy` | Explicit and implicit duplication |
| `PartialEq` / `Eq` | Equality |
| `PartialOrd` / `Ord` | Ordering |
| `Hash` | Usable as `HashMap` key |
| `Default` | `T::default()` |
| `From` / `Into` | Infallible conversion |
| `TryFrom` / `TryInto` | Fallible conversion |
| `Iterator` | Sequence producer |
| `Deref` | Smart pointer dereferencing |
| `Drop` | Cleanup on scope exit |
| `Send` / `Sync` | Thread-safety marker traits |
| `AsRef` / `Borrow` | Cheap reference conversion |

````rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Default)]
struct Id(u32);
````

### Associated types and operator overloading

````rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct V2 { x: f64, y: f64 }

impl Add for V2 {
    type Output = V2;
    fn add(self, o: V2) -> V2 { V2 { x: self.x + o.x, y: self.y + o.y } }
}
````

**Orphan rule:** you may implement a trait for a type only if the trait or the type is local to your crate.

---

## 11. Collections and strings

### Strings

````mermaid
flowchart TD
    A["&str<br/>borrowed UTF-8 slice"] -- "to_string / String::from / into" --> B["String<br/>owned, growable"]
    B -- "&s or as_str" --> A
    C["char"] --> D["Single Unicode scalar"]
    E["&[u8] / Vec of u8"] -- "String::from_utf8" --> B
    B -- "as_bytes" --> E
````

````rust
let mut s = String::new();
s.push('a');
s.push_str("bc");
let t = format!("{s}-{}", 42);

for c in "héllo".chars() { /* by Unicode scalar */ }
for b in "héllo".bytes() { /* by byte */ }

// s[0] does not compile: UTF-8 is variable width
let first = s.chars().next();
````

### Vec

````rust
let mut v: Vec<i32> = Vec::new();
v.push(1);
let w = vec![1, 2, 3];
let x = w[0];                 // panics if out of bounds
let y = w.get(10);            // Option<&i32>
for n in &w { /* shared */ }
for n in &mut v { *n += 1; }  // exclusive
````

### HashMap, HashSet, BTreeMap

````rust
use std::collections::{HashMap, HashSet, BTreeMap, VecDeque};

let mut m: HashMap<String, i32> = HashMap::new();
m.insert("a".into(), 1);
*m.entry("a".into()).or_insert(0) += 1;     // upsert pattern
if let Some(v) = m.get("a") { println!("{v}"); }
````

````mermaid
flowchart TD
    A[Pick a collection] --> B{Ordered sequence by index?}
    B -- Yes --> C{Push/pop at both ends?}
    C -- Yes --> D[VecDeque]
    C -- No --> E[Vec]
    B -- No --> F{Key to value?}
    F -- Yes --> G{Need sorted keys?}
    G -- Yes --> H[BTreeMap]
    G -- No --> I[HashMap]
    F -- No --> J{Unique values?}
    J -- Yes, sorted --> K[BTreeSet]
    J -- Yes, unsorted --> L[HashSet]
    J -- Priority access --> M[BinaryHeap]
````

---

## 12. Closures and iterators

### Closures

````rust
let add = |a: i32, b: i32| a + b;
let offset = 10;
let plus = |x| x + offset;           // borrows offset

let name = String::from("x");
let own = move || println!("{name}"); // takes ownership of name
````

| Trait | Captures | Callable |
|-------|----------|----------|
| `Fn` | Borrows immutably | Many times |
| `FnMut` | Borrows mutably | Many times, needs `mut` |
| `FnOnce` | Moves captured values | Once |

````mermaid
flowchart TD
    A[Closure body] --> B{Moves a captured value out?}
    B -- Yes --> C[FnOnce only]
    B -- No --> D{Mutates a captured value?}
    D -- Yes --> E[FnMut and FnOnce]
    D -- No --> F[Fn, FnMut and FnOnce]
````

````rust
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }
fn boxed() -> Box<dyn Fn(i32) -> i32> { Box::new(|x| x + 1) }
````

### Iterators

Iterators are **lazy**. Adapters build a pipeline, and a consumer drives it.

````rust
let total: i32 = (1..=10)
    .filter(|n| n % 2 == 0)
    .map(|n| n * n)
    .sum();                       // consumer: runs the pipeline

let names: Vec<String> = users.iter()
    .filter(|u| u.active)
    .map(|u| u.name.clone())
    .collect();

let parsed: Result<Vec<i32>, _> = ["1", "2", "x"].iter()
    .map(|s| s.parse::<i32>())
    .collect();                   // short-circuits on first Err
````

| Adapters (lazy) | Consumers (eager) |
|-----------------|-------------------|
| `map`, `filter`, `enumerate` | `collect`, `sum`, `count` |
| `zip`, `chain`, `rev` | `fold`, `for_each` |
| `take`, `skip`, `take_while` | `any`, `all`, `find`, `position` |
| `flat_map`, `flatten`, `peekable` | `min`, `max`, `last` |

````mermaid
flowchart TD
    A[Source iter / into_iter / iter_mut] --> B[Adapter: filter]
    B --> C[Adapter: map]
    C --> D[Adapter: take]
    D --> E[Consumer: collect]
    E --> F[Vec / HashMap / String / Result]
````

| Method | Yields |
|--------|--------|
| `.iter()` | `&T` |
| `.iter_mut()` | `&mut T` |
| `.into_iter()` | `T` (consumes the collection) |

Custom iterator:

````rust
struct Countdown(u32);

impl Iterator for Countdown {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.0 == 0 { None } else { self.0 -= 1; Some(self.0 + 1) }
    }
}

let v: Vec<_> = Countdown(3).collect();   // [3, 2, 1]
````

---

## 13. Smart pointers

| Type | Ownership | Thread-safe | Purpose |
|------|-----------|-------------|---------|
| `Box<T>` | Single | Yes if `T` is | Heap allocation, recursive types, trait objects |
| `Rc<T>` | Shared, counted | No | Multiple owners, single thread |
| `Arc<T>` | Shared, counted | Yes | Multiple owners across threads |
| `Cell<T>` | Single | No | Interior mutability for `Copy` values |
| `RefCell<T>` | Single | No | Interior mutability, borrow rules checked at runtime |
| `Mutex<T>` | Shared via Arc | Yes | Exclusive access across threads |
| `RwLock<T>` | Shared via Arc | Yes | Many readers or one writer |
| `Weak<T>` | Non-owning | Matches Rc/Arc | Break reference cycles |

````mermaid
flowchart TD
    A[Need a pointer type] --> B{Multiple owners?}
    B -- No --> C{Need heap or fixed size indirection?}
    C -- Yes --> D["Box"]
    C -- No --> E[Plain value or reference]
    B -- Yes --> F{Across threads?}
    F -- No --> G["Rc"]
    F -- Yes --> H["Arc"]
    G --> I{Need to mutate?}
    H --> J{Need to mutate?}
    I -- Yes --> K["Rc wrapping RefCell"]
    J -- Yes --> L["Arc wrapping Mutex or RwLock"]
    I -- No --> G2[Rc alone]
    J -- No --> H2[Arc alone]
````

````rust
// Recursive type requires Box (size must be known)
enum List { Cons(i32, Box<List>), Nil }

use std::rc::Rc;
use std::cell::RefCell;

let shared = Rc::new(RefCell::new(vec![1, 2]));
let a = Rc::clone(&shared);          // bump refcount, not deep copy
a.borrow_mut().push(3);              // panics if already mutably borrowed
println!("{}", Rc::strong_count(&shared));
````

> `Rc<RefCell<T>>` moves borrow checking to runtime. A violation panics instead of failing to compile. Reference cycles leak memory; break them with `Weak`.

### Deref coercion

`&String` automatically coerces to `&str`, and `&Vec<T>` to `&[T]`, `&Box<T>` to `&T`, through the `Deref` trait.

---

## 14. Concurrency

Rust prevents data races at compile time using two marker traits:

- `Send`: a type can be **moved** to another thread.
- `Sync`: a type can be **shared by reference** across threads (`&T` is `Send`).

````rust
use std::thread;

let handle = thread::spawn(|| {
    println!("in thread");
    42
});
let result = handle.join().unwrap();   // 42
````

### Move semantics with threads

````rust
let data = vec![1, 2, 3];
let h = thread::spawn(move || {        // move: thread owns data
    println!("{:?}", data);
});
h.join().unwrap();
````

### Shared state: `Arc<Mutex<T>>`

````rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..8 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut g = c.lock().unwrap();   // guard unlocks on drop
        *g += 1;
    }));
}
for h in handles { h.join().unwrap(); }
println!("{}", *counter.lock().unwrap());   // 8
````

### Message passing

````rust
use std::sync::mpsc;

let (tx, rx) = mpsc::channel();
for id in 0..3 {
    let tx = tx.clone();
    thread::spawn(move || tx.send(id).unwrap());
}
drop(tx);                                // close the original sender
for got in rx { println!("{got}"); }     // ends when all senders dropped
````

### Scoped threads (borrow without `move`)

````rust
let mut nums = vec![1, 2, 3];
thread::scope(|s| {
    s.spawn(|| println!("{:?}", nums.len()));
});   // all scoped threads joined here, so borrowing is safe
nums.push(4);
````

````mermaid
flowchart TD
    A[Concurrent work needed] --> B{CPU-bound or IO-bound?}
    B -- IO-bound, many tasks --> C[async with tokio]
    B -- CPU-bound --> D{Data parallel loop?}
    D -- Yes --> E[rayon par_iter]
    D -- No --> F[std::thread]
    F --> G{Share or send data?}
    G -- Send ownership --> H[mpsc channel]
    G -- Share state --> I["Arc plus Mutex or RwLock"]
    G -- Simple counter or flag --> J[Atomic types]
````

| Primitive | Use |
|-----------|-----|
| `Mutex` | Exclusive access; lock guard releases on drop |
| `RwLock` | Many readers, one writer |
| `AtomicUsize`, `AtomicBool` | Lock-free counters and flags |
| `Condvar` | Wait for a condition |
| `Barrier` | Sync a group of threads |
| `OnceLock` | Thread-safe one-time initialization |

---

## 15. Modules and visibility

````mermaid
flowchart TD
    Crate[crate root<br/>main.rs or lib.rs] --> M1[mod network]
    Crate --> M2[mod models]
    M1 --> M1a[mod server]
    M1 --> M1b[mod client]
    M2 --> M2a[struct User]
    M2 --> M2b[fn helper - private]
````

````rust
// src/lib.rs
mod models;                 // loads src/models.rs or src/models/mod.rs
pub mod network;            // public module

use models::User;
use std::collections::HashMap;
use std::io::{self, Read};          // nested import
use std::fmt::Result as FmtResult;  // rename

// src/models.rs
pub struct User {
    pub name: String,       // field-level visibility
    id: u32,                // private to this module
}

impl User {
    pub fn new(name: &str) -> Self { Self { name: name.into(), id: 0 } }
}

pub(crate) fn internal() {}        // visible within the crate
pub(super) fn parent_only() {}     // visible to the parent module
````

| Modifier | Visible to |
|----------|-----------|
| *(none)* | Current module and its children |
| `pub` | Everyone who can reach the path |
| `pub(crate)` | Whole crate |
| `pub(super)` | Parent module |
| `pub(in path)` | Specified ancestor |

Path kinds: `crate::a::b` (absolute from crate root), `self::x`, `super::x`.

---

## 16. Macros

### Declarative macros (`macro_rules!`)

````rust
macro_rules! square {
    ($x:expr) => { $x * $x };
}

macro_rules! my_vec {
    ( $( $x:expr ),* $(,)? ) => {{
        let mut v = Vec::new();
        $( v.push($x); )*
        v
    }};
}

let a = square!(4);
let b = my_vec![1, 2, 3];
````

### Procedural macros

| Kind | Example | Use |
|------|---------|-----|
| Derive | `#[derive(Serialize)]` | Generate trait impls |
| Attribute-like | `#[tokio::main]` | Transform an item |
| Function-like | `sqlx::query!(...)` | Custom syntax |

Procedural macros must live in their own crate with `proc-macro = true`.

````mermaid
flowchart TD
    A[Source with macro call] --> B[Tokenize]
    B --> C{Macro type}
    C -- macro_rules --> D[Pattern match on tokens]
    C -- proc macro --> E[Rust code transforms TokenStream]
    D --> F[Expanded Rust code]
    E --> F
    F --> G[Normal compilation]
````

Inspect expansion with `cargo expand` (requires `cargo-expand`).

---

## 17. Async Rust

`async fn` returns a **future**: a state machine that does nothing until polled. An **executor** (like `tokio`) polls futures.

````rust
// Cargo.toml: tokio = { version = "1", features = ["full"] }

use tokio::time::{sleep, Duration};

async fn fetch(id: u32) -> u32 {
    sleep(Duration::from_millis(100)).await;   // yields to the executor
    id * 2
}

#[tokio::main]
async fn main() {
    let a = fetch(1).await;                    // sequential

    let (b, c) = tokio::join!(fetch(2), fetch(3));   // concurrent

    let h = tokio::spawn(async { fetch(4).await });  // independent task
    let d = h.await.unwrap();

    println!("{a} {b} {c} {d}");
}
````

````mermaid
sequenceDiagram
    participant M as main task
    participant E as Executor
    participant F as Future
    participant R as Reactor (OS events)
    M->>E: spawn / block_on(future)
    E->>F: poll()
    F-->>E: Pending (waiting on IO)
    F->>R: register waker
    R-->>E: IO ready, wake task
    E->>F: poll() again
    F-->>E: Ready(value)
    E-->>M: result
````

Rules of thumb:

- `.await` only inside `async` contexts.
- Do not block inside async code (`std::thread::sleep`, heavy CPU work). Use `tokio::task::spawn_blocking`.
- Do not hold a `std::sync::MutexGuard` across an `.await`.
- Futures are lazy: calling `fetch(1)` without `.await` or spawning does nothing.

---

## 18. Unsafe Rust

`unsafe` does **not** disable the borrow checker. It unlocks five extra abilities:

1. Dereference a raw pointer
2. Call an `unsafe` function or method
3. Access or modify a mutable `static`
4. Implement an `unsafe` trait (like `Send`, `Sync`)
5. Access fields of a `union`

````rust
let mut n = 5;
let p1 = &n as *const i32;
let p2 = &mut n as *mut i32;

unsafe {
    *p2 += 1;
    println!("{}", *p1);
}

unsafe fn dangerous() {}

extern "C" {
    fn abs(x: i32) -> i32;      // FFI
}
let v = unsafe { abs(-3) };
````

````mermaid
flowchart TD
    A[Considering unsafe] --> B{Can safe Rust or a vetted crate do it?}
    B -- Yes --> C[Use safe code]
    B -- No --> D[Write minimal unsafe block]
    D --> E[Document the safety invariants<br/>with a SAFETY comment]
    E --> F[Wrap in a safe API]
    F --> G[Test with Miri<br/>cargo +nightly miri test]
````

---

## 19. Testing

````rust
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds() {
        assert_eq!(add(2, 3), 5);
        assert_ne!(add(2, 3), 6);
        assert!(add(1, 1) == 2, "math broke: {}", add(1, 1));
    }

    #[test]
    #[should_panic(expected = "overflow")]
    fn panics() { /* ... */ panic!("overflow"); }

    #[test]
    fn with_result() -> Result<(), String> {
        if add(1, 1) == 2 { Ok(()) } else { Err("bad".into()) }
    }

    #[test]
    #[ignore]
    fn slow() {}
}
````

````bash
cargo test                      # all tests
cargo test adds                 # filter by name
cargo test -- --nocapture       # show println! output
cargo test -- --ignored         # run ignored tests
cargo test --doc                # doc tests only
````

| Test type | Location |
|-----------|----------|
| Unit | Same file, `#[cfg(test)] mod tests` |
| Integration | `tests/*.rs`, uses only the public API |
| Doc tests | Code blocks inside `///` comments |

Doc test example:

````rust
/// Adds two numbers.
///
/// ```
/// assert_eq!(my_crate::add(1, 2), 3);
/// ```
pub fn add(a: i32, b: i32) -> i32 { a + b }
````

---

## 20. Common compiler errors

| Error | Meaning | Typical fix |
|-------|---------|-------------|
| E0382 borrow of moved value | Used after move | Borrow (`&`), `.clone()`, or restructure |
| E0499 two mutable borrows | Overlapping `&mut` | Narrow scopes, split struct borrows, use indices |
| E0502 mutable and immutable borrow | Shared ref still live | Finish using the shared ref first |
| E0505 move out while borrowed | Moved value that is borrowed | End the borrow before moving |
| E0597 does not live long enough | Reference outlives data | Return owned data or extend the owner's scope |
| E0106 missing lifetime specifier | Ambiguous output lifetime | Add `<'a>` annotations |
| E0308 mismatched types | Wrong type | Convert with `as`, `into`, `parse`, etc. |
| E0277 trait bound not satisfied | Missing impl | Derive or implement the trait; add a bound |
| E0599 no method found | Method or trait not in scope | `use` the trait; check the type |
| E0384 assign twice to immutable | Variable not `mut` | Add `mut` |
| E0373 closure may outlive | Borrowed capture sent to a thread | Use `move` |

````mermaid
flowchart TD
    A[Borrow checker error] --> B{Which kind?}
    B -- Use after move --> C{Need original afterwards?}
    C -- Yes --> D[clone or borrow]
    C -- No --> E[Check for accidental reuse]
    B -- Conflicting borrows --> F[Shorten the earlier borrow<br/>or split into separate scopes]
    B -- Does not live long enough --> G[Return owned data<br/>or move the owner outward]
    B -- Missing lifetime --> H[Add lifetime annotations]
    D --> I[Still stuck: restructure data<br/>or use Rc / Arc / indices]
    F --> I
    G --> I
````

---

## 21. Cheat sheet

### Type conversions

````rust
let a: i64 = 5i32.into();             // lossless, From/Into
let b: u8 = u8::try_from(300i32).unwrap_or(255);  // fallible
let c = 3.9_f64 as i32;               // 3, `as` truncates silently
let d: i32 = "42".parse().unwrap();
let e = 42.to_string();
````

### Format macros

````rust
println!("{} {:?} {:#?}", x, y, z);   // Display, Debug, pretty Debug
println!("{x:>8.2} {name:<10}");      // width, precision, alignment
println!("{:08.3} {:#x} {:#b}", 3.14159, 255, 5);
eprintln!("to stderr");
let s = format!("{a}-{b}");
````

### Attributes

````rust
#[derive(Debug, Clone)]       // auto-implement traits
#[allow(dead_code)]
#[cfg(target_os = "linux")]   // conditional compilation
#[inline]
#[must_use]
#![forbid(unsafe_code)]       // crate-level (top of lib.rs/main.rs)
````

### Idioms

| Instead of | Prefer |
|------------|--------|
| Manual index loops | Iterator chains |
| `null` checks | `Option` with `?`, `map`, `if let` |
| `&String` / `&Vec<T>` params | `&str` / `&[T]` |
| Many `.clone()` calls | Restructure ownership or use references |
| Constructors with many args | Builder pattern or struct update syntax |
| `unwrap()` everywhere | `?`, `expect`, or handled `match` |
| Stringly-typed values | Enums and newtypes |
| Boolean flags in args | Enums with named variants |

### Learning path

````mermaid
flowchart TD
    A[Syntax and types] --> B[Ownership and borrowing]
    B --> C[Structs, enums, match]
    C --> D[Error handling]
    D --> E[Traits and generics]
    E --> F[Iterators and closures]
    F --> G[Lifetimes in depth]
    G --> H[Smart pointers and concurrency]
    H --> I[Async, macros, unsafe]
````

### Resources

- *The Rust Programming Language* ("the Book"): https://doc.rust-lang.org/book/
- *Rust by Example*: https://doc.rust-lang.org/rust-by-example/
- *Rustlings* (exercises): https://github.com/rust-lang/rustlings
- *The Rustonomicon* (unsafe): https://doc.rust-lang.org/nomicon/
- *Asynchronous Programming in Rust*: https://rust-lang.github.io/async-book/
- Standard library docs: https://doc.rust-lang.org/std/