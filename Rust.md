# Rust

* https://www.rust-lang.org/learn/get-started
* https://exercism.org/tracks/rust

## Things to learn about the language

* How to do unit tests
* How to do Documentation

* CLI
* Multi-threading
* TCP/UDP
* WebSocket
* GUI
* Audio

## Introduction

### References

* Wol21: Wolverson Hands-on Rust

### Vocabulary

* borrowing - call by reference

### Quick commands

* Create a new project: `cargo new MY_PROJECT`
* compile and run an aplication: `cargo run`



## Documentation

https://doc.rust-lang.org/rust-by-example/hello/comment.html

* // - line comment
* /* ... */ - block comment 
* /// - Single line documentation
* //! - documentation block start

https://doc.rust-lang.org/rust-by-example/meta/doc.html

* `cargo doc` to generate documentation

## base info

### Types

* str - generally used as string literals, which are strings entered in the source code and generally unchanging(Wol21,p27)
* String - dynamic because they store a location, length, and capacity. You can append Strings and edit them(Wol21,p27).

#### struct

```rust
struct Visitor {
  name: String,
  greeting: String,
}

impl Visitor {
    fn new(name: &str, greeting: &str) -> Self {
        Self {
            name: name.to_lowercase(),
            greeting: greeting.to_string(),
        }
    }
    fn greet_visitor(&self) {
        println!("{}", self.greeting);
    }
}
```

* Structures can also have associated functions and methods(wol21,p30).
* Associated functions that operate on an instance of the struct are sometimes called methods.
  * In Rust, `&self` as a parameter denotes a method that has access to the instance contents(Wol21,p30)

### Operations

#### loops

* `for i in 0..10 { println!("{}", i) }`
  * loop from 0 to 9(Wol21,p28)
  * `0..=10` loop 0 to 10

Iterate an array(Wol21,p28)

```rust
for visitor in &visitor_list {
  if visitor == your_name { ... }
}
``` 
'&' means “borrow a reference.”

## Unit tests

* https://doc.rust-lang.org/rust-by-example/testing/unit_testing.html

* `cargo test` - to run unit tests.

## Installing rust

* https://www.rust-lang.org/tools/install

* ~/.rustup - Rustup metadata and toolchains will be installed into this directory.
  * This can be modified with the RUSTUP_HOME environment variable.
* ~/.cargo - 
  * This can be modified with the CARGO_HOME environment variable.
* ~/.cargo/bin - The cargo, rustc, rustup and other commands will be added here

## Scratchpad

* println! is a [macro](https://doc.rust-lang.org/rust-by-example/macros.html) that prints text to the console.
  * {:?} the ':?' - Replacing the {} placeholder with {:?} uses the debug placeholder. Any type that supports debug printing will print a detailed debugging dump of its contents(Wol21,p25)
* a line that doesn’t end with a semicolon is Rust shorthand for return(,p25).
  * Any expression may return this way. It’s the same as typing return your_name;.
  * Clippy will complain if you type return when you don’t need it.