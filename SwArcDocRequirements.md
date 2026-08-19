# Requirements

## Introduction

### Purpose

Open question: this section has never been filled in. Decide who reads this
document and what it should help them do before extending it further.

### Vocabulary

- Derived: A child requirement that decomposes its parent, usually because each child is allocated to a different entity (Mu06, 54).
- Description: A plain-language explanation of what the product does for the user.
  - Example: "The product shall make it easy for a buyer to find his chosen music."
- DFD: Data Flow Diagram.
- ERD: Entity-Relationship Diagram.
- Fit criterion: An acceptance criterion (Rob06, c10, p28). Rob06's term for the formal requirement text.
  - Example: "The average music buyer shall be able to locate any piece of music within six seconds, using no more than three actions."
- FIP: Feature Implementation Proposal.
- Non-functional requirement: A constraint or quality goal.
- Orphaned: A requirement whose parent was deleted. Resolve it by deleting it, reparenting it, or reclassifying it as Secondary.
- PAORE: Package-Oriented Requirements Elicitation
- Primary: An external requirement with contractual value or weight.
  - Open question: can it occur at any level? Rob06 (c9, p5) suggests the picture is more nuanced than a flat yes.
- Rationale: The reason a requirement matters, why it's needed and how it contributes to the product's purpose (Rob06, c10, p28).
  - Example: "Music buyers are used to convenience and will not tolerate slow or awkward searches for their chosen tracks."
- Secondary: A requirement with no parent that isn't an external requirement, not voice-of-customer.
  - Secondary requirements usually originate from design constraints, from considerations unknown to the layer above, or because a Primary requirement is missing. They carry no contractual value (Bec00). When a requirement is Secondary, check whether there's still a business reason to keep it.
- SOW: Statement of Work.
- STD: State-Transition Diagram.
- SyRS: System Requirements Specification.
- User requirements: The tasks users need to accomplish with the system, plus their expectations for performance, usability, and other quality attributes.
- WBS: Work Breakdown Structure. Open question: expand this with the WBS process this team actually uses.

### Requirement class vs. type

TODO unresolved: what's the difference between a requirement class and a requirement type? 
This document uses "type" for pattern identification, see "Requirement type and pattern type" below.
Is "Business," "Non-functional," and so on then an example of a class? This needs a decision before the two words are used interchangeably elsewhere in this document.

### Well-defined vs. open-ended problems

- A well-defined problem is a set of criteria against which any proposed solution either definitely solves the problem or definitely fails to, along with the information needed to solve it, such as which materials are available (Kov99, 28).
- An open-ended problem is a situation where some improvement seems possible, but no definite criteria exist yet for measuring the improvement. Discovering good criteria is itself part of the problem (Kov99, 28).

### References

- Bec00: Kent Beck, _Extreme Programming Explained_, 2000. Open question:
  add the full citation details; only the key is recorded today.
- Dav93: TODO add full citation details.
- IEEE Std 1233-1998, _IEEE Guide for Developing System Requirements
  Specifications_, ISBN 0-7381-0337-3. Cited here as `Iee98`. This standard
  was replaced by ISO/IEC/IEEE 29148:2011. Some older notes in this
  document cited the same standard as `IEEE1223`; that key has been
  normalized to `Iee98` throughout.
- Iee04: TODO add full citation details (SWEBOK-style source,
  cited as `Iee04, p2-x`).
- Kat02: TODO add full citation details.
- Kot00: TODO add full citation details.
- Kov99: TODO add full citation details.
- Mu06: _Requirements Management Fundamentals_, CICI3131.
- Rob06: TODO add full citation details. Cited heavily throughout
  as `Rob06, cX, pY` but never added to this list.
- Rob99: TODO add full citation details.
- Rum91: TODO add full citation details.
- The97: TODO add full citation details.
- Wid03: Don Widrig and Dean Leffingwell, _Managing Software Requirements: A
  Use Case Approach_, Second Edition.
- Wie03: Karl E. Wiegers, _More About Software Requirements_. A third
  edition exists (2013). Some older notes in this document cited the same
  book as `Wei03`; that key has been normalized to `Wie03` throughout.
- Wit07: TODO add full citation details.

## Requirement types and classification

### Primary, Secondary, Derived, and Orphaned requirements

See the Vocabulary definitions above for Primary, Secondary, Derived, and
Orphaned.

### Capabilities, conditions, and constraints

A well-formed requirement is a statement of system functionality (a capability) that can be validated, that a system must exhibit to solve a customer problem or achieve a customer objective, and that's qualified by measurable conditions and bounded by constraints (IEEE1223 origin, normalized to Iee98, p17).

- Capability: The fundamental requirement, the feature or function the customer needs or wants.
  - State it as what the system should do, in a way that's solution-independent (Iee98, p17).
- Condition: An attribute of a capability that may limit the options open to a designer.
  - Identify conditions as attributes of capabilities, not as primary capabilities, so the requirement stays about the need rather than imposing unnecessary bounds on the solution space (Iee98, p17).
- Constraint: A requirement imposed on the solution by circumstance, force, or compulsion.
  - Constraints limit the designer's options absolutely, by imposing immovable boundaries (Iee98, p18).
  - A constraint may stand alone, or bound an individual capability.
  - Example of a non-functional constraint: the system must be painted a particular shade of blue solely for decorative purposes (Iee98, p17).

Worked example (Iee98, p17): "Move people from New York to California at a maximum speed of 5300 km/hr."

- Capability: Move people between Los Angeles and New York.
- Condition: Cruising speed of 2500 km/hr.
- Constraint: Maximum speed of 5300 km/hr.

### Functional, non-functional, and process requirements

- Software requirement: A property a system must exhibit to solve some real-world problem (Kot00).
  - It must be verifiable, both software requirements staff and quality staff need to confirm it can be verified within the available resource constraints (Iee04, p2-1).
- Product parameter: A requirement on the software to be developed(Iee04, p2-2).
- Process parameter: A constraint on how the software is developed, for example a mandated implementation language, or use of a particularly rigorous analysis technique to reduce faults that could hurt reliability(Iee04, p2-2).
- Functional requirement: Describes a function the software must execute.
- Non-functional requirement: Constrains the solution. Covers performance, maintainability, safety, and reliability requirements.
- Emergent property: A requirement that no single component can satisfy on its own; it depends on how all the software components interoperate.
  Example: the throughput requirement for a call center (Iee04, p2-3).
- System requirement: The requirement for the system as a whole, the "black-box" description of what the system should do in terms of its interactions with its external environment.
- Software requirement (derived): In a system with software components, software requirements derive from system requirements.
- User requirement: A requirement of the system's customers or end users, a subset of the system requirements.

### Requirement type and pattern type

Sort order below is alphabetical by `Type`. Open question: does `Type` reflect the requirement's Why, What, or How? The working assumption in this document is Why, though using a pattern to write the requirement may need the What instead.

