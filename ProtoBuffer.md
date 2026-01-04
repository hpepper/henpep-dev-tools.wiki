# Protobuffer

## Introduction

### Purpose

### References

- [protobuf releases](https://github.com/protocolbuffers/protobuf/releases)
- [Edition 2024 specifications](https://protobuf.dev/reference/protobuf/edition-2024-spec/)
- [Protocol Buffers Documentation - Rust Reference](https://protobuf.dev/reference/rust/)
- [Language Guide - editions](https://protobuf.dev/programming-guides/editions/)
- [rust files](https://protobuf.dev/reference/rust/rust-generated/)
- [Proto Best Practices](https://protobuf.dev/best-practices/dos-donts/)
  - [One entity per .proto file](https://protobuf.dev/best-practices/1-1-1/)
- [](https://users.rust-lang.org/t/protocol-buffers-in-rust-what-to-use-and-how-to-use-it/88647)
- [](https://protobuf.dev/support/version-support/)
- [](https://github.com/protocolbuffers/protobuf/releases)
- [Covers how to use the Protobuf to JSON conversion utilities.](https://protobuf.dev/programming-guides/json/)
- [trying protobuf with rust](https://github.com/hpepper/learning_protobuf)

- The edition must be the first non-empty, non-comment line of the file: [Language Guide - editions](https://protobuf.dev/programming-guides/editions/).
- You should use the field numbers 1 through 15 for the most-frequently-set fields. Lower field number values take less space in the wire format.
  - field numbers in the range 1 through 15 take one byte to encode. Field numbers in the range 16 through 2047 take two bytes.
  - [Protocol Buffer Encoding](https://protobuf.dev/programming-guides/encoding/#structure)
- It’s recommended to include as few message types per .proto file as possible, [](https://protobuf.dev/programming-guides/editions/).

- proto_src - proto source files.
- proto_gen - generated rust code from the .proto files.

You need to add 'protobuf = "4.33.2-release"' it must fit the version used for protoc

- [style guide](https://protobuf.dev/programming-guides/style/)

## Designing

- one message per .proto file, as per: [One entity per .proto file](https://protobuf.dev/best-practices/1-1-1/)
