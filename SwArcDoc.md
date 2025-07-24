# Software Architecture Documentation

Open issues:

* Where do I describe the installation procesS?
* How to use this document for doing threat analysis
* How to use this document for requirement traceability.

## Introduction

### Purpose

Describe the concepts of the 'Software Architecture Documentation' and how to write your own Software architecture document for a product.

#### The purpose of documenting the architecture

The goal of documenting an architecture is to write it down so that others can successfully use
it, maintain it, and build a system from(Cle02,p20)

### Scope

#### Out of scope

* How to elicit requirements.

### References

* Bas03: Software Architecture in Practice, Second Edition, ISBN: 0-321-15495-9
* Cle02: Documenting Software Architectures: Views and Beyond, ISBN: 0-201-70372-6
* Cle11: Documenting Software Architectures - Views and Beyond - Second Edition, ISBN 978-0-321-55268-6
* [Examples and templates](https://wiki.sei.cmu.edu/confluence/display/SAD)

### Vocabulary

* ABC - Architecture Business Cycle, which states: Software architecture is a result of technical, business, and social influences. Its existence in turn affects the technical, business, and social environments that subsequently influence future architectures. We call this cycle of influences, from the environment to the architecture and back to the environment, the ABC(Bas03,ch1,5).
* abstract machine - is a collection of modules that together provide a cohesive set of services that other modules can use without knowing how those services are implemented(Cle02,70), Sometimes called a 'Virtual machine'.
* __Aggregate__: is a collection of items that are gathered together to form a total quantity
* __Architecture__: the result of a set of business and technical decisions(Bas03,ch1,6).
* __Architectural cartoon__: is the graphical portion of a view's primary presentation, without supporting documentation(Cle02,p243).
  * __Cartoon__: is a preliminary sketch of the final work; it is meant to remind us that the picture, although getting most of the attention, is not the complete description but only a sketch of it.
* __Architectural mismatch__: When the components that are candidates for importation and re-use are distinct subsystems that have been built with conflicting architectural assumptions, unanticipated complications can increase the effort required to integrate their functions(Bas03,33).
* __Architectural pattern__: is a description of element and relation types together with a set of constraints on how they may be used.
  * A pattern can be thought of as a set of constraints on an architecture—on the element types and their patterns of interaction—and these constraints define a set or family of architectures that satisfy them(Bas03,24).
  * An architectural pattern is not an architecture, then, but it still conveys a useful image of the system— it imposes useful constraints on the architecture and, in turn, on the system(Bas03,25).
    * One of the most useful aspects of patterns is that they exhibit known quality attributes(Bas03,25).
    * Choosing an architectural pattern is often the architect’s first major design choice(Bas03,25).
* __Architectural style__: See Architectural pattern.
* __C&C__: component-and-connector.
* __COTS__: Commercial off the shelf.
* DSM - Dependency structure matrix(Cle11,p62).
  * a table that shows modules as the column and row headings and dependencies as the table cells.
  * The DSM is built as a square matrix (that is, a matrix with same number of rows and columns) where
    * element ij is nonzero if there is a dependency between module i and module j in the architecture.
* Element - the architecture building blocks(Cle11,p50).
* ERD - Entity-Relationship Diagram(Cle11,p62).
  * It shows data entities that require a representation in the system and their relationships.
  * These relationships can be one-to-one, one-to-many, or many-to-many.
* Feature - TODO: fix this. Something that covers the entire system.
* Module - is an implementation unit of software that provides a coherent unit of functionality(Cle02,ch1).
  * E.g: PERL Package, C++ Class, grouping of source code units etc.
* Port - Component interfaces are referred to as ports to emphasize their runtime nature and to distinguish them from the interfaces of other kinds of architectural design elements, such as classes(Cle02,p79).
* __Protocol__: describes what patterns of events or actions can take place for an interaction(Cle02,p80).
* __reference architecture__: is a reference model mapped onto software elements (that cooperatively implement the functionality defined in the reference model) and the data flows between them(Bas03,25).
  * Whereas a reference model divides the functionality, a reference architecture is the mapping of that functionality onto a system decomposition. The mapping may be, but by no means necessarily is, one to one. A software element may implement part of a function or several functions(Bas03,25).
* __Reference model__: is a division of functionality together with data flow between the pieces(Bas03,25).
  * A reference model is a standard decomposition of a known problem into parts that cooperatively solve the problem(Bas03,25).
  * E.g. Naming the standard parts of a compiler and how they work together to accomplish their collective purpose(Bas03,25).
* Relation - determine how the elements work together to accomplish the work of the system(Cle11,p50).
* __Role__: Connector interfaces(Cle02,88).
* __Software Product Lines__: software-intensive systems sharing a common, managed set of features that satisfy the specific needs of a particular market segment or mission and that are developed from a common set of core assets in a prescribed way(Bas03,32).
  * Product line architects choose an architecture that will serve all envisioned members of the product line
    * by making design decisions that apply across the family early(Bas03,32).
    * by making other decisions that apply only to individual members late(Bas03,32).
  * The architecture defines what is fixed for all members of the product line and what is variable(Bas03,32).
* __Stakeholder__: people and organizations that are interested in the construction of a software
system. E.g. The customer, the end users, the developers, the project manager(s), the maintainers, ...(Bas03,ch1,6).
* __Subsystem__: (Informally) refers to a system portion that can be usefully considered separately from the other portions(Cle02,44).
  * At a minimum, a subsystem must exhibit some coherent, useful functionality.
  * The portion of the system that can execute more or less independently and that directly supports the system's overall purpose.
  * Subsystems do not partition a system into completely separate parts, because some parts are used in more than one subsystem.
  * Can be:
    * Handed off to other teams.
    * can often be fielded and accomplish useful work before the whole system is complete.
    * Allow teams to work independent, including in testing.
* __Style__:
* __System architecture__: includes the highest-level decomposition of the system(Bas02,29).
* __Type__:
* __View__:
* __View packet__:
* __work breakdown structure of a system__: method for dividing up the labor in a large system is to assign different groups different portions of the system to construct(Bas02,29).

### Whitepaper

### Overview

TODO decsribe view packets.

The three viewtypes: "module, C&C, and allocation" represent the three perspectives that an architect must consider when designing a system(Cle02,p13):

* Module: the system as units of implementation
  * Here the elements are modules, which are units of implementation.
  * Modules represent a code-based way of considering the system.
  * They are assigned areas of functional responsibility.
  * There is less emphasis on how the resulting software manifests itself at runtime.
  * Module structures allow us to answer questions such as(Bas03, ch2, p35)
    * What is the primary functional responsibility assigned to each module?
    * What other software elements is a module allowed to use?
    * What other software does it actually use?
    * What modules are related to other modules by generalization or specialization (i.e., inheritance) relationships?
  * are for:
    * construction: can provide a blueprint for the source code and the data store(Cle11,p59).
    * analysis:
      * traceability:
        * it should be possible to determine how the functional requirements of a system are supported by module responsibilities(Cle11,p59).
        * Some functional requirements will be met by a sequence of invocations among modules. Documenting such sequences shows how the system is meeting its requirements and identifies any unaddressed requirements(Cle11,p59).
      * impact analysis: helps to predict the effect of modifying the system(Cle11,p59).
        * Module views that show dependencies among modules or layers provide a good basis for impact analysis(Cle11,p59).
        * dependency information has to be available and correct in order to create useful results(Cle11,p59).
      * Communication: can be used to explain the system’s functionality to someone not familiar with the system(Cle11,p60).
        * The various levels of granularity of the module decomposition provide a top-down presentation of the system’s responsibilities and therefore can guide the learning process(Cle11,p60).
        * if kept up to date, are very helpful, as they explain the structure of the code base to a new developer on the team(Cle11,p60).
  * Does not show runtime relations(Cle11, p63).
* C&amp;C: the system as units of runtime execution
  * Here the elements are runtime components (which are the principal units of computation) and connectors (which are the communication vehicles among components).
  * Component-and-connector structures help answer questions such as(Bas03, ch2, p36)
    * What are the major executing components and how do they interact?
    * What are the major shared data stores?
    * Which parts of the system are replicated?
    * How does data progress through the system?
    * What parts of the system can run in parallel?
    * How can the system’s structure change as it executes?
* Allocation: the mapping from software elements to environmental structures.
  * Allocation structures show the relationship between the software elements and the elements in one or more external environments in which the software is created and executed.
  * They answer questions such as(Bas03, ch2, p36)
    * What processor does each software element execute on?
    * In what files is each element stored during development, testing, and system building?
    * What is the assignment of software elements to development teams?

#### Relation between the "4+1 view" and DocArch

(Bas03,ch2, p41, l1281)

* Logical = Module view
* Process = component-and-connector
* Developement =  Allocation
* Physical = allocation

#### Stakeholders and the arc doc they might fund most useful

(Bas03, ch9, p205, l4437)

Adopted from Cle03:

Stakeholder           | M-Decomp | M-Uses | M-Layer | M-Gen  | C&C | A-Depl | A-Imp
--------------------  | -------- | ------ | ------- | ------ | --- | ------ | --------
Projet Manager        | s        | s      | s       |        |     | d      | .
Dev team              | d        | d      | d       |        | d   | s      | s
Test and Integration  |          | d      |         |        | s   | s      | s
Maintainer            | d        | d      | d       |        | d   | s      | s
Prod line app bld     |          | d      | o       |        | s   | s      | s
Customer              |          |        |         |        | s   | o      | .
End user              |          |        |         |        | s   | s      | .
Analyst               | d        | d      | d       | s      | d   |        | .
Infrastructure supp   | s        | s      | s       | s      | d   |        | .
New stakeholder       | x        | x      | x       |        | x   | x      | x
Architect             | d        | d      | d       |        | d   | d      | s

* d: detailed information
* s: some details
* o: overview information
* x: anything

### View packet template

For an more description on this please see: [template_sw_arc_doc.md]

A view packet is the smallest cohesive bundle of documentation that you would give to a stakeholder, such as a development team or a subcontractor(Cle03, ch6.p139).

* a view consists of a set of view packets that are related by sibling and parent/child relationships.
  * Documenting a view, then, becomes a matter of documenting a series of view packets(Cle02,p240).

Sections:

#### ViewTmpl: Primary presentation

Shows the elements and the relationship among those that populate the view(Bas03, ch9.4, p206, l206)
Both graphical and textual

Start with a textual description of the primary element.

* (I propose a textual introduction to what this module does)
* Seems to describe, show this module and the sub-modules(should it also show the super modules)
  * Should there be a presentation, that shows the full tree of the decompisitions?
* Graphical presentation
  * shows the elements and relationships among them that populate the portion of the view shown in this view packet.
* Textual presentaion
* State the purpose of the module.

* The primary presentation should contain the information you wish to convey about the system in the vocabulary of that view first.
  * It should certainly include the primary elements and relations but under some circumstances might not include all of them.
    * For example, you may wish to show the elements and relations that come into play during normal operation but relegate error handling or exception processing to the supporting documentation.
  * What information you include in the primary presentation may also depend on what notation you use and how conveniently it conveys various kinds of information.
  * A richer notation will tend to enable richer primary presentations. or points to an explanation of the notation used in the presentation.

### ViewTmpl: Context diagram

shows how the system or portion of the system depicted in this view packet relates to its environment.

(Bas03, ch9.4, p208, l4484).
See:[ContextModel]

```mermaid
  graph TD;
      B[Adjacent1]---|Connector|A((The Work));
      C[Adjacent2]---;
```

Create a table with a description of the Entities of the ContextDiagram

Entity      | Type      | Description | Reference
----------- | --------- | ----------- | ---------
x           | Adjacant  |                       | X
x           | TheWork   |                       | X
x           | Connector |                       | X

* Description: Short description of the Entity.
* Entity: Name of the entity.
* Reference: Link to a more detailed description of the the Entity.
* Type: Adjacent, Connector, TheWork.

#### Element catalog

Details at least those elements and relations depicted in the primary presentation, and perhaps others that are not i the primary presentation(Bas03, ch9.4, p207, l4476).

* Elements and their properties
* Relations and their properties
* Elements interfaces - boundary accross which elements interact or communicate with each other(Bas03, ch10, p241).
* Elements behavior - MSC, UseCase, State chart, etc.

#### ViewTmpl: Element catalog - Elements and their properties

This section names each element in the view packet and lists the properties of that element.

* Element properties(Cle11,p57)
  * Name(Cle11, p57)
  * Responsibility(Cle11, p57)
    * meant to encompass the kinds of features that a unit of software might provide: that is, its functionality and the knowledge it maintains(Cle11, p56).
    * Responsibilities should be described in sufficient detail to make clear to the
reader what each module does(Cle11, p58).
  * Visibility of interface(s)(Cle11, p58)
    * (TODO I assume this will capture some of the access points for the Threat analysis)
    * An interface is a boundary accross which elements interact or communicate with each other(Bas03, ch10, p241).
    * An interface constitues every interaction an element has with its environment. Though you may not document everything about it(Bas03, ch7, p170).
      * The interface documents what other developers need to know about an component in order to use the component.
    * Is this possibly what is documented at 'A template for documenting interfaces' at (Bas03, ch9, p211,l4544)
    * For Applications it would be: Config files, ENV variables, CLI parameters.
    * For Functions it would be: Parameters, global variables.
    * For Services it would be: The protocol? ports?
  * Implementation information(Cle11, p58)
    * Mapping to source code units(Cle11, p59)
    * Test information(Cle11, p59)
      * test plan
      * test cases (TODO I assume this is for tests at the architecture level, not internal module tests and unit tests)
        * TODO interoperability tests and visibli interaface tests?
      * test scaffolding(TODO what is this?)
      * test data
    * Management information - schedule and budget, how much revenue it is going to generate(Cle11, p59).
      * TODO I think this does not belong in this document, this information is fickle and short lived. You could put this in your backlog information?.
    * Implementation constraints(Cle11, p59).
      * TODO I have no idea what kind of constraints are meant by this?

* elements in a module decomposition view have the property of "responsibility" -an explanation of each module's role in the system.
* elements in a communicating-processes view have timing parameters, among other things, as properties.

#### ViewTmpl: Element catalog - Relations and their properties

Each view has specific relation type(s) that it depicts among the elements in that view.

* Module
  * View Level(Bas03, p29):
    * The is-part-of relation may have an associated visibility property that defines whether a submodule is visible outside the aggregate module.
    * The depends-on relation can have constraints assigned to specify in more detail what the dependency between two modules is.
    * The is-a relation may have an implementation property, denoting that a more specific module—the child A—inherits the implementation of the more general module—the parent B—but does not guarantee to support the parent's inteface and thereby does not provide substitutabiliity for the parent.
  * Decomposition: Visibility, the extent to which the existence of a module is known, and its facilities are available, to those modules outside its parent(Bas03, 38).
  * Uses: may have a property that describes in more detail what kind of uses one module makes of
another(Bas03, 46).
  * Uses - may have a property that describes in more detail what kind of uses one module makes of another.
  * generalization - relation can have a property that distinguishes between interface and implementation inheritance.
  * Layered - As for the module viewtype
* CnC
  * View Level(Bas03, p78):
    * Name: should suggest the nature of its interactions.
    * Type: defines the nature of interaction, the number and types of roles, and required properties.
    * Other properties: depending on the type of connector may include protocol of interaction and performance values.
  * pipe-and-filter - Same as defined by the C&C viewtype.
  * shared-data -Same as defined by the C&C viewtype and refined as follows: types of data stored, data performance-oriented properties, data distribution.
  * publish-subscribe - Same as defined by the C&C viewtype but refined as follows: which events are announced by which components and which events are subscribed to by which components, and when components are allowed to subscribe to events.
  * client-server - Same as defined by the C&C viewtype but refined by the server: the numbers and types of clients that can be attached and performance properties, such as transactions per second.
  * peer-to-peer - Same as defined by the C&C viewtype, with an emphasis on protocols of interaction and performance oriented properties. Attachments may change at runtime.
  * communicating-processes - ?
* Allocation
  * View Level(Bas03, 125)
    * Dependent on the particular style.
  * deployment - Allocated-to relation: either static or dynamic, as discussed in Section 6.4
  * install - (Cle11,198)
  * implementation - None(Bas03, 131).
  * work assignment - None(Bas03, 133).

#### ViewTmpl: Element catalog - Element interfaces section

An interface is a boundary across which elements interact or communicate with each other.

* An interface is a boundary accross which elements interact or communicate with each other(Bas03, ch10, p241).
* An interface constitues every interaction an element has with its environment. Though you may not document everything about it(Bas03, ch7, p170).
  * The interface documents what other developers need to know about an component in order to use the component.
* Is this possibly what is documented at 'A template for documenting interfaces' at (Bas03, ch9, p211,l4544)
* For Applications it would be: Config files, ENV variables, CLI parameters.
* For Functions it would be: Parameters, global variables.
* For Services it would be: The protocol? ports?

Different aspects of the interface may be captured and documented in different views. Or you may wish to document the interfaces in a single document, in which case this section consists of a pointer.

This can also be a reference to a different view where the interface is described(cle02,ch7):

   Interfaces for the elements shown in this view are specified under the corresponding elements in the module decomposition view (Volume II, Chapter 1).

documenting the interfaces of the elements shown in that view.
The characteristics of an interface depend on the viewtype of its element.
If the element is a component, the interface represents a specific point of potential interaction of a component with its environment.
If the element is a module, the interface is a definition of services.
There is a relation between these two kinds of interfaces, just as there is a relation between components and modules.

#### ViewTmpl: Element catalog - Element behavior

Some elements have complex interactions with their environment. For purposes of understanding or analysis, it is often incumbent on the architect to specify element behavior.

See also Bas03, p209-211.

* (Bas03,ch9,o209,l4507)
* Behavior can be documented either about an element or about an ensemble of elements working in concert,
* Exactly what to model will depend on the type of system being designed.
  * e.g. if it is a real-time embedded system, you will need to say a lot about timing properties and the time of events.

E.g.

* Message Sequence Charts(Bas03,209). [MessageSequenceChart]
* Statechart(Bas03,209). [StateDiagrams]
* [TimingDiagram] ?
* UseCase:
* Activity diagram: in Module-Uses style (are activity diagrams a more detailed version of use cases?)

### ViewTmpl: Variability guide

* What: Explains what can be changed/modified, like:
  * Where to deploy
  * The target CPU structure
  * scalability
  * Token to use for authentication.
  * If there are many variation points, it may be useful to have a specific view that shows just the variation points. This view would appear in the variability guide(Cle03,p161).
  * TODO refactor. Some set of decisions has not yet been made during the design process for a single system, but options have been explored(cle03,p159)
  * Modular view:
    * If your possible architectures differ logically, choose a module view to show the variation(Cle03,p161).
    * The various versions or parameterizations of modules.
  * Component and Connector:
    * If they differ in the processes they contain, choose a communicating-processes view to show the variation(Cle03,p161).
    * Constraints on replication
    * Scheduling
    * Choice of protocol
  * Allocation:
    * Conditions under which a sw element would be allocated to a particular processor.
* Purpose:
  * let implementer know what can be changed/customized and how.
  * let people shopping around for a solution know what can be changed
* Where to document:
  * the packet that makes sense, I guess it can occur in any style.
  * TODO when will it be necesarry to document the same variability in multiple packets?
* How to document:
  * element name
  * description - TODO what should this describe?
    * describing what the variability is???
  * optional or mandatory
    * TODO if it is optional what is the default "value"?
  * number of possible occurrences of the variants - TODO what is this used for????
  * the rules for choosing the option(s) listed. - TODO what does this mean?
  * binding time for variation decision, when the variation occur
    * Deployment
      * azure/aws/cloudstack/kvm/...
    * Program write time,
      * when most design decisions are frozen into code
        * including the decisions not to bind certain decisions, which are inserted into the code as points of variation to be bound at one of the later times.
    * Compile time
      * when variation points that can be understood by a compiler are bound.
      * Through macrofacilities, such as #ifdef, alternative versions of the code can be selected.
      * Parameters, often numbers, can be assigned their value.
      * Compile-time parameters are used to achieve the effect of multiple copies of the source code that differ in slight ways but without having to maintain actual copies.
    * Link time
      * when the system build environment looks around for all the files and external definitions it expects to have available at runtime.
      * Some late-binding parameters are bound at link time, especially those having to do with versions of external files—components—with which the main program expects to interact.
    * Program start-up time,
      * when programs take special actions, which may be made to vary, the first time or each time they are powered up.
      * For example, a large air traffic control system reads a massive file of adaptation data each time it starts. The data is a rich compendium of directions to the software, telling it the displays and display formats chosen by its human users, what the geography is like where it's been installed, how to divide the local sky into sectors, and a host of other tailoring information.
      * Another example; is the worm that, on finding itself infiltrated into your computer, consults your address book to see where to send itself.
    * Runtime,
      * when many decisions in modern infrastructures are bound.
      * Browsers patiently wait while their users obtain necessary plug-ins on demand;
      * middleware oversees the negotiation of compatible interfaces among components written in almost total ignorance of one another.
      * And architectures that we call dynamic change their shape and connectivity.

* Dynasism
  * TODO e.g. used for services for high and low water marks
  * An architecture can change dynamically by creating or deleting components and connectors, including replicas(Cle03,p160).
    * Components or connectors can be created or deleted either in a fine-grained (e.g., object) or a coarse-grained (e.g., client) fashion.
      * For example, when a new user enters an environment and wants new services, components to provide those services would be created. When the user leaves the environment, the components would be deleted.
  * Another way in which an architecture can change dynamically is by reallocation of resources or responsibilities(Cle03,p161).
    * Components may be moved from one processor to another to offer better performance.
    * Responsibilities may be shifted among components;
      * perhaps a backup could assume primary status in the event of a failure.
    * Other resources that affect the architecture could also be reallocated.
  * The circumstances under which resources are reallocated and the particular reallocation that will occur must be documented(Cle03,p161).

OLD DOCUMENTATION

A variability guide explaining any built-in mechanisms available for tailoring the architecture(cel11,23)

* shows how to execise any variation points that are a part of the architecture show in this view(Bas03, ch9.4, p208, l4484).
* should include documentation about each point of variation in the architecture, among which choices is to be made(Bas03,p208)
* describes what needs to be done - ranging from editing a configuration file to implementing new module - in order to choose an alternative that fulfills certain interfaces(Cle03,p160).

* must include:
  * points of variation are identified,
    * the options among which a choice is to be made.
    * rationale for choosing one option over another are given,
  * the APIs are identified for extensions.
    * In the case of documenting a framework, extension points need to be documented(Cle03,p160).
    * Each extension point is documented by an interface description of what the framework provides and the extension requires(Cle03,p160)
  * the binding time of the option
    * Some choices are made at design time, some at build time, and others at runtime.
* Where to put the variability  

* Variability in an architecture can occur because:
  * The architecture is for a family of systems, and the option taken will depend on the specifics of the particular member of the family to be constructed(cle03,p159)
  * The architecture is a framework for a collection of systems and contains explicit places where extensions to the framework can occur(cle03,p159)
* Show what's constant and what's not.
  * Each view you choose should indicate places where the architecture is the same across all possibilities and where it may vary.
* Denote when the change can take place.
  * When you document variability, indicate whether the alternatives apply at design time, at build time, at runtime or at some finer shading of one of these (such as compile time or link time).
* Document dependencies among options.
  * When variabilities or dyanamic options are linked, show that linkage.
* Use scenarios of building different types of systems as a portion of the variability guide.
  * Begin with constructing a simple system and progress to more complicated ones.
  * Scenarios should show dependencies among options.

* variation point: a place in the architecture where a specific kind of flexibility has been built in(cel11,231) .
  * are places in the architecture where specific instances of flexibility have been built in.(cel11,231)(Cle03,p160)
  * places in the architecture where a specific decision has been narrowed to several options but the option to be chosen for a particular system has been left open(Cle03,p159).
  * The flexibility is achieved by intentionally leaving specific architectural decisions open, but in a way so that they can be easily bound later, almost always by someone other than the architect.
  * Architects design variation points into an architecture to achieve variability, which is the ability quickly to achieve change in preplanned ways.
  * A variation point is the place in the architecture where variation can occur(Cle03,p159).
  * The options within a variation point are a list of alternatives.
    * Each alternative has, in turn, a list of elements impacted if that option is chosen.
  * Variation points can be represented graphically by any symbol that represents options.
    * Each option is then attached to this symbol(Cle03,p161).
* Variability: the ability to quickly achieve change in preplanned ways(cel11,231).
  * refers to the decisions that will be made by a member of the development team prior to system deployment(Cle03,p159).
* Binding time of an option(Cle03,p159) - at what point does the variability selected.
  * Possible binding times include design time, compile time, link time, or runtime;
    * if it is runtime, many options are possible.
    * Binding can be done when the program starts or restarts, when the program containing the option starts, or at any other time during execution.
  * Choosing different binding times for elements affects their properties.
    * For example, deciding to bind two components during initial load time will yield different system properties than deciding to bind these two components through a dynamic link mechanism.

* The elements affected by the option(Cle03,p159).
  * Each option will affect the existence of an element, its interface, the properties of that element, or the relations among the elements.
    * An element can exist in one option and not in another.
    * An element can exist in two options but compute different functions or have different properties.
      * For example, multiple elements may realize a particular interface.
    * Two elements can be related in one fashion in one option and in another fashion or not at all in another option.
    * The elements and relations affected by an option need to be documented.

* Some of the attributes that may be used to characterize the variation point are(cle03,p161)
  * name,

### ViewTmpl: Architecture background

Explains why the design reflected in the view came to be.
The goal of this section is to explain to someone why the design is as it is and to provide a convincing agument that it is sound(Bas03, ch9.4, p208, l4492).

TODO did I see something similar in Weiss' Req books.

Assumptions can play a crucial role in the validation of an architecture. The design that an architect produces is a function of these assumptions, and writing them down explicitly makes it vastly easier to review them for accuracy and soundness than trying to ferret them out by examining the design.

* rationale, explaining why the descisions reflected in the view were made and why alternatives were rejected(Bas03, ch9.4, p208, l4492).
* analysis results, which justify the design or explain what would have to change in the face of a modification(Bas03, ch9.4, p208, l4499).
* assumptions reflectd in the deisgn(Bas03, ch9.4, p208, l4499).
* SIPOC See: [BlastOff]
* Business events: see [BlastOff]
* Business use cases
* Business scenarios
* Problem domains for business events
* TODO maybe also the requirements?

#### ViewTmpl: Architecture background - Design rationale

The architect explains why the design decisions reflected in the view packet were made and gives a list of rejected alternatives and why they were rejected. This information will prevent future architects from pursuing dead ends in the face of required changes.

TODO I think the ADR could be used here

#### ViewTmpl: Architecture background - Result of Analysis

The architect should document the results of analyses that have been conducted, such as the results of performance or security analysis or a list of what would have to change in the face of a particular kind of system modification.

* ''Analysis results:'' The architect should document the results of analyses that have been conducted, such as
  * the results of performance analysis
  * the results of security analysis
  * a list of what would have to change in the face of a particular kind of system modification.

will vary according to the standard practices of each organization or the needs of the particular project. Information in this section is, strictly speaking, not architectural.

May include a reference to specific sections of a requirements document, to establish traceability(Bas03,p209).

#### ViewTmpl: Architecture background - Assumptions

The architect should document any assumptions he or she made when crafting the design. Assumptions are usually about either environment or need.

* Assumptions about the environment document what the architect assumes is available in the environment and what can be used by the system being designed. assumptions about the environment can pertain to the development environment: tool suites available or the skill levels of the implementation teams, for example.
  * Assumptions are also made about invariants in the environment.
  * Assumptions about need state why the design provided is sufficient for what's needed.

* ''Assumptions:'' The architect should document any assumptions he or she made when crafting the design.
  * Assumptions about the environment
    * document what the architect assumes is available in the environment and what can be used by the system being designed.
    * Assumptions are also made about invariants in the environment.
      * For example, a navigation system architect might make assumptions about the stability of the earth's geographic and/or magnetic poles.
    * Finally, assumptions about the environment can pertain to the development environment:
      * tool suites available
      * the skill levels of the implementation teams
      * ...
  * Assumptions about need
    * state why the design provided is sufficient for what's needed.
      * For example, if a navigation system's software interface provides location information in a single geographic frame of reference, the architect is assuming that it is sufficient and that alternative frames of reference are not useful.
  * Assumptions can play a crucial role in the validation of an architecture.
  * The design that an architect produces is a function of these assumptions, and writing them down explicitly makes it vastly easier to review them for accuracy and soundness than trying to ferret them out by examining the design.

### ViewTmpl: Glossary of terms

used in the views, with a brief description of each(Bas03, ch9.4, p208, l4499).

### ViewTmpl: Other information

content will vary according to the standard practices of your organization (Bas03, ch9.4, p208, l4499).

e.g.

* installation information
* test procedures
* configuration data

Will vary according to the standard practices of each organization or the needs of the particular project.

* If the view packet is maintained as a separate document, you can use this section to record document information (see Section 10.1).
* Or the architect might record references to specific sections of a requirements document to establish traceability.

Information in this section is, strictly speaking, not architectural. Nevertheless, it is convenient to record such information alongside the architecture, and this section is provided for that purpose.

### ViewTmpl: Related view packets

(Bas03, ch9.4, p207, l4476).

* Sibling view packets document different parts of the same system. These view packets form a mosaic of the whole view, as if each partial view were a photograph taken by a camera that panned and tilted across the entire view. (Cle03, ch5.p139)
* Children view packets document the same part of the system but in greater detail. These viewpackets come into focus when our hypothetical camera zooms in on a particular part of the system.(Cle03, ch5.p139)

### Where to document X

* module/component description - Module
* protocols - C&C
* Message Sequence Charts - (Cle03,ch8,p194)
  * behavior section of the relevant view

### Module styles

* Decomposition - presents the functionality of a system understanable modules that grows ever more detailed as you dive deeper.
* Uses - Show what a module requires to operate correctly.
* Generalization -
* Layered - used to describe the allowed-to-use relation in a restricted fashion between groups of modules called layers(Cle11,p65)
* Aspect - describe particular modules called aspects that are responsible for crosscutting concerns(Cle11,p65)
  * What is this?
* Data model - how the relations among data entities(Cle11,p65)
  * What is this?

#### Module Decomposition style

* Helps get an overview at any level of decomposition.
* No loops are allowed in the graph. Cannot be part of more than one module in a view.
* this style is an excellent learning and navigation tool for newcomers in the project or other people who do not necessarily have the whole functional structure of the system memorized(Cle02, 38).
* The decomposition style most often serves as the input for the work assignment view of a system, which maps parts of a software system onto the organizational units, or teams, that will be given the responsibility for implementing and testing them(Cle02, 38).
* Each module's structure should be simple enough to be understood fully

#### Module Uses style

* Enables you to understand which parent modules might be affected by changing the current module.
* This style tells developers what other modules must exist in order for their portion of the system to work correctly(Cle02,45).
* This powerful style enables incremental development and the deployment of useful subsets of full systems(Cle02,45).
* showing relationships among the code-based elements: which elements use which other elements to achieve their functions(Cle02,45).
* Useful for
  * Planning incremental development.
  * System extensions and subsets.
  * Debugging and testing.
  * Gauging the effects of specific changes.

#### Module Generalization style

#### Module Layered style

#### Module Aspect style

#### Module Data Model style

### Components and Connector styles

* client-server - components interact by requesting services of other components. The essence of this style is that communication is typically paired and initiated by the client(,99).
* Multi-tier -
* peer-to-peer - components directly interact as peers by exchanging services.
* pipe-and-filter - A filter transforms data that it receives through one or more pipes and transmits the result through one or more pipes.
* publish-subscribe - components interact via announced events.
* Service-Oriented Architecture - a collection of distributed components that provide and/or consume services.
* shared-data - The data has multiple accessors and at least one shared-data store for retaining persistent data(,94).

#### OLD CnC styles

* communicating-processes
  * the interaction of concurrently executing components through various connector mechanisms.
    * Examples of the connector mechanisms are synchronization, message passing, data exchange, start, stop, and so forth(,103).
  * The units here are processes or threads that are connected with each other by communication, synchronization, and/or exclusion operations.
  * The relation in this (and in all component- and-connector structures) is attachment, showing how the components and connectors are hooked together.
  * The process structure is important in helping to engineer a system’s execution performance and availability(Bas03,38).
* Concurrency - This component-and-connector structure allows the architect to determine opportunities for parallelism and the locations where resource contention may occur(Bas03,38).
  * The units are components and the connectors are "logical threads."(Bas03,38)
    * A logical thread is a sequence of computation that can be allocated to a separate physical thread later in the design process(Bas03,38).
    * The concurrency structure is used early in design to identify the requirements for managing the issues associated with concurrent execution.
* produce-consume(new)
  * The producing components send data to the consuming component. The consumer is not required to deal with the data immidiatly.
    * I suppose the difference to publish/subscribe, is that the connection is fixed/hardcoded from when the components are done initializing?

#### CnC client-server style

(Cle11,p162)
(Bas03,p99)

* clients - Requesters
* servers - service providers
  * which provide a set of services through one or more of their ports.
* Some components may act as both clients and servers.
* When more than one service can be requested on the same connector, a protocol specification is often used(Cle11,p162)
* the client must know the identity of a service to invoke it, and clients initiate all interaction(Cle11,p163).
* What It’s For
  * Promoting modifiability and reuse by factoring out common services(Cle11,p163)
  * Improving scalability and availability in case server replication is in place(Cle11,p163)
  * Analyzing dependability, security, and throughput(Cle11,p163)

#### CnC pipe-and-filter style

* A single filter can pass data through multiple ports. Examples of such systems are signal processing systems and systems built using UNIX pipes.* client-server - components interact by requesting services of other components. The essence of this style is that communication is typically paired and initiated by the client(,99).

#### CnC peer-to-peer style

* Peer-to-peer communication is a kind of request/reply interaction without the asymmetry found in the client-server style(,101).

#### CnC publish-subscribe style

* Components may subscribe to a set of events. It is the job of the publishs-subscribe runtime infrastructure to make sure that each published event is delivered to all subscribers of that event(,97).

#### CnC Service-Oriented Architecture style

p169

#### CnC shared-data style

* Database systems is one example of this style.
* This structure comprises components and connectors that create, store, and access persistent data.It shows how data is produced and consumed by runtime software elements, and it can be used to ensure good performance and data integrity(Bas03,38).

### Allocation styles

* Deployment - In the deployment style, software elements native to a C&C style are allocated to the hardware of the computing platform on which the software executes(Cle11, p191)
  * mapping between sw C&C and hw of the computing platform where the SW is executed(Cle11, p190)
* Install - the important properties of the SW and environmental elements affecting the allocation of the SW to configuration items(Cle11, p200)
  * Mapping between the SW components and the file system of the production environment(Cle11, p190).
* work assignment -
  * mapping between SW modules and the work units tasked with the development of those modules(Cle11, p190).
* other allocations -

#### Allocation Deployment style

* Resource requirements and consumption of components(Cle11,p194)
  * SW component properties
    * CPU requirements?
    * Memory requirements
    * bandwith requirements
    * storage requirements
    * timing requirements - how fast must a reply be provided
    * availability -
    * Mirgration trigger?
  * Environmental elements properties
    * CPU properties
    * Memory properties
    * Storage unit capacities
    * Bandwidth
    * Fault tolerance.

* What it is for
  * useful for analyzing performance, availability, reliability, and security(Cle11, p194).
  * used by
    * testers
    * cost estimation(Cle11, p194)

#### Allocation Install style

* how a configuration management system deals with histories and branches is a configuration item property(Cle11, p200)
* a specific version of the Java runtime environment to use might be a required property of a software component(Cle11, p200)

* An install view might be designed to make extensive use of variation points, because installation requirements will likely be different on different platforms(Cle11, p200).

Purpose: to help devs, deployers and operators:

* TODO is this a mix of multiple views in one view, but specifically about how the component(in this view) is installed.
* TODO this view does not described how to install the component, but it does reference the installation documentation.

* TODO
  * These files need to be organized so as to retain control over and maintain
the integrity of the system build and package process,
    * as well as to help deployers and operators locate and manipulate the
files when necessary.
  * Configuration management techniques, build tools, and installation tools usually help to get this job done.
    * But an architecture description shows how the installed system is organized as a structure of files and folders, and describing how software elements map to that structure is important to assist developers, deployers, and operators(Cle11 , 198).
  * The install style helps describe what specific files should be used and how they should be configured and packaged to produce different versions of the system(Cle11, 198)

* Create build-and-deploy procedures(Cle11, p200)
  * what sources are required
    * TODO both image and source repositories.
  * what package to create
  * TODO pipelines/scripts used for generating the packages
    * are the scripts pipepile properties of components?
  * TODO what security is required for doing the installation.
  * what configuration files to include
  * TODO is the target system part of this or the deployment style?
  * TODO does this also include the external library and packages?
* id location of files, log, configuration and binaries(Cle11, p200).
* how to package a specific version of a sw prod line(Cle11, p200)
* Update and configure files of multiple installed versions of the same system(Cle11, p200)
* Identify the purpose or contents of a missing or damaged file, which is causing a problem in production(Cle11, p200)
* Design and implement an "automatic updates" feature(Cle11, p200)

* how a configuration management system deals with histories and branches is a configuration item property(Cle11, p200)
* a specific version of the Java runtime environment to use might be a required property of a software component(Cle11, p200)

* An install view might be designed to make extensive use of variation points, because installation requirements will likely be different on different platforms(Cle11, p200).

* Overview
  * The install style describes the mapping of components in the software architecture to a file system in the production environment.
* Elements
  * Software element: a C&C component.
    * Required properties of a software element, if any, usually include requirements on the production environments, such as a requirement to support Java or a database, or specific permissions on the file system.
  * Environmental element:
    * a configuration item, such as a file or a folder. Provided properties of an environmental element include indications of the characteristics provided by the production environments.
* Relations
  * Allocated-to
    * A component is allocated to a configuration item.
  * Containment.
    * One configuration item is contained in another.
* Constraints
  * Files and folders are organized in a tree structure, following an is-contained-in
relation.
