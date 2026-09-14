# Financial metrics

## Introduction

### Acronyms

- IRR: Internal Rate of Return
- LSL: Lower specification Limit
- NPV: Net Present Value
- Occ: Occurence C?
- RACI: Resource, Accountable, Consulted, and Informed.
- RPN: Risk Priority Number. is calculated by multiplying the estimated financial impact of the failure by the probability of occurrence.
- USL: Upper specification Limit

- Equation 1: Project After-Tax Profit \* After-Tax Profit = Annual Sales Volume x (Sales Price per Pound - Prouction Cost per Pound/Yield) x ( 1 -Tax Rate)

- Equation 2: Annual After-Tax Profit \* After-Tax profit = This is just the above equation with the example numbers.

- Equation 3: Net present value
  - NPV = - Initial Investment + SIGMA(i=1;n){ (Anual Net Income)/(1+Cost of Capital)^i }
  - n: is the number of years the project is expected to generate benefits.
  - Cost of capital: can be thought of as the interest rate charged for use of the money invested, just like borrowing the money.
  - ??? Shouldn't this be the interest the money could have generated, if invested elsewhere??? \* The interpretation of the NPV is very simple. If the NPV is positive, the value of our company will increase by the NPV value, in today's dollars, if we decide to execute this project. If the NPV is negative, we are destroying company value by the amount of the negative NPV, also in today's dollars.

The IRR is defined as the value of the cost of capital that would result in an NPV of zero.
Calculating the IRR is an iterative mathematical process that is best left to computers and calculators.

### Quantifying Project Risk

#### Cost of Commercialization Delays

- the product life cycle is determined by competitive forces, not by the quota of sales volume we need in order to make our financial commitments.
- So delays to the new product will hurt our income.
- Now, instead of receiving $6.5M in year 1, we will only receive 9/12 of $6.5M or $4.9M. So the Eq3 (Anual Net Income) is now reduced to $4.9M
- NPV = 18.7M, IRR = 28.1%
- A three-month delay in bringing a product to market may result in missing a key market window such as a model year introduction in the auto industry. In this case, a delay may even make the product obsolete before it has ever been launched.

#### Cost of Not Killing a Poor Project

One of the biggest problems in the commercialization process of most companies is the inability to kill projects. A second, related failure is the inability to prioritize resources to work only on the company's highest-priority projects. These two failure modes are directly linked. If a company fails to quickly recognize and kill projects that are doomed to failure, these projects continue to consume valuable resources but ultimately return no value. Failure to kill projects "clogs" the commercialization system, consuming vital resources that should be applied to projects that can succeed and bring value to the company.

- Cost of money spent
- Cost of resources being used
- Credibility with customers
- Credibility with investment community.

#### Cost of Poor Quality

- _Entitlement:  - can be defined as the best possible theoretical performance for a process. In bowling, entitlement is 300, a perfect game.
  - an addition to the definition of entitlement for these cases the best ever-demonstrated performance. When The best theoretical result is unrealistically high.
- _baseline:  - is the current value at which our process is operating.
  - Once baseline and entitlement have been established, the goal for the project can be determined.
- _goal:  - is determined by business management and the Six Sigma team in such a way as to significantly close the gap between baseline and entitlement.

- After-Tax Profit(ENT) = $9.0M per year
  - This is for 100% yield.
- NPV(Ent) = $35.3M

So COPQ = ($35.3M - $20.1M) = $15.2M

- IRR = ( 43.8% - 30.4%) = 13.4%

The assumptions are:

- that the waste is 10%
- Waste cannot be re-used
- waste can be disposed of without cost.

#### Calculating the Sigma Level of the Process

Equation 8:
Sigma leve = Minimum { (Operation Average - Lower Specification Limit)/(Process Standard Deviation) | ( Upper Specification Limit - Operation Average)/(Process Standard Deviation) }

Example Minimum{ (50-47)/1.8 | (53-50)/1.8} = 1.67
Average: 50 psi
USL: 53 psi
LSL: 47 psi
Std dev: 1.8 psi

In fact, even though a 6 sigma process is typically thought of as entitlement, most well-running industrial processes strive for a sigma level of at least 4.

Example Changing the USL and LSL
USL: 52
LSL: 48

Waste is now: 26.6%
After-Tax Profit(TS) = $0.95M per year
NPV(TS) = -$14.1M
After-Ta

### Cost of Long-Term Variation

While not exact for all processes, a general rule of thumb is that, over the long term, processes tend to shift by 1.5 standard deviations.

No doubt the project team will need to reduce the short-term variation of the process as well as improve control of the process in the long term.

#### Financial Sensitivity Analysis

Designing a process to be a Six Sigma performer from the start is far easier and more economically feasible than trying to improve it to that level of performance later.

#### Single Factor Financial Sensitivity

Continued work to drive the product to a Six Sigma performance level is still of interest in order to minimize the impact of long-term variation, but in the short term we can see that project value can easily be lost by mistakes in forecasting sales price, sales volume, and production cost.

