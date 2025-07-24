# Software Architechture Documentation

## Introduction

### Purpose

### Scope

### Vocabulary

### References

### Document roadmap

### Product/System overview

### Description of the view template

Each view is presented as a number of related view packets.
A view packet is a small, relatively self-contained bundle of information about the system or a particular part of the system, rendered in the language-element and relation types-of the view to which it belongs.

Two view packets are related to each other as either

* parent/child - because one shows a refinement of the information in the other
* siblings - because both are children of another view packet.

Each view packet has the following subsections:

#### Description of the Primary presentation section

that shows the elements and their relationships that populate the view packet.
The primary presentation contains the information important to convey about the system, in the vocabulary of
that view, first.
It includes the primary elements and relations of the view packet, but under some circumstances might not include all of them.
For example, the primary presentation may show the elements and relations that come into play during normal operation, relegating error handling or exception processing to the supporting documentation.
The primary presentation is usually graphical. If so, the presentation will include a key that explains the meaning of every symbol used.
The first part of the key identifies the notation: If a defined notation is being used, the key will name it and cite the document that defines it or defines the version of it being used. If the notation is informal, the key will say so and
proceed to define the symbology and the meaning, if any, of colors, position, or other informationcarrying aspects of the diagram.

#### ViewNTag: Description of the Context diagram

showing how the system depicted in the view packet relates to its environment.

#### Description of the Element catalog

detailing at least those elements depicted in the primary presentation and others that were omitted from the primary presentation.
Specific parts of the catalog include

#### ViewNTag: Element catalog - Elements and their properties

This section names each element in the view packet and lists the properties of that element.
For example, elements in a module decomposition view have the property of "responsibility," an explanation of each module’s role in the system, and elements in a communicating-process view have timing parameters, among other things, as properties.

#### Description of the Relations and their properties

Each view has a specific type of relation that it depicts among the elements in that view.
However, if the primary presentation does not show all the relations or if there are exceptions to what is depicted in the primary presentation, this section will record that information.

#### Description of the Element interface

An interface is a boundary across which elements interact or communicate with each other.
This section is where element interfaces are documented.

#### Description of the Element behavior

Some elements have complex interactions with their environment and for purposes of understanding or analysis, the element’s behavior is documented.
The behavior of elements is specified in component-and-connector views in (TODO C Provide the actual references here:)Volume II, Chapters 5, 6, and 7.

#### Description of the Variability guide

showing how to exercise any variation points that are a part of the architecture shown in this view packet.

#### Description of the Architecture background

explaining why the design reflected in the view packet came to be.
The goal of this section is to explain why the design is as it is and to provide a convincing argument that it is sound.
Architecture background includes TODO finish this

#### Description of the Design rationale

This explains why the design decisions reflected in the view packet were made and gives a list
of rejected alternatives and why they were rejected. This will prevent future architects from pursuing dead ends in
the face of required changes.

#### Description of the Analysis results

This documents the results of analyses that have been conducted, such as the results of
performance or security analyses, or a list of what would have to change in the face of a particular kind of system
modification.

#### Description of the Assumptions

This documents any assumptions the architect made when crafting the design.
Assumptions are generally about either environment or need.
Environmental assumptions document what the architect assumes is available in the environment that can be used
by the system being designed. They also include assumptions about invariants in the environment.
For example, a navigation system architect might make assumptions about the stability of Earth’s geographic
and/or magnetic poles.
Finally, assumptions about the environment may be about the development environment: tool suites available or
the skill levels of the implementation teams, for example.
Assumptions about need state why the design provided is sufficient for what’s needed.
For example, if a navigation system’s software interface provides location information in a single geographic frame of reference, the architect is assuming that is sufficient, and that alternative frames of reference are not useful.

#### Description of the Other information

This section includes nonarchitectural and organization-specific information. will usually include management or configuration control information, change histories, bibliographic references or lists of useful companion documents, mapping to requirements, and the like.

#### Description of the Related view packets

This section will name other view packets that are related to the one being described in a parent/child or sibling capacity.

### UML notation used in this document

TODO C Also include a description of the UML used in this document.

### Mapping between views

This section establishes the relationship between corresponding elements and structures that appear in different views
in part (TODO V Provide reference to the correct part).
Not all pairwise view combinations have a mapping in this section, and not every element is mapped.
The emphasis is on mappings that provide useful insights.
The following table summarizes the mappings in this chapter.
The table cells tell which section contains a mapping between the corresponding views on the cell’s row and column header.

### Rationale, Background, and Design Constraints

The following records those contextual and requirements aspects that were the primary motivators behind the major architectural decisions.
There were, of course, a large number of specific requirements that had to be satisfied, but these are the major ones that had profound architectural influence.

#### Why the architecture is the way it is

#### Business context

#### SIPOC

#### Key data management features

#### Key data ingest features

#### Key data processing features

#### Key user interface features

## Overview

Background
TODO V Write the background subsection on the PRODUCT

### Broad requirements

### What will not be done

TBD

### Deploying the product

#### Prototype deployment

#### Production deployment

#### Planned upgrades

#### Intended operational life

### System level context diagram

### Physical entities

