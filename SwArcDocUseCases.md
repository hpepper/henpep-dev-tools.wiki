# Use cases

## Introduction

### Purpose

### References

* Wid03 - Managing Software Requirements: A Use Case Approach, Second Edition By Don Widrig, Dean Leffingwell
* coc98 - [Basic use case template](https://www.cs.helsinki.fi/u/mluukkai/ohmas09/usecase.pdf)
* iet24 - [Use Case Assumption vs Pre-Condition](https://argondigital.com/blog/product-management/use-case-assumption-vs-pre-condition/)

### Vocabulary

## Use case

### Use case Textual representation

* Name:
* Related requirements:
* Preconditions:
* Goal in context:
* Successful end conditions:
* Failed end conditions:
* Primary Actor(s):
* Secondary Actor(s):
* Trigger:
* Includes:
* Frequency of use:
* Main flow:
  * 1
  * 2
  * ...
* Exceptions:
* Priority:
* Business rules:
* Special requirements:
* Assumptions:
* Notes and issues:

* Description
  * Assumptions: These are things you already know about the site or platform where you're writing the use case. An assumption could be the site map, current update levels or known customer activities(iet24).
  * Business rules:
  * Exceptions: , each refering to the step of the main flow(coc98).
    * (step altered)(condition) : (action or sub.use case)
  * Failed end conditions: the state of the world if goal abandoned(coc98).
  * Frequency of use: how often it is expected to happen(coc98).
  * Goal in context: The purpose of the use case should be described in one or two sentences(coc98).
  * Includes: List of use cases that this use-case includes in its flows.
    * a directed relationship between two use cases which is used to show that behavior of the included use case (the addition) is inserted into the behavior of the including (the base) use case[UML Use Case Include](https://www.uml-diagrams.org/use-case-include.html).
  * Main flow: put here the steps of the scenario from trigger to goal delivery, and any cleanup after(coc98).
    * (step #) (action description)
    * ...
  * Name: Unique name, can be a few words in length(coc98).
  * Notes and issues:
  * Preconditions: what we expect is already the state of the world(coc98).
  * Primary Actor(s): a role name for the primary actor, or description(coc98).
  * Priority: how critical to your system / organization(coc98).
  * Related requirements:
  * Secondary Actor(s):
  * Special requirements:
  * Successful end conditions: the state of the world upon successful completion(coc98).
  * Trigger: the action upon the system that starts the use case, may be time even(coc98).
  
### Use case Graphical representation

### Checklist for use-cases

* Is the use case a stand-alone, discrete task?
* Is the goal, or measurable value, of the use case clear?
* Is it clear which actor or actors benefit from the use case?
* Is the use case written at the essential level, free of unnecessary design and implementation details?
* Are all anticipated alternative courses documented?
* Are all known exception conditions documented?
* Are there any common action sequences that could be split into separate use cases?
* Are the steps for each course clearly written, unambiguous, and complete?
* Is each actor and step in the use case pertinent to performing that task?
* Is each alternative course defined in the use case feasible and verifiable?
* Do the preconditions and postconditions properly frame the use case?

