# QFD

- See also SixSigmaDmadvMeasure

(Bij07,p6): Problem solving methods focus on reducing defects, is like "Scraping burnt toast"
-- Dr. Deming.

Quality isn't the absence of defects but the presence of value.

## Introduction

### Purpose

### Vocabulary

- HoQ - House of quality.
- QFD - Quality Function Deployment

## Phase 1: The "House of Quality" customer attributes/quality characteristics matrix.

See also: (Git06, ch5.5)

This matrix answers the question "What does a "good product" mean to our customers?"

The definitions of goodness contained in the customer attributes are mapped into the quality characteristics of the product.

So this is where the "voice of the customer" represented by the product attributes is translated into the language of the product quality characteristics.

- VOC
- Regulatory Req
- Customer Importance Rating
  - Can I use Kano here?
- Customer rating of Competition
- Technical Descriptors - Voice of the Engineer
  - Hvad med VOB? Is that a later phase?
- Direction of Improvement \* Is that like increase/decrease?
- Relationship Matrix
- Organizational difficulty
- Technical analysis of competitor Product
- Target values for Technical Descriptors
- Corelation Matrix
- Absolute Importance

### Room 1 in the House of Quality

Room 1 is used to identify, list, and weight primary, secondary, and tertiary "Voice of the _Stakeholder_" data and benchmark data by stakeholder segment. Examples of stakeholder segments are(Git06, ch5.5):

- Voice of the Customer by market segment.
- Voice of the Employee by employee segment (top management, middle management, supervisors, employees).
- Voice of the Investor by investor segment.
- Voice of the Supplier by type of supplier.
- Voice of the Sub-Contractor by type of sub-contractor.
- Voice of the Regulator by regulator.
- Voice of the Environment.
- Voice of the Community.

- list the cognitive images (features) for each stakeholder segment using a systematic (tree) diagram (primary voice, secondary voice, and tertiary cognitive image).
- System:
- Component lvl A:
- Component lvl B:
- Component lvl C:
- Feature or Service:
- identify the Kano category for each tertiary cognitive image.
- weight each stakeholder segment on a 0.0 to 1.0 scale, such that the sum of the weights equals 1.00. \* Internal experts develop these weights based on revenue or other considerations.
- establish 0.0 to 1.0 weights for the cognitive images within a stakeholder segment that sum to 1.0.

### Room 2 in HoQ - Competition

Room 2 compares your organization with best-in-class organizations with respect to each
cognitive image.

Room 2 is not always appropriate in a House of Quality; for example, a new product, service, or process
might not have any competition.

- select a sample of stakeholders from each segment, administer a survey to the selected individuals or organizations.
  - in each segment using a rating scale for the importance of each cognitive image (1 = very unimportant, 3 = neutral, 5 = very important),
  - and compute the average importance rating for each cognitive image for each stakeholder segment.
- rate each competitor's performance on each cognitive image.
  - list the "best of the competition" in the columns of Room 2 (list created by internal experts).
    - "Best of the competition" organizations are market share leaders, innovative providers in respect to quality, cost, service, delivery, safety, environment, and more.
  - rate each 'best competitor' on each cognitive image for each stakeholder segment.
  - The same rating scale is used as the one in the stakeholder survey earlier.
- compare and contrast all organizations on each cognitive image by stakeholder segment.

### Room 3 in the House of Quality

Room 3 is used to translate each cognitive image into one or more product, service, or process CTQs.

CTQs are identified using:

- Product, service, or process knowledge.
- Benchmark information.
- Data from existing QFD tables for similar designs

Team members can ask: "How might we meet the need or want stated by this "Voice?"
There are three basic types of relationships between cognitive images and CTQs:

- One cognitive image to one CTQ.
- One cognitive image to many CTQs.
- Many cognitive images to many CTQs.

Room 3 encourages team members to ask the following set of questions about each CTQ, for each stakeholder segment:
$ Can we measure this CTQ?: If we can measure the CTQ, how will we measure it and how will we ensure data integrity? If there are different methods and people involved in collecting the measurements, can we perform a Gage R&amp;R (i.e., a repeatability and reproducibility) study on this measure of how well we are achieving the CTQ requirement?
_ Is this CTQ important to one or more stakeholder groups?
_ Does it relate to one or more cognitive images?
_ Will improving this CTQ improve the product, service, or process?
_ Will the stakeholder pay to collect and analyze data on this CTQ?
$ Is the CTQ easy to understand?:
_ Can employees interpret the measurement associated with the CTQ?
_ Do employees understand why the CTQ is important to stakeholders?
$ Does the CTQ have a direction?:
_ Does the CTQ have a nominal value and specification limit(s)?
_ Does the CTQ assist in good, cost-effective, timely decision making?