#### Monte Carlo Simulation in Financial Sensitivity Analysis

---+ Chapter 4. Project Identification and Portfolio Management

## Linking Projects to Strategy

Identifying good projects begins with identifying projects that meet the needs of both the business and the customer. The needs of the business are initially determined in the strategic plan for the business

once the strategic plan is translated into an operating plan, it generally produces projects related to productivity improvement and growth

- Manufacturing Goals -> DMAIC
  - Efficiency improvement
  - Capacity Utilization
  - Costreduction
  - Income enhancement
- Growth Goals -> DFSS
  - Customer needs
  - New market opportunities
  - Technology advancement
  - Revenue and income growth

This is the Dashboard.

## The Project Charter

- Boundaries: Areas the project will and will not examin. (Sounds like Scope, to me).
- Assumptions: Initial assumptions made.

## DFSS Projects Linked to Financial Results

### Project Hopper and Pipeline Management

- Is the project opportunity real?
- Can we win if we pursue the opportunity?
- If we pursue the opportunity and win, is the result worth the effort?

---+ Project Hopper and Pipeline Management

- As the commercialization effort proceeds, the state of the technology and marketing information improves.
  - For this reason, we would expect the current NPV of a project to approach entitlement NPV as the project nears the end of the commercialization process.
- In our case, we are showing a consolidated average sigma level for projects as they proceed through the commercialization effort as a measure of technology improvement.
  - Unfortunately, the measurement of technical sigma level alone does not account for potential changes in marketing and business targets for the project.
  - Use of a maturing NPV estimate takes both technical and marketing progress into account.
- Managing the commercialization pipeline involves making sure that the expected NPV of the pipeline at each stage is balanced.
  - In this way, the business can make sure that there are no periods of drought in the delivery of new product value to the business.

## Technology Platform Projects

Often, a question arises concerning how projects related to the development of new technology platforms that do not produce immediate sales should be assessed.
Projects centered around critical future technologies should be placed into a special basic research project category and should compete with similar projects for funding.
Strategically, the business should determine the amount of the total R&amp;D budget that will be allocated for this type of future
research, depending on the nature of the business. Projects in this grouping should then be
rated on criteria such as business potential of the technology, strategic fit with the business,
and probability of success.
Market-driven projects will normally make up the majority of the development budget, but special technology-driven funding is also very important for future business success.

## Project Pipeline Scorecard

Figure 4-6. DFSS Project Pipeline Management
Project Pipeline Scorecard
Score
Product Differentiation (1-10 Scale) 7.43
Strategic Fit (1-10 Scale) 5.33
Risk Score (1-10 Scale) 5.33
Project Scoring Average 6.03
- Millions
Entitlement Pipeline Net Present Value � Full Process $377.1
Entitlement Pipeline Net Present Value � Fast Track $67.2
Total Entitlement Pipeline Net Present Value $444.2
Expected Pipeline Net Present Value � Full Process $196.4
Expected Pipeline Net Present Value � Fast Track $45.2
Total Expected Pipeline Net Present Value $241.6
Months
Full Commercialization Project Cycle Time (Months to Implement) 16
Fast Track Project Cycle Time (Months to Implement) 7

Full Commercialization Process % of Entitlement NPV
Stage 1 27%
Stage 2 35%
Stage 3 65%
Stage 4 80%
Stage 5 85%
Stage 6 90%
Fast-Track Process
Stage 1 46%
Stage 2 80%
Stage 3 90%

## Chapter 5. Stage-Gate Processes

Developing great products requires structure and discipline�but not bureaucracy. In 1988,
Dr. Robert Cooper developed an approach for new product development known as Stage-Gate,
which provides a framework for this much-needed structure.
R. G. Cooper, "The New Product Process: A Decision Guide for Managers," Journal of Marketing Management 3, (1988): 238�255.

### The Stage-Gate Structure

Figure 5-2. Gate Review Scoring Guidelines
Score Information Quality Go/No Go
90-100 Have excellent information No doubt about proceeding
80-89 Very good information Strongly believe should proceed
70-79 Good information Comfortable this is a Go
60-69 Reasonable quality information May be a Go but not sure
50-59 Less than reasonable quality Very unsure whether a Go or No Go
40-49 Poor information May be a No Go but not sure
30-39 Very poor information Think this is a No Go
20-29 Have little information Comfortable this is a No Go
10-19 Very little information Strongly believe should not proceed
0-9 Have no information Kill

### Stage-Gate 1: Opportunity Assessment

In this stage, projects identified based on the strategic and operating plan flow from the project hopper into the beginning of the commercialisation process.

The commercialisation team should be careful not to formalise final product solutions at this point,
because much additional Voice of the Customer and product concept development work will follow.

It is sufficient at this point to have a general idea of the product that the market will value.

Is it real? Can we win? and Is it worth it?
Any no, and the project should be killed.

