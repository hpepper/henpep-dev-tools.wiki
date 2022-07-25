# Rust

* [get started with rust](https://www.rust-lang.org/learn/get-started)
* [Rust training](https://exercism.org/tracks/rust)

## Things to learn about the language

* How to do unit testsRust allows us to use multiple let statements to create new
variables with the same names as old variables, but we can't just assign a new value to an
existing variable, unless that variable is mutable.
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
* Arb18: Rust quick start guide

### Vocabulary

* borrowing - call by reference
  * TODO understand this: Rust’s safety features make a mutable borrow exclusive. If a variable is mutably borrowed, it cannot be borrowed—mutably or immutably—by other statements while the borrow remains.(Wol21,p112)
* Closure - seems to be a lambda function? [Closures](https://doc.rust-lang.org/1.18.0/book/first-edition/closures.html)
  * For now, think of a closure as a function you define in place. The inline closure |visitor| visitor.name == name is the same as defining a function: FirstStepsWithRust/inline_closure_include.rs
fn check_visitor_name(visitor: &Visitor, name: &String) -> bool { return visitor.name == name;
}(Wol21,p33)
* ECS - Entity Component System. managing game data
  * Entity can be anything: an adventurer, an orc, or a pair of shoes.
    * The game map is usually not an entity, but rather a resource entity’s reference to travel(Wol21,p103)
    * Entities don’t have logic associated with them; they are little more than an identification number(Wol21,p103).
  * Componnent describes a property an entity may have(Wol21,p104).
    * e.g. position, RenderComponent descritption
    * Components don’t have logic associated with them(Wol21,p104).
  * Systems query the entities and components and provide one element of game-play/world simulation.(Wol21,p104)
* Options - Options either contain a value or they don’t(Wol21,p33).
  * Rust options are an enumeration
  * Options have two possible values:
    * Some(x) - in a match you can now operate on 'x'(Wol21,p33).
    * None -
* Result type - Results are Rust’s standard method for handling errors. Results are an enumeration(Wol21,p51).
  * The only requirement to use ? is that your function must return a Result type(Wol21,p51).
* striding - transforming a map location (x,y) into a vector indices(Wol21,p81)
* Traits - are a way to define shared functionality for objects.2 Traits are similar to interfaces found in other languages, which you use to define a contract(Wol21,p49).
  * [Rust traits](https://doc.rust-lang.org/book/ch10-02-traits.html)

### Quick commands

* Create a new project: `cargo new MY_PROJECT`
* compile and run an application: `cargo run`

### Cargo

#### Cargo.toml

```text
[dependencies]
bracket-lib = "~0.8.1"
```

* The tilde (~) in the version number means: favor version 0.8.1, but accept patches from the 0.8 base.(wol21,p48)

## Documentation

[Example of rust comment](https://doc.rust-lang.org/rust-by-example/hello/comment.html)

* // - line comment
* /* ... */ - block comment
* /// - Single line documentation
* //! - documentation block start

[documentation](https://doc.rust-lang.org/rust-by-example/meta/doc.html)

* `cargo doc` to generate documentation

## Unit testing

## base info

### debug

* println
  * {:} - take
  * {:?} - raw printing
  * {:#?} - prtty print anyt type that supports the debug trait(Wol21,35)

### Types

* array -
  * fixed size
  * [0; 1000] - create an array with 1000 elements, all set to 0.
* list - 
* str - generally used as string literals, which are strings entered in the source code and generally unchanging(Wol21,p27)
* String - dynamic because they store a location, length, and capacity. You can append Strings and edit them(Wol21,p27).
* list -
  * Rust ignores any trailing commas at the end of a list(Wol21,p32).
* vector -
  * dynamic size
  * vectors are indexed by a variable of type usize(Wol21,p82)
* i32 - 32 bit signed integer
* isize - integers that take up the same number of bits as a memory address on the target architecture;(Arb18,p31)
* shadowing - Creating a new variable with the same name as an existing variable(Arb18,p31)
  * A shadowed variable still contains the value it did before, but cannot be accessed by name any more, because that name now belongs to a different variable. ???
* str - generally used as string literals, which are strings entered in the source code and generally unchanging(Wol21,p27)
* String - dynamic because they store a location, length, and capacity. You can append Strings and edit them(Wol21,p27).
* tuple - (Arb18,p24)
  * a_tuple = (1, "wow", true)`
  * `a_tuple.1` is "wow"
  * `(5,)` a tuple container only a single value(Arb18,p25)
* type inference - rust infers(guesses) what type the variable should be(Arb18,p32).

* Tuples - group multiple values, unlike stucts their fields aren't named(Wol21,p93).
  * let tuple = (a, b, c);
* u64 - 64 bit unsigned integer
* usize - bit size is picked on what the CPU supports/prefers(Wol21,p79).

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
  * You can’t access new with name.new(); instead, it’s available in the structure’s
namespace. You can call it with Visitor::new()(Wol21,p31).

#### Syntax

* the semicolon tells Rust that the expression before it should be treated as a statement(Arb18,p25),
  * which basically means that it won't produce a value, or if it does, we don't care what that value is(Arb18,p25).
  * In some cases, the semicolon can be left off of expressions prior to the last one in a block, but I don't recommend it, because explicitly discarding the results of expressions whose results we're not going to use allows the compiler more freedom to make inferences and optimizations, and can help avoid some fairly obscure compiler errors(Arb18,p25).
  * If we put a ; after the final expression in a block, we're saying that the block doesn't have a meaningful resulting value at all. In that case, it ends up having () as its resulting value(Arb18,p26).
    * That's an empty tuple, which is a pretty good way of saying: Nothing to see here, folks. () is used that way throughout the Rust language and libraries(Arb18,p26).

* if(Arb18,p26)

```rust
if my_value > 4 {
  println!("value {} is greater than four.", my_value);
}
else if my_value == 4 {
  println!("value {} is four.", my_value);
}
else {
  println!("value {} is less than four.", my_value);
};
```

* while(Arb18,p27)


* for(Arb18,p27)
 * A for loop runs its block expression once for each value produced by an iterator(Arb18,p28).

```rust
for num in 3..7 {
  println!("for loop {}", num);
}
```

3..=7 will include the 7

### Modules

#### Creating modules

* A module as a section of a file(Arb18,p19)
  * `pub mod module_a {`
    * The pub keyword means that module_a is part of the public interface of the current module(Arb18,p19).
* A module as a separate file(Arb18,p19)
  * `pub mod module_b;`
    * this is used in the file that wants to access the module.
    * the compiler will look for either of:
      * `module_b.rs`
      * `module_b/mod.rs`


#### Accessing functions in modules

* accessing using Full name
  * `module_a::a_second_thing();` (Arb18,p20)
  * `std::path::Path()`
* using short name(Arb18,p21)
  * `use std::path::Path;`
    * You can now access the function using: `Path();`
  * The use lasts until the closing '}' or the end of the module.

* Modules are organized as a tree(Wol21,p79). 
* When you import access to other modules with use, you have several ways of accessing different parts of the module tree(Wol21,p79).
  * super:: accesses the module immediately above your module in the tree(Wol21,p79).
  * crate:: accesses the root of the tree, main.rs(Wol21,p79).

#### Public and private items

items are functions, structures etc.

* if it has `pub` in front of it, it is accessible outside the module.
* if not, it is only accessible inside the module.
  * private is default.

* The private/public only shows intent, a private function in not protected in any way. We just don't how to provide any API stability to private items(Arb18,p21).

#### usefulness of modules
 
Things in modules are by default private(Wol21,p77).

* modules branching from crate are visible throughout your program(Wol21,p77).
* Publicly using the bracket_lib prelude re-exports it inside your prelude. Anything that uses your prelude also uses bracket_lib(Wol21,p77).
  * TODO go into understanding and describing the `prelude` thing
* Adding pub to constants makes them public. Declaring them in your prelude makes them available to any section of code that uses your prelude(Wol21,p77).

* Modules are organized as a tree(Wol21,p79).
  * When you import access to other modules with use, you have several ways of accessing different parts of the module tree(Wol21,p79).
    * super:: accesses the module immediately above your module in the tree(Wol21,p79).
    * crate:: accesses the root of the tree, main.rs(Wol21,p79).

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

#### iterators

(Wol21,p32)

* Create an iterator with iter() that contains all of the data from the list(Wol21,p32).
  * find() runs a closure. If the closure returns true, find() returns the matching
value. The semicolon finishes the statement.
* Iterators are also very fast, often faster than writing equivalent loops yourself(Wol21,p34).
  * The compiler can be certain that you aren’t trying dangerous operations such as reading beyond the
end of an array. It’s able to make a number of optimizations as a result(Wol21,p34).

### other syntax

* #[derive(Copy, Clone, PartialEq)]
  * Clone - adds a clone() function to the type(Wol21,p80).
    * Calling mytile.clone() makes a deep copy of the variable without affecting the original.
    * If you clone a struct, everything the struct contains will also be cloned.
  * Copy - changes the default action when assigning a TileType from one variable
to another(Wol21,p81).
    * Instead of moving the value, it takes a copy. Smaller types are often faster when you copy them around.
  * PartialEq - adds code that allows you to compare TileType values with the ==
operator(Wol21,p81).

* #[derive(Debug)] - Derive macros are a very powerful mechanism to save you from typing
repetitive boilerplate code(Wol21,p35).
  * Once you’ve derived Debug, you can use the println! placeholder {:?} to print your entire struct(Wol21,p35).

* #[system] -
  * Using systems automatically turns your game into a multi-threaded program(Wol21,p117).

#### Options - Some(x)/None

Source: (Wol21,p33)

```rust
match known_visitor {
  Some(visitor) => visitor.greet_visitor(),
  None => println!("You are not on the visitor list. Please leave.")
}
```

## Unit tests

* [Unit testing](https://doc.rust-lang.org/rust-by-example/testing/unit_testing.html)

* `cargo test` - to run unit tests.

## Installing rust

* [How to install rust](https://www.rust-lang.org/tools/install)

* ~/.rustup - Rustup metadata and toolchains will be installed into this directory.
  * This can be modified with the RUSTUP_HOME environment variable.
* ~/.cargo -
  * This can be modified with the CARGO_HOME environment variable.
* ~/.cargo/bin - The cargo, rustc, rustup and other commands will be added here

### Update rust

* rustup update

## Scratchpad

* println! is a [macro](https://doc.rust-lang.org/rust-by-example/macros.html) that prints text to the console.
  * {:?} the ':?' - Replacing the {} placeholder with {:?} uses the debug placeholder. Any type that supports debug printing will print a detailed debugging dump of its contents(Wol21,p25)
* a line that doesn’t end with a semicolon is Rust shorthand for return(,p25).
  * Any expression may return this way. It’s the same as typing return your_name;.
  * Clippy will complain if you type return when you don’t need it.
* let - 
  * Rust allows us to use multiple let statements to create new variables with the same names as old variables, but we can't just assign a new value to an existing variable, unless that variable is mutable(Arb18.p30).

## Best practices

### Borrow


Rust’s borrow/lending system makes it easy to share data. 
It is always tempting to store the borrowed data in case you need it later.
Rust’s borrow checker makes your life difficult when you do this, it has to be able to prove that no unsafe behavior occurs.
Keeping your borrows as short as they can be prevents this frustration, and also avoids a whole class of common bugs that Rust was designed to prevent(Wol21,p132).


## Troubleshooting

### Troubleshooting compiler error

#### error: linker `cc` not found

See: [Fix: 'cc' not found](https://unixcop.com/how-to-fix-rust-linker-cc-not-found-error-on-linux/)

* `sudo apt install build-essential`

```rust
error: linker `cc` not found
  |
  = note: No such file or directory (os error 2)

error: could not compile `libc` due to previous error
warning: build failed, waiting for other jobs to finish...
error: could not compile `proc-macro2` due to previous error
```
