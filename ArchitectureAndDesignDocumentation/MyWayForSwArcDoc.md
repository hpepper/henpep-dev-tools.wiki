# My way for Sotfware Architecture Documentation

## Introduction

### Purpose

Describe the way I approch the creation/writing of the Sotfware Architecture Documentation.

### References

* Cle11: Documenting Software Architectures - Views and Beyond - Second Edition, ISBN 978-0-321-55268-6

### Overview

* Create the document from the template.
* Start with the Module Decomposition module and describe the whole product in there.
* From there go where it makes sense to you
  * Usually for me, I do Module use for the next view packet,
  * The more module decomposition, possibly start on the CnC.

## Process

* Initially put all the relevant data into the viewpacket, then later you might want to go into more details by creating a child view packet and then move the detail information into the child view.
  * This is probably guided by when the information becomes too dense in the current packet.

## Documentation princips

* Rule 1: Write Documentation from the Reader’s Point of View(Cle11, p36)
  * Introduce only one new subject per paragraphs/line?
  * Introduce the information right before the reader needs it?
  * Find out who your readers are, what they know, and what they expect of the document(Cle11, p37).
  * Avoid unnecessary insider jargon(Cle11, p37).
  * Avoid overuse of acronyms. Resist using an acronym when the spelled-out phrase is short or it appears only a few times(Cle11, p37).
* Rule 2: Avoid Unnecessary Repetition(Cle11, p37)
  * However, at times the cost to the reader of not repeating information in the other places where it’s needed is high. Readers don’t like to flip pages or click hyperlinks unnecessarily(Cle11, p38).
* Rule 3: Avoid Ambiguity(Cle11, p40)
  * Ambiguity occurs when documentation can be interpreted in more than one way and at least one of those ways is incorrect(Cle11, p40).
    * It is far better to be explicit and wrong than to be vague.
      * —Frederick Brooks, Jr. (1995, p. 259)
  * A well-defined notation with precise semantics goes a long way toward eliminating whole classes of linguistic ambiguity from a document(Cle11, p40).
* Rule 3a: Explain Your Notation(Cle11, p40)
  * The ubiquitous box-and-line diagrams that people always draw on whiteboards are one of the greatest sources of ambiguity in architecture documentation(Cle11, p40).
  * Make it as easy as possible for your reader to determine the meaning of the notation(Cle11, p41).
* Rule 4: Use a Standard Organization(Cle11, p43)
  * Establish a standard, planned organization scheme, make your documents adhere to it, and ensure that readers know about it(Cle11, p43).
  * Organize documentation for ease of reference. Software documentation may be read from cover to cover at most once, probably never(Cle11, p43).
  * Don’t leave any section blank; mark as "TBD" what you don’t yet know or "NA" what you know is not applicable(Cle11, p44).
* Rule 5: Record Rationale(Cle11, p44)
  * For the most important decisions, you should record why you made them the way you did(Cle11, p44).
  * You should also record the important or most likely alternatives you rejected and state why(Cle11, p44).
    * Later, when those decisions come under scrutiny or pressure to change, you will find yourself revisiting the same arguments and wondering why you didn’t take another path.
    * Recording your rationale will save you enormous time in the long run, although it requires discipline to record your rationale in the heat of the moment(Cle11, p44).
* Rule 6: Keep Documentation Current but Not Too Current(Cle11, p44)
* Rule 7: Review Documentation for Fitness of Purpose(Cle11, p45)