If the project receives an overall passing score but an individual item is very weak,
the gatekeeper has the right to deny passage through the gate until an acceptable score on
that item is received. A disciplined approach to assessing the key items contained in the
scorecard will minimize business risk as the company selects projects for further
commercialisation work.

As a final step, all projects passing the Gate 1 review should have a well-defined project charter.
Figure 5-3. Stage-Gate Scorecards: Gate 1

### Stage-Gate 2: Market Analysis and Product Definition

During this stage, targeted customers for the potential new product or service are identified.
The business begins in this stage to further define the value that the product or service will
bring to the market and the reason customers will purchase the product.

For example, specific definition may be given to how the product will lower the operating cost
for customers in the value chain or improve production efficiency in the production of
downstream products.

DFSS tools such as

- SWOT Analysis
- Market FMEA
- Initial Financial Analysis
- Customer Interviewing
- KJ Analysis
- Pugh Concept Selection
- QFD1
  are used to identify the best market segmentation strategy for the product in order to capture the most product value for the business.

- Identify critical customer requirements
- Stage 2 continues with a completed QFD1 that details the highest-rated product requirements that will meet key customer needs.

Figure 5-4. Stage-Gate Scorecards: Gate 2

### Stage-Gate 3: New Product Concept Finalized

the best new product concept is finalized, a more detailed project schedule is developed,
and a detailed business plan is prepared.

When the final product concept is completed in QFD1.5, a more detailed development plan for
commercialization of the product is completed and a business plan is prepared.

#### A Key Milestone: The Gate 3 Review

TODO V So is the end product of Gate 3, the same as the M13 FIP?

Exit products:

- Business plan:
- marketing plans:
- technology plans:
- manufacturing plans:
- financial plans: The financial plan is the final section of the business plan and describes the estimated financial value and risks of the project.

The business plan is a detailed expansion of the original project charter,
with much more information obtained from Stage 2 Voice of the Customer work and concept selection.

The commercialization team will

- finalize the marketing strategy
- define pricing
- finalize annual sales volume projections for each targeted market segment.

Targeted customers and sales goals for each of these customers will be outlined in support of
the marketing plan. In addition to the marketing plan, an initial technology and
manufacturing plan will be developed.

an initial assessment of technical and manufacturing feasibility, along with estimated
production cost, is important.

After the marketing, technology, and manufacturing plans are finished, a final financial plan
will be completed.

Figure 5-5. Stage-Gate Scorecards: Gate 3

### Stage-Gate 4: Design of the New Product and Supporting Manufacturing Process

detailed product specifications are identified in the QFD2 analysis.

After finalizing the critical product specifications in QFD2, the top process manufacturing
options are identified in QFD2.5.

The selection of a manufacturing process depends on the ability of the process to meet external
customer requirements as well as the internal cost and productivity requirements of the business.

- The top process for manufacturing the product is then mapped in order to identify key process parameters.
- The process map is used to complete a QFD3 designed to identify critical process parameters for experimental evaluation, monitoring, and control.

- Key measurement systems are evaluated, and statistically designed experiments to improve the product technology are run.
- Process capability for the new product is also assessed.
- Plans to take the product to full-scale production and to provide samples to customers are established at this point

Figure 5-6. Stage-Gate Scorecards: Gate 4

### Stage-Gate 5: Validate Product and Process Design

approval for capital construction of the manufacturing facility is given

Also during this stage, a detailed control plan for critical parameters is developed.

the project team will identify measurement techniques for critical parameters, sampling frequencies for these parameters, and a reaction plan for use if these parameters drift out-of-control.

### Stage-Gate 6: Product Launch Plan

After start-up of the new process is complete, any items requiring modification prior to final transfer to manufacturing are placed on a "punch list" for completion.

Conduct Leassons Learned.

Figure 5-8. Stage-Gate Scorecards: Gate 6

### Managing the Stage-Gate Process

Figure 5-9. Fast-Track Stage-Gate Process
Figure 5-10. Fast-Track Stage-Gate Process: Gate 1
Figure 5-11. Fast-Track Stage-Gate Process: Gate 2
Figure 5-12. Fast-Track Stage-Gate Process: Gate 3

## Chapter 6. Project Management

"If you don't know where you're going, any road will get you there"

Figure 6-1. DFSS Project Tools Roadmap

### Developing the Project Schedule

For instance, from the project charter we know the final project completion date required by
the business in order for the project to deliver the anticipated financial benefit to the business.
Completing successful project implementation by this date should be the primary objective of
the project team. Of course, we know the starting date, and therefore we know the maximum total
time that project execution can take. As we develop the project schedule, we also know some of
the key tasks that must be accomplished�the tasks given in our DFSS Tools Roadmap.
Each of the tools to be used should be placed in the project schedule with a start date and
an end date.

#### Defining the Tasks

The tasks should be worded in a way that indicates the task is complete; for example, Initial Financial Analysis Complete. Some of the tasks recorded will be the use of DFSS tools, and some will be simple tasks that are required in order to gather information, for example. The team members will normally take approximately 20 minutes to complete the assignment; each member will normally produce 20-30 notes.