| Type | Pattern type | Description |
| --- | --- | --- |
| Accessibility | Accessibility | E.g., different navigation paths for novice and experienced users. |
|  | Approval |  |
| Availability | Availability | E.g., expected hours of operation. |
|  | Authentication, User |  |
|  | Authorization, Configurable |  |
|  | Authorization, Specific |  |
|  | Authorizations, User |  |
|  | Calculation |  |
|  | Capacity, Dynamic |  |
|  | Capacity, Static |  |
|  | Chronicle |  |
| Compatibility to existing systems |  | E.g., uses the analog telephone system as the default mode. |
|  | Configuration |  |
| Conversion |  | E.g., accepts data produced by older versions of the system. |
| Documentation | Documentation | E.g., an online help facility. |
|  | Data Archiving |  |
|  | Data Longevity |  |
|  | Data Type |  |
| Environmental conditions |  | E.g., dust levels that must be tolerated. |
| Ergonomic |  | E.g., use of particular colors to reduce eye strain. |
| External interfaces | Inter-System Interface | E.g., RS232, an FTP port. |
| External interfaces | Inter-System Interaction | The protocols, hardware and software. |
| Facility requirements |  | E.g., use of domestic electrical current. Related to "Environmental conditions." Open question: does this cover water and cooling connections too? |
| Growth capacity | Extendability | E.g., support for an additional number of users. |
|  | ID |  |
|  | Information Storage Infrastructure | Open question: why "Information" and not "Data"? |
| Input |  | E.g., receive EDI data. |
|  | Inquiry |  |
| Installation | Installability | E.g., ability to put a new system into service. |
|  | Living Entity |  |
| Maintainability |  | E.g., ease with which components can be replaced. |
|  | Multi-Lingual |  |
|  | Multiness |  |
| Output |  | E.g., export a particular format. |
| Performance |  | E.g., response time. |
| Policy and regulatory |  | E.g., environmental protection agency policies. |
| Quality provisions |  | E.g., minimum required calibration intervals. |
|  | Refer-to-Requirements |  |
|  | Registration, User |  |
| Reliability |  | E.g., mean time to failure. |
|  | Report |  |
|  | Reporting Infrastructure |  |
|  | Response Time |  |
| Safety |  | E.g., below specified limits for electromagnetic radiation. |
| Security |  | E.g., limits to physical, functional, or data access, by authorized or unauthorized users. |
| Standards and technical policies | Comply-with-Standard | Includes laws (tax, privacy, disability access), government regulations, industry-specific regulations and codes of conduct, company standards, and quality standards. |
| Standards and technical policies | Technology | Specifies technology that must (or must not) be used to build or run the system, or that the system must interact with or be compatible with. |
|  | Throughput |  |
|  | Transaction |  |
| Testing |  |  |
| Training |  | E.g., includes tutorials or computer-based training. |
| Transportability |  | E.g., weight limits for portability. |
|  | Unparochialness | Sounds like a special case of Adaptability. Open question: should this instead be called "Universalism"? |
|  | User Interface Infrastructure | A coherent set of components that together let a user interact with the system, excluding anything built for a specific system, general underlying software such as an operating system, and hardware (Wit07, p163). |

## Writing a requirement

### Requirement statement format

- `<WHO> shall <WHAT> <WHERE> <WHEN> <CONSTRAINTS>`
- `<CONSTRAINT>, <WHO> has the ability to <WHAT>`

| Field | Meaning |
| --- | --- |
| CONSTRAINT | Process point, validation. |
| WHAT | Predicate, action, result. |
| WHEN | Process point, speed. |
| WHERE | Process point, item location. |
| WHO | Everyone, group, subject. |

Take inspiration from SMART: Specific, Measurable, Attainable, Relevant, Time-bound.

"To be" verbs carry meaning:

- Shall and must mean required. Don't switch between the two within a document, or a reader may assume an implied priority.
- Will states a fact, a future intent.
- Should or may specifies optionality, a goal rather than a requirement.

Structured natural language, augmented with graphical models, remains the most practical way for most software projects to document their requirements (Wie03, 106).

### Words with a special meaning

- Handling: Takes responsibility and acts on something.
- Manage: Sets up, tears down, distributes, and makes decisions.
- Open question: this document once had a placeholder entry, `x: Will log the information, but will not take remedy actions.` Give it a real name before relying on it.

### Characteristics of a good requirement

This list consolidates three overlapping lists that used to live separately in this document: a course-derived list, IEEE 1233's requirement properties (Iee98, p4), and a related IEEE 1233 property list (Iee98, p18).
Where a source adds a nuance the others don't, that nuance is called out.

- Abstract / design-independent: States what, not how. Don't force a specific design; functionality or performance statements are fine.
  - Requirements elicitation focuses on the what, but there's a gray area between analysis and design, hypothetical "hows" can help clarify and refine the understanding of what users need (Wie03, 78).
- Bounded: The boundaries, scope, and context for the set of requirements are identified.
- Clear / unambiguous: Ensure the requirement has a single interpretation, without chasing a "watertight" wording.
  - Keep it to a single function, so it can't be split into two or more requirements.
  - Give long explanations their own paragraph in the document body instead of cramming them into the requirement itself.
  - Write it to be easy to read: simple, concise, correct grammar and spelling, using terminology the target audience understands, with enough detail to guarantee correct downstream implementation but no more.
- Complete: The requirement states a need on its own. If it contains a TBD,  it isn't done. If the reason for the requirement isn't obvious, provide a description, either inline or in the document body.
- Configurable: Under version control.
- Consistent: Doesn't contradict other requirements, uses terminology consistently for a given item, and stays consistent with its parent requirement.
  - Consistency also spans level of detail and presentation style across the whole set.
- Correct: Accurately describes the functionality to be delivered.
- Feasible: If developers can't say whether the goal is reachable, either start a prototype project, run a blitz (a prototype at a very small scale), or write the minimum negotiated with the customer and add a "Goal" section to the requirement.
- Granular: Written at the level of abstraction appropriate for the system being defined, and individually testable.
  - If you can think of a small number of related test cases to verify a requirement, it's probably at the right level of detail.
  - If the tests you envision are numerous and diverse, the requirement probably bundles several requirements that should be separated (Wie03, 118).
- Leveled: Keeps the requirement at a consistent hierarchical level.
- Linked set: Explicit relationships are defined among individual requirements.
- Maintainable: (Open question: this category was named but never fleshed out in the source notes.)
- Necessary: Ask what's driving the requirement, voice of customer or voice of business, why it's needed, and whether it specifies an essential capability.
  - Would it make a difference if it were omitted?
  - If the requirement is Secondary, review thoroughly whether there's a business reason for it.
- Normalized: Requirements don't overlap; they don't refer to other requirements or to the capabilities of other requirements.
- Prioritized: (Open question: this category was named but never fleshed out in the source notes.)
- Traceable: Each requirement has a unique identifier for reference in a traceability matrix, implementations, and so on (see "Identifier format").
  - It should be feasible to determine the relationship between documented customer statements of need and the corresponding statements in the SyRS.
- Unique: Each requirement is stated only once.
- Validatable / verifiable: There's a means to prove the system satisfies the requirement, by demonstration, test, analysis, or inspection.
  - If you can't devise tests to tell whether a requirement was correctly implemented, it's probably ambiguous or missing information (Wie03, 119).

### Style rules

- Write complete sentences with proper grammar, spelling, and punctuation.
  - Keep sentences and paragraphs short and direct (Wie03, 117).