TABLE 5.4 Examples of Relationships Among Cognitive Images and CTQs
|Cognitive Image(s) |CTQ(s)|
|_One-to-One Relationship_| |
|Guaranteed on-time arrival at destination by shuttle bus.| Arrival at destination within 15 minutes of arrival to shuttle bus station|
|^| (% of riders arriving at destination within 15 minutes of arrival to shuttle bus station).|
|_One-to-Many Relationship_| |
|Create a Visitor's Center in the Ponce de Leon parking garage.| CTQ1&#8212;Fifty additional parking spaces reserved for visitors (Y/N).|
|^| CTQ2&#8212;Information Center to answer questions and provide directions(Y/N).|
|^| CTQ3&#8212;Kiosk for bookstore (U of Miami paraphernalia) (Y/N).|
|^| CTQ4&#8212;Kiosk for Admissions (U of Miami brochures and bulletins)(Y/N).|
|^| CTQ5&#8212;Kiosk for food services (vending area) (Y/N).|
|^| CTQ4&#8212;Shuttle car service for VIP visitors (Y/N).|
|_Many-to-Many Relationship_| |
|Cease using the services of a towing company. End the $80 towing fee.| Begin "booting" cars that were previously towed (Y/N).|
|^| Charge a $50 booting fee (Y/N).|

### Room 4 in the House of Quality

Room 4 presents the relationships between the cognitive images in Room 1 and the CTQs in
Room 3, and prioritizes the CTQs by stakeholder segment.

A team of internal experts determines and presents the relationship between each cognitive image and CTQ.

It is important for the internal experts to document the logic for the cell relationship values.
If this is not done, the entire analysis may collapse under scrutiny by management.

The scale:

- 9 = strong relationship (positive or negative) between a cognitive image and a CTQ.
- 3 = moderate relationship (positive or negative) between a cognitive image and a CTQ.
- 1 = weak relationship (positive or negative) between a cognitive image and a CTQ.
- 0 = no relationship (blank cell) between a cognitive image and a CTQ.

1 calculate each weighted cell value by multiplying each cell relationship value by its appropriate row importance rating.
1 compute the column totals for each stakeholder segment by adding the weighted cell values down the column for each CTQ.
1 compute the weighted column total for each CTQ overall stakeholder segment by multiplying the segment weight by the segment column total for each CTQ and summing over all segments.
1 calculate the relative percentage for each CTQ by dividing the weighted value of each CTQ overall segment by the total of all of the weighted values for all CTQs overall segment.
1 study the empty rows and/or columns of Room 4.
_ An empty row indicates a stakeholder voice that is not being serviced by any CTQ.
_ This represents the opportunity to fill an unmet stakeholder need or want.
_ An empty column indicates a CTQ that is not related to any stakeholder need or want.
_ This represents an opportunity to eliminate an unnecessary CTQ.

### Room 5 in the House of Quality

- It helps to uncover perceptual problems with your product, service, or process, rather than technical problems.

Room 5 is used to compare your organization with the best-in-class organizations with respect
to each CTQ (use internal experts and benchmarking to make the comparisons).

Room 5 assumes that there is a benchmark product, service, or process. However, if no benchmark exists, as in
the case of a new invention, then Room 5 is vacant.

Room 5 involves team members assessing the perceived or actual performance of your organization
and best-in-class competitors for each CTQ.

- Internal experts use a 1 to 5 scale to score the performance of your product, service, or process using benchmark data.
- Internal experts use another 1 to 5 scale to score the performance of your best-in-class competitor's products, services, or processes using benchmark data.
- Frequently, team members only benchmark 50% of all CTQs.

### Room 6 in the House of Quality

Room 6 is used to set target (nominal values) and specification limits for each CTQ .

Establish targets (nominal values) and specification limits for each CTQ, using:

- product
- service
- process knowledge
- technical expertise.

$ Targets (nominal values): identify the ideal level of performance necessary to satisfy stakeholders,
overall or by stakeholder segment.

