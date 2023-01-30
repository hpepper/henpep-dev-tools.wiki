# Web Assembly (C++)

## Introduction

### Vocabulary

* WAT - Web Assembly Text

### References

* Hof19 - Programming WebAssembly with Rust, Kevin Hoffman

* [Porting Examples and Demos](https://github.com/emscripten-core/emscripten/wiki/Porting-Examples-and-Demos)
* [Emscripten docs](https://emscripten.org/)

* [Emscripten Tutorial for Web Developers](https://www.youtube.com/watch?v=WHwl8mqVRUg)

## WebAssembly tools

* wasm-objdump - show information about a wasm file.
  * e.g. `wasm-objdump add.wasm  -x`
* wasm2wat - convert wasm object file to wat text file
  * e.g. `wasm2wat add.wasm -o back_to_text_add.wat`
* wat2wasm - compile wat to wasm code.
  * e.g. `wat2wasm add1.wat -o add.wasm`

## Notes

* If a web browser has access to both the binary format and the original source code, then you can expose a source map through the developer tools(Hof19,p16).

## Syntax

* local - the keyword declares a temporary variable that will only be visible within
its enclosing scope(Hof19,p35).
  * you can’t declare and set a local in the same line of code(Hof19,p35).

## Using Emscripten

### Testing emscript output

#### Tutorial

* https://emscripten.org/docs/getting_started/Tutorial.html#tutorial

* python -m http.server

## Using Qt

* [Qt WebAssembly Demos & Examples](https://www.qt.io/qt-examples-for-webassembly)