- Use the active voice, for example "The system shall do something," not "Something shall happen" (Wie03, 117).
- Use terms consistently and as defined in the glossary. Watch out for synonyms and near-synonyms; the SRS isn't the place to creatively vary language to keep the reader's interest (Wie03, 117).
- Decompose a vague top-level requirement into enough detail to clarify it and remove ambiguity (Wie03, 117).
- State requirements consistently, such as "The system shall" or "The user shall," followed by an action verb, followed by the observable result.
  Specify the trigger condition or action.
  - Example: "If the requested chemical is found in the chemical stockroom, the system shall display a list of all containers of the chemical currently in the stockroom."
  - You may use "must" as a synonym for "shall," but avoid "should," "may,"  "might," and similar words that leave the requirement's status unclear (Wie03, 117).
- When stating "The user shall...," name the specific actor whenever possible, for example "The Buyer shall..." (Wie03, 117).
- Use lists, figures, graphs, and tables to present information visually.
  - Readers glaze over when confronting a dense mass of text (Wie03, 117).
- Emphasize the most important information, through graphics, sequence (the first item gets the most attention), repetition, white space, or visual contrast such as shading (Kov99, cited in Wie03, 117).
- Avoid vague and subjective terms; see "Ambiguous terms to avoid" below (Wie03, 117).
- Write specifically enough that satisfying the requirement satisfies the customer's need (Wie03, 118), but avoid unnecessarily constraining the design.
  - Provide enough detail to reduce the risk of misunderstanding, but no more, based on the team's knowledge and experience.
  - If a developer can think of several acceptable ways to satisfy a requirement, the level of detail is about right. If a reviewer isn't clear on the customer's intent, add detail rather than risk having to fix the product later(Wie03, 118).
- Avoid long narrative paragraphs that bundle multiple requirements. Words like "and," "or," and "also" suggest several requirements have been combined; never use "and/or," it leaves the interpretation up to the
  reader. Words like "unless" and "except" also signal multiple requirements (Wie03, 119).
- Represent a set of related requirements as a table where that fits better than prose, for example "The Text Editor shall be able to parse documents in several formats that define laws in the jurisdictions shown in Table 10-2" (Wie03, 119). Put N/A in any table cell where a combination doesn't need a corresponding requirement.

### Ambiguous terms to avoid

| Ambiguous term | Way to improve it |
| --- | --- |
| acceptable, adequate | Define what constitutes acceptability and how the system can judge it (Wie03, 117). |
| as much as practicable | Don't leave "practicable" up to the developers to determine. Make it a TBD and set a date to find out (Wie03, 117). |
| at least, at a minimum, not more than, not to exceed | Specify the minimum and maximum acceptable values (Wie03, 117). |
| between | Define whether the endpoints are included in the range (Wie03, 117). |
| depends on | Describe the nature of the dependency: does another system provide input, must other software be installed first, or does the system rely on another one for calculations or services (Wie03, 118)? |
| efficient | Define how efficiently the system uses resources, how quickly it performs specific operations, or how easy it is to use (Wie03, 118). |
| fast, rapid | Specify the minimum acceptable speed at which the system performs the action (Wie03, 118). |
| flexible | Describe the ways the system must change in response to changing conditions or business needs (Wie03, 118). |
| improved, better, faster, superior | Quantify how much better or faster counts as adequate improvement in a specific area (Wie03, 118). |
| including, including but not limited to, and so on, etc., such as | List all possibilities; otherwise it can't be used for design or testing (Wie03, 118). |
| maximize, minimize, optimize | State the maximum and minimum acceptable values of the parameter (Wie03, 118). |
| normally, ideally | Also describe the system's behavior under abnormal or non-ideal conditions (Wie03, 118). |
| optionally | Clarify whether this is a system choice, a user choice, or a developer choice (Wie03, 118). |
| reasonable, when necessary, where appropriate | Explain how to make the judgment (Wie03, 118). |
| robust | Define how the system handles exceptions and responds to unexpected operating conditions (Wie03, 118). |
| seamless, transparent, graceful | Translate the user's expectations into specific, observable product characteristics (Wie03, 118). |
| several | State how many, or give the minimum and maximum bounds of a range (Wie03, 118). |
| shouldn't | State requirements as positives, describing what the system will do (Wie03, 118). |
| state-of-the-art | Define what this means for this product (Wie03, 118). |
| sufficient | Specify how much of something counts as sufficient (Wie03, 118). |
| support, enable | Define exactly what functions the system performs that constitute supporting the capability (Wie03, 118). |
| user-friendly, simple, easy | Describe the system characteristics that achieve the customer's usage and usability expectations (Wie03, 118). |

## Identifying and tracing requirements

### Identifier format

`FEAT-TYPE-nnnnn`

- FEAT:
  - PLTF: Platform.
  - Open question: is there a generic way to define the cardinal FEATures?
- TYPE:
  - FR: Functional Requirement.
  - AR: Architectural Requirement.
  - FD: Functional Design, design decisions at the FR level.
  - AD: Architectural Design, design decisions at the AR level.

If a requirement changes from one project version to the next, change its unique ID.

### Attributes to record

Adapted from IEEE 1233's categorization guidance (Iee98, s7.3, p13-19).

- Criticality: The analyst, working with the customer, defines how critical each requirement is.
  - A requirement can be low priority from the user's perspective but still essential to the system's success, for example measuring ambient temperature to support maintaining cabin temperature.
  - Record that relationship so a supporting requirement is reconsidered if the primary requirement it supports is removed.
- Difficulty: Rates the requirement's technical complexity. Used internally to prioritize review, test, and evaluation; not shared with a vendor or included in an RFP. Ratings: High (very complex), Medium (moderately complex), Low (simple).
- Feasibility: The customer and analyst jointly assess how feasible the requirement is, based on the current state of technology, the customer's readiness to accept change, and the risk or cost involved.
- Identification: Each requirement gets a unique identifier, number, name, tag, or similar, see "Identifier format" above.
- Priority: The customer identifies the priority of each requirement, established by consensus among potential customers if needed. Use a scale such as 1-10, or a scheme such as High/Medium/Low/Out.
- Related requirements: (Open question: this attribute was named but never fleshed out in the source notes.)
- Risk: Major risks relate to potential financial loss, environmental impact, safety and health issues, or national standards and laws.
- Source: A label identifying who originated the requirement. There may be multiple sources. Recording the originator lets you know who to consult if the requirement is unclear, conflicts with another, or needs to change (Wie03, p16).
- Stability: The likelihood the requirement will change, based on experience or known upcoming events (political negotiations, proposed legislation, regulatory change). Ratings: High, Medium, Low probability of changing.
- Trace: A link from the requirement to its higher-level source.

### Traceability links

A requirement links to:

- Higher-level requirements.
- Use cases.
- Voice of customer / voice of business.
- Test cases.
- Story cards.
- The project and version the requirement belongs to.

Traceability supports several activities:

- Implementation coverage.
- Decomposition logic.
- Verification coverage.
- Constraints and information.
- Impact assessment.

## Developing requirements: process overview

### The high-level process

Getting from a fuzzy story card to a real requirement means first understanding the problem you're solving, why you want to solve it, and what you expect to get out of it.

1. Capture: Capture the customer's or developer's want, the fuzzy need, as a story card. If it describes a process, do a use case or a SIPOC
   analysis.
2. Analysis: Discover what's really going on, build domain knowledge.
3. Design: Decide how to go about it. Evaluate the solution options and document the reason for selecting the one you pick.
4. Write the system requirement specification.
5. Write the software requirements.
6. Write the user requirements.
7. Review.

Before writing a requirement:

- Brainstorm the problem domain by yourself: what challenges exist, how
  could this be implemented.