- Unaffected/untainted by:
  - not on company constraints.
  - not set on current or projected process capability.
    $ Specification limits: are developed by determining the minimum (LSL = Lower Specification Limit) and/or maximum (USL = Upper Specification Limit) level of performance that will satisfy the customer.
  - They identify the performance at which a product, service, or process is deemed nonconforming.
  - Recall, this is called the "goal post" view of quality

Team members should set to surpass the needs and want of relevant stakeholder segments.

- Some Six Sigma professionals define CTQs as specifications (Max 70dB at highway speed)
- or others define CTQs as general needs("quiet" car riding) with specifications identified later.

- A one-sided specification limit is an upper or lower boundary on the acceptable performance of a quality characteristic (CTQ or CTP).
- A two-sided specification limit is an upper and lower boundary on the acceptable performance of a quality characteristic (CTQ or CTP).

| _Waiting Time_ | _Very Satisfied (1)_ | _Satisfied (2)_ | _Neutral (3)_ | _Dissatisfied (4)_ | _Very Dissatisfied (5)_ |
|00&lt;15 min. | 100 | 0| 0| 0| 0 |
|15&lt;30 min. | 95| 5| 0| 0| 0 |
|30&lt;45 min. | 25| 50| 25| 0| 0|
|45&lt;60 min. | 0| 0| 0| 75| 25|
|60&lt;75 min. | 0| 0| 0| 0| 100|
|75 + min. | 0| 0| 0| 0| 100|

- an upper specification limit of 30 minutes is acceptable, if a 5% not "Very Satisfied" rating is acceptable (USL = 30).
- if a 5% not "Very Satisfied" rating is not acceptable, the upper specification limit is 15 minutes (USL = 15).

| _Waiting Time_ | _Very Satisfied (1)_ | _Satisfied (2)_ | _Neutral (3)_ | _Dissatisfied (4)_ | _Very Dissatisfied (5)_ |
|4 days early |0 |0 |0 |0 |100|
|3 days early |0 |25 |50 |25 |0|
|2 days early |60 |40 |0 |0 |0|
|1 day early |98 |2 |0 |0 |0|
|On time |100 |0 |0 |0| 0|
|1 day late |95 |5 |0 |0 |0|
|2 days late |50 |50| 0| 0 |0|
|3 days late |0 |25 |50| 25| 0|
|4 days late |0 |0 |0| 0 |100|

that 1 day early is the LSL and 1 day late is the USL
on number of days a delivery can be off target before there is serious erosion in the level of customer
dissatisfaction. A stricter interpretation may indicate that only on-time delivery (0 days
early or late) is acceptable to customers. The specification depends on what the company is trying
to achieve with the product, service, or process.

### Room 7 in the House of Quality

Team members use Room 7 to quantify and study the relationships among the CTQs and to create trade offs among the CTQs.

1 establish the directional goals for each CTQ, using the following scale:
_ (+) = customer satisfaction increases as we increase this CTQ.
_ (0) = customer satisfaction increases as we get closer to target for this CTQ.
_ (-) = customer satisfaction increases as we decrease this CTQ.
1 state the strength of the relationship between CTQ pairs in the triangular portion of the table, using the following scale:
_ (++) = strong positive relationship between a pair of CTQs.
_ (+) = moderate positive relationship between a pair of CTQs.
_ (-) = moderate negative relationship between a pair of CTQs.
_ (- -) = strong negative relationship between a pair of CTQs.
1 define tradeoffs between negatively related CTQs. This requires much time and thought to satisfy the conflicting needs and wants expressed by the CTQs.
_ Customer's needs and wants, not organizational constraints, should be considered when creating tradeoffs between negatively related CTQs.

$ Deploying Stakeholder Voices Beyond CTQs.: Team members deploy the various "Voices of Stakeholders" beyond the CTQs into product parts or service steps, manufacturing or delivery operations, and production or service requirements. The construction of a cascading set of QFD matrices entails a significant amount of effort (see Table 5.13). It is important that the effort be justified by financial or customer satisfaction benefits.

## 2. Phase 2: The Parts Deployment quality characteristics/parts characteristics matrix.

This matrix answers the question "What parts of the product deliver the quality characteristics our customers want?"

Critical quality characteristics are mapped into parts and their characteristics.
(Note that the design, and therefore the necessary parts, is already determined. There is no design in the software
development sense in this model, as a parts supplier in a build-to-print environment cannot do systems design; it can only upgrade the existing product. It is constrained to only make changes within parts or within its production process.)

