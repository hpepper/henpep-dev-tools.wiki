# Architecture Desicions Records

## Introduction

### References

* [Lesson 55 - Architecture Decision Records](https://www.youtube.com/watch?v=LMBqGPLvonU)
* [Lesson 141 - Managing Architecture Decisions](https://www.youtube.com/watch?v=PoarX66AO5s)
* [Lesson 157 - Incorporating ADRs Into Existing Systems](https://www.youtube.com/watch?v=7qsEgEfqDDk)
* [Lesson 106 - Architecture Stories](https://www.youtube.com/watch?v=Z0HMnZyoHP0)
* [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

### Overview

* record
  * title - short noun phrase
  * status - proposed/accepted/superseded
    * superseded - when an accepted(and implemented) requirement needs to be changed due to changes, e.g. new platform etc(Lesson 141).
  * context - force at play
    * also include other options
    * TODO maybe make this the same as the design decision format described in the 'Design.md'
  * decision - response to forces with justification
  * consequences- context after decision is applied
  * meta-data[optional]
    * author
    * who approved
    * when was it approved
    * modified by whom, when
  * measurements[optional]
    * measurements for compliance - TODO how to do this