- Ask what the goal or purpose of the action is (the "five whys").
- Describe the rationale: why the requirement matters and how it
  contributes to the product's purpose (Rob06, c10, p28), and identify its
  requirement type.
- If multiple methods exist, do a design analysis and select the best one.
  Do a use case or a SIPOC analysis of the process (Rob06, c10, p27).
- Write the requirement's fit criterion.

### Wie03's detailed process

The first seven steps run once, at the start of the project (Wie03, p37).

1. Define vision and scope (the charter).
2. Identify user classes (stakeholders).
3. Identify user representatives.
4. Identify requirements decision makers.
5. Select elicitation techniques: workshop, survey, interview, and so on.
6. Identify use cases.
7. Prioritize use cases.

The remaining steps repeat as the project develops:

- Develop use cases.
- Specify quality attributes.
- Derive and document functional requirements.
- Model the requirements.
- Review requirements specifications.
- Develop prototypes.
- Develop or evolve the architecture.
- Allocate requirements to components.
- Develop test cases.
- Validate use cases, functional requirements, analysis models, and
  prototypes.

### Related topics not yet written

This document points to several related pages that don't exist yet in this wiki: ConceptFanTool, LateralThinkingHabbits, and ArchitectureConcepts.
Write them, or drop the references, before relying on this section as a complete map of the process.

## Eliciting requirements

### Sources of requirements

- Interviews and discussions with potential users (Wie03, 59).
- Documents describing current or competing products (Wie03, 59).
- The SyRS (Wie03, 60).
- Problem reports and enhancement requests for a current system
  (Wie03, 60).
- Marketing surveys and user questionnaires (Wie03, 60).
- Observing users at work (Wie03, 60).
- Scenario analysis of user tasks (Wie03, 60).
- Events and responses (Wie03, 60).

Open question: this list probably belongs earlier in the process, closer to the charter or the pre-charter phase, rather than here.

### Elicitation techniques

- Interviews.
- Facilitated requirements workshops.
- Document analysis.
- Surveys.
- Customer site visits.
- Business process analysis.
- Workflow and task analysis.
- Event lists.
- Competitive product analysis.
- Reverse engineering of existing systems.
- Retrospectives from the previous project.

- Users naturally emphasize functional requirements, so steer the discussion to also cover
 - quality attributes
 - performance goals
 - business rules
 - external interfaces
 - constraints (Wie03, p40).

Review the designs, code, and test cases derived from the requirements afterward, to confirm they were interpreted correctly (Wie03, p41).

Learn how your collaborators prefer to communicate, and avoid imposing your own filter of understanding on what you hear. Watch for assumptions
underlying either what you hear from others or your own interpretation (Wie03, p42).
Much of the code that gets written handles exceptions, so probe for possible error conditions and how the system should respond(Wie03, 42).

Skills an analyst needs (Wie03, 44-45): listening, interviewing and questioning, analysis, facilitation, observation, writing, organization,
modeling, interpersonal skills, and creativity.

### Planning an elicitation session

A plan should address (Wie03, 71-72):

- Elicitation objectives.
- Elicitation strategies and processes.
- Products of the elicitation effort.
- Schedule and resource estimates.
- Elicitation risks.

Practical tips:

- Use the vocabulary of the application domain instead of forcing customers to understand computer jargon (Wie03, 72).
- Ask what could prevent the user from completing a task (Wie03, 72).
- Use open-ended questions (Wie03, 72): "What else could...," "What happens when...," "Would you ever need to...," "Where do you get...,"   "Why do you (or don't you)...," "Does anyone ever..."
- Suggest ideas and alternatives during elicitation rather than simply transcribing what customers say (Wie03, 73).
- After each interview, document what the group discussed and ask interviewees to review and correct the list (Wie03, 73).
- Timebox discussion: allocate a set time for a topic, then move on, to avoid rat-holing (Wie03, 74).
- Consider running multiple workshops in parallel to explore different user classes' requirements (Wie03, 74).
- Workshop participants should include the product champion, other user representatives, perhaps a subject matter expert, a requirements analyst, and a developer (Wie03, 74).

### Voice of the customer

Ask "What do you need to do?" (Wie03, 71). Emphasize user tasks over user interfaces, and root needs over expressed desires.

### Classifying voice-of-customer input

Voice-of-customer statements typically fall into one of these buckets(Wie03, 75):

- Business requirement.
- Use case or scenario: "I need to [do something]" is probably describing a use case (Wie03, 76).
- Business rule: only certain user classes can perform an activity under specific conditions (Wie03, 76).
- Functional requirement.
- Quality attribute: statements about how well the system performs a behavior, or lets the user take an action.
- External interface requirement.
- Constraint: record the rationale behind each one (Wie03, 77).
- Data definition.
- Solution idea: when someone describes a specific way to interact with the system, they're presenting a suggested solution.
  - Probe below the surface of a solution idea to get to the real requirement (Wie03, 78).

Information that doesn't fit one of these buckets might instead be(Wie03, 75):

- A requirement not related to software development, such as training users on the new system.
- A project constraint, such as a cost or schedule restriction, as opposed to a design or implementation constraint.
- An assumption.
- A data requirement associated with some system functionality (you store data only so you can get it back out later).
- Additional historical, context-setting, or descriptive information.

### User classes

- Prioritize user classes, so requests from an important class carry more weight than requests from others (Wie03, 61).
  - Remember indirect users, like a customer who accesses the system through a bank teller (Wie03, 62).
- A user class doesn't have to be human, a car's fuel system is a user class(Wie03, 62).
- Document each user class's characteristics, responsibilities, and physical location in the SRS (Wie03, 62).
- Consider a catalog of user classes that recur across multiple applications (Wie03, 63).
  -To bring a user class to life, write a persona, a description of a representative member (Wie03, p63).

What each user class might contribute across the project (Wie03, 66):

- Planning: refine the scope and limitations of the product, define interfaces to other systems, evaluate the new system's impact on
  business operations, define a transition path from current applications.
- Requirements: collect requirements from other users, develop usage scenarios and use cases, resolve conflicts between proposed  requirements, define implementation priorities, specify quality and performance requirements, evaluate user interface prototypes.
- Validation and verification: inspect requirements documents, define user acceptance criteria, develop test cases from usage scenarios, provide
  test data sets, perform beta testing.
- User aids: write portions of user manuals and help text, prepare training materials, present product demonstrations to peers.
- Change management: evaluate and prioritize defect corrections and enhancement requests, evaluate the impact of proposed requirements  changes, participate in change decisions.

### Resolving conflicting requirements

- If individual users disagree, the product champions decide (Wie03, 69).
- If different user classes or market segments have incompatible needs, go with the most-favored user class, or the segment with the greatest  impact on business success (Wie03, 69).
- Managers who aren't part of a user class should defer to that class's product champion (Wie03, 69).
- When what developers think should be built conflicts with what customers say they want, the customer's decision normally wins (Wie03, 69).
- When marketing or product management's requirements conflict with what developers think should be built, marketing's input, as a customer  surrogate, should carry more weight, though marketing sometimes never says no to a customer request, however infeasible or expensive(Wie03, 69).

### Finding missing requirements

- Trace system requirements, use cases, event-response lists, and business rules into their detailed functional requirements, to confirm all  necessary functionality was derived (Wie03, 79).
- Represent complex logic as decision tables or decision trees, to make sure every situation is covered (Wie03, 79).