## 3. Phase 3: The Process Planning part characteristics/process parameters matrix.

This matrix answers the question "Where in our manufacturing process can we affect the critical parts characteristics?"

Critical parts characteristics are mapped into process steps and parameters. So this is where the "voice of the customer," translated into critical process steps and parameters, reaches the factory floor.

## 4. Phase 4: The Production Planning process parameters/production requirements matrix.

This matrix answers the question "What should the production plans, procedures, and inputs be for the key process operations to produce the key parts (with their critical characteristics) to satisfy the customer?"

So now the "voice of the customer" has reached the machine operators, and it determines the settings on the production machinery.

In software development, when we are making design
decisions during the design phase and are choosing
which implementing technology to use, it is useful and
appropriate to examine logical or design conflicts&#8212;and
the roof can be helpful. But that is in the design phase,
not in the analysis phase, and the "House of Quality" is
an analysis phase matrix.

# QFD 1

See also: SixSigmaQfd.

DFSS Philosophy: Critical decisions should be based on customer needs, data and proper analysis(Fic10,c4, p44).

Input to this:
a. Requirements KJ.
a. Relative Importance Questionnaire.
a. Optional: invention
a. Ideation
a. PughMatrix Selection.

Then:

- QFD1
- Design FMEA
- QFD 1.5

QFD Initial steps according to (Fic10,c3,p42), (Fic10,c6,p92).
1 Gather VOC
a. Also gather VOB (Though it is not on the official list)((well maybe because VOC is _very_ broad in the QFD context)).
_ Prepare for and visit customers. (See also (Fic10,c16)).
_ Gather all customer voices, positiv and negative.
_ Gather customer complaints.
1 Analyze the VOC
a. Sort the VOC into major categories
_ Needs and Benefits
_ Substitute Quality Characteristics
_ Reliability Reqruirements
_ other
a. Structure the needs in an AffinityDiagram.
a. Arrange the needs in the Customer Requiremetns section.
1 Define Customer Priotitzed needs.
1 Validate customer needs.
1 Begin the HoQ work.
_ Create the "Customer Needs and Benefit" section.

## QFD phase 1 process

### Prepare for and visit customers

(Fic10,c6,p91)

Se also the Greenbelt book notes on getting customer feedback.
About the importing thing was the information that came up as side-notes/comments during interviews.

listening only, and not trying to solve any problems that may be discussed or observed(Fic10,c6,p93).

- Do a discussion guide, developed aroudn open-ended questions. See (Fic10,c17).
- Observe

The result of the interviews is a set of customer phrases and image descriptions representing the customers� wants and needs.
The customer phrases will initially be a mixture of:

- true needs
- most-favorite and least-favorite product features
- complaints
- suggestions
- and other types of comments.

### Analyze the VOC

See also:

- ExtractRequirementsFromVoc
- FiveWhys

#### Sort the VOC into major categories

(Fic10,c6,p95).

- ID: Link back to source of the phrase. Customer interview, date or other.
- Customer demographics: Info on the source of the req.
- Customer need: Seems like it has to be cooked down to one word. (How on earth can you do that? one sentence yes, one word???)
- Use: Information that describes the situation in which the product is used.
  - What:
  - When:
  - Where:
  - Why:
  - How:
  - I/E: Internal or external source. If a company employee adds some data then it is (I).
  - Data: The actual sentence used.

| Id | Customer demographic | Customer need | Use ||||||||||
| ^ | ^ | ^ | What || When || Where || Why || How ||
| ^ | ^ | ^ | I/E | Data | I/E | Data | I/E | Data | I/E | Data | I/E | Data |
| | | | | | | | | | | | | |

In Part 2, the customer phrases are placed in one list or another depending on whether the phrase is a true
customer need, a suggested or requested product function, or any of the other categories the development team
may be interested in(Fic10,c6,p96).

