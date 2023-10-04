# Go lang

## Introduction

### Purpose

### References

* [](https://go.dev/doc/install)
* [](https://go.dev/doc/tutorial/getting-started)
* [](https://go.dev/learn/)
* [Packages](https://pkg.go.dev)
* [](https://gobyexample.com/http-servers)
* [](https://go.dev/doc/tutorial/getting-started)

### Installation

### Overview

#### write a project

1. mkdir my_server
2. cd my_server
3. go mod init my_server
4. vi my_server.go
5. go mod tidy

#### Run project

* go run .

## Syntax

### Basic syntax

* single line comment: `//`
* block comment: `/* */`

### Structures

* [](https://stackoverflow.com/questions/47357201/how-to-modify-struct-fields-in-golang/47357229)

#### Bytes

* [](https://yourbasic.org/golang/convert-string-to-byte-slice/)

## Files

### JSON

* [](https://gobyexample.com/json)

## Scratch pad notes

* multi threads : [](https://gobyexample.com/goroutines)
  * [](https://github.com/dev-yakuza/study-golang/tree/main/goroutine)
  * [](https://dev-yakuza.posstree.com/en/golang/goroutine/)
  * [](https://medium.com/a-journey-with-go/go-goroutine-os-thread-and-cpu-management-2f5a5eaf518a)
  * [](https://www.geeksforgeeks.org/golang-goroutine-vs-thread/)
* IPC : [](https://gobyexample.com/channels)
  * [](https://go.dev/tour/concurrency/2)
  * [](https://www.educative.io/edpresso/what-are-channels-in-golang)
* sleep - [](https://ispycode.com/GO/Date-and-Time/Sleep)

### Tools

* [](https://go.dev/doc/articles/race_detector)
* [](https://appdividend.com/2022/01/30/golang-how-to-convert-string-to-byte-array/)

### RabbitMQ

* [](https://dev.to/koddr/working-with-rabbitmq-in-golang-by-examples-2dcn)

## Networking

* DNS
  * [](https://jameshfisher.com/2017/08/03/golang-dns-lookup/)

### TCP

* [](https://pkg.go.dev/net/http#ListenAndServe)
* [](https://go.dev/src/net/lookup.go)

### Websocket

* [](https://github.com/gorilla/websocket)
  * [](https://github.com/gorilla/websocket/tree/master/examples)
  * documentation - [](https://pkg.go.dev/github.com/gorilla/websocket)
* [](https://github.com/SamWolfs/protocol-examples/tree/main/websocket/servers/gorilla_server)
* [](https://yalantis.com/blog/how-to-build-websockets-in-go/)

To use it:

1. Add `"github.com/gorilla/websocket"` to the codes `import()` section
2. run: go mod init example.com/m/v2
3. go mod tidy

and now you can build.

### protobuf

1. go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
2. add `option go_package = "./mypkgname";` to the .proto file
3. protoc -I=. --go_out=. ./my.api.proto
4. go mod tidy

* [](https://stackoverflow.com/questions/61666805/correct-format-of-protoc-go-package)
* [](https://stackoverflow.com/questions/70586511/protoc-gen-go-unable-to-determine-go-import-path-for-simple-proto)
* [](https://software-factotum.medium.com/protobuf-and-go-handling-oneof-field-type-172ca780ec47)
* [](https://github.com/golang/protobuf/issues/205)
* [](https://github.com/protocolbuffers/protobuf/tree/main/examples/go/cmd/list_people)
* [](https://developers.google.com/protocol-buffers/docs/gotutorial)
* [](https://github.com/golang/protobuf)

### WebRTC

* [](https://github.com/pion/webrtc)
  * [](https://github.com/pion/webrtc/blob/master/examples/README.md)
  * [](https://github.com/pion/webrtc/tree/master/examples/rtp-to-webrtc)
