# Design patterns

009_design_patterns.mp4

Design patterns good and bad:

* good
  * vocabulary
  * design guide
* bad
  * not an implementation guide
  * not a panacea
  * religion
  * Dont let it impede your creativity


The usefulness of patterns really comes to fruition when you combine them.

* Strategy - Define a family of algorithms, encapsulate each one and make then interchangeable
  * Strategy allows the algorithm to vary independently from clients that use it.
* Command - Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations
  * For when your language does not have higher order functions(provide functions as a parameter to other functions)