Catergories:
$ Needs:
_ Example of a VOC that is tied to the product(autombile)
_ Responsive to my foot pressure on the accelerator pedal
_ Interviews attempt at getting to the core of the request:
_ "If it was responsive to foot pressure on the accelerator pedal, how would you benefit from that?"
_ Seems a bit like FiveWhys methology.
_ Benefit shifts the focus toward the customer and away from the Technical Response(Fic10,c6,p97).
$ SQC: solution-independent descriptions up front provide the best chance for creative solutions later on(Fic10,c6,p97).
$ Functions: Functions are descriptions of ways in which the product or service operates(Fic10,c6,p98).
$ Reliability Requirements:
_ In the Kano model, reliability needs are classified as Dissatisfiers.
_ Customers are very dissatisfied when products or services cannot be relied upon, but are not highly satisfied just because they can be relied upon.
$ Target values: Target values are indications as to how much of some technical characteristic a customer wants(Fic10,c6,p99).
_ It is probably a good idea to identify 'why' the customer is asking for the particular values.
_ Verify that it the correct values the customer has mentioned, people sometimes misspeak, hours/minutes etc.(Fic10,c6,p99). \* Understand the context, it is given in(Fic10,c6,p99).

### Structure the needs

For structuring, possibly use

-
- SixSigmaObjectives

1 Arrange needs into AffinityDiagram(Fic10,c6,p102).
_ Possibly use FiveWhys to identify the groupings/categories where everything belonges.
1 Refine by using the TreeDiagram(Fic10,c6,p104).
_ Use at maximum three levels.
1 The development team chooses one level for analysis, placing that level against the left edge of the Relationships section of the HOQ(Fic10,c6,p105).

## etc

### Tools of QFD

#### QFD tools

- AffinityDiagram(Fic10,c4,p60). Bottom Up.
  - This looks very much like the sorting part of the BrainStorming process.
  - The book states that the AffinityDiagram closely resembles KjMethod
- TreeDiagram(Fic10,c4,p68). Top Down.
- MatrixDiagram(Fic10,c4,p69). Just a matrix that show relations.
- PrioritizationMatrix(Fic10,c4,p70). As MatrixDiagram but also shows the relative importance of coloumns of entries.

#### SixSigma QFD Tools

- CriticalParameterManagement(Fic10,c4,p75): QFD does the planning to meet customer needs, and CPM keeps track of all the engineering relationships and performance numbers that are developed to meet those needs, along with the amount of variability that flows up from engineering simulation, manufacturing, and supplier capabilities.
- DesignScorecard(Fic10,c4,p76): is used to assess the overall design quality against all customer requirements distinguishingit from CPM and some of the flow downward of parameters in QFD.
- MeasurementSystemsAnalysis(Fic10,c4,p77).
- FailureModeAndEfectsAnalysis(Fic10,c4,p78).
- DesignOfExperiments(Fic10,c4,p79).
- KanoModel(Fic10,c4,p80).
- PughMatrix(Fic10,c4,p80).
- ProcessMapping(Fic10,c4,p83).

#### Non-QFD tools

- InterrelationshipDiagram
- ProcessDecisionProgramChart
- MatrixDataAnalysis
- ArrowDiagram

## Various steps and stuff

Service Value, according to Quality, Cost, and Time(Fic10,c3,p48):

- Quality value added from
  - Features
  - Ease of Use
  - Performance
  - Benefits
- Minus the Costs of
  - Acquisition/Installation
  - Maintenance
  - Disposal/Recycle
- Minus the (cost of) Time to
  - Purchase or select
  - Modify or customize
  - Setup
  - Install
  - Use
  - Recycle or dispose

### TFSS

Value, according to fundamentals (Value = Benefits versus Price)(Fic10,c3,p53)
� Qualities & Benefits in
_ Performance
_ Features
_ Appearance or Aesthetics
_ Conformance
_ Reliability
_ Durability
_ Serviceability
_ Cost Savings
_ Time Savings
_ Perception (e.g., reputation, image)

- Minus Cost(s) for
  - Acquisition
  - Installation
  - Use or Operation
  - Replenishment or Replacement
  - Removal
  - Disposal or Recycling
- Minus Time to
  - Purchase the new technology
  - Unpack the new technology
  - Set up the new technology
  - Install the new technology
  - Train or learn the new technology
  - Use or apply the new technology
  - Recycle or dispose of the new technology
- Market Acceptance
  _ Introductory value proposition message(s) about the new technology
  _ Allowing or facilitating existing customer behaviors
  _ Enabling technology for markets not previously open
  _ Disruptive technology in underserved markets
  _ Needs satisfaction for prospective customers of the new technology
  _ Reshaping the supply chain or business model, creating new advantages
  _ Acceptance of the new technology in first/early adopter market segments
  _ Definition of market volume segments of the new technology
  Technology must be assessed against Maturity, Value, and Likely Market Acceptance
