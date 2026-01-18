# Advanced Rust Topics

Explore advanced Rust features: concurrency, async/await, unsafe code, macros, and more.

## Concurrency

Rust's ownership system prevents data races at compile time!

### Threads

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("hi number {} from spawned thread!", i);
            thread::sleep(Duration::from_millis(1));
        }
    });

    for i in 1..5 {
        println!("hi number {} from main thread!", i);
        thread::sleep(Duration::from_millis(1));
    }

    handle.join().unwrap();  // Wait for thread to finish
}
```

### Moving Data into Threads

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("Here's a vector: {:?}", v);
    });

    // println!("{:?}", v);  // ❌ ERROR: v was moved

    handle.join().unwrap();
}
```

### Message Passing with Channels

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    thread::spawn(move || {
        let val = String::from("hi");
        tx.send(val).unwrap();
    });

    let received = rx.recv().unwrap();
    println!("Got: {}", received);
}
```

### Multiple Producers

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    let tx1 = tx.clone();
    thread::spawn(move || {
        let vals = vec![
            String::from("hi"),
            String::from("from"),
            String::from("the"),
            String::from("thread"),
        ];

        for val in vals {
            tx1.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    thread::spawn(move || {
        let vals = vec![
            String::from("more"),
            String::from("messages"),
            String::from("for"),
            String::from("you"),
        ];

        for val in vals {
            tx.send(val).unwrap();
            thread::sleep(Duration::from_secs(1));
        }
    });

    for received in rx {
        println!("Got: {}", received);
    }
}
```

### Shared State with Mutex

```rust
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(5);

    {
        let mut num = m.lock().unwrap();
        *num = 6;
    }  // Lock is automatically released here

    println!("m = {:?}", m);
}
```

### Sharing Mutex Between Threads

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    println!("Result: {}", *counter.lock().unwrap());
}
```

**Arc**: Atomic Reference Counting (thread-safe Rc)
**Mutex**: Mutual exclusion lock

---

## Async/Await

Asynchronous programming for concurrent I/O operations.

### Basic Async Function

**Cargo.toml:**
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

```rust
use tokio::time::{sleep, Duration};

async fn say_hello() {
    println!("Hello");
    sleep(Duration::from_secs(1)).await;
    println!("World");
}

#[tokio::main]
async fn main() {
    say_hello().await;
}
```

### Concurrent Execution with join!

```rust
use tokio::time::{sleep, Duration};

async fn task1() {
    sleep(Duration::from_secs(1)).await;
    println!("Task 1 complete");
}

async fn task2() {
    sleep(Duration::from_secs(1)).await;
    println!("Task 2 complete");
}

#[tokio::main]
async fn main() {
    tokio::join!(task1(), task2());  // Run concurrently
    println!("Both tasks complete");
}
```

### Spawning Tasks

```rust
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async {
        // Do async work
        "return value"
    });

    // Do other work

    let result = handle.await.unwrap();
    println!("Result: {}", result);
}
```

### Async HTTP Request

```rust
use reqwest;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let response = reqwest::get("https://www.rust-lang.org")
        .await?
        .text()
        .await?;

    println!("Body: {}", response);
    Ok(())
}
```

---

## Unsafe Rust

Opt out of Rust's safety guarantees when necessary.

### Unsafe Superpowers

1. Dereference raw pointers
2. Call unsafe functions
3. Access or modify mutable static variables
4. Implement unsafe traits
5. Access fields of unions

### Raw Pointers

```rust
fn main() {
    let mut num = 5;

    let r1 = &num as *const i32;  // Immutable raw pointer
    let r2 = &mut num as *mut i32;  // Mutable raw pointer

    unsafe {
        println!("r1 is: {}", *r1);
        *r2 = 10;
        println!("r2 is: {}", *r2);
    }
}
```

### Unsafe Functions

```rust
unsafe fn dangerous() {
    // Unsafe code
}

