# Collections in Rust

Common collection types for storing multiple values: vectors, strings, and hash maps.

## Vectors - Vec<T>

Vectors store multiple values of the same type in a contiguous, growable array.

### Creating Vectors

```rust
fn main() {
    // Empty vector with type annotation
    let v: Vec<i32> = Vec::new();

    // Using vec! macro (type inferred)
    let v = vec![1, 2, 3, 4, 5];

    // With capacity (pre-allocate space)
    let mut v: Vec<i32> = Vec::with_capacity(10);
}
```

### Adding Elements

```rust
fn main() {
    let mut v = Vec::new();

    v.push(5);
    v.push(6);
    v.push(7);

    println!("{:?}", v);  // [5, 6, 7]
}
```

### Reading Elements

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];

    // Method 1: Indexing (panics if out of bounds)
    let third = v[2];
    println!("Third element: {}", third);

    // Method 2: get() method (returns Option)
    match v.get(2) {
        Some(third) => println!("Third element: {}", third),
        None => println!("No third element"),
    }

    // Out of bounds behavior
    // let does_not_exist = v[100];  // ❌ PANIC!
    let does_not_exist = v.get(100);  // ✅ Returns None
}
```

### Iterating Over Vectors

```rust
fn main() {
    let v = vec![100, 32, 57];

    // Immutable iteration
    for i in &v {
        println!("{}", i);
    }

    // Mutable iteration
    let mut v = vec![100, 32, 57];
    for i in &mut v {
        *i += 50;  // Dereference to modify
    }
    println!("{:?}", v);  // [150, 82, 107]
}
```

### Vector Methods

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4, 5];

    // Length
    println!("Length: {}", v.len());

    // Check if empty
    println!("Is empty: {}", v.is_empty());

    // Remove last element
    if let Some(last) = v.pop() {
        println!("Popped: {}", last);
    }

    // Insert at index
    v.insert(2, 100);  // Insert 100 at index 2

    // Remove at index
    let removed = v.remove(2);  // Remove element at index 2

    // Clear all elements
    v.clear();

    // Check capacity
    println!("Capacity: {}", v.capacity());
}
```

### Storing Multiple Types with Enums

```rust
enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
}

fn main() {
    let row = vec![
        SpreadsheetCell::Int(3),
        SpreadsheetCell::Text(String::from("blue")),
        SpreadsheetCell::Float(10.12),
    ];

    for cell in &row {
        match cell {
            SpreadsheetCell::Int(i) => println!("Integer: {}", i),
            SpreadsheetCell::Float(f) => println!("Float: {}", f),
            SpreadsheetCell::Text(s) => println!("Text: {}", s),
        }
    }
}
```

---

## Strings

Rust has two main string types: `String` and `&str`.

### String vs &str

- **String**: Owned, growable, mutable, heap-allocated
- **&str**: Borrowed string slice, immutable, can point to stack or heap

```rust
fn main() {
    // String (owned)
    let mut s = String::from("hello");
    s.push_str(", world!");  // Can modify

    // &str (string slice)
    let s: &str = "hello";  // String literal
    // s.push_str(", world!");  // ❌ ERROR: cannot modify
}
```

### Creating Strings

```rust
fn main() {
    // From string literal
    let s = String::from("initial contents");

    // Using to_string()
    let s = "initial contents".to_string();

    // Empty string
    let mut s = String::new();

    // From UTF-8 bytes
    let s = String::from_utf8(vec![104, 101, 108, 108, 111]).unwrap();
}
```

### Updating Strings

```rust
fn main() {
    let mut s = String::from("foo");

    // Append string slice
    s.push_str("bar");

    // Append single character
    s.push('!');

    println!("{}", s);  // foobar!
}
```

### Concatenation

```rust
fn main() {
    // Using + operator
    let s1 = String::from("Hello, ");
    let s2 = String::from("world!");
    let s3 = s1 + &s2;  // s1 is moved, s2 is borrowed
    // println!("{}", s1);  // ❌ ERROR: s1 was moved

    // Using format! macro (doesn't take ownership)
    let s1 = String::from("tic");
    let s2 = String::from("tac");
    let s3 = String::from("toe");
    let s = format!("{}-{}-{}", s1, s2, s3);
    println!("{}", s);  // tic-tac-toe
    // s1, s2, s3 still valid
}
```

### String Indexing

**Rust doesn't support string indexing!**

```rust
fn main() {
    let s = String::from("hello");
    // let h = s[0];  // ❌ ERROR: cannot index into String
}
```

**Why?** Strings are UTF-8 encoded. One "character" might be multiple bytes.

```rust
fn main() {
    let hello = "Здравствуйте";  // Russian
    // Each character is 2 bytes!
    println!("Length: {}", hello.len());  // 24 bytes, not 12
}
```

### Iterating Over Strings

