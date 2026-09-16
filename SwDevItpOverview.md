# Software Developement from idea to product

## Introduction

### Purpose

Describe how to get from an idea to a finished product

### Vocabulary

- AR - Architecture Requirements. Subset of the TRS.
- DR -
- UBP - Integrated business plan.
- FIP - Feature Implementation Plan.
- FMEA - Failure Mode and Effect Analysis.
- ICD - Interface Control Document
- ITP - Idea To Product.
- MRD - Markenting Requirement Document. Like the PRD but written from the point-of-view of the company marketing department.
- PRD - Product Requirement Document.
- QFD -
- ROM - Rough Order of Magnitude.
- SPD - System and Product Development.
- SRO - System Requirements Overview.
- SRS - Software Requirements Specification
- TRD - Technical Requirements Document.
- TRS - Technical Requirements Specification. AKA TRD.

### References

- [](http://www.klariti.com/business-writing/Five-Steps-Effective-Business-Plan.shtml)
- [](http://en.wikipedia.org/wiki/Software_development_process)
- CIC0119\_-_Digitial_Six_Sigma_Tools_Training.pdf

## Overview

### TODO

Figure out:

- how to handle ideas coming in during development
  - e.g. prep for putting it into the agile backlog.
- where to integrat FIP.

### Project life cycle overview

1. BusinessCaseDevelopment - %INCLUDE{BusinessCaseDevelopment}%
2. Project development/maturing
3. Developing the product
4. Product testing
5. Product launch

### Project phases

TODO, i think the VOC should be captured after the Opporunity assesment by before prototyping, so that the prototype can represent the customer wishes and feedback can start to flow in.

| ITP        | 6SigFinancial | QFD      | xPoint | Topic                                  | DMADV                 | EndDoc                     | Description                                                     |
| ---------- | ------------- | -------- | ------ | -------------------------------------- | --------------------- | -------------------------- | --------------------------------------------------------------- |
| ItpPhase0  |               |          |        | SwDevFitpPgPhase0InitialCharter        | SixSigmaDmadvDefine   | InitialCharter             |                                                                 |
| ItpPhase1  |               |          |        | ProjectHopper                          |                       | InitialFinancialEstimate   |                                                                 |
| ItpPhase2  | Stage1        |          |        | SwDevItpPgPhase2OpportunityAssessment  | SixSigmaDmadvDefine   | SixSigmaCharterTable       | Opportunity assessment.                                         |
|            |               |          |        |                                        |                       |                            |                                                                 |
| ItpPhase3  |               |          | x15    | SwDevFitpPgStage1bProtoTyping          |                       |                            | Prototyping/Blitz                                               |
| ItpPhase4  | Stage2        | QfdStp-  |        | SwDevFitpPgStage2ProductDefinition     | SixSigmaDmadvMeasure  | First part of FIP          | Market analysis and product definition.                         |
| ItpPhase5  |               |          |        | TechnicalWhitePaper                    |                       | Tech White Paper           |                                                                 |
| ItpPhase6  | Stage3        | QfdStp15 |        | SwDevFitpPgPhase5BusinessSelection     | SixSigmaDmadvAnalyze  | Last part of FIP           | New product concept finalized.                                  |
| ItpPhase7  | Stage4        | QfdStp25 | x13    |                                        | SixSigmaDmadvDesign   | 1- part of FIP             | Design of the new product and supporting manufacturing process. |
| ItpPhase8  | Stage5        |          |        |                                        |                       |                            |                                                                 |
| ItpPhase9  |               |          |        |                                        | SixSigmaDmadvValidate |                            | Create buy in etc.                                              |
| ItpPhase10 |               |          | x11    |                                        |                       | Functional Requirements    |                                                                 |
|            |               |          |        |                                        |                       | Architectural Requirenebts |                                                                 |
| ItpPhase12 | Stage6        |          | x07    |                                        |                       |                            |                                                                 |

TODO integrate these in the above table:

- Project steps
  - Business case development - PRD.MD - x15
  - Portfolio planning- SYRS.md (TRS) - x13
    - a System Requirements Specification (SyRS, per IEEE/ISO/IEC 29148). It defines what the system must do and the constraints it must meet: functional requirements, performance, interfaces, and non-functional needs. It's requirements-focused and generally solution-agnostic (describes the "what," not the implementation).
  - Project definition - SRS, TST - x8
  - Implementation - DESIGN.md - Design, Documentation - x7
    - a design document. It describes how the system will be built to satisfy those requirements: architecture, components, data models, interfaces, key technical decisions and trade-offs.
  - Launch -
  - Maintenance -
  - Sunset -
  - EOL-

So the SYRS drives the DESIGN — requirements come first, design is the response to them. A design choice should be traceable back to a requirement in the SYRS.

Docs for inspiration:

1. IdeaCapture (Scott Berkun)
2. InitialCharter
3. FullCharter

- FeatureImplementationPlan - TODO what was the include this in this document.
- TemplateCTaylorGameDesign
- BlastOff
- LeanDevelopment
- RequirementHandling
- Google 5 day product thing

- ItpPhase0 Init/ideation : SwDevFitpPgPhase0InitialCharter
  - Enough information to get the bearing and put the project in the hopper
  - Before you can start on the QFD you need to have decided on what the project premises are.
- ItpPhase- - ProjectHopper
  - Estimate PNV, IRR
  - Identify how well the project fits with the Company Objectives.
- Optional ItpPhase4 TechnicalWhitePaper -
  - Investigation into solutions
  - Trying to determine what the requirement should be.
  - Appendix with how testing has been done.
  - Blitz understanding what can and cannot be done, which technologies can provide what.
  - Narrow the scope.
- ItpPhase2 Finish charter SwDevFitpPgStage1OpportunityAssessment
  - Summary is in charter form.
  - Get the Customer needs
  - This is not yet an accepted project, but now it can compete with the other projects, to see which one will be funded.
  - Develop Customer Economic Model
  - Synthesize High level business case
  - Write \_Marketing specification - See the SyRS creatuib
  - Possibly a better FMEA.
  - Work Context: shows the interfaces between your project and other people, organizations, and technology. [[http://groups.google.com/group/volere/browse_thread/thread/710c163d1641686d]]
    - Do both the current state and the desired state. To ensure all agree on where we are and where we are going.
  - TODO V Is this where the QFD is used?
- Optional; ItpPhase5 Write business case. (If you need to raise venture capital or start a business.)
- ItpPhase3 - Blastoff (Idea Accepted m15) - SwDevFitpPgPhase1Blastoff
  - Is this what produces the FIP?
  - Called Blast-off in (Rob06,c3)
    - Capture customer needs
    - Produce Major risks
    - Work scope
    - Project Goals.
  - identifies the work area the product is to become a part of.(Rob06,c3)
  - Is this where the Define phase starts?
- ItpPhase5 - Idea portfolio SwDevFitpPgStage2ProductDefinition
- ItpPhase6 - SyRS SwDevFitpPgPhase2SyRS
  - %X% This looks like the define/measure phase
  - Customer feedback loop
  - Tech competencies
  - High level go-to-Market strategy
  - Dev Solution Plan
  - Synth detailed business plan
  - Write External system interfaces
  - Write RFP
    - Focus on Solutions, not features (Apple: iPhone User Interface Design)
    - What problem will your application solve
    - Create an application definition statement (Mission statement)
    - Summarize the intended purpose of your application (Vision)
    - Let it guide everything you do
    - Filter every aspect of your design through it
- ItpPhase7 - WAG
  - Make the initial estimates(Rob06, pn\*3.4)
  - Counting Function Points: Requirement-Led Projects, ch8
- Solution Selected m13
  - QFD
- Portfolio Accepted M12
  - Write _System requirements_.
- Solution lockdown M11
- Project initiated
- System Requirements Baselined
- System Requirements Allocated
- Contract book baselined and approved.

### Task list sample from Per6 c6 p73

- Idea
- Key customers identified
- Initial value proposition identified
- Initial assessment of returns complete
- Check for strategic fit complete
- Project team identified
- Preliminary market assessment / segmentation complete
- Preliminary technical assessment complete
- Initial risk assessment acceptable
- Project charter written
- Stage gate system identified
- Gate - review

---

- Assemble project team
- project schedule complete
- Gather marketing and technical information from prior ???
- Initial financial value
- Target customers identified
- Value chain mapped
- Value proposition identified
- market segmentation
- market FMEA
- SWOT
- Product positioning map
- market perceived quality profile
- Customer selection matrix
- Customer interviews
- Image KJ analysis
- Requirements KJ
- Relative Importace questionaire
- Ideation
- Pugh concept selection
- QFD 1
- Gate 2 Review

---

- Design FMEA
- QFD 1.5
- Marketing plan complete
- Customer sampling plan
- Supplier capability
- Initial technology plan complete
- initial manufacturing plan complete
- financial value
- Monte carlo risk analysis
- Business plan developed
- Gate 3 Review

---

- QFD 2
- QFD 2.5
- Process mapping
- Identify key measyrement system
- QFD 3 or C and E Matrix
- Process FMEA
- MSA conducted on key process variables
- Multivari analysis
- DOE
- Process capability
- Critical parameters management plan developed
- Multi response opimization
- scale-up plan
- customer sampling plan
- Gate 4 Review

---

- Control plan
- Update standard operating procedures
- Capital Project schedule/risk analysis(monte carlo simulation)
- Capital Project cost / risk analysis(monte carlo simulation)
- Statistical tolerancing / Reliability engineering
- Advanced process control strategy developed
- customer sampling plan
- start-up
- training for manufacturing complete
- training for sales force complete
- Gate 5 Review

---

- Post launch follow-up
- Gate 6 Review

### FIP - Feature Implementation Proposal

- Introduction
  - Scope
  - Vocabulary
  - References
- System Requirements
  - Goal of the feature
  - Use cases
  - Upstream compliance
- Laws, Regulations and Standards
  - Export control
- Feature compatibility
  - System X
  - Other systems
- Y Standard
  - Standard and TIP status
  - Standard and TIP constraints
- Competity analysis and interoperability
- x13 Feature implementation considerations
  - Feature #- xxx
  - Feature #2 xxx
- x1- recomendations
  - Deployment scope
- ROM estimation guidelines
- X11- feature implementation propose
  - Chosen options
    - Opportunities that could or shall be exploited
    - Concerns and issues that should be addressed
  - Functional entities
    - Funtional entities overview
    - Configuration of xxx
  - Basic information flow
  - Networkmanagement
  - User provisioning
  - Network security
  - Performance
  - Capacity
  - Test, Integration and Prototyping
  - CAPEX/NI/OPEX
  - Upgrade
  - Redundance and availability
  - Feature interaction
  - Laws, regulations and standards
    - export control
  - Best practices design guidelines
  - Allocation of functionality
    - Allocation for feature #- xxx
    - Allocation for feature #2 xxx
  - Budgetary estimation guidelines

### PRD - Product Requirement Document

- [Product requirements document](https://en.wikipedia.org/wiki/Product_requirements_document)

- containing all the requirements for a certain product.
- written to allow the audience to understand what the product should do.

A PRD tags requirements at the capability level(lvl-4 sections) — one ID per user-facing behavior — because it's meant for stakeholders and traceability-to-business-goals, not verification.

- Introduction
  - Executive summary
  - Purpose
  - Vocabulary
  - References
  - Scope
  - Stakeholder identification
  - Market assessment and target demographics
    - TODO is that the same as this? Goals and Metrics: Clear success metrics, Key Performance Indicators (KPIs), and target audiences.
  - Product Overview: An elevator pitch, vision, and the specific user problem you are solving.
- Features and User Stories: Core functionalities, prioritized must-haves vs. nice-to-haves, and step-by-step user interactions.
- User Experience (UX): Wireframes, mockups, or user flow diagrams.
- Technical and System Requirements: Security standards, performance benchmarks, and environmental or platform needs.
- Requirements, including
  - functional requirements (e.g. what a product should do)
  - usability requirements
  - technical requirements (e.g. security, network, platform, integration, client)
  - environmental requirements
  - support requirements
  - interaction requirements (e.g. how the product should work with other systems)
- Risks, Constraints and Dependencies: Any technical limitations, project dependencies, or business assumptions.

### TRS

### TRS - AR

- Introduction
  - Purpose
  - Scope
  - Vocabulary
  - References
- System Architecture
  - Physical model
  - Interfaces used
- Functional model
  - Functional entities
  - Informaiton flows
- Functional entity actions
  - Configurations
  - COMMUNICATIONS
- Implementation considerations
- MSCs
- Requirements tags index

### TRS - FR_AR

- Introduction
  - Purpose
  - Scope
  - Vocabulary
  - References
- Overview
  - System operation
  - Background
  - Deployment
  - Limitations
  - Concepts
- Function and Architecture requirements

## ICD

- Introduction
  - Purpose
  - Scope
  - Vocabulary
  - References
- Design

## TODO

#### Extract requirements from VOC

- PAORE - PAckage Oriented Requirements Elicitation method

- Replace Idioms
  - e.g. 'He kicked the bucket last night.' meaning die.
- Divide the sentence into more than one sentences if it is not a simple sentence(Kat02).
- For each sentence
- Make it a full and valid sentence.
  - link-grammar accepts it
  - Remove ambiguity, if possible. Perhaps write multiple sentences if the current one is ambiguous.
- Reduce sentence list/pool
  - Find alias words, like parking spot/parking place
  - Do semantic decomposition; like 'mare' being horse/female/adult
- What causes this problem
- What is the result of the problem
- How does the problem relate to
  - Financial
  - Process
  - Innovation
  - Customer satisfaction
  - Employee growth and development
  - (Resources)
  - I think this one should only be used if nothing else fits. There is no direct link to Cardinal Objectives.

## Getting to the CTQs

### Kano Survey

(Get06, ch14, table 14.15)
| | Absent ||||||
| Present | | Delighted | Expected it | No feeling | Live with it | Do not like it |
| ^ | Delighted | Q | A | A | A | O |
| ^ | Expected it | R | I | I | I | M |
| ^ | No feeling | R | I | I | I | M |
| ^ | Live with it | R | I | I | I | M |
| ^ | Do not like it | R | R | R | R | Q |
'Expected it' is actually:'Expected it,and likes it.'

- One Dimensional (O): User satisfaction is proportional to the performance of the feature; the less performance, the less user satisfaction, and the more performance, the more user satisfaction.
- Must-Be (M): User satisfaction is not proportional to the performance of the feature; the less performance, the less user satisfaction to the feature, but high performance creates feelings of indifference to the feature.
- Attractive (A): Again, user satisfaction is not proportional to the performance of the feature. However, in this case, low levels of performance create feelings of indifference to the feature, but high levels of performance create feelings of delight to the feature.
- Reverse (R): The researcher's a priori judgment about the user's view of the feature is the opposite of the user's view.
- Indifferent (I): The user is indifferent to the presence and absence of the feature.
- Questionable (Q): There is a contradiction in the user's response to the feature.

used for three purposes:

- Level A surveys: to improve existing products, services, or processes or to create less-expensive versions of existing products, services, . or processes
- Level B survyes: create major new features for existing products, services, or processes  
- Level C surveys: to invent and innovate an entirely new product, service, or process.

#### Level A Survey -- Improved or Less Expensive Designs

(Git06, ch14.)
Level A surveys are used to improve existing products, services, or processes or to create less-expensive versions of existing products, services, or processes.

gather Voice of the Customer data from the market segments selected for study by team members.

Voice of the Customer data are either reactive or proactive.
Reactive data reaches an organization as a direct result of doing business.

- complaints,
- compliments,
- product returns or credits,
- product/service sales preferences,
- contract cancellations,
- market share,
- customer defections/acquisitions,
- customer referrals,
- closure rates of sales calls,
- web page hits,
- problem or services hot line calls,
- technical support calls,
- accounts receivables where customers refuse to pay as they do not believe the service/product was as expected,
- and sales data.

Proactive data arrives only if an organization collects it through positive action, such as

- data gathered through interviews,
- focus groups,
- surveys,
- comment cards,
- sales calls,
- market research,
- customer observations,
- benchmarking,
- or dashboards.

Six Sigma team members use Level A studies to collect and analyze Voice of the Customer data to develop critical to quality characteristics (CTQs).

Two examples of the use of Level A studies are waiting times in a hospital and weights for chocolate bars.

#### Level B Survey: Major New Features of Existing Designs

Level B surveys are used to create major new features for existing products, services, or processes.

a. STAGE ONE -- Collect Voice of the Lead User (VoU) and Voice of the Customer (VoC) Data
1 Select an innovation as the subject of a DFSS project and segment the market for it.
1 Identify lead users and heavy users in each market segment.
1 Collect VoU and VoC data concerning circumstantial issues from each market segment.
a. STAGE TWO -- Analyze VoU and VoC Data
1 Classify "VoU" and "VoC" data as circumstantial or product-related data in each market segment.
1 Determine the critical circumstantial issues to regular users in each market segment.
a. STAGE THREE Develop New Features
1 Determine the focus point for each circumstantial issue in each market segment.
1 Develop cognitive images (CTQs) for each focus point in each market segment.
a. STAGE FOUR Evolve Strategies for New Features
1 Classify cognitive images (CTQs) by Kano category and cost distribution in each market segment.
1 Develop strategic themes for each cognitive image (CTQs) for selected market segments.

STAGE ONE: Collect "Voice of the User" (VoU) and "Voice of the Customer" (VoC) Data

#### STAGE ONE -- Step 1: Select an Innovation as the Subject of a DFSS Project and Segment the Market for It

The output for this step:

- Select project
- segment market
- Select area to sample
- select when to sample
- select whom to sample, which stakeholders
- Ask the following question "I feel **\_** about the parking conditions in this particular lot."
  - Extremely Satisfied
  - Satisfied
  - Neutral
  - Dissatisfied \* 5. Extremely Dissatisfied

A graduate student sampled 50 parkers in the Ring Parking Lot every hour between noon
and 2:30 P.M. on April 29, 10:30 A.M. and 2:00 P.M. on April 30, noon and 2:30 P.M. on May 1, and 10:30 A.M. to 2:30 P.M. on May 2. These times were selected due to peak parking demand patterns.
The week of April 29 was deemed a typical week for parking by the members of the team.
The 50 parkers selected each hour were the first people encountered by the interviewer in each
corner and center of the lot.

-#### STAGE ONE -- Step 2: Identify Lead Users and Heavy Users in Each Market Segment
These questions could really be asked in step one.

- Identify experts
  - Whom do you regard as the person most expert in the use of this product, service, or process?(Git06,ch14)
  - Whom do you turn to when facing difficulties with this product, service, or process?
- Once the external and internal expert(s) have been identified, the following questions:
  - TODO
    - Who are asked these questions? the lead users or the people in the parking lot or those that have identified the lead/heavy users
    - What is the point of these questions?
    - Who are the 'experts'? the lead/heavy users?
  - What environment, images, emotions, needs, and wants come to mind when you think of lead users of this product, service, or process? Heavy users?
  - For what purpose do lead users use this product, service, or process? Heavy users?
  - How do lead users use this product, service, or process? Heavy users?
  - Who do you regard as the person who exhibits the most ingenuity with the product, service, or process? How do they exhibit ingenuity?
  - What are the characteristics of a lead user? Of a heavy user?
- the experts are asked how lead and heavy users would benefit from resolving the problems that exist with the current product or service.
- the team members construct a 'Lead User and Heavy User Characteristics by Market Segment' matrix
- Identification of Lead Users and Heavy Users.
  - TODO There are two approaches for identifying lead users and heavy users.
  - ask experts to insert names and addresses of lead users and heavy users in a "Lead User and Heavy User Characteristics by Market Segment" matrix.
  - In the second approach, for each market segment, team members develop a questionnaire based on "lead user" and "heavy user" characteristics.
  - The questionnaire should be distributed to a large sample of regular users.
  - Analysis of the questionnaire data involves doing a cluster analysis to identify lead users and heavy users.(Git06,ch14)

- Lead users: are consumers of a product, service, or process who are months or years ahead
of regular users in their use of the item and will benefit greatly by an innovation.(Git06,ch14)
  - Lead users are useful for identifying the unknown needs and wants of regular users necessary for creating innovative new features of existing products, services,or processes.
  - For example, a lead user of a hair dryer may attach a portable battery pack and use it as a body warmer at football games played in cold weather.
- Heavy users: are useful for identifying the needs and wants of regular users necessary for improving existing products, services, or processes

#### STAGE ONE -- Step 3: Collect "VoU" and "VoC" Data Concerning Circumstantial Issues from Each Market Segment

gather "Voice of the User" and "Voice of the Customer" data by asking the following questions:
1 What emotions come to mind when you think about the product, service, or process?
1 What needs and wants come to mind when you think about the product, service, or process?
1 What complaints or problems would you like to mention about the product, service, or process?

- Voice of the User: Gathered from the lead users.
- Voice of the Customer: Gathered from the heavy users.

#### STAGE TWO -- Step 4: Classify VoU and VoC Data as Circumstantial or Product-Related Data for Each Market Segment

As team members collect circumstantial
data, they also accidentally collect product-related data. Product-related data identifies
the current expectations and perceptions of lead users and heavy users.
This step involves classifying the collected data into product-related data.

- Product related data: Used for Level A studies.
- Circumstantial data: Used for Level B and C studies.

Classifying data as product-related or circumstantial takes practice.

- Product-Related Data
  - Puts sign on windshield: Engine won't start.
  - Stop people from backing out of parking spaces.
  - Add additional spaces.
  - Create one-way lanes, not two-way lanes, in parking lots.
  - Stop dangerous driving via patrols.

- Circumstantial Data
  - I am so annoyed and pissed off at being forced to drive like a manic.
  - I get anxious when I realize I have to come to the university and find a parking spot.
  - Annoyance.
  - Crowded.
  - Dangerous
  - People back up without looking. I beep my horn, but they don't hear me.
  - Racing to get to a spot before someone else.
  - Why aren't there more accidents?
  - I always try for a legal spot first.
  - Parking garage was full when I went to use it. I never went back to it.
  - The flow of traffic is crazy and scary.

#### STAGE TWO -- Step 5: Determine the Critical Circumstantial Issues to Regular Users in Each Market Segment

Step 5 creates a survey that is given to a large sample of regular users to identify which circumstantial issues are critical to them. This is done when a large amount of circumstantial data results from Steps 3 and 4.

#### STAGE THREE -- Step 6: Determine the Focus Point for Each Circumstantial Issue in Each Market Segment

- Focus points: are the underlying needs and wants (themes) upon which circumstantial issues are based.
- circumstantial data point: Afinity grouping

They are identified by using:
1 Create affinity diagrams: See also: AffinityDiagramCreation
1 organize the raw circumstantial data into:
_ major circumstantial themes.
_ TODO V What are these three entries???
_ system
_ minor circumstantial themes.
1 Identify focus points
a. technical investigations
_ Ask Tech Experts about a circumstantial data point
a. lateral thinking.
_ Use ConceptFanTool to identify the focus points
_ Within each subject use the LateralThinkingHabbits to leverage the optimal for each subject.
_ So when asking the question: 'What alternative ways of achieving this purpose are there?' \* Is that then when we in the concept fan take a step back, and then come up with newpoints?

| Raw Circumstantial Data | Affinity Diagram Circumstantial Themes and Their Raw Data Points| Focus Points |
| | | |

Is the step back a kind of hidden 'Why'???

- reference points: are general and nonspecific ways of doing things
- Direction: very broadest reference point.
_ The difference between a reference point and a direction is in the broadness of the reference point.
- Alternatives: ( Other ref point, found by going one step up from the org ref point, reference points
_ What (or the req) , and a direction \* How (Implementation)

Focus Point-Encourage people to get to campus other ways (e.g., by bicycle). Lots of students and faculty live within easy cycling distance. But in order for a large number of people to commute by bicycle, some changes would be helpful.

- Cognitive Image-Develop a bicycle-friendly campus (bike pathways and racks, and shower facilities for sweaty bikers).

- WHAT: (Initial Focus Point) Parking Creates Feelings of Stress Anger over time to find a parking space. Fixed spaces and variable demand creates a tense and frustrating environment.
- WHY: (Final Focus Point) Uncontrolled flow of traffic patterns create negative environment.
- How: (Cognitive Image) Create lots with one entrance and one exit. Install a counter system that adds one car to the count upon admission and subtracts one car from the count upon exiting from the lot. ...

#### STAGE THREE -- Step 7: Develop Cognitive Images (CTQs) for Each Focus Point in Each Market Segment

This step actually creates potential innovations by translating focus points (user's underlying and unexpressed needs and wants) into detailed, unambiguous, qualitative statements of needs and wants in the language of design engineers.
These statements are called cognitive images (CIs) or CTQs.
The pathways available to translate focus points into cognitive images (CTQs) include:

- restating a focus point into one or more obvious actionable and designable ideas;
- design engineers using technical knowledge to restate a focus point into one or more obvious actionable and designable ideas;
- experts in the field under study use their product knowledge to restate a focus point into one or more actionable and designable ideas;
- team members use the "alternatives" or "concept fan" techniques to restate a focus point into one or more actionable and designable ideas.
  - uses each focus point as a reference point to create new alternatives as in Step 6
