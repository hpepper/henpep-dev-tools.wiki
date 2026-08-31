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

| ITP        | 6SigFinancial | QFD      | xPoint | Topic                                  | DMADV                 | EndDoc                     | Description                                                     |
| ---------- | ------------- | -------- | ------ | -------------------------------------- | --------------------- | -------------------------- | --------------------------------------------------------------- |
| ItpPhase0  |               |          |        | SwDevFitpPgPhase0InitialCharter        | SixSigmaDmadvDefine   | InitialCharter             |                                                                 |
| ItpPhase1  |               |          |        | ProjectHopper                          |                       | InitialFinancialEstimate   |                                                                 |
| ItpPhase2  | Stage1        |          |        | SwDevFitpPgStage1OpportunityAssessment | SixSigmaDmadvDefine   | SixSigmaCharterTable       | Opportunity assessment.                                         |
| ItpPhase3  |               |          | x15    | SwDevFitpPgStage1bProtoTyping          |                       |                            | Prototyping/Blitz                                               |
| ItpPhase4  | Stage2        | QfdStp1  |        | SwDevFitpPgStage2ProductDefinition     | SixSigmaDmadvMeasure  | First part of FIP          | Market analysis and product definition.                         |
| ItpPhase5  |               |          |        | TechnicalWhitePaper                    |                       | Tech White Paper           |                                                                 |
| ItpPhase6  | Stage3        | QfdStp15 |        | SwDevFitpPgPhase5BusinessSelection     | SixSigmaDmadvAnalyze  | Last part of FIP           | New product concept finalized.                                  |
| ItpPhase7  | Stage4        | QfdStp25 | x13    |                                        | SixSigmaDmadvDesign   | 11 part of FIP             | Design of the new product and supporting manufacturing process. |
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
- ItpPhase1 - ProjectHopper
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
  - Write _Marketing specification_ See the SyRS creatuib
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

1 Idea
1 Key customers identified
1 Initial value proposition identified
1 Initial assessment of returns complete
1 Check for strategic fit complete
1 Project team identified
1 Preliminary market assessment / segmentation complete
1 Preliminary technical assessment complete
1 Initial risk assessment acceptable
1 Project charter written
1 Stage gate system identified
1 Gate 1 review
1 --
1 Assemble project team
1 project schedule complete
1 Gather marketing and technical information from prior ???
1 Initial financial value
1 Target customers identified
1 Value chain mapped
1 Value proposition identified
1 market segmentation
1 market FMEA
1 SWOT
1 Product positioning map
1 market perceived quality profile
1 Customer selection matrix
1 Customer interviews
1 Image KJ analysis
1 Requirements KJ
1 Relative Importace questionaire
1 Ideation
1 Pugh concept selection
1 QFD 1
1 Gate 2 Review
1 --
1 Design FMEA
1 QFD 1.5
1 Marketing plan complete
1 Customer sampling plan
1 Supplier capability
1 Initial technology plan complete
1 initial manufacturing plan complete
1 financial value
1 Monte carlo risk analysis
1 Business plan developed
1 Gate 3 Review
1 --
1 QFD 2
1 QFD 2.5
1 Process mapping
1 Identify key measyrement system
1 QFD 3 or C and E Matrix
1 Process FMEA
1 MSA conducted on key process variables
1 Multivari analysis
1 DOE
1 Process capability
1 Critical parameters management plan developed
1 Multi response opimization
1 scale-up plan
1 customer sampling plan
1 Gate 4 Review
1 --
1 Control plan
1 Update standard operating procedures
1 Capital Project schedule/risk analysis(monte carlo simulation)
1 Capital Project cost / risk analysis(monte carlo simulation)
1 Statistical tolerancing / Reliability engineering
1 Advanced process control strategy developed
1 customer sampling plan
1 start-up
1 training for manufacturing complete
1 training for sales force complete
1 Gate 5 Review
1 --
1 Post launch follow-up
1 Gate 6 Review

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
  - Feature #1 xxx
  - Feature #2 xxx
- x11 recomendations
  - Deployment scope
- ROM estimation guidelines
- X111 feature implementation propose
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
    - Allocation for feature #1 xxx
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
