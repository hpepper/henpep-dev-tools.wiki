# Elixir

## Introduction

### References

* https://livebook.manning.com/book/elixir-in-action/chapter-1/
* https://serokell.io/blog/learn-elixir
* https://elixir-lang.org/learning.html

### Vocabulary

* BEAM - Bogdan/Björn’s Erlang Abstract Machine.
 * The Erlang Virtual machine.
 * BEAM is a single OS process.
 * Can contain millions of Erlang processes.
 * BEAM can straddle multiple logical CPUs

## Overview

### Basic

* Atom - ':foo' - An atom is a constant whose name is its value.
  * Names of modules in Elixir are also atoms. MyApp.MyModule is a valid atom, even if no such module has been declared yet.
* Strings in Elixir are UTF-8 encoded and are wrapped in double quotes
* boolean operators: ||, &&, and !
* comparison: Elixir comes with all the comparison operators we’re used to: ==, !=, ===, !==, <=, >=, <, and >.
  * For strict comparison of integers and floats, use ===:
    * 2 == 2.0 - true
    * 2 === 2.0 - false
* Sort order: number < atom < reference < function < port < pid < tuple < map < list < bitstring

* [] - list
* {} - tuple
* %{} - Map

### String

#### String Interpolation

```
iex> name = "Sean"
iex> "Hello #{name}"
"Hello Sean"
```

#### String Concatenation

```
iex> name = "Sean"
iex> "Hello " <> name
"Hello Sean"
```