```rust
fn main() {
    let s = String::from("नमस्ते");  // Hindi

    // Iterate by characters
    for c in s.chars() {
        println!("{}", c);
    }

    // Iterate by bytes
    for b in s.bytes() {
        println!("{}", b);
    }
}
```

### String Slicing

```rust
fn main() {
    let hello = "Здравствуйте";

    // Slice by byte indices
    let s = &hello[0..4];  // First 2 characters (4 bytes)
    println!("{}", s);     // Зд

    // ❌ PANIC if slice not on character boundary!
    // let s = &hello[0..1];  // PANIC: byte 1 is not a char boundary
}
```

### Common String Methods

```rust
fn main() {
    let s = String::from("  hello world  ");

    // Length
    println!("{}", s.len());

    // Check if empty
    println!("{}", s.is_empty());

    // Contains substring
    println!("{}", s.contains("world"));

    // Starts/ends with
    println!("{}", s.starts_with("hello"));
    println!("{}", s.ends_with("world"));

    // Trim whitespace
    let trimmed = s.trim();
    println!("'{}'", trimmed);

    // Replace
    let replaced = s.replace("world", "Rust");
    println!("{}", replaced);

    // Split
    for word in s.split_whitespace() {
        println!("{}", word);
    }

    // To uppercase/lowercase
    println!("{}", s.to_uppercase());
    println!("{}", s.to_lowercase());
}
```

---

## Hash Maps - HashMap<K, V>

Hash maps store key-value pairs.

### Creating Hash Maps

```rust
use std::collections::HashMap;

fn main() {
    // Create empty hash map
    let mut scores = HashMap::new();

    // Insert key-value pairs
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);

    // From vectors (using zip and collect)
    let teams = vec![String::from("Blue"), String::from("Yellow")];
    let initial_scores = vec![10, 50];
    let scores: HashMap<_, _> = teams.into_iter()
        .zip(initial_scores.into_iter())
        .collect();
}
```

### Accessing Values

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);

    // Get value (returns Option)
    let team_name = String::from("Blue");
    let score = scores.get(&team_name);
    match score {
        Some(s) => println!("Score: {}", s),
        None => println!("Team not found"),
    }

    // Get value with default
    let score = scores.get(&team_name).unwrap_or(&0);
    println!("Score: {}", score);
}
```

### Iterating Over Hash Maps

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Yellow"), 50);

    for (key, value) in &scores {
        println!("{}: {}", key, value);
    }
}
```

### Ownership and Hash Maps

```rust
use std::collections::HashMap;

fn main() {
    let field_name = String::from("Favorite color");
    let field_value = String::from("Blue");

    let mut map = HashMap::new();
    map.insert(field_name, field_value);
    // field_name and field_value are moved into map

    // println!("{}", field_name);  // ❌ ERROR: value moved

    // For Copy types, values are copied
    let mut map2 = HashMap::new();
    let key = 1;
    let value = 2;
    map2.insert(key, value);
    println!("{}", key);  // ✅ OK: i32 implements Copy
}
```

### Updating Hash Maps

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();

    // Overwriting a value
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Blue"), 25);  // Overwrites
    println!("{:?}", scores);  // {"Blue": 25}

    // Only insert if key doesn't exist
    scores.entry(String::from("Yellow")).or_insert(50);
    scores.entry(String::from("Blue")).or_insert(50);  // Doesn't change
    println!("{:?}", scores);  // {"Yellow": 50, "Blue": 25}

    // Update based on old value
    let text = "hello world wonderful world";
    let mut map = HashMap::new();

    for word in text.split_whitespace() {
        let count = map.entry(word).or_insert(0);
        *count += 1;  // Dereference to modify
    }

    println!("{:?}", map);  // {"hello": 1, "world": 2, "wonderful": 1}
}
```

### Common HashMap Methods

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    map.insert("a", 1);
    map.insert("b", 2);

    // Length
    println!("Length: {}", map.len());

    // Check if empty
    println!("Is empty: {}", map.is_empty());

    // Check if key exists
    println!("Contains 'a': {}", map.contains_key("a"));

    // Remove key
    map.remove("a");

    // Clear all entries
    map.clear();

    // Get keys
    let mut map = HashMap::new();
    map.insert("a", 1);
    map.insert("b", 2);
    for key in map.keys() {
        println!("{}", key);
    }

    // Get values
    for value in map.values() {
        println!("{}", value);
    }

    // Get mutable values
    for value in map.values_mut() {
        *value += 10;
    }
}
```

---

## Choosing the Right Collection

| Collection | Use When |
|-----------|----------|
| **Vec<T>** | Need ordered list, access by index, frequent push/pop at end |
| **String** | Need to store and manipulate UTF-8 text |
| **HashMap<K,V>** | Need to look up values by key, key-value associations |

### Other Collections

- **VecDeque<T>**: Double-ended queue (efficient push/pop at both ends)
- **LinkedList<T>**: Doubly-linked list
- **HashSet<T>**: Set of unique values (like HashMap with no values)
- **BTreeMap<K,V>**: Sorted map
- **BTreeSet<T>**: Sorted set
- **BinaryHeap<T>**: Priority queue