### Customer rights and responsibilities

Requirements Bill of Rights for software customers (Wie03, 21):

- Expect analysts to speak your language, without wading through computer jargon.
- Expect analysts to learn your business and your objectives for the system.
- Expect analysts to structure what you present during elicitation into a written specification, and to explain every work product created from
  the process.
- Expect analysts and developers to treat you with respect and maintain a collaborative, professional attitude.
- Expect ideas and alternatives, both for your requirements and for how to implement the product.
- Describe the characteristics that would make the product easy and enjoyable to use.
- Get opportunities to adjust your requirements to permit reuse of existing software components.
- Receive good-faith estimates of the cost, impact, and trade-offs of a requested change.
- Receive a system that meets your functional and quality needs, to the extent those needs were communicated and agreed upon.

Requirements Bill of Responsibilities for software customers (Wie03, 21):

- Educate analysts and developers about your business and define your jargon.
- Spend the time it takes to provide, clarify, and iteratively flesh out requirements.
- Be specific and precise; if you can't be, agree to a process, often prototyping, that generates the necessary precision.
- Make timely decisions about requirements when asked.
- Respect a developer's assessment of cost and feasibility.
- Set priorities for functional requirements, features, or use cases, in collaboration with the developers.
- Review requirements documents and evaluate prototypes.
- Communicate requirement changes as soon as you know about them, and follow the organization's process for requesting them.
- Respect the processes analysts use for requirements engineering.

### Analyst role and skills

- Tell stakeholders and user representatives what work and input you expect from them (Wie03, p40).
  - See "Elicitation techniques" above for the skill list.

## Capturing ideas with story cards

Before you can get to requirements and code, capture the idea, in a story card.

### Writing story cards

- Write the story cards.
- Ask what the goal or wanted outcome is: ask the five whys, so the story card holds the root reason for doing it in the first place.
- Play the planning game (Bec00, 86).
- Write the Statement of Work.
- Order the cards.
- Move the first batch to the analysis phase, and execute in iterations.

### Story card fields

Adapted from Bec00, 88:

- Id: References a specific card and distinguishes it from others.
- Tag: An easy, unique way to reference the card, if IDs alone aren't enough.
- Project: The project the card belongs to, so cards can be grouped by project.
- Headline: A summary of what the card achieves.
- Description: A description of what the card achieves. This can also link to a use case.
- Priority.
- Customer.
- Tech.
- Complexity or difficulty.
- What if not done: what happens if the card isn't implemented.
- Estimation: The technical estimate for the work. It can change over time, so track it alongside the SOW it was made against.
- SOW: A technical description of the expected work, so you don't forget what was in scope after estimating it. Include the work to be done and a best-case, worst-case, and expected time estimate.
- Risk: What risks are associated with this work.
- Dependency: Whether this work depends on something else.
- Type of work: New, Fix, or Enhancement.
- Date.

### Why capture ideas this way

Different audiences need the story card for different reasons:

- Customer: Needs to see and understand the fuzzy requirement, how
  important it is, and what happens if it isn't implemented.
- Developer (implementer): Needs to understand what to implement and why.
- Developer (maintainer): May need to understand how a later change came
  about.
- Manager (dev): Needs to understand how and where it fits the schedule.
- QA: Uses it for continuous improvement and to gather statistics.

### Worked example: from story card to requirement

This example follows a real story card, "Support table associations," which started life as an idea called "Table of Tables (TOT)," through
analysis to a use case.

Story card:

- Headline: Support table associations.
- Description: Support associations between tables, and, in XML, support a table nested inside another table. While in there, also distinguish
  between local and global access of associated data, for example in drop-down boxes.
- Priority: Critical.
- Type of work: New.
- Other fields (SOW, estimation, risk) were left blank in this example.

Open questions raised while working this card:

- What does OneToMany mean: many referenced instances, or many types? If it belongs in the dictionary, define it there.
- How do you reference the dictionary to transfer that knowledge to other developers?
- If the work automates a process, do a use case for it.
- Why do you need to associate data or tables in the first place?

The association need, once analyzed:

- Type: one, one-or-more, or zero-or-more.
- LinkTo: the table to link to.
- Creation: local creation, or "global" creation.
- Embed: whether to embed the association table in the current table.
  Only applies to XML; not supported for SQL.

What needs to come out of this work:

- Implemented in the data structure.
- Implemented in the middle layer.
- Implemented in the GUI.
- Documented in the manuals, for both developers and end users.

Dictionary entries that came out of this analysis:

- Association: Any dependency between two or more classes, used in the analysis phase to provide the object model with a link description.
  - Another name for association is "relation," though this document avoids that word to prevent confusion with the relational-database sense(Rum91, 31).
- Single association: Exactly one.
- ZeroOrMore.
- OneOrMore: One to many.
- Optional: None or one.
- Association type: Single, Optional, ZeroOrMore, and so on.

### Extracting requirements from voice-of-customer text (PAORE)

PAORE, Package-Oriented Requirements Elicitation, is a technique for turning raw customer statements into requirement candidates:

- Replace idioms, for example "He kicked the bucket last night" means "he died"(Kat02).
- Split a sentence into more than one if it isn't a simple sentence(Kat02).
- For each resulting sentence, make it a full, valid sentence that a link-grammar parser would accept, and remove ambiguity, splitting it further if needed.
- Reduce the sentence pool: find alias words, like "parking spot" versus "parking place," and do semantic decomposition, like recognizing that "mare" means horse, female, adult.
- Ask what causes the problem, what results from it, and how it relates to financial impact, process, innovation, customer satisfaction, or employee growth and development. Use "resources" only if nothing else fits; it has no direct link to cardinal objectives.

## Business rules

Because business rules can influence multiple applications, manage them at the enterprise level rather than per application (Wie03, 102).

### Types of business rules

- Fact: A simple truth about the business (Wie03, 99). Example: "Every container has a unique bar code identifier." Example: "Sales tax is not computed on shipping charges."
- Constraint: Restricts the actions the system or its users may perform(Wie03, 100).
  - Example: "A borrower who is less than 18 years old must have a parent or a legal guardian as cosigner on the loan."
  - Example: "A library patron may place up to 10 items on hold."
- Inference: Establishes new knowledge based on the truth of certain conditions (Wie03, 101). Often written as "if/then," like an action enabler, but the "then" clause implies a fact or piece of information, not an action. Example: "If the vendor cannot ship an ordered item within five days of receiving the order, then the item is back-ordered."
- Action enabler: Triggers some activity under specific conditions(Wie03, 101).
  - "If <condition or event>, then <something happens>" is a clue you're describing one. Example: "If the customer ordered a book by an author who has written multiple books, then offer the author's other books to the customer before accepting the order."
- Computation: Performed using a specific mathematical formula or algorithm (Wie03, 101). Unlike action-enabling rules, computational rules can normally serve as software requirements as stated.
  - Example: "The unit price is reduced by 10% for orders of 6 to 10 units, by 20% for orders of 11 to 20 units, and by 35% for orders of more than 20 units."

Record each business rule with: an ID, the rule definition, its type, stability, and source.

### Discovering business rules

Ask, for each of these angles (Wie03, 104):

- Policies: Why do we have to do it like that?
- Data models: How are these pieces of data related?
- Actor decisions: What may the user do next?
- Events: What can and can't happen?
- System decisions: How does the system know what to do next?
- Object lifecycles: What causes a change in the object's state?
- Formulas: How is that number calculated?
- Regulations: What does the government require?