#### Identifying Key Milestones

#### Determining the Project Schedule

Ensure that the project end date is before the Required end date.

Run tasks in concurrency if required.

What about delays?, how is that handled?

#### Assigning Resources

Resource, Accountable, Consulted, and Informed (RACI) approach.

Each task must have one and only one person identified who is accountable for getting the task done. That person may have help from others as resources or consultants

#### Defining the Critical Path

Both the schedule and RACI information should next be put into a Gantt chart format for tracking and update.

Work to shorten critical path.

They say it's futile to try to shorten any other task, but shortening other tasks might
free up resources to shorten the critical path?

### Project Schedule Management

Two things need to remain at the forefront of the project team's thinking as the project proceeds.

- have any items arisen that would suggest we cannot successfully complete this project?
  - If the project team has concerns about the viability of the project and believes 'at any time' that it should be killed, an immediate meeting with management to discuss the concerns should be called.
- are we on track for a successful, on-time project completion?
  - If for some reason the schedule slips and cannot be recovered, management must be advised of the slippage immediately, and the project must be reviewed for viability.

Monte Carlo simulation can be a very valuable tool in identifying project schedule risk.
%X% How ????

- also remain focused on the project budget and should proactively manage the project for completion within that budget.

### Good Project Management

- The project must work
- be on time
- finish within budget.

As business management selects Blackbelt and Greenbelt candidates, significant consideration
should be given to finding people for these roles who have the ability to organize and execute
many things simultaneously. These people must also be able to think logically and carefully
when things go wrong, as they certainly will. Finding good people with project management
skills and then training them in world-class project management techniques are keys to
successfully achieving the benefits targeted from a company's new product commercialization
effort.

<!-- ==================================================================================== -->

## Chapter 7. Business Plan Overview

- Is the project opportunity real?
- Can we win if we pursue the opportunity?
- If we pursue the opportunity and win, is the result worth the effort?

To answer these key questions, the business plan will contain several sections, as shown in Table 7-1.

Table 7-1. Key Components of a Business Plan

1 Executive Summary
1 Marketing Plan and Competitive Analysis
1 Business Description
1 Market Definition and Opportunity
1 Product Description
1 Business Strategy
1 Competitive Analysis
1 Value Analysis and Product Positioning
1 Pricing Strategy
1 SWOT Analysis
1 Place of Operation
1 Promotion and Advertising
1 Sales Outlook
1 Sales Force
1 Distribution Channels
1 Operating Plan
1 Technology Assessment
1 Design Specifications
1 Cost Analysis
1 Development and Testing
1 Growth Strategy
1 Intellectual Property Protection
1 Management and Organization Plan
1 Financial Plan
1 Financial Assumptions
1 Income Statement
1 Cash Flows

### Executive Summary

- Audience: Senior Management
- Purpose: Give an overview of tkey project assumptions and analysis
- Length: half to full page.
- Content: The Executive Summary section should contain a vision for the business, including markets served, sales volume growth rates, pricing projections, and financial returns. \* The details behind these projections are discussed later in the marketing, operations, and financial analysis sections.

### Marketing and Competitive Analysis

- Audience: -
- Purpose: presents a description of the product and examines why the product represents a real opportunity for the company.
- Length: -
- Content: description of the product and examines why the product represents a real opportunity for the company.
  - also analyzes how the company can win against the competition.
  - Who are the customers?
  - How much product will they buy?
  - Why will they buy this product?
  - how the product will be positioned against competitive products.
- Tools Used:
  - establish the value of the product in the market.
  - Market Segmentation
  - Value Chain Mapping
  - Value Proposition Identification
  - Market FMEA
  - determine how well the product is positioned against competitive products
  - SWOT Analysis
  - Product Positioning Maps
  - Market Perceived Quality Profile
  - establish specific customer requirements and to design product concepts with features intended to address these requirements
  - Customer Selection Matrix
  - Customer Interviews
  - Image KJ
  - Requirements KJ
  - Relative Importance Questionnaire
  - Ideation
  - Pugh Concept
  - present a pricing and growth strategy for the product.
  - sales outlook
  - promotion strategy
  - distribution plan.

### Operating Plan

- Audience:
- Purpose: detailed assessment of technology and production.
- Length:
- Content:
1 Using QFD1, key product requirements focused on meeting customer needs are identified.
1 Using QFD1.5, where product design options are evaluated.
  - Based on the product requirements from the previous step
1 identify for the product.
  - best product concept
  - assessment of the technology
  - cost
  - intellectual property
1 using QFDs 2, 2.5, and 3, further refine product specifications and process requirements
  - Upon approval of the business plan in a Gate 3 review \* Done by the technology team
1 product development and testing strategy.
1 detailed plan for developing and protecting intellectual property through patents and trade secrets.

### Management and Organization

- Audience: Investors(mainly)
- Purpose:
- Length:
- Content:
  - review of the business unit organization responsible for the product development effort
  - description of personnel responsible for marketing, sales, operations, technology, distribution, and overall profit and loss \* \*