fn main() {
    unsafe {
        dangerous();
    }
}
```

### Safe Abstraction over Unsafe Code

```rust
use std::slice;

fn split_at_mut(slice: &mut [i32], mid: usize) -> (&mut [i32], &mut [i32]) {
    let len = slice.len();
    let ptr = slice.as_mut_ptr();

    assert!(mid <= len);

    unsafe {
        (
            slice::from_raw_parts_mut(ptr, mid),
            slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}
```

### Calling External C Functions

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    unsafe {
        println!("Absolute value of -3 is: {}", abs(-3));
    }
}
```

---

## Macros

Write code that writes code!

### Declarative Macros with macro_rules!

```rust
macro_rules! say_hello {
    () => {
        println!("Hello!");
    };
}

fn main() {
    say_hello!();
}
```

### Macros with Parameters

```rust
macro_rules! create_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("You called {:?}()", stringify!($func_name));
        }
    };
}

create_function!(foo);
create_function!(bar);

fn main() {
    foo();
    bar();
}
```

### vec! Macro Example

```rust
#[macro_export]
macro_rules! vec {
    ( $( $x:expr ),* ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}
```

### Procedural Macros

More powerful but complex. Three types:
1. **Custom derive macros**: `#[derive(MyTrait)]`
2. **Attribute-like macros**: `#[my_attribute]`
3. **Function-like macros**: `my_macro!(...)`

Example with `serde`:
```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct Point {
    x: i32,
    y: i32,
}
```

---

## Smart Pointers

Pointers with additional metadata and capabilities.

### Box<T> - Heap Allocation

```rust
fn main() {
    let b = Box::new(5);
    println!("b = {}", b);
}  // Box deallocated when goes out of scope
```

### Recursive Types with Box

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
}
```

### Rc<T> - Reference Counting

```rust
use std::rc::Rc;

enum List {
    Cons(i32, Rc<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let a = Rc::new(Cons(5, Rc::new(Cons(10, Rc::new(Nil)))));
    println!("count after creating a = {}", Rc::strong_count(&a));

    let b = Cons(3, Rc::clone(&a));
    println!("count after creating b = {}", Rc::strong_count(&a));

    {
        let c = Cons(4, Rc::clone(&a));
        println!("count after creating c = {}", Rc::strong_count(&a));
    }

    println!("count after c goes out of scope = {}", Rc::strong_count(&a));
}
```

### RefCell<T> - Interior Mutability

```rust
use std::cell::RefCell;

fn main() {
    let x = RefCell::new(5);

    {
        let mut y = x.borrow_mut();
        *y = 10;
    }

    println!("x = {:?}", x);
}
```

### Combining Rc and RefCell

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
struct Node {
    value: i32,
    children: RefCell<Vec<Rc<Node>>>,
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        children: RefCell::new(vec![]),
    });

    let branch = Rc::new(Node {
        value: 5,
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });
}
```

---

## Lifetimes (Advanced)

### Generic Lifetime Parameters

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

### Lifetime in Structs

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("Could not find a '.'");
    let i = ImportantExcerpt {
        part: first_sentence,
    };
}
```

### Lifetime Elision Rules

Compiler can infer lifetimes in many cases:

```rust
// Explicit
fn first_word<'a>(s: &'a str) -> &'a str {
    &s[..1]
}

// Elided (compiler infers)
fn first_word(s: &str) -> &str {
    &s[..1]
}
```

### Static Lifetime

```rust
let s: &'static str = "I have a static lifetime.";
```

---

## Trait Objects and Dynamic Dispatch

```rust
trait Draw {
    fn draw(&self);
}

struct Screen {
    components: Vec<Box<dyn Draw>>,  // Trait object
}

impl Screen {
    fn run(&self) {
        for component in self.components.iter() {
            component.draw();
        }
    }
}

struct Button;
struct TextField;

impl Draw for Button {
    fn draw(&self) {
        println!("Drawing button");
    }
}

impl Draw for TextField {
    fn draw(&self) {
        println!("Drawing text field");
    }
}