## Analyzing requirements

Analysis is about gaining domain knowledge so you can make intelligent, data-driven decisions.

### Identifying objects

This step identifies the static parts of the problem (Rum91, 153):

- Read the problem statement and isolate the nouns.
- List the entities involved.
- Identify the stakeholders; this overlaps with the entity list.
- Write the user documentation. This might be a challenge before the first
  analysis iteration finishes.
- Run a blitz, ideally after the first analysis iteration, not before.

You may need to prune the object list. If you do, explain why each pruned object was dropped, and note where you're still tracking it (Rum91, 153).

Open question: does this pruning resemble the House of Quality process?

### Building the dictionary

The dictionary keeps everyone aligned on what a word means: it avoids misunderstandings, removes ambiguity, and helps new project members learn the project's jargon. Example: deciding that all measurements use the metric system, so you don't lose a billion-dollar spacecraft over a unit mismatch.

A dictionary entry is simply the word and its explanation, illustrated where that helps.

### Describing associations between objects

Identifying associations shows what needs to be linked, and prepares for the dynamic model.

- An association is a link connecting objects; any dependency between two or more classes counts (Rum91, 156). Example: class `Person` shouldn't have an attribute `employer`; instead relate `Person` and `Company` with a `Works-for` association.
- Associations often correspond to stative verbs or verb phrases(Rum91, 156):
  - physical location ("next to," "part of," "contained in"), 
  - directed action ("drives"), 
  - communication ("talks to," "communicates  with"),
  - ownership ("has," "part of," "owns"),
  - condition ("works for," "married to," "manages").
  - Some verbs don't fit neatly: "consists of," "entered by," "entered on," "authorized by," "accesses," "concerns."
- An association isn't an action (Rum91, 158), though there may be an underlying structural relationship behind it (Rum91, 159).
- Dependency and aggregation are related concepts. Aggregation is an association with extra connotations (Rum91, 156, 36). 
  -Open question: pin down exactly what aggregation means here.
- An association is not about the data exchanged between objects.
  -If you find yourself thinking about what two objects exchange, write that up for the dynamic model instead, and mark the association itself as a "communication" association.

Implementation notes: most associations become a pointer, an attribute in one object that explicitly references another (Rum91, 27).

In an RDBMS, an association becomes a relation, either a foreign key reference or a lookup table.

Process: for each object, find how it associates with every other object, describe the nature of each link you find, and illustrate the result with an object diagram.

Open questions carried over from the source notes: associations seem to matter mostly for relational databases, even though the concept comes from the object-oriented design literature; what do associations turn into in real systems, access functions perhaps?

### Describing attributes

An attribute is a property of an object or of an association (Rum91, 31).

Attributes are often nouns followed by possessive phrases, and adjectives often represent specific enumerated attribute values (Rum91, 161).

- Don't do an exhaustive search for attributes at this point, capture only the important ones (Rum91, 162).
- Don't record attributes that exist solely for implementation(Rum91, 162).
- Associations can have attributes too.

Open question: what are attributes actually good for? Possibly to force deeper thinking about what's going on and expand domain knowledge, and to better understand what data the objects reference.

### Grouping objects into modules

A module is an intermediate unit of packaging, a set of objects that captures some logical subset of the entire model (Rum91, 43, 168).

- Aim for fewer links between modules than within a module (Rum91, 43).
- The same object may be referenced from different modules (Rum91, 43).
- Group tightly coupled objects together (Rum91, 168).

### Writing use cases

Capture the fields below for each use case: name, description, system, actors (users, other systems or applications, a device), basic flow, alternative flows, preconditions, postconditions, invariants, other stakeholders, special requirements, extension points, open issues.

For the full use-case template and the use-case checklist, see[SwArcDocUseCases.md](SwArcDocUseCases).

## Modeling requirements graphically

### Choosing a notation

Map the words in a voice-of-customer statement to analysis-model components (Wie03, 126):

| Word type | Example | Analysis-model components |
| --- | --- | --- |
| Noun: people, organizations, software systems, data items, or objects that exist | "buyer," "catalog" | Terminators or data stores (DFD); actors (use-case diagram); entities or their attributes (ERD); classes or their attributes (class diagram) |
| Verb: actions, things a user can do, or events that take place | "search," "pay" | Processes (DFD); use cases (use-case diagram); relationships (ERD); transitions (STD); activities (activity diagram) |

Highlight the significant nouns and verbs in a voice-of-customer statement:
nouns in **bold**, verbs in _italic_ (Wie03, 126).

| Notation | Name | Best for |
| --- | --- | --- |
| Decision table |  | Lists the values for all factors that influence a behavior, and the expected system action for each combination (Wie03, 139). |
| Decision tree |  | The same information as a decision table, in tree form. |
| Dialog map |  | Modeling a user interface as a finite-state machine (Wie03, 134). |
| DFD | Data Flow Diagram | Transaction-processing, function-intensive apps. |
| ERD | Entity-Relationship Diagram | A data model that depicts the system's data relationships. |
| STD | State-Transition Diagram | A concise, complete, unambiguous representation of a finite-state machine. |

Don't create both a decision table and a decision tree for the same information; either one suffices (Wie03, 139).

### Data flow diagrams

A DFD identifies the transformational processes of a system, the collections (stores) of data or material it manipulates, and the flows of data or material between processes, stores, and the outside world(Wie03, 126).

```mermaid
flowchart LR
    T1([Terminator]) -->|data flow| P1((Process))
    P1 --> DS1[(Data store)]
    DS1 --> P1
```

Notation (Wie03, 127): arrows are data flows, boxes are terminators, circles are processes, and parallel lines are data stores.

- The Context Diagram is the highest-level DFD. The next level down, the level-0 DFD, splits the Context Diagram's single bubble into its major processes.
- Place data stores only on the level-0 DFD and lower, never on the Context Diagram (Wie03, 129).
- Processes communicate through data stores, not through direct flows to each other; data can't flow directly from one store to another either, it must pass through a process bubble (Wie03, 129).
- Don't imply a processing sequence through the DFD (Wie03, 129).
- Name each process as a concise action, verb plus object, for example "Generate Inventory Reports" (Wie03, 129), using names meaningful to the customer and to the business or problem domain.
- Number processes uniquely and hierarchically. On the level-0 diagram, number each process with an integer; a child DFD for process 3 numbers its processes 3.1, 3.2, and so on (Wie03, 129).
- Keep each diagram to eight or ten processes at most; beyond that it
  becomes hard to draw, change, and understand, so introduce another layer
  of abstraction by grouping related processes into a higher-level
  process (Wie03, 129).
- Be suspicious of a bubble with only incoming or only outgoing flows; a
  DFD bubble normally needs both input and output (Wie03, 129).

Review: confirm all known processes are represented, and that no process
has missing or unnecessary inputs or outputs.

### Entity-relationship diagrams

```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : relationship
```

Notation:

- Box: an entity, a physical item (including a person) or an aggregation of data items important to the business (Wie03, 129).
- Diamond: a relationship, identifying the logical and numeric linkage between a pair of entities (Wie03, 130): one-to-one, one-to-many, or many-to-many.

Review: ask reviewers whether the relationships shown are all correct and appropriate, and whether any possible relationships with entities are missing from the model (Wie03, 130).