- Maturity
  $ Robustness: How robust is this technology in its suitability when there are small variations in suppliers, materials, and processes?
  $ Tunability: Can the technology be fine-tuned as it gets into product development?
  $ Supply-Chain Development: Is there more than one source?
- Value, according to the three of the directed evolution laws of TRIZ6
  $ Law of Ideality: How well does this new technology move the system(s) involved towards an "ideal function"? Versus alternatives? The ideal function is that which accomplishes the primary system objective with virtually no resources and in virtually no time. Think of the contrast between on-demand movies at home versus going to the theater in terms of cost, time, and travel investments.
  $ Law of Dynamization: Does this technology make system elements more dynamic? Folding knives versus fixed-blade knives are a simple example of this, allowing for the elimination of a sheath and instead carrying the knife in one�s pocket.
  $ Law of Flexibility: Does this technology create a more-flexible system overall? For example, technologies that allow creating an MP3 player inside a cellphone allows for one product serving two functions(calls and music).

(Fic10,c3,54)
1 gather all technologies from your R&D experts that may be on the near and far horizons and rank them (VOT/VOE).
1 gather a list of all market segments in the near and far horizons from key marketing analysts (VOM).
1 Rank all technologies on the horizons
_ 1. Potential disruptive technology8�not yet feasible
_ 2. Disruptive technology�feasible, not yet practical
_ 3. Disruptive technology�feasible, practicality demonstrated, not yet in products
_ 4. Disruptive or other technology�feasible, practical, in emerging products
_ 5. Disruptive or other technology�mainstream and practiced in other products.
1 Rank all market trends on the horizons
_ 1. Potential emerging or new market trend�entry not feasible
_ 2. Potential emerging market�entry feasible but not practical
_ 3. Emerging, feasible market�entry is early but carries some risks
_ 4. New market�entry is warranted, risk of being late is on horizon
_ 5. Developed or developing market�competitors already have presence
1 To evaluate the synergy between market trends and technology trends using a matrix or a graph, multiply the anks for each technology in each appropriate market segment

| Technology Idea & Target Market | Technology Rank | Market Rank | Combined Score |
| Tech 1, Market 26 | 4 | 4 | 16 |
| Tech 1, Market 23 | 4 | 5 | 20 |
| Tech 3, Market 26 | 3 | 4 | 12 |
| Tech 3, Market 23 | 3 | 5 | 15 |
| Tech 4, Market 21 | 2 | 4 | 8 |

Roadmap Development(Fic10,c3,p55)
1 Define what�s important in market, business, and technology trends
1 Invent/Innovate along the lines of current and feasible trends and voices
1 Develop the technologies that look most promising
1 Optimize the technology for use in product portfolios, making it robust and tunable
1 Certify the technology for use in products and manufacturing

<!-- TO BE MOVED TO QfdStp15, when it has been created. -->

# QFD 1.5

See also: SixSigmaQfd, SixSigmaDmadvAnalyze.

Keep the customer satisfied(long-term satisfaction)(Fic10,c7,p59)

Create the PlanningMatrix; contianing a series of coloumns that represent key strategic product planning information and questions(Fic10,c7,p60)
The PlanningMatrix is used for strategic decissions about the product(Fic10,c7,p60).

1 Identify the "Importance Weighting" of each customer need.
_ Either: Ask the customer for an importance rating of each customer need.
_ Use AnalyticalHierarchyProcess(AHP) Offer a pairings of requirements to consider.
_ %T% Only combine data from a single market segment, don't mix data from different market segments.
_
1 Provide measure of customer satisfaction with available products in the market.
_ Use colour coding to distinguish between the products.
_ Use lines thorught the whole list.
_ Needs down the side, rating across (1-5).
1 Other coloumns:
_ Planned Satisfaction Rating:
_ Improvement Factor: Planned performance score - Existing performance score x ???
_ Sales Point(market leverage factor).

<!-- TO BE MOVED TO QfdStp25, when it has been created. -->

# QFD 2.5

%TOC%

See also: SixSigmaQfd, SixSigmaDmadvDesign.

VOE section.

- Coloumns:
  - Performance measures
  - Size of range
  - Technical details.
- Direction line: For each coloumn provide a direction of the requirement; decrease, increase or level.
