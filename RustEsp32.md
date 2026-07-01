# Rust ESP32

## Introduction

### References

- [https://www.youtube.com/watch?v=TOAynddiu5M](Embedded Rust setup explained)
- [Rust on ESP32 - Getting started](https://www.youtube.com/watch?v=o8yNNVFzNnM)
- [Writing Rust apps on ESP32-C3](https://github.com/flyaruu/rust-on-esp32)
- [Rust on ESP-IDF "Hello, World" template](https://github.com/esp-rs/esp-idf-template)
- [Comparison table for ESP8266/ESP32/ESP32-S2/ESP32-S3/ESP32-C3/ESP32-C6](https://gist.github.com/sekcompsci/2bf39e715d5fe47579fa184fa819f421)
- [ESP32 WiFi Networking](https://docs.wokwi.com/guides/esp32-wifi)
- [Rust on ESP Community](https://docs.esp-rs.org/)
- [Rust APIs and abstractions for embedded services](https://github.com/esp-rs/embedded-svc)
- [The Rust on ESP Book](https://docs.esp-rs.org/book/)
- [Edge IoT with Rust on ESP: Ping!](https://dev.to/theembeddedrustacean/edge-iot-with-rust-on-esp-ping-56bg)

- [How to set up Rust for BBC micro:bit on Ubuntu](https://users.rust-lang.org/t/how-to-set-up-rust-for-bbc-micro-bit-on-ubuntu/110884)
- [Embedded Rust on BBC Micro Bit: unlocking Vec and HashMap ](https://dev.to/cyrilmarpaud/embedded-rust-on-bbc-micro-bit-unlocking-vec-and-hashmap-2nm0)

## Installation

### Install for micro:bit

- Origin: [https://www.youtube.com/watch?v=TOAynddiu5M](https://www.youtube.com/watch?v=TOAynddiu5M)
- [Embedded Rust on BBC Micro ](https://dev.to/cyrilmarpaud/embedded-rust-on-bbc-micro-bit-unlocking-vec-and-hashmap-2nm0)

- On fedora
  - sudo groupadd -r plugdev
  - sudo usermod -a -G plugdev <your-username>

- install rust with rustup
- rustup update
- rustup show
- curl --proto '=https' --tlsv1.2 -LsSf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh
  - If glibc is too old (e.g. 2.31): `cargo install probe-rs-tools --locked`
- echo "SUBSYSTEMS==\"usb\", ATTRS{idVendor}==\"0d28\", ATTRS{idProduct}==\"0204\", MODE=\"0660\", GROUP=\"plugdev\"" | sudo tee /etc/udev/rules.d/99-microbit.rules
- sudo udevadm control --reload-rules && sudo udevadm trigger
- Identify the micro controller on the board
  - [About the BBC micro:bit](https://tech.microbit.org/hardware/)
    - Core variant: Arm Cortex-M4
  - [Cortex-M4](https://developer.arm.com/Processors/Cortex-M4)
    - Architecture: Armv7E-M
    - ISA(Instruction set): Thumb ot Thumb-2
  - [Platform Support - The rustc book](https://doc.rust-lang.org/beta/rustc/platform-support.html)
    - search for ARMV7em
      - [16.16.8. thumbv7em-none-eabi\*](https://doc.rust-lang.org/beta/rustc/platform-support/thumbv7em-none-eabi.html)
        - Verify it is for bare-metal
        - look for the one with FPU.
        - thumbv7em-none-eabihf
          - How do I no to choose the one ending in 'hf'?
- Install the target
  - `rustup target add thumbv7em-none-eabihf`
  - `rustup target add thumbv6m-none-eabi`
  - `rustup show`

#### Look up required crates

- [Search Results for 'cortex-m-rt'](https://crates.io/search?q=cortex-m-rt)
  - [cortex-m-rt](https://crates.io/crates/cortex-m-rt)

#### Start a new project for micro:bit

- cargo new first_rustymicrobit
- cd first_rustymicrobit
- cargo add cortex-m-rt
- touch memory.x
- mkdir .cargo
- touch .cargo/config.toml
- mkdir .vscode
- touch .vscode/settings.json
- cargo add panic_halt
- rustup component add llvm-tools
- cargo install cargo-binutils
  - wrapper for llvm-tools
- cargo size -- -Ax
- install probe-rs (includes cargo-embed)
  - `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh`
  - If glibc is too old: `cargo install probe-rs-tools --locked`
  - [probe-rs](https://probe.rs/)
- plugin the microbit
- probe-rs chip list

- memory.x
  - find the data sheet under [nRF52 Application Processor](https://tech.microbit.org/hardware/#nrf52-application-processor)
    - the microbit v1.5 uses [nRF51822](https://www.nordicsemi.com/Products/nRF51822)

- .cargo/config.toml

- src/main.rs

### Old install

- . ~/export-esp.sh
- cargo espflash board-info
- cargo espflash flash
- cargo espflash monitor
- ctrl-r
  - restarts the board

remember to export these two variables, so env inside the code . can pick them up

RUST_ESP32_STD_DEMO_WIFI_PASS=
RUST_ESP32_STD_DEMO_WIFI_SSID=

### examples

WIFI_SSID
WIFI_PASS
MCU=esp32c3 cargo espflash flash --target riscv32imc-esp-espidf --example wifi --monitor

#### wifi does not connect

[](https://github.com/esp-rs/esp-idf-svc/blob/master/examples/wifi.rs)

#### Error: espflash::image_too_big

cargo espflash flash --partition-table partitions.csv

```text
# Name,   Type, SubType, Offset,  Size, Flags
# Note: if you have increased the bootloader size, make sure to update the offsets to avoid overlap
nvs,      data, nvs,     ,        0x6000,
phy_init, data, phy,     ,        0x1000,
factory,  app,  factory, ,        3M,
```

- cargo espflash flash --release
- vi ./.embuild/espressif/esp-idf/v5.1.4/components/spiffs/test_apps/partitions.csv
- [image_too_big error when using espflash v3.0.0 617](https://github.com/esp-rs/espflash/issues/617)
- [cargo espflash behaves differently to espflash when trying to flash bins > 1MB #569](https://github.com/esp-rs/espflash/issues/569)
- [](https://github.com/esp-rs/esp-idf-sys/blob/master/partitions.csv)

```text
Chip type:         esp32c3 (revision v0.4)
Crystal frequency: 40 MHz
Flash size:        4MB
Features:          WiFi, BLE
MAC address:       dc:da:0c:dd:9b:8c
Bootloader:        Sources/esp32/GettingStarted/esp32-video/target/riscv32imc-esp-espidf/debug/build/esp-idf-sys-9ae8e50fa251c371/out/build/bootloader/bootloader.bin
Partition table:   Sources/esp32/GettingStarted/esp32-video/target/riscv32imc-esp-espidf/debug/build/esp-idf-sys-9ae8e50fa251c371/out/build/partition_table/partition-table.bin
Error: espflash::image_too_big (link)

  × Supplied ELF image of 1213104B is too big, and doesn't fit configured app partition of 1048576B
  help: Reduce the size of the binary or increase the size of the app partition.
```

#### core not exsiting

[](https://github.com/esp-rs/esp-idf-svc/issues/443)

#### WIFI not connecting

[](https://www.reddit.com/r/embedded/comments/1aqmsjo/cant_connect_esp32c3_to_wifi_no_matter_what_i_try/)

####


```text
> cargo install cargo-embed
    Updating crates.io index
  Downloaded cargo-embed v1.0.1
  Downloaded 1 crate (1.7KiB) in 0.66s
  Installing cargo-embed v1.0.1
    Updating crates.io index
   Compiling cargo-embed v1.0.1
error: failed to run custom build command for `cargo-embed v1.0.1`

Caused by:
  process didn't exit successfully: `/tmp/cargo-installdamEfN/release/build/cargo-embed-bc2d30bfcc84f29c/build-script-build` (exit status: 101)
  --- stderr

  thread 'main' (420539) panicked at /home/hck/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/cargo-embed-1.0.1/build.rs:18:5:

  !!!!!!!!!!!!!!!!!!!!!!!!
  `cargo-embed` is now a part of `probe-rs`. To install it, run the following command:

  curl --proto '=https' --tlsv1.2 -LsSf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh

  Once installed, you can use the "cargo embed" command just like before, although there might be minor changes in the API. For more information, please refer to the documentation at https://probe.rs/docs/tools/cargo-embed/.
  !!!!!!!!!!!!!!!!!!!!!!!!

  note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
error: failed to compile `cargo-embed v1.0.1`, intermediate artifacts can be found at `/tmp/cargo-installdamEfN`.
To reuse those artifacts with a future compilation, set the environment variable `CARGO_TARGET_DIR` to that path.
```