Useful questions while building the model: "What information do you need to perform this step?" and "What information does this step produce that we should store?" Correlating the answers across all process steps surfaces steps that need data no one has, and steps that produce data no one needs.

### State-transition diagrams

```mermaid
stateDiagram-v2
    StateA --> StateB: event or condition
```

Notation (Wie03, 131): an arrow is an allowed state transition, a box is a possible system state, and a label on a transition arrow names the event or condition that causes it, and may also name the system's response.

Review: ask reviewers whether the relationships shown are all correct and appropriate, and whether any possible relationships with entities are missing from the model (Wie03, 130).

### Dialog maps

A user interface can be modeled as a finite-state machine: only one dialog element, a menu, workspace, dialog box, line prompt, or touch screen display, is active at a time, and the user navigates to other elements based on the action taken at the active one (Wie03, 134).

A dialog map shows the dialog elements and the navigation links between them, at a high level of abstraction, without the detailed screen designs (Wie03, 134).

Dialog maps are related to system storyboards, which add a short description of each screen's purpose (Leffingwell and Widrig 2000, cited in Wie03, 134).

Notation (Wie03, 134): an arrow is an allowed navigation option, a box is a dialog element, and a label names the condition that triggers a transition, a user action, an invalid data value, a system condition such as a printer running out of paper, or a combination, such as typing a menu option and pressing Enter.

### Decision tables and decision trees

Open question: this document doesn't yet have a clear description of decision tables; find or write a better one.

Decision-tree notation: a box is a possible outcome (Wie03, 140).

See also "Ambiguous terms to avoid" above for why quality attributes deserve the same rigor as functional requirements.

## Organizing the requirements document

### Audiences and their needs

The SRS serves several audiences at once (Wie03, 107):

| Audience | What they need from it |
| --- | --- |
| Customers, marketing, sales | What product to expect. |
| Documentation writers | A base for user manuals and help screens, alongside the UI design. |
| Legal staff | Confirmation that requirements comply with applicable laws and regulations. |
| Project managers | A basis for estimating schedule, effort, and resources. |
| Software development | What to build. |
| Subcontractors | The basis of their work, and what they can be legally held to. |
| Support and maintenance | What each part of the product is supposed to do. |
| Testing group | A basis for test plans, cases, and procedures. |
| Training personnel | A source, alongside user documentation, for educational materials. |

The SRS must be comprehensive: developers and customers should make no assumptions. If a desired capability or quality doesn't appear somewhere in the requirements agreement, no one should expect it in the product(Wie03, 107).

Whenever someone proposes a new feature, use case, or functional requirement, ask "Is this in scope?" If yes, it belongs in the specification. If no, it doesn't. If "no, but it ought to be," the business requirements owner or funding sponsor decides whether to expand the project's scope to accommodate it (Wie03, 7).

A feature is a group of requirements a stakeholder recognizes as helping their purchase decision (Wie03, 7).

### FR/AR document outline

Chapters for the Functional Requirements and Architectural Requirements document:

- Introduction: Purpose, Scope and audience, Acronyms, Definitions, References, Document Conventions, Reading Guide.
- Operation, an overview of how the feature or product works:
  - Overview
  - Operational aspects
  - Major system capabilities
  - User characteristics
  - Assumptions and dependencies
  - Operation scenarios
  - Quality attributes(listed in priority order, with the effect of each on the product)
  - User documentation (the user-facing docs delivered alongside the software, and any required delivery formats, standards, or tools)
  - (Wie03, 112).
- Functional requirements: Constraints, Hardware, Operating environment, Consolidation, Network.
- External interface requirements:
  - User interfaces: references to GUI standards or product-family style guides; standards for fonts, icons, button labels, images, color schemes, tabbing sequence, and common controls; screen layout or resolution constraints; standard buttons or navigation links that appear on every screen; shortcut keys; message display conventions; layout standards that support localization; accommodations for visually impaired users. Screen mock-ups help communicate the requirements, but make clear they aren't the committed screen designs(Wie03, 114).
  - Hardware interfaces: the characteristics of each interface between the software and hardware components (Wie03, 115).
  - Software interfaces: the connections to other software components,  the purpose of exchanged messages, the control items exchanged, the services needed from external components, the nature of the intercomponent communication, the data shared across components, and any constraint on how that sharing must be implemented (Wie03, 115).
  - System interface.
- Network and service management.
- Integration and testing.
- Migration and upgrade.
- Performance.
- Service and feature interactions.
- Standards and interoperability.
- Provisioning.
- Appendices: cross-reference to the SyRS and FIP, driving requirements.

### SyRS document outline

The System Requirements Specification is a separate deliverable from the FR/AR document above; it gives a black-box description of what the system should do, in terms of its interactions with its external environment (Iee98, s4.3). It should completely describe all inputs, all outputs, and the required relationships between them.

Chapters: 

- Introduction
  - System purpose
  - System scope
  - Definitions, acronyms and abbreviations
  - References
  - System overview
- General system description
- System context, System modes and states
- Major system capabilities, 
- Major system conditions,
- Major system constraints,
- User characteristics,
- Assumptions and dependencies,
- Operational scenarios,
- System capabilities/conditions/constraints,
- Physical (construction, durability, adaptability, environmental conditions)
- System performance characteristics
- System security
- Information management
- System operations (human factors, maintainability, reliability), 
- Policy and regulations
- System life-cycle sustainment
- System interfaces.

- The SyRS gets its input from three sources (Iee98, s5):
  - the customer
    - Customer-provided input, for example story cards, is usually a mix of levels; some belongs in the charter and some is lower-level detail, such as a mandated color scheme that's really a company standard.
  - the environment,
  - the technical community.

Uses of the SyRS (Iee98, s4.4): input to system design, writing verification plans, writing hardware and software test plans, writing test procedures, and as the basis for validation and factory acceptance testing. Open question: wouldn't test procedures normally derive from the lower-level requirement specs, not the SyRS directly? Or does this mean the system-level test procedures specifically?

### Requirements development and management activities

Requirements development activities (Wie03, 9):

- Identify the product's expected user classes.
- Elicit needs from individuals representing each user class.
- Understand user tasks and goals, and the business objectives they align with.
- Analyze the information from users to separate task goals from functional requirements, non-functional requirements, business rules, suggested solutions, and extraneous information.
- Allocate portions of the top-level requirements to software components defined in the system architecture.
- Understand the relative importance of quality attributes.
- Negotiate implementation priorities.
- Translate the collected user needs into written requirements specifications and models.
- Review the documented requirements, to build a common understanding and fix problems before the development group accepts them.

Requirements management activities (Wie03, 9):

- Define the requirements baseline, a snapshot of the currently agreed-upon requirements for a specific release.
- Review proposed requirement changes and evaluate their likely impact before approving them.
- Incorporate approved changes into the project in a controlled way.
- Keep project plans current with the requirements.
- Negotiate new commitments based on the estimated impact of requirement changes.
- Trace individual requirements to their corresponding designs, source code, and test cases.
- Track requirements status and change activity throughout the project.

Periodically ask "What are we assuming?" to surface hidden, implicit requirements (Wie03, p11).

## Requirement patterns

### Pattern template

Each requirement pattern has these sections:

