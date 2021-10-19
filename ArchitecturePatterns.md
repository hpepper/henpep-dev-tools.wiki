# Architecture Patterns

## Introduction

### References

* [10 Common Software Architectural Patterns in a nutshell](https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013)

## Pattern Overview

### layered architecture

* presentation layer - user interface
* business layer - business rules and business logic
* persistence layer - persistence ... ???
* database layer - storage

All layers are closed, meaning the presentation layer has to talk to the business layer in order to get something from the persistence layer.

The request always asks down, never up. The business layer will never ask the presentation layer

Smell: If you start passing things through a layer, then that is an indication that you are using the wrong pattern.

Open layers can be skipped. e.g. a service layer can be open, and thus be skipped.

Good:

* general purpose architechture
* easy to implement, test and govern

Bad:

* Performance not good
* Scalability not good.


Advantages? You can relatively replace layer implementation


### event-driven architecture

aka:

* EDA
* SEDA - stage EDA

We have(all individual):

* Events
* Process ( can push out new events, that other process can react to)

There are three topologies:

* Event processor topology
* broker topology
* broker-less topology


### service-oriented architecture