### Financial Plan

- Audience:
- Purpose: Documentation of the financial assumptions and overall expected returns for the project.
- Length:
- Content:
  - assumptions,
  - values for pricing
  - sales volume
  - raw material cost
  - labor, yield
  - capital expenditure
  - cost of capital
  - tax rates
  - projected income statement and a cash flow analysis for each year over the life of the project
  - Net Present Value (NPV)
  - Internal Rate of Return (IRR)
  - project risk is also given. \* Monte Carlo simulations are run to demonstrate the potential upside potential and downside risk for the project.

<!-- ==================================================================================== -->

## Chapter 8. Market Segmentation

%X% How do you defend charging some segments more for the same product???

Developing the Segmentation Strategy

Market segmentation is conducted by performing the following six steps:
1 Determine the market boundaries.
1 Decide on segmentation variables to use. \* The total number of customer segments for a product is typically in the range of three to eight.
1 Collect and analyze segmentation data.
1 Develop a profile of each segment.
1 Target segments to be served.
1 Incorporate the segmentation strategy into the business plan.

- Market boundaries: The market boundary discussion should include
  - a review of which geographic regions the product will serve
  - which end uses will be included in the analysis \* which customers are candidates to purchase the new product

### Decide on segmentation variables to use

#### Decide on segmentation variables to use

Customers can typically be categorized into three fundamental types:

- transactional: low level of relationship and loyalty to suppliers.
  - driven by a desire for low-priced products that meet their required specifications.
  - will often buy generic products at the lowest price as long as these products meet their basic needs.
- teaming: interested in developing a moderate relationship with suppliers with the intent of gaining some special level of product differentiation and support from the supplier.
  - pricing to these customers should be somewhat, but the customer expectations are also higher.
  - Loyalty to the supplier is moderate, which means that these customers will work with other suppliers if the situation dictates a need to do so.
- partnering: both the supplier and customer share the profit and loss from a joint business venture.
  - loyalty is high and each party has a significant amount of financial risk.
  - linked by a common business relationship, such as a joint venture, and share common goals, resources, and strategies.

|_Relationship Type_| _Pros  - | _Cons  - |
|Transactional | Simple |No loyalty|
| | Low maintenance|Spot business|
| | Low cost|Difficult to forecast and plan for needs|
| | Few resources|Demand uncertainty|
| | Low time commitment required|Low level of market understanding or information|
| | Price flexibility when supply is short|Can't affect product specs|
| | Low risk| |

|Teaming| "Strategically" focused Can drive new product and technology without being committed to one customer Can share resources (cost-effective)| Higher product developmentcycle time|
| |Improved turnaround time | Risks tend to be more one-sided|
| | | May limit market development potential|
| | | May meet only limited number of customer's requirements |
| | | "Middle of the road" higher costs, but may not be differentiated enough|
| Partnering| Customer-assisted design| Have to share rewards|
| | Highly differentiated products and services|May partner with wrong customer|
| | Shared risks|Low flexibility to serve entire market|
| | Potential for breakthrough products|High risk (all eggs in one basket)|
| | First to market and "beat out" competition|Have to share too much information (e.g., patents)|
| | High switching costs| |
| | Faster cycle time| |

#### Defining the Final Segmentation Strategy

Descriptive market segmentation variables include items such as

- product end use
- geographical location
- population demographics.

behavioral segmentation variables include

- customer brand loyalty
- rate of use
- benefits sought from product usage

#### Market Segmentation Key Questions

- Customer Analysis:
1 Who are the targeted customers for the new product?
1 Who are the most profitable customers in the targeted market?
1 What elements of the product/service do customers value most?
1 What are the customers' objectives? What are they really buying?
1 How do segments differ in their motivation priorities?
1 Why are some customers dissatisfied? Why are some changing brands or suppliers?
1 What are unmet needs that customers can identify?
- Competitor Analysis:
1 Against whom do we usually compete? Who are our most intense competitors? Who are the makers of substitute products?
1 Who are the potential competitive entrants? What are their barriers to entry? Is there anything that can be done to discourage them?
1 What are competitors' objectives and strategies?
a. Level of commitment?
a. Exit barriers?
1 What are competitors' cost structures?
1 What leverage points (our strategic weaknesses or customer problems/unmet needs) could competitors exploit to enter the market or become more serious competitors?
- Environmental Analysis:
  - Government
1 What changes in regulation are possible? What would their impact be?
1 What tax or other incentives are being developed that might affect strategy?
1 What are the political risks of operating in a governmental jurisdiction?
  - Technology
1 To what extent are existing technologies maturing?
1 What technological developments or trends are affecting or could affect the industry?

| _Product: ...  - ||||
| | _Segment 1  - | _Segment 2  - | _Segment n  - |
| | Video Screen film | Hot food Wrap | Safety Glassfilm|
|_Descriptive Base Key Traits  - | | | |
|_Behavioral base key traits  - | | | |
|_Customer Analysis  - | | | |
|_Competitor Analysis  - | | | |
|_Environmental Analysis key traits  - | | | |