- Pattern name.
- Basic details: manifestation (version number, date last changed, the requirements approach or author, customer organization, requirements specification language, for example English), owning domain, related patterns (and how they relate, if that helps), anticipated frequency of use, pattern classification (for example Functional: Yes; Performance: Yes), pattern author.
- Applicability: in what situations the pattern applies, and when it doesn't.
- Discussion: how to write a requirement of this type, and what it needs to consider.
- Content: what a requirement of this type must say, and what it might also say. This is the pattern's main substance.
- Template(s): a starting point for writing a requirement of this type, more than one if there are distinct alternative ways.
- Example(s): one or more representative requirements written using the pattern.
- Extra requirements: what requirements often follow from one of this type, and any pervasive, systemwide requirement that applies to every requirement of this type.
- Considerations for development: hints for designers and engineers implementing a requirement of this type.
- Considerations for testing: what to bear in mind when deciding how to test this type of requirement.

### Worked example (draft): Operations pattern

This is an unfinished attempt at applying the template above; most fields are still empty.

- Pattern name: Operations.
- Requirements specification language: English.
- Applicability: open, "Operations...", still needs the in-scope and out-of-scope conditions filled in.
- The remaining fields (Discussion, Content, Template(s), Example(s), Extra requirements, Considerations for development and testing) are still blank.

### Mapping requirement types to pattern types

Notes toward deciding which pattern type a given requirement type maps to; these are open questions, not settled guidance yet.

- Installation (PLTF-AR-13020) seems to end up motivated by: cost reduction, resource usage or improvement, consolidation, flexibility, configuration, customization, and possibly efficiency.
- Authorization, specific (PLTF-AR-13030) seems to end up motivated by: flexibility, control, limitation, and access. "Authorization" itself is really the method, not the motivation.
- Technology and Comply-with-Standard: technology isn't itself a selection   criterion.
- Shutdown: is this about operations, or about the interface?

## Common pitfalls and risks

### Pitfalls when writing requirements

- Missing requirements.
- Ambiguity.
- Combining requirements together.
- Let-out clauses.
- Writing implementation requirements instead of the actual need.
- Speculation.
- Vague terms.
- Specifying suggestions rather than requirements.
- Specifying the impossible.
- Incorrect assumptions.
- Rambling.

See also Iee98, s7.3, p20.

### Common requirements risks

Adapted from Wie03, p11-20:

- Insufficient user involvement.
- Creeping user requirements: manage scope creep by starting with a clear statement of the project's business objectives, strategic vision, scope, limitations, success criteria, and expected usage, and evaluate every proposed feature or requirement change against that reference frame(Wie03, 12).
  - Track which changes to accept, and their cost in time, resources, or trade-offs.
- Ambiguous requirements: a reader can interpret the statement several ways, or imprecise, insufficiently detailed requirements force developers to fill in the blanks. See "Ambiguous terms to avoid" above.
- Gold plating: trace each bit of functionality back to its origin, so you know why it's included, to reduce the risk of gold plating (Wie03, p13).
- Minimal specification.
- Overlooked user classes, including a user type with two different usage experience levels.
- Inaccurate planning.
- Missing requirements.
- Resentment of the product: users upset about a new system forced on them by management may not want to work with the developers, seeing them as harbingers of an undesired future (Wie03, p20). Work with key user  representatives and management sponsors to reconcile the conflict.
- Managers overriding user-supplied requirements to suit their own agenda, which also generates friction (Wie03, p20).

## Reviewing requirements

### Review types

- Peer deskcheck: one colleague looks over your work product (Wie03, 173).
- Passaround: several colleagues examine a deliverable concurrently(Wie03, 173).
- Walkthrough: the author describes a deliverable and solicits comments on it (Wie03, 173).
- Inspection: a formal review, see below.

Reviewers fall into three groups:

- Upstream: stakeholders, test engineers, technical domain experts (peer review).
- Peer.
- Downstream: domain experts in the sub-system areas the requirements affect.

| Review focus | Stakeholder | Tester | Expert |
| --- | --- | --- | --- |
| Correct | + |  | + |
| Verifiable |  | + |  |

### One requirement per line

Usually a requirement fits in one sentence. Needing more than one sentence to describe it is a sign you may be describing several requirements.

Using two verbs in the sentence is the same signal, write each requirement as a single sentence with a single verb (Rob06, c10, p34).

### Inspection roles and entry criteria

Have six or fewer participants, or use a moderator (Wie03, 175).

- Inspectors: author(s), upstream, downstream, peer(s), the party responsible for the external interface, and a system representative.
- Roles: Author, Moderator, Reader, Recorder.
- Entry criteria (Wie03, 175): conforms to the template, spell-checked, visually checked for layout errors, all references available, line numbers printed on the document for reference, all open issues marked TBD, and the moderator didn't find more than three major defects in a ten-minute examination of a representative sample(Wie03, 176).

### Running an inspection

- Planning: the author and moderator plan together (Wie03, 176), expecting 2-4 pages per hour, based on the team's previous inspection data, the amount of text per page, the specification's complexity, the risk of undetected errors, how critical the material is to project success, and the experience level of the person who wrote the SRS.
- Overview meeting.
- Preparation: read the whole document and find defects. Budget about five minutes per page. Downstream reviewers rate their understanding of each requirement on a 1-5 scale, 1 meaning "huh," 5 meaning "got it" (Pfleeger 2001, cited in Wie03).
- Inspection meeting.
- Rework.
- Follow-up.

It can help to give each inspector only a subset of the checklist groups below, so they focus on one area.

### Exit criteria

(Wie03, 178)

- All issues raised during the inspection have been addressed.
- Any changes made to the document and related work products were made correctly.
- The revised document has been spell-checked.
- All TBDs have been resolved, or each one's resolution process, target date, and owner has been documented.
- The document has been checked into the project's configuration management system.

### Requirements checklist

(Wie03, 179)

- Organization and completeness:
  - Are all internal cross-references to other requirements correct?
  - Are all requirements written at a consistent, appropriate level of detail?
  - Do the requirements provide an adequate basis for design?
  - Is each requirement's implementation priority included?
  - Are all external hardware, software, and communication interfaces defined?
  - Are algorithms intrinsic to the functional requirements defined?
  - Does the SRS include every known customer or system need?
  - Is any necessary information missing? If so, is it marked TBD?
  - Is the expected behavior documented for every anticipated error condition?
- Correctness:
  - Do any requirements conflict with or duplicate another?
  - Is each requirement written clearly, concisely, and unambiguously?
  - Is each requirement verifiable by test, demonstration, review, or analysis?
  - Is each requirement in scope for the project?
  - Is each requirement free of content and grammatical errors?
  - Can all the requirements be implemented within known constraints?
  - Are all specified error messages unique and meaningful?
- Quality attributes:
  - Are all performance objectives properly specified?
  - Are all security and safety considerations properly specified?
  - Are other quality-attribute goals explicitly documented and quantified, with acceptable trade-offs specified?
- Traceability:
  - Is each requirement uniquely and correctly identified?
  - Is each software functional requirement traced to a higher-level requirement, such as a system requirement or use case?
- Special issues:
  - Are all requirements actually requirements, not design or implementation solutions?
  - Are time-critical functions identified, with their timing criteria specified?
  - Have internationalization issues been adequately addressed?

TODO carried over from Wie03, p180: for a large inspection team, consider assigning each inspector a different subset of this checklist to focus on.

### Use-case checklist

See [SwArcDocUseCases.md](SwArcDocUseCases) for the full use-case checklist and template; it's identical to what used to be duplicated here.
