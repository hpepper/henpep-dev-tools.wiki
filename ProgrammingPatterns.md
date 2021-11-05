# Programming Patterns

## Introduction

### References

* Nys14 - Game programming patterns


* keep variable scope as narrow as possible, to have fewer places to keep in the head, while working with the code(Nys14, 114)

### Singleton

When to use: Seemingly never?

Replacement for the Singleton:

* Requiring a single instance - (Nys14, 112)
* To provide convenient access to an instance
  * Pass it in (Nys14, 114)
  * Get it from the base class (Nys14, 114)
    * Maybe also see: ServiceLocator pattern(Nys14, 116)
  * Get it from something already global(Nys14, 116)
  * Get it from a service locator(Nys14, 117)


When the class interacts with an external system that maintains its own global state(Nys14, 99).

