# Software Developement from idea to product

## Introduction

### Purpose

Describe how to get from an idea to a finished product

### Vocabulary

### References

* [](http://www.klariti.com/business-writing/Five-Steps-Effective-Business-Plan.shtml)
* [](http://en.wikipedia.org/wiki/Software_development_process)

## Overview

### Project life cycle overview

1. BusinessCaseDevelopment - %INCLUDE{BusinessCaseDevelopment}%
2. Project development/maturing
3. Developing the product
4. Product testing
5. Product launch

### Project phases

| ITP        | 6SigFinancial | QFD      | Topic                                  |  DMADV                | EndDoc                     | Description |
| ---------- | ------------- | -------- | -------------------------------------- | --------------------- | -------------------------- | ---------------------------------------- |
| ItpPhase0  |               |          | SwDevFitpPgPhase0InitialCharter        | SixSigmaDmadvDefine   | InitialCharter             |  |
| ItpPhase1  |               |          | ProjectHopper                          |                       | InitialFinancialEstimate   | |
| ItpPhase2  |  Stage1       |          | SwDevFitpPgStage1OpportunityAssessment | SixSigmaDmadvDefine   | SixSigmaCharterTable       | Opportunity assessment. |
| ItpPhase3  |               |          | SwDevFitpPgStage1bProtoTyping          |                       |                            | Prototyping/Blitz |
| ItpPhase4  |  Stage2       | QfdStp1  | SwDevFitpPgStage2ProductDefinition     | SixSigmaDmadvMeasure  | First part of FIP          | Market analysis and product definition.  |
| ItpPhase5  |               |          | TechnicalWhitePaper                    |                       | Tech White Paper           | |
| ItpPhase6  |  Stage3       | QfdStp15 | SwDevFitpPgPhase5BusinessSelection     | SixSigmaDmadvAnalyze  | Last part of FIP           | New product concept finalized. |
| ItpPhase7  |  Stage4       | QfdStp25 |                                        | SixSigmaDmadvDesign   | 11 part of FIP             | Design of the new product and supporting manufacturing process. |
| ItpPhase8  |  Stage5       |          |                                        |                       |                            | |
| ItpPhase9  |               |          |                                        | SixSigmaDmadvValidate |                            | Create buy in etc. |
| ItpPhase10 |               |          |                                        |                       | Functional Requirements    | |
|            |               |          |                                        |                       | Architectural Requirenebts | |
| ItpPhase12 |  Stage6       |          |                                        |                       |                            | |

Docs for inspiration:

1. IdeaCapture (Scott Berkun)
2. InitialCharter
3. FullCharter

* FeatureImplementationPlan
* TemplateCTaylorGameDesign
* BlastOff
* LeanDevelopment
* RequirementHandling
* Google 5 day product thing

* ItpPhase0 Init/ideation : SwDevFitpPgPhase0InitialCharter
  * Enough information to get the bearing and put the project in the hopper
  * Before you can start on the QFD you need to have decided on what the project premises are.
* ItpPhase1 - ProjectHopper
  * Estimate PNV, IRR
  * Identify how well the project fits with the Company Objectives.
* Optional ItpPhase4 TechnicalWhitePaper -
  * Investigation into solutions
  * Trying to determine what the requirement should be.
  * Appendix with how testing has been done.
  * Blitz understanding what can and cannot be done, which technologies can provide what.
  * Narrow the scope.
* ItpPhase2 Finish charter SwDevFitpPgStage1OpportunityAssessment
  * Summary is in charter form.
  * Get the Customer needs
  * This is not yet an accepted project, but now it can compete with the other projects, to see which one will be funded.
  * Develop Customer Economic Model
  * Synthesize High level business case
  * Write _Marketing specification_ See the SyRS creatuib
  * Possibly a better FMEA.
  * Work Context: shows the interfaces between your project and other people, organizations, and technology. [[http://groups.google.com/group/volere/browse_thread/thread/710c163d1641686d]]
    * Do both the current state and the desired state. To ensure all agree on where we are and where we are going.
  * TODO V Is this where the QFD is used?
* Optional; ItpPhase5 Write business case. (If you need to raise venture capital or start a business.)
* ItpPhase3 - Blastoff (Idea Accepted m15) - SwDevFitpPgPhase1Blastoff
  * Is this what produces the FIP?
  * Called Blast-off in (Rob06,c3)
    * Capture customer needs
    * Produce Major risks
    * Work scope
    * Project Goals.
  * identifies the work area the product is to become a part of.(Rob06,c3)
  * Is this where the Define phase starts?
* ItpPhase5 - Idea portfolio SwDevFitpPgStage2ProductDefinition
* ItpPhase6 - SyRS   SwDevFitpPgPhase2SyRS
  * %X% This looks like the define/measure phase
  * Customer feedback loop
  * Tech competencies
  * High level go-to-Market strategy
  * Dev Solution Plan
  * Synth detailed business plan
  * Write External system interfaces
  * Write RFP
    * Focus on Solutions, not features (Apple: iPhone User Interface Design)
    * What problem will your application solve
    * Create an application definition statement (Mission statement)
    * Summarize the intended purpose of your application (Vision)
    * Let it guide everything you do
    * Filter every aspect of your design through it
* ItpPhase7 - WAG
  * Make the initial estimates(Rob06, pn*3.4)
  * Counting Function Points: Requirement-Led Projects, ch8
* Solution Selected m13
  * QFD
* Portfolio Accepted M12
  * Write _System requirements_.
* Solution lockdown M11
* Project initiated
* System Requirements Baselined
* System Requirements Allocated
* Contract book baselined and approved.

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
1 QFD 3 or C&amp;E Matrix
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