## Chapter 9. Identifying Market Opportunities

### SWOT Analysis

(Chapter 9. Identifying Market Opportunities)

#### Opportunity and Threats

Opportunities and threats always come from outside the company and directly address key items
needed for success in the markets being evaluated. Opportunities and threats are found in
either market conditions or the environment surrounding the business.
%X% They are stated in positive terms in a way that reflects that if such conditions exist,
the company will have a better opportunity for success in targeted markets.

- In the market
  - Growth rate
  - Customers
- In the environment
  - Competition (Why isn't this in the market?)
  - Regulations
  - Economy
  -

- opportunities: may include items such as the existence of large markets, markets having high growth rates, or markets where a high level of customer interest in our product exists
- threat: will be defined as the absence of an identified opportunity and will be determined as the team begins the subsequent SWOT scoring process

#### Strength and Weaknesses

Strengths and weaknesses always come from within our company and relate to how well the company can take advantage of the identified opportunities.

As with opportunities and threats, strengths and weaknesses are stated in positive terms in a way that reflects that if such conditions exist in the company, the market will be satisfied and our probability for successful product commercialization will be improved.

- Strengths: for a company may include having reliable products, possessing a well-trained sales force, and offering acceptable product pricing.
- Weakness: will be defined as the absence of a strength and will be determined as the team conducts the SWOT scoring.

- In the Product
  - efficient product
  - reliable product
- In the Company
  - Sales force
  - Reputation
  - Budget
  - Product R n D
  -
  -

#### Assigning Importance Weights

The weights of importance are determined based on how much influence the presence of that opportunity or strength has on our company's ability to achieve success in the marketplace.

Candy Wrappers Hot Food Wrap Video Screen Film Safety Glass Film
Opportunities and Threats Weight Rating Score Rating Score Rating Score Rating Score
High Level of Customer Satisfaction 19 3 57 1 19 2 38 0 0
Many Customers in the Market 15 2 30 1 15 -1 -15 -1 -15
Large % of Customers Using Our Type of Product 15 3 45 2 30 3 45 3 45
High Willingness of Customers to Use Our Type of Product 15 2 30 2 30 3 45 1 15
High Level of Customer Expectation from Product Performance 14 2 28 -1 -14 0 0 0 0
Low Level of Competitor Activity 10 0 0 1 10 2 20 2 20
Large Customer Base 8 1 8 2 16 3 24 0 0
End Use Provides Significant Benefit to Society 4 3 12 0 0 3 12 1 4
TOTAL 100 210 106 169 69
Candy Wrappers Hot Food Wrap Video Screen Film Safety Glass Film
Strengths and Weaknesses Weight Rating Score Rating Score Rating Score Rating Score
Diverse Product Portfolio 18 1 18 0 0 0 0 -1 -18
Act on Data/Evidence 12 1 12 0 0 0 0 0 0
Siginificant Experience in the Market 12 0 0 0 0 1 12 -1 -12
Ability to Target Specific Customer Needs 5 2 10 2 10 1 5 2 10
Products in the Top 10% of Performers in the Market 15 2 30 2 30 1 15 0 0
High Level of Promotion Expertise 18 2 36 2 36 0 0 0 0
Skilled Sales Force 12 3 36 2 24 1 12 2 24
Significant Customer Education Capabilities 8 1 8 1 8 1 8 1 8
TOTAL 100 150 108 52 12
Market Size (M lbs): 250 100 150 59

Every segment will not place the same level of importance on the items identified. In fact, some segments may view the presence of the item listed as an opportunity to actually be a threat. As shown in Table 9-4, the rating scale chosen is a -1 to 3 scale with -1 meaning that the item listed as an "opportunity" is actually a threat and 3 meaning that the presence of this particular opportunity is very important to success in this market segment

Table 9-4. SWOT Rating Scale
Score Opportunities and Threats
3 Very important to success in this segment
2 Above average importance to success in this segment
1 Average importance to success in this segment
0 Not important to success in this segment
-1 A detrimental impact on this segment
Score Strengths and Weaknesses
3 Our capability offering would have the greatest impact here.
2 Our capability would have an above average effect on the market.
1 Our internal capabilities have an expected, normal impact.
0 Our capability would have no effect. No impact.
-1 Among the worst. Always an internal problem. Really bad internal capability effect.

#### SWOT Analysis Results

- X-axis: Strength
- Y-axis: Opportunities
- Dot size: Size of market(in product weight/number/...)

So when comming up with projects, one could segment the customer base and then possible use the number of users as the market size.

### Market FMEA

The purpose of a Market FMEA is to identify possible areas of market failure that may hinder the successful introduction of a new product into the chosen market.

If the commercialization team identifies substantial risk areas that cannot be adequately mitigated, after review of the available data, the team and business management will determine if the project should proceed, be placed on hold, or killed.

1 definition of the market to be served by our new product
1 identify the potential categories of risk that the project may experience.
  - e.g.
  - technology
  - competitors
  - customers.
1 identify major project-related failure modes that may occur in each of these key categories.
1 Identify cost/impact
1 identifies and records the potential causes for the failure mode.

## Chapter 10. Defining Product Value

balancing the price of a new product against the benefits the product provides our customers is even more important.

Simply put, value is the amount of benefit that a customer receives from the use of a product or service minus the price the customer is asked to pay for the product.

- Value = Benefits Received - Price Paid
- Benefits Received = Quality of Product + Quality of Service
  - (This seems like an extreme simplification, Benefits also includes the time it saves the customer, or the new things the customer can do with the product.)
  - product quality and service quality described in Equation 10-2 are measures of how effectively the most important needs of customers are met by the product's attributes and the services provided.
    - Relative Value: While these equations define the relationship between value, quality, and price in absolute terms, it is even more important to determine the relative value that customers receive from us versus our competitors. Why is relative value so important? Customers constantly make comparisons, and buying decisions are ultimately based on their perceptions of where they can obtain the highest relative value. Why do people drive five miles to save three cents per gallon for gasoline? The answer is clearly that the customer believes that the relative value of the gasoline five miles away, even with the cost of getting there, is better than the value of the fuel available much closer. If we understand that relative value is defined as follows

- dValue = Value.us - Value.competition
  - Delta Value
- dValue = ( (QOP + QOS).us - PricePaid.us ) - ( (QOP + QOS).competition - PricePaid.competition )
  - QOP - Quality of Product
  - QOP - Quality of Service
- PricePaid.us < PricePaid.competition + ( (QOP + QOS).us - (QOP + QOS).competition )
  Given this analysis, the reason that we care about relative value is clear. If we provide higher levels of product quality and service quality versus our competition, this improved quality performance should result in a higher selling price for our product. If, however, we offer the same "me too" product quality as our competition, customers will only see value in our products if we charge a lower price. The strategy of competing for business based on a "price only" approach presents many problems, such as product commoditization and eroding profit margins. Our goal is to avoid this situation by understanding the product and service features that customers value and by developing products that possess those attributes.

### Quality as a Competitive point

- Many people view quality exclusively as a program to ensure product conformance to an internal set of product specifications. As mentioned in the last section, a more important view of quality is "How well do external customers perceive that our product meets their most important needs?
- To be successful in making quality a weapon that can be used to gain competitive advantage, a company must have a fundamental understanding of what customers want and how well the company can meet these needs compared to the competitors.
-

#### The Dimensions of Quality

David Garvin, "Competing on the Eight Dimensions of Quality." Harvard Business Review No. 87603, Nov.-Dec. 1987.
David Garvin, Managing Quality: The Strategic and Competitive Edge (The Free Press, 1988)

According to David Garvin,[1], [2] product quality from a customer's point of view can be summed up in eight key dimensions:
- performance: The primary operating characteristic provided by a product.
  - Light bulb�Must provide a certain number of lumens of light.
  - Paint�Must provide coverage of the surface.
- features: Secondary characteristics of a product or service.
  - Light bulb�The color of the bulb.
  - Paint�Protection against weathering.
- reliability: The frequency with which a product fails.
  - Light bulb�Less than 0.1% of light bulbs fail to reach the expected life for the bulb.
- conformance: The product matches the expected specifications for the product. The most common general definition of quality.
  - Light bulb�The number of units produced (e.g., on a parts per million basis) that do not meet the specifications for lumens.
- durability: Product life.
  - Light bulb�How long a light bulb is expected to last under typical operating conditions.
- serviceability: How easily, fast, competently, and courteously a repair of the product is conducted.
  - Light bulb�The ease of return of light bulbs that fail within the warranty period.
  - Car repair�Rapid and courteous service in performing engine repairs.
- aesthetics: The product has a nice appearance to the customer.
  - Light bulb�A consistent bulb surface with no scratches.
- perceived quality: The reputation of the company producing and marketing the product.
  - A belief that a company's products have a higher level of quality than competitive products.
  - Light bulb�Customers purchase a bulb because the brand has been promoted to last longer than competing products.

While understanding customer needs in light of the dimensions of product quality is important, the design team should also explore what service expectations customers have for the new product.

Berry's Quality Characteristics for Services
- Reliability: Consistency of performance
  - Accuracy in billing
- Responsiveness: Timeliness of service
  - Turnaround time on orders
- Competence: Possession of required skills and knowledge
  - Expertise and knowledge of customer contact personnel
- Access: Approachability and ease of contact
  - Frequency of busy signals or being put on hold on the telephone
- Courtesy: Politeness, respect, consideration, and friendliness
  - Tone of voice and appearance of customer contact personnel
- Communication: Listening to customers and keeping them informed in a language they can understand
  - Clear explanations of the service being provided
- Credibility: Trustworthiness, believability, and honesty
  - Perceptions of the company and company reputation
- Security: Freedom from danger, risk, or doubt
  - Confidence in physical safety, financial security, and confidentiality
- Understanding of the customer: Efforts to understand the customer's needs
  - Learning the customer's specific requirements and providing individualized attention
- Tangibles: Physical evidence of the service
  - Facilities, tools, and equipment

As a new product is introduced, the product moves through its life cycle and goes from being a "surpriser and delighter" to being "expected." The new product development effort and the need to constantly stay in touch with the changing needs of the marketplace never ends.

### Mapping the value chain

The value chain map is a simple but effective graphical representation of the flow of production from suppliers through final product end use. The value chain map contains key financial information for both suppliers and customers in the production of a final product.

- determine which company is making the most money in producing the final product and thus who holds the power in influencing purchasing decisions.
- identify areas of
  - waste
  - excessive material usage
  - high raw material cost
- as areas where a new product can lower the overall cost of production while still demanding a substantial selling price and sales volume.

Figure 10-1

Consider, for instance, a CWF product that would cost 20% more than the current film being used by film printers but that would also increase film printer yields. This increased film printer yield will result in reduced material purchases of 40%. In this case, the film price would increase from $1.03 per pound to $1.236 per pound. Due to the higher productivity of the new film material, the required purchase volume would decrease from 275 million pounds to 165M pounds. The overall financial value to the film printing customer can be calculated as follows:

Old Material Cost = $1.03 x 275M pounds per year = $283.3M/yr
New Material Cost = $1.236 x 165M pounds per year = $203.9M/yr
Material Cost Savings = $79.4M/yr

- Product Cannibalization
  - The hardest question in this situation is whether or not a company should introduce an improved product that would cannibalize its own product sales. The hard answer to this question is ultimately yes. If a company identifies ways to bring improved value to the value chain but refuses to bring it to market, that company risks a competitor's introduction of a similar product based on the same technology and the resulting increase in the competitor's market share. A company not willing to cannibalize its own products is placing itself at great risk of losing both volume and technology position in the marketplace.
- The Value Chain Map and Market Segmentation

The internal assessment is only valid for initial project evaluation and review in Gates 1 and 2. Prior to a Gate 3 review, the team must conduct customer interviews in order to identify and validate the important product attributes from the customer's perspective. Failure to obtain the customer's input through an interviewing process, and thus commercializing products based on internal opinion only, is a major failure mode in new product commercialization.

## Chapter 11. Estimating Financial Value

To estimate the financial value for a product under development, the DFSS team must assemble the
best information available from

- marketing - The marketing group will be asked to provide estimates of sales volume and sales price
- sales
- technology - provide estimates of production costs
- manufacturing - provide estimates of production costs
- engineering - estimate the capital required to implement the project
  The financial value of the project will be determined by use of a net income and cash flow analysis. The final estimate of financial value will be the Net Present Value (NPV) of the project.

### Calculating the project value

- marketing group has made some estimates for sales volume and sales price
  - enter the market with a sales volume of 100 million pounds per year, but reduce the sales volume to 80 million pounds within ten years
  - initial sales price for the product will be $0.52 per pound, price will fall to $0.485 per pound within ten years
- technology and manufacturing project that the unit variable cost for production of the new product will decrease from $0.411 per pound to $0.385 per pound by year 3
- project team has also estimated the personnel requirements, by function, needed to launch the product. The number of person-years for each function is multiplied by the annual cost for each function per person.
  - For the CWF project, each function has the same cost of $150K per year per person.

### Handling fixed cost

- Actuall fixed cost is not included in the calculation of the project.
- Variable cost is included.
- Be carefull of the death spiral, including distributed/shared fixed cost which then makes a project look unproffitable.

### Financial Sensitivity Analysis

One approach to evaluating financial sensitivity is to consider the impact of each major cost element on the NPV and IRR. A graphical representation of a one-factor-at-a-time sensitivity analysis is given in Figure 11-7. To place the factors on a common basis, the sensitivity of each factor is considered based on the change in NPV and IRR per percent change in the expected value of the factor

- factors influencing NPV and IRR can be ordered from highest sensitivity to lowest. \* According to this analysis, the factor that has the most impact on NPV and IRR is sales price,
  Table 11-4. One-Factor Financial Sensitivity Pareto Analysis at 100% of Expected Value
  Delta NPV per Delta %Expected Delta IRR per Delta %Expected
  Sales Price $1.63 1.8%
  Yield $1.30 1.4%
  Manufacturing Cost -$1.29 -1.4%
  Sales Volume $0.34 0.4%
  Capital Costs -$0.18 -0.3%
  Direct Labor -$0.07 -0.1%
  Non-Capital Project Costs -$0.01 0.0%

### Monte Carlo Simulation

While one-factor-at-a-time sensitivity analysis can be useful, a more informative overall approach to financial sensitivity analysis is Monte Carlo simulation.

- The tool we use to conduct our financial Monte Carlo simulation is Crystal Ball, an Excel program add-in.

## Chapter 12. Product Positioning

-
-
-
