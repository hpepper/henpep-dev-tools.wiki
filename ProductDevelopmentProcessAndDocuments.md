# Product Development Process and Documents

## Introduction

### Purpose

Describe the process for SW project development and the document to use when.

### Vocabulary

- AR - Architecture Requirements. Subset of the TRS.
- DR - 
- FMEA - Failure Mode and Effect Analysis.
- ICD - Interface Control Document
- MRD - Markenting Requirement Document. Like the PRD but written from the point-of-view of the company marketing department.
- PRD - Product Requirement Document.
- SPD - System and Product Development.
- SRS - Software Requirements Specification
- TRD - Technical Requirements Document.
- TRS - Technical Requirements Specification. AKA TRD.

### References

### Overview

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


## Document overview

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


