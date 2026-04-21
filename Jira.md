# Jira

- [](https://community.atlassian.com/learning/path/get-the-most-out-of-jira/course/get-started-quickly-with-jira/lesson/create-work-items-in-jira#what-are-the-types-of-work)

Create space

- SW dev
  - scrum
    - Company managed

and then in the dashboard you  have to set group to none

https://community.atlassian.com/forums/Jira-questions/Display-Sub-Tasks-on-Scrum-Board/qaq-p/2808156

- how to convert team-managed project to company-managed project
  - you can't
  - Create a new space and then bulk move the issues form the old space to the new.
  - To see the type: click the three dot thing next to the name of the space.
  - https://support.atlassian.com/jira-software-cloud/docs/migrate-between-team-managed-and-company-managed-projects/
    - Click Search in the top center
    - click filter for old project
    - click the return icon at the bottom of the dialog
    - click the select all check box at the top of the list.
    - click the ... in the top right.
    - Click: Bull change work items 
    - Select the work items you'd like to perform the bulk operation on
    - Scroll down and click Next.
    - Select Move work items and select Next.
    - Select a destination space and work type, and select Next.
    - Select a value for any required fields for this move, and if available, decide whether you'd like to send email notifications. Select Next.
    - Review your changes and select Confirm, then Acknowledge.



- Epic -
- Story - user-facing work (feature behavior)
- Task - technical/internal work

From Gemini

- Story: Focuses on the user. It represents a piece of value delivered directly to the customer.
  - Example: "As a user, I want to reset my password."
- Task: Focuses on the system or team. It represents technical chores, maintenance, or backend work that needs to happen but doesn't directly interact with a user journey.
  - Example: "Update the database schema to support new password tokens."
- Feature: Focuses on the product capability.
    -  When placed at this level, teams usually use "Feature" for a piece of tangible product functionality that is described by what the software does, rather than a specific user journey. It might feel slightly meatier than a Story, but it still must be sprint-sized.
  - Example: "Password Reset Email Service."


The below is not jiras way of handeling things

- Level	Time scale
- Initiative - 
- Epic - Months
- Feature - Weeks
- User Story - Days (fits in sprint)
- Task - Hours–days



#### Example


- Epic: E-commerce checkout
- Feature: Payment processing
- User Story: “As a customer, I want to pay with a credit card so I can complete my purchase.”
- Tasks:
  - Integrate payment API
  - Build payment form
  - Validate card details
  - Handle errors



- Epic: send telemetry over grpc to telk
- Feature: Send complex metrix over grpc to telk
- Feature: Send full traces over grpc to telk
- Feature: Send logs over grpc to telk
- Feature: Send telemetryc over grpc to Collector
- Epic: send telemetry over grpc to elastic
- Feature: Send complex metrix over grpc to elastic?
- Feature: Send full traces over grpc to apm
- Feature: Send logs over grpc to elasticsearch
- Epic: set collector up to be able to receive current gan apm format
  - for slow move over from current telemetry method to OpenTelemetry
  - Feature: set up collector for current clients and telk
  - Feature: Also attach ELK 9  to the collector
- Epic: Implement app sim
  - Story: learnings(poc nats
  - Story: 
- Epic: write poc in javascript
  - sent to collector


## Epics in backlog

- in the backlog view
- Click the filter icon over to the right
  - ensure the top entry 'Epic panel' is enabled.


