# SW Dev itp Pg Stage 2 Opportunity Assessment


## Introduction

### Purpose

Help describe how to gather the VOC+VOB and consolidate the information and write up the business worthiness of the project.

### Vocabulary

- AHP - Analytic Hierarchy Process.
- CVT - Customer Voice Table. Translate raw verbatim statements and observations into positive, solution-independent statements of customer benefits/needs
- DFSS - Design for Six Sigma.
- [Gemba](https://en.wikipedia.org/wiki/Gemba) - a Japanese term that means "the actual place" where work gets done and value is created.
- HOQ - House of Quality.
- KANO -
- KJ Analysis
- QFD - Quality Function Deployment.
- VOC - Voice of the Customer.
- VOCT - Voice of the Customer Table.

### Overview

Consists of

- SixSigmaDmadvDefine
- WritingTheCharter
- SixSigmaCharterTable

TODO should it also contain the first VOC and QFD?

VOC is part of this.


The purpose of this phase is to document the business worthiness of the project.

When this phase is over the Business project team will be able to give this project a go or no-go.

- Project is picked out of the project hopper.
- SixSigmaDmadvDefine is followed.
- The SixSigmaCharterTable is filled out.
- The Business project team evaluates the project based on the project charter, the out come can be one of:
  - Project is dropped.
  - Project is put back in the hopper, e.g. technological advancement is needed before the project is viable.
  - Charter needs more work, some areas might need more substance.
  - Project is accepted and passes on to SwDevFitpPgStage1bProtoTyping/SwDevFitpPgStage2ProductDefinition

In this stage( 'Opportunity Assessment' (Stage-Gate 1) ), projects identified based on the strategic and operating plan flow from the project hopper into the beginning of the commercialization process.

The commercialization team should be careful not to formalize final product solutions at this point, because much additional Voice of the Customer and product concept development work will follow.

It is sufficient at this point to have a general idea of the product that the market will value.

- Is it real?
- Can we win?
- Is it worth it?
  Any no, and the project should be killed.

## Gathering VOC

TODO where does KANO fit in?

Follow:

- SixSigmaDmadvDefine
  - Identify VOC(in the SixSigmaDmadvDefine)

- Customer Interviews: Conduct interviews with targeted customers to capture raw customer verbatims—their exact spoken statements—without introducing solution bias.
- Going to the Gemba (Direct Observation): Visit the actual location (gemba) where customers perform their work or use the product.
  - Observing customers firsthand in their real-world environment reveals context, operational struggles, and unstated problems that customers may fail to articulate during standard interviews.
- Historical Sources: Analyze customer complaints, warranty records, service logs, and praise regarding existing offerings.
- Capturing Environmental "Images": Record non-verbal, visual observations (images) during plant tours or site visits—such as workers struggling with manual tasks, cramped conditions, or makeshift workarounds.
- Indirect Sources: Use structured mail, telephone, or digital surveys to gather feedback across broader target segments.


### Customer Interviews

- let the customer list what they want
- let them explain what they do now

### Observing customers firsthand


### Historical Sources

- Complaints
- Praise


## Translating and Processing Raw VOC Data

- Customer Voice Table (CVT): Translate raw verbatim statements and observations into positive, solution-independent statements of customer benefits/needs.
- Structuring Needs (KJ Analysis / Affinity Diagrams): Organize qualitative customer statements from the bottom up into logical clusters using the KJ Method to reveal the customer's natural cognitive structure.
- Hierarchical Organization and Prioritization: Arrange customer needs into a Hierarchy Diagram (primary, secondary, and tertiary levels) and quantify their relative importance using the Analytic Hierarchy Process.
- Validation: Validate the identified customer needs and relative importance weights directly with target users through Relative Importance Surveys before commencing matrix design work.

### Customer Voice Table

Purpose: get to the true needs/requirements.

- Enter each input(Interviews, Observations, Historical sources)
- Strip away solution bias
  - Customers often ask for specific technical solutions or features rather than articulating their true needs
    - (e.g., asking for "tinted glass" instead of "privacy").
    - Sort features, hardware/software functions, cost limits, or technology choices out into their respective non-need columns
      - TODO what does this mean?
- Identify what outcome or goal the request desires.
  - What benefit are they seeking, or what opportunity are they trying to enable?
- Link related entries
- KJ analysis?
  - cppWdfss-ch16-kj_analysis.pdf
- Formulate the customer requirements/needs
  - Customer Requirements / Needs: Formulate 1 to 5 benefit-focused, factual, solution-independent statements describing what the customer really needs

### Populate the What of the HOQ

- TODO kano diagram population
  - What do we use the kano diagram for and where?
  - Uncovering Different Levels of Customer Needs (Kano Model).
  - When gathering feedback, customers express different types of quality attributes:
    - Expected Needs/Fitness to Standard:
      - Basic requirements that customers take for granted when present, but cause extreme dissatisfaction when missing[15].
      - Because customers rarely request these explicitly, 
        - customer complaints serve as the primary source for identifying missing expected quality.
    - Desired/Normal Needs (Fitness to Use):
      - Explicit attributes that customers actively request and evaluate competitively (e.g., lower price, faster transaction speed, higher storage capacity).
    - Latent/Delighter Needs (Fitness to Latent Expectations): Unspoken, hidden needs that deliver pleasant surprises[17][18].
      - Customers cannot ask for delighters directly because they are unaware of what is possible.
      - These can only be uncovered by observing customer usage directly in the gemba.

- Group the extracted needs using an Affinity Diagram (the KJ Method) and organize them into a Hierarchy Diagram
- Rank the needs using the Analytic Hierarchy Process (AHP) or relative importance surveys
- Populate QFD Matrices: Transfer the prioritized customer needs directly into the left side ("Whats") of the House of Quality (HOQ)


- TODO next prompts: Would you like to see a fully worked example of a CVT for a specific product, or move on to creating an Affinity Diagram/KJ Analysis for customer needs?

### Validating VOC data

## Filling in the Charter

Charter template at: SixSigmaCharterTable

TODO V - Also see WritingTheCharter for how to fill out the content.

- Mission statement: A single sentence capturing the essence of the product. It can be hard to produce a mission statement, ...Preferably sum up the project in a single sentence.Memorable feature: What does the Company/Product provide to the customer that can be summed up into a single line. A Mission statement can:
  - Be an inspiration to the team/participants.
  - Provide a summary of what the project is about.
- Opportunities: What opportunities might present them selves if this projects is executed. \* %X% TODO V Does it have to be successful in order for the opportunities to present themselves?

## Opportunity tollgate

If the project receives an overall passing score but an individual item is very weak, the gatekeeper has the right to deny passage through the gate until an acceptable score on that item is received.

A disciplined approach to assessing the key items contained in the scorecard will minimize business risk as the company selects projects for further commercialization work.

As a final step, all projects passing the Gate 1 review should have a well-defined project charter. Figure 5-3. Stage-Gate Scorecards: Gate 1

- Product concept identified
- Are the customer real
- Will the customer buy
- Can we make the product better than the competition.
- Are the returns acceptable.
- Can we make the product at a reasonable cost.
- Does this project fit our strategy?
- Are resources available and assigned.
- Has a project charter been written.
- Preliminary market assessment/segmentation complete.
- Preliminary technical assessment complete.
- Value proposition identified.
- Initial risk assessment acceptable.
