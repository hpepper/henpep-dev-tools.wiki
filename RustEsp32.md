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

### Installing for esp32

#### Installing tools and environments

- [ESP32 embedded Rust setup explained](https://www.youtube.com/watch?v=dxgufYRcNDg)
- [esp-rs](https://github.com/esp-rs)


- rustup target add riscv32imc-unknown-none-elf
- rustup target list --installed
- cargo install espflash
  - It looks like the probe-rs is required for this [ESP32 embedded Rust setup explained - The tools](https://youtu.be/dxgufYRcNDg?si=M8Sog2YVAxtiwsWu&t=406)
- cargo install esp-generate --locked
  - TODO why locked?

#### Setting up access to the board

- plugin the board
  - not all usbc cables will work.
    - lsusb will not show the esporessif it the cable does not work.
    - sudo dmesg | tail -40
- lsusb | grep Espressif
   - Bus 003 Device 031: ID 303a:1001 Espressif USB JTAG/serial debug unit
- sudo vi /etc/udev/rules.d/99-esp32.rules
  - SUBSYSTEMS=="usb", ATTRS{idVendor}=="303a", ATTRS{idProduct}=="1001", MODE="0660", GROUP="plugdev"
- unplug and re-plugin the esp32.
- lsusb | grep Espressif
  - Bus 003 Device 033: ID 303a:1001 Espressif USB JTAG/serial debug unit
  - sudo ls -la /dev/bus/usb/003/033
    - crw-rw----. 1 root plugdev 189, 288 Jul 26 19:55 /dev/bus/usb/003/033


#### Creating a new esp32 project wit esp-generate

- [](https://github.com/esp-rs/esp-generate/blob/main/README.md)

- esp-generate

- specific esp32c3
  - esp-generate --chip esp32c3 --option vscode  esp_blinker
    - or: --chip esp32c3 -o vscode -o esp32c3-mini-1
    - --output-path - where the project will be created.
    - Select the module board
      - press esc to back to main menu.
    - press s for save
  - cd esp_blinker
  - vi .cargo/config.toml
    - add `target-dir = "/tmp/test_esp32c3"` to [build]
  - cargo run --release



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

#### error: failed to run custom build command for cargo-embed v1.0.1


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
## high level comminication protocols

Zigbee	802.15.4	Battery-powered sensors or Zigbee mesh extenders	Low to Medium
Matter over Thread	802.15.4 / IP	Standardized, cross-platform smart home setups	Medium
MQTT	Wi-Fi	Lightweight custom C++/Arduino code integrations	Medium


## low-level Communication protocols

[Every Hardware Protocol Explained Simply in 10 Minutes!](https://www.youtube.com/watch?v=2LaiScfoYGQ)

- UART - Universal Asynchronous Receiver Transmitter.
- SPI - 
- I2C -
  - All devices receives the data
  - Each device has its own unique address, 7 bits long
    - Oled typicly has address: 0x3c
    - time-clock typicly has address: 0x68
- RS-232
- One-wire

### I2C

- [Don't Pick the Wrong OLED! I²C and SPI Explained for Arduino & ESP32](https://www.youtube.com/watch?v=ICXznCN3NOI)

- SDA - Data
  - esp32c3- pin8
- SCL - Clock
  - esp32c3- pin9

- Master
  - sends START condition
  - send 7-bit address + R/W bit.
- Matching device responds with an ACK
  - all other devices does not drive the data pin
    - (I assume they still listen)

### SPI

[SPI Explained for Arduino & ESP32](https://youtu.be/ICXznCN3NOI?si=-uLdfRvK4vPHBzP2&t=209)

TODO are these pins always the same on the c3 or are they arbitrarity selected?

- CLK
  - esp32c3- pin4
- MOSI - Master Out Slave In
  - esp32c3- pin6
- MISO - Master In Slave Out
  - esp32c3- pin5
- A pin for each chip select line to each device.
  - The line is low for the device you want to talk to, the other devices are high, and the high devices wont listen.

An Oled display also uses 

- a pin to reset the display for every time you want to start a new scetch.
- a pin for DC - Data Command. Selects wether it the incomming data is raw pixel data or system commands.


## Electronics projects

https://espressif.github.io/esp32-c3-book-en/chapter_5/index.html


- DC-DC Auto Buck Boost Converter 2.5V-15V To 5V
- Matrix MAX7219 LED 8x8x4 Panel SPI Display Module
- WS2812B RGB
  - https://www.adafruit.com/product/1787?srsltid=AfmBOorGzARZjjaF-9efjJlMqox5WQpk8VHm2BvkwjbFkFHCLMKLWYAJ
- DFPlayer Mini MP3 Player Module
- Wemos D1 Mini Display 64×48 Shield

## Troubleshooting

### Assogmomg the port

#### board keeps re-connecting

2. Put the Chip into ROM Bootloader Mode
If the flashed code crashes immediately upon boot (e.g., watchdog reset, invalid pin config, or panic), the native USB controller will crash with it and trigger a USB disconnect.

Press and hold the BOOT button on the ESP32-C6 board.

Press and release the RESET / EN button.

Release the BOOT button.

Check dmesg or run ls /dev/ttyACM*. The device should now remain steadily connected in ROM Download Mode.


#### hangs at Connecting...

```text
 cargo run --release
   Compiling esp_c6_home_assistant_client v0.1.0 (/home/hck/Dropbox/Sources/esp32/learning_esp32_hw/esp_c6_home_assistant_client)
    Finished `release` profile [optimized + debuginfo] target(s) in 0.63s
     Running `espflash flash --monitor --chip esp32c6 /tmp/esp_c6_home_assistant_client/riscv32imac-unknown-none-elf/release/esp_c6_home_assistant_client`
[2026-08-16T11:59:51Z INFO ] Serial port: '/dev/ttyACM0'
[2026-08-16T11:59:51Z INFO ] Connecting...
```
or

1. Perform a Cold USB Boot
A soft reset via buttons often preserves glitchy register states in the USB peripheral. A cold boot forces the ROM bootloader to initialize USB cleanly from power-off.

Unplug the USB cable completely.

Press and hold down the BOOT button.

Plug the USB cable back in while continuing to hold BOOT.

Release the BOOT button.

Run the erase command:

Bash
espflash erase-flash --chip esp32c6 --port /dev/ttyACM0


####


- press the reset button
- espflash monitor
- press ctrl+r


```text
> cargo run --release
    Finished `release` profile [optimized + debuginfo] target(s) in 0.07s
     Running `espflash flash --monitor --chip esp32c6 /tmp/esp_c6_home_assistant_client/riscv32imac-unknown-none-elf/release/esp_c6_home_assistant_client`
[2026-08-16T12:10:11Z INFO ] Serial port: '/dev/ttyACM0'
[2026-08-16T12:10:11Z INFO ] Connecting...
[2026-08-16T12:10:12Z INFO ] Using flash stub
Chip type:         esp32c6 (revision v0.2)
Crystal frequency: 40 MHz
Flash size:        4MB
Features:          WiFi 6, BT 5
MAC address:       14:c1:9f:e4:c9:a8
App/part. size:    75,712/4,128,768 bytes, 1.83%
[00:00:00] [========================================]       1/1       0x0      Verifying... OK!                                                                                                                                                                                            [00:00:00] [========================================]       1/1       0x8000   Verifying... OK!                                                                                                                                                                                            [00:00:00] [========================================]       1/1       0x10000  Verifying... OK!                                                                                                                                                                                            [2026-08-16T12:10:12Z INFO ] Flashing has completed!
Commands:
    CTRL+R    Reset chip
    CTRL+C    Exit

ESP-ROM:esp32c6-20220919
Build:Sep 19 2022
rst:0x15 (USB_UART_HPSYS),boot:0x0 (USB_BOOT)
Saved PC:0x40800822
wait usb download
``` 