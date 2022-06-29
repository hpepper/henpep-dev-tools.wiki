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