### FAQ

## Directory

The directory is an index of all the elements, relations, and properties that appear in any of the views.
This index is intended to help a reader find all places where a particular kind of element, relation, or property is used.

## Module decomposition style

### Module Decomposition view packet 1.1.y: X

TODO state the purpose of the element

#### 1.1.y: Primary presentation

```mermaid
  graph LR;
      A[ALPHA]-->BRAVO;
      A-->CHARLIE;
      A-->DELTA;
```

* ALPHA
  * BRAVO - For handling xxx

#### 1.1.y: Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 1.1.y: Element catalog - Elements and their properties

* ELEMENT_NAME
  * Name
  * Responsibility:
  * Visibility of interfaces:

#### 1.1.y: Element catalog - Relations and their properties

#### 1.1.y: Element catalog - Element interfaces section

#### 1.1.y: Element catalog - Element behavior

#### 1.1.y: Variability guide

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 1.1.y: Architecture background - Design rationale

* Status : proposed/accepted/superseded
* Desciption:
* Reasoning:
* consequences:

| Option | Eval1 | Eval2 | Eval3 | Eval4 | Eval5 | Eval6 |
| ------ | ----- | ----- | ----- | ----- | ----- | ----- |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |

* Option-X:
  * description

#### 1.1.y: Architecture background - Result of Analysis

#### 1.1.y: Architecture background - Assumptions

#### 1.1.y: Glossary of terms

#### 1.1.y: Other information

#### 1.1.y: Rationale

#### 1.1.y: Related views

* Parent:
* Siblings:
* Children:

## Module uses style

### Module Uses view packet 1.2.y: Z

TODO state the purpose of the element

#### 1.2.y: Primary presentation

```mermaid
  graph LR;
      A[ALPHA]-->BRAVO;
      A-->CHARLIE;
      A-->DELTA;
```

* ALPHA
  * BRAVO - uses for xxx

#### 1.2.y: Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 1.2.y: Element catalog - Elements and their properties

* ELEMENT_NAME
  * Name
  * Responsibility:
  * Visibility of interfaces:

#### 1.2.y: Element catalog - Relations and their properties

#### 1.2.y: Element catalog - Element interfaces section

#### 1.2.y: Element catalog - Element behavior

#### 1.2.y: Variability guide

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 1.2.y: Architecture background - Design rationale

* Status : proposed/accepted/superseded
* Desciption:
* Reasoning:
* consequences:

| Option | Eval1 | Eval2 | Eval3 | Eval4 | Eval5 | Eval6 |
| ------ | ----- | ----- | ----- | ----- | ----- | ----- |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |

* Option-X:
  * description

#### 1.2.y: Architecture background - Result of Analysis

#### 1.2.y: Architecture background - Assumptions

#### 1.2.y: Glossary of terms

#### 1.2.y: Other information

#### 1.2.y: Rationale

#### 1.2.y: Related views

* Parent:
* Siblings:
* Children:

## Module Generalization style

### Module Generalization view packet 1.3.y: Z

## Module Layered style

### Module Layered view packet 1.4.y: Z

## Module Aspect style

### Module Aspect view packet 1.5.y: Z

## Module Data model style

### Module GeneraData modellization view packet 1.6.y: Z

## C&C client-server style

### C&C client-server view packet 2.1.y: Z

TODO state the purpose of the element

#### 2.1.y: Primary presentation

```mermaid
  graph LR;
      GameClient---|json|EdgeConnector;
      EdgeConnector---|json|SessionManager;
```

* TODO on this level is it the protocol or the content being shown?
  * I think the content and then the protocol in the context diagram

TODO textual presentation

#### 2.1.y: Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 2.1.y: Element catalog - Elements and their properties

* ELEMENT_NAME
  * Name
  * Responsibility:
  * Visibility of interfaces:

#### 2.1.y: Element catalog - Element interfaces section

#### 2.1.y: Element catalog - Element behavior

#### 2.1.y: Variability guide

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 2.1.y: Architecture background - Design rationale

* Status : proposed/accepted/superseded
* Desciption:
* Reasoning:
* consequences:

| Option | Eval1 | Eval2 | Eval3 | Eval4 | Eval5 | Eval6 |
| ------ | ----- | ----- | ----- | ----- | ----- | ----- |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |

* Option-X:
  * description

#### 2.1.y: Architecture background - Result of Analysis

#### 2.1.y: Architecture background - Assumptions

#### 2.1.y: Glossary of terms

#### 2.1.y: Other information

#### 2.1.y: Rationale

#### 2.1.y: Related views

* Parent:
* Siblings:
* Children:

## C&C pipe-and-filter style

### C&C pipe-and-filter view packet 2.2.y: Z

## C&C peer-to-peer style

### C&C peer-to-peer view packet 2.3.y: Z

## C&C service-oriented-architecture style

### C&C service-oriented-architecture 2.4.y: Z

## C&C publish-subscribe style

### C&C publish-subscribe 2.5.y: Z

#### 2.5.y: Primary presentation

```mermaid
  graph LR;
      GameClient---|json|EdgeConnector;
      EdgeConnector---|json|SessionManager;
```

