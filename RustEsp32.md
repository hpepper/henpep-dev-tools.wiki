# Rust ESP32

## Introduction

### References

* [Rust on ESP32 - Getting started](https://www.youtube.com/watch?v=o8yNNVFzNnM)
* [Writing Rust apps on ESP32-C3](https://github.com/flyaruu/rust-on-esp32)
* [Rust on ESP-IDF "Hello, World" template](https://github.com/esp-rs/esp-idf-template)
* [Comparison table for ESP8266/ESP32/ESP32-S2/ESP32-S3/ESP32-C3/ESP32-C6](https://gist.github.com/sekcompsci/2bf39e715d5fe47579fa184fa819f421)
* [ESP32 WiFi Networking](https://docs.wokwi.com/guides/esp32-wifi)
* [Rust on ESP Community](https://docs.esp-rs.org/)
* [Rust APIs and abstractions for embedded services](https://github.com/esp-rs/embedded-svc)
* [The Rust on ESP Book](https://docs.esp-rs.org/book/)
* [Edge IoT with Rust on ESP: Ping!](https://dev.to/theembeddedrustacean/edge-iot-with-rust-on-esp-ping-56bg)

## Installation

* . ~/export-esp.sh
* cargo espflash board-info
* cargo espflash flash
* cargo espflash monitor
* ctrl-r
  * restarts the board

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

* cargo espflash flash --release
* vi ./.embuild/espressif/esp-idf/v5.1.4/components/spiffs/test_apps/partitions.csv
* [image_too_big error when using espflash v3.0.0 #617](https://github.com/esp-rs/espflash/issues/617)
* [cargo espflash behaves differently to espflash when trying to flash bins > 1MB #569](https://github.com/esp-rs/espflash/issues/569)
* [](https://github.com/esp-rs/esp-idf-sys/blob/master/partitions.csv)

```text
Chip type:         esp32c3 (revision v0.4)
Crystal frequency: 40 MHz
Flash size:        4MB
Features:          WiFi, BLE
MAC address:       dc:da:0c:dd:9b:8c
Bootloader:        /home/hck/Dropbox/Sources/esp32/GettingStarted/esp32-video/target/riscv32imc-esp-espidf/debug/build/esp-idf-sys-9ae8e50fa251c371/out/build/bootloader/bootloader.bin
Partition table:   /home/hck/Dropbox/Sources/esp32/GettingStarted/esp32-video/target/riscv32imc-esp-espidf/debug/build/esp-idf-sys-9ae8e50fa251c371/out/build/partition_table/partition-table.bin
Error: espflash::image_too_big (link)

  × Supplied ELF image of 1213104B is too big, and doesn't fit configured app partition of 1048576B
  help: Reduce the size of the binary or increase the size of the app partition.
```

#### core not exsiting

[](https://github.com/esp-rs/esp-idf-svc/issues/443)

#### WIFI not connecting

[](https://www.reddit.com/r/embedded/comments/1aqmsjo/cant_connect_esp32c3_to_wifi_no_matter_what_i_try/)