```rust
use std::collections::{HashSet, VecDeque, BTreeMap};

fn main() {
    // HashSet - unique values
    let mut set = HashSet::new();
    set.insert(1);
    set.insert(2);
    set.insert(1);  // Duplicate ignored
    println!("{:?}", set);  // {1, 2}

    // VecDeque - efficient both ends
    let mut deque = VecDeque::new();
    deque.push_back(1);
    deque.push_front(2);
    println!("{:?}", deque);  // [2, 1]

    // BTreeMap - sorted keys
    let mut map = BTreeMap::new();
    map.insert("c", 3);
    map.insert("a", 1);
    map.insert("b", 2);
    for (k, v) in &map {
        println!("{}: {}", k, v);  // Prints in alphabetical order
    }
}
```

---

## Real-World Example: Word Frequency Counter

```rust
use std::collections::HashMap;

fn word_frequency(text: &str) -> HashMap<String, usize> {
    let mut frequencies = HashMap::new();

    for word in text.split_whitespace() {
        // Convert to lowercase and remove punctuation
        let word = word
            .to_lowercase()
            .trim_matches(|c: char| !c.is_alphabetic())
            .to_string();

        if !word.is_empty() {
            let count = frequencies.entry(word).or_insert(0);
            *count += 1;
        }
    }

    frequencies
}

fn main() {
    let text = "Hello world! Hello Rust. Rust is great, Rust is fast.";
    let frequencies = word_frequency(text);

    // Convert to vector and sort by frequency
    let mut freq_vec: Vec<_> = frequencies.iter().collect();
    freq_vec.sort_by(|a, b| b.1.cmp(a.1));

    println!("Word frequencies:");
    for (word, count) in freq_vec {
        println!("{}: {}", word, count);
    }
}
```

---

## Performance Considerations

### Vector

- **Access by index**: O(1)
- **Push/pop at end**: O(1) amortized
- **Insert/remove middle**: O(n)
- **Memory**: Contiguous, cache-friendly

### String

- **Concatenation (+)**: O(n), allocates new string
- **push_str()**: O(n), may reallocate
- **Indexing**: Not supported (use slices/chars)

### HashMap

- **Insert/get/remove**: O(1) average, O(n) worst case
- **Iteration**: Unordered
- **Memory**: More overhead than Vec

### Capacity and Reallocation

```rust
fn main() {
    let mut v = Vec::new();

    // Pre-allocate to avoid reallocations
    v.reserve(100);

    for i in 0..100 {
        v.push(i);  // No reallocation needed
    }

    println!("Capacity: {}", v.capacity());  // At least 100
    println!("Length: {}", v.len());          // 100

    // Shrink capacity to fit
    v.shrink_to_fit();
}
```

---

## Best Practices

### 1. Use Capacity When Size is Known

```rust
// ❌ Reallocates multiple times
let mut v = Vec::new();
for i in 0..1000 {
    v.push(i);
}

// ✅ Single allocation
let mut v = Vec::with_capacity(1000);
for i in 0..1000 {
    v.push(i);
}
```

### 2. Prefer &str Over String When Possible

```rust
// ❌ Unnecessary allocation
fn print_message(s: String) {
    println!("{}", s);
}

// ✅ More flexible (accepts String and &str)
fn print_message(s: &str) {
    println!("{}", s);
}
```

### 3. Use entry() API for HashMap Updates

```rust
use std::collections::HashMap;

// ❌ Checks twice
let mut map = HashMap::new();
if !map.contains_key("key") {
    map.insert("key", 0);
}

// ✅ Single lookup
let mut map = HashMap::new();
map.entry("key").or_insert(0);
```

---

## Common Patterns

### Filter and Collect

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6];

    let even_numbers: Vec<i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)
        .copied()
        .collect();

    println!("{:?}", even_numbers);  // [2, 4, 6]
}
```

### Map and Collect

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5];

    let squared: Vec<i32> = numbers
        .iter()
        .map(|&x| x * x)
        .collect();

    println!("{:?}", squared);  // [1, 4, 9, 16, 25]
}
```

### Joining Strings

```rust
fn main() {
    let words = vec!["Hello", "world", "from", "Rust"];
    let sentence = words.join(" ");
    println!("{}", sentence);  // Hello world from Rust
}
```

---

## Next Steps

1. **05-error-handling/** - Learn Result and Option in depth
2. Practice with exercises in **exercises/04-collections/**
3. Experiment with different collection types
4. Read about [collections](https://doc.rust-lang.org/book/ch08-00-common-collections.html) in the Rust Book

Key takeaways:
- Use Vec<T> for growable arrays
- Strings are UTF-8 encoded, can't index directly
- HashMap for key-value storage
- Choose collection based on access patterns
- Pre-allocate when size is known for better performance