* TODO on this level is it the protocol or the content being shown?
  * I think the content and then the protocol in the context diagram

TODO textual presentation

#### 2.5.y: Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 2.5.y: Element catalog - Elements and their properties

* ELEMENT_NAME
  * Name
  * Responsibility:
  * Visibility of interfaces:

#### 2.5.y: Element catalog - Element interfaces section

#### 2.5.y: Element catalog - Element behavior

#### 2.5.y: Variability guide

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 2.5.y: Architecture background - Design rationale

* Status : proposed/accepted/superseded
* Desciption:
* Reasoning:
* consequences:

| Option | Eval1 | Eval2 | Eval3 | Eval4 | Eval5 | Eval6 |
| ------ | ----- | ----- | ----- | ----- | ----- | ----- |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |
|        |       |       |       |       |       |       |

* Option-X:
  * description

#### 2.5.y: Architecture background - Result of Analysis

#### 2.5.y: Architecture background - Assumptions

#### 2.5.y: Glossary of terms

#### 2.5.y: Other information

#### 2.5.y: Rationale

#### 2.5.y: Related views

* Parent:
* Siblings:
* Children:

## C&C shared-data style

### C&C shared-data view packet 2.6.y: Z

## C&C multi-tier style

### C&C multi-tier view packet 2.7.y: Z

## Allocation Deployment style

### Allocation Deployment view packet 3.1.y: Z

#### View 3.1.y: Primary presentation

```mermaid
graph TB
  subgraph VM1 [Game VM]
    CS2[CS2 server]
    Filebeat
  end

  subgraph VM2 [Statistics VM]
    HAProxy
    subgraph Docker
      Logstash
      Elasticsearch
      Kibana
      Statistics2web
      WebServer
    end
  end
```

* Azure - resource group
  * public IP
  * network security group
  * Game VM
    * CS2
    * filebeat
  * Statistics VM
    * logstash
    * elasticsearch
    * statistic_gen_py
    * web_server

#### 3.1.y: Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 3.1.y: Element catalog - Elements and their properties

* SW_component_ELEMENT_NAME
  * CPU requirements?
  * Memory requirements
  * bandwith requirements
  * timing requirements
  * availability
* ENVIRONMENTAL_ELEMENT_NAME
  * CPU properties
  * Memory properties
  * Storage unit capacities
  * Bandwidth
  * Fault tolerance

#### 3.1.y: Element catalog - Relations and their properties

#### 3.1.y: Element catalog - Element behavior

TODO is this where the scale-up/down requirements are written or are those requirements written in the module section.
I think the 3.1 section is for DevOps/Ops, the scaling indicators should be in the module section, the how to do it should be here?

#### 3.1.y: Variability guide

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 3.1.y: Architecture background - Design rationale

To ensure the CS2 server aren't randomly slowed doen the ELK stack is allocated on a VM of its own.

This way it seems easier to troubleshoot any CS2 server lag.

#### 3.1.y: Architecture background - Result of Analysis

#### 3.1.y: Architecture background - Assumptions

#### 3.1.y: Glossary of terms

#### 3.1.y: Other information

#### 3.1.y: Rationale

#### 3.1.y: Related views

* Parent:
* Siblings:
* Children:

## Allocation Install style

### Allocation Install view packet 3.2.y: Z

#### View 3.2.y: Primary presentation

// Show what installation elements talk to each other

```mermaid
graph LR
    G[source repository]--->|clone|I[Install machine]
    I--->|terraform|P[IaaS]
    P--->|terraform|V[VMs]
    G--->|clone|V
    V--->|ansible|A[applications]
```

* Azure - resource group

#### 3.2.y: Context diagram

```mermaid
  graph TD;
      B[github]---A((CS2 product));
      C[IAAS]---A;
```

TODO describe how to install the 'install machine': terraform, az or ssh etc

| Entity      | Type      | Description | Reference |
| ----------- | --------- | ----------- | --------- |
|        |             |                       |                     |
|        |             |                       |                     |
|        |             |                       |                     |

#### 3.2.y: Element catalog - Elements and their properties

#### 3.2.y: Element catalog - Relations and their properties

#### 3.2.y: Element catalog - Element behavior

// Shows the steps taken to do the installation

#### 3.2.y: Variability guide

// what variability exists at install time
// TODO e.g. the steam token, can be provided during installation, should it be defined here or at the server component module

* ELEMENT_NAME
  * Description: ?
  * Optional/Mandatory
    * (default_value_if_optional)
  * Binding time for variation decision: Deployment, Program write time, Compile time, Link time, Program start-up time, Runtime
  * When to use:
  * Downside:
  * Relevant files:
  * Affected components:

#### 3.2.y: Architecture background - Design rationale

#### 3.2.y: Architecture background - Result of Analysis

#### 3.2.y: Architecture background - Assumptions

#### 3.2.y: Glossary of terms

#### 3.2.y: Other information

#### 3.2.y: Rationale

#### 3.2.y: Related views

* Parent:
* Siblings:
* Children:

## Allocation work assignment style

### Allocation work view packet 3.3.y: Z

## Allocation other style

### Allocation other view packet 3.4.y: Z