fn main() {
    let screen = Screen {
        components: vec![
            Box::new(Button),
            Box::new(TextField),
        ],
    };

    screen.run();
}
```

---

## Closures (Advanced)

### Closure Type Inference

```rust
fn main() {
    let example_closure = |x| x;

    let s = example_closure(String::from("hello"));
    // let n = example_closure(5);  // ❌ ERROR: type is now String
}
```

### Fn Traits

- **FnOnce**: Consumes captured variables
- **FnMut**: Mutably borrows captured variables
- **Fn**: Immutably borrows captured variables

```rust
fn apply<F>(f: F) where F: FnOnce() {
    f();
}

fn main() {
    let x = vec![1, 2, 3];

    let print = move || {
        println!("{:?}", x);
    };

    apply(print);
    // print();  // ❌ ERROR: print was moved
}
```

---

## Pattern Matching (Advanced)

### Irrefutable vs Refutable Patterns

```rust
// Irrefutable: always matches
let x = 5;

// Refutable: may not match
if let Some(x) = some_option_value {
    // ...
}
```

### @ Bindings

```rust
enum Message {
    Hello { id: i32 },
}

fn main() {
    let msg = Message::Hello { id: 5 };

    match msg {
        Message::Hello {
            id: id_variable @ 3..=7,
        } => println!("Found an id in range: {}", id_variable),
        Message::Hello { id: 10..=12 } => {
            println!("Found an id in another range")
        }
        Message::Hello { id } => println!("Found some other id: {}", id),
    }
}
```

---

## Type Aliases

```rust
type Kilometers = i32;

let x: i32 = 5;
let y: Kilometers = 5;

println!("x + y = {}", x + y);  // Both are i32
```

### Never Type

```rust
fn bar() -> ! {
    // Function never returns
    panic!();
}
```

---

## Function Pointers

```rust
fn add_one(x: i32) -> i32 {
    x + 1
}

fn do_twice(f: fn(i32) -> i32, arg: i32) -> i32 {
    f(arg) + f(arg)
}

fn main() {
    let answer = do_twice(add_one, 5);
    println!("The answer is: {}", answer);
}
```

---

## Real-World Example: Thread Pool

```rust
use std::thread;
use std::sync::{mpsc, Arc, Mutex};

type Job = Box<dyn FnOnce() + Send + 'static>;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: mpsc::Sender<Job>,
}

impl ThreadPool {
    pub fn new(size: usize) -> ThreadPool {
        let (sender, receiver) = mpsc::channel();
        let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);
        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)));
        }

        ThreadPool { workers, sender }
    }

    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static,
    {
        let job = Box::new(f);
        self.sender.send(job).unwrap();
    }
}

struct Worker {
    id: usize,
    thread: thread::JoinHandle<()>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || loop {
            let job = receiver.lock().unwrap().recv().unwrap();
            println!("Worker {} got a job", id);
            job();
        });

        Worker { id, thread }
    }
}
```

---

## Performance Tips

1. **Use release builds**: `cargo build --release`
2. **Profile before optimizing**: Use `cargo-flamegraph`
3. **Avoid unnecessary cloning**: Use references
4. **Use iterators**: More efficient than for loops
5. **Consider Box<[T]> over Vec<T>**: When size is fixed
6. **Use &str over String**: When ownership not needed

---

## Next Steps

1. Practice with exercises in **exercises/09-advanced/**
2. Build a real project using advanced features
3. Read [Rust Async Book](https://rust-lang.github.io/async-book/)
4. Explore the [Rustonomicon](https://doc.rust-lang.org/nomicon/) for unsafe Rust
5. Study popular crates (tokio, serde, rayon)

Key takeaways:
- Rust prevents data races at compile time
- Async/await for concurrent I/O
- Unsafe code when you need low-level control
- Macros for metaprogramming
- Smart pointers for advanced memory management
- Trait objects for runtime polymorphism

Congratulations on completing the Rust curriculum!
