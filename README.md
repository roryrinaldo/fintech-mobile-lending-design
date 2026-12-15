# Fintech Mobile Lending Application – Solution Design

## Overview

This repository contains the proposed solution design and technical
documentation for PT XYZ's mobile-based online lending application.

The project was prepared as a technical assessment for the Solution
Analyst position, covering requirement analysis, system architecture,
data modeling, API design, and mobile application screen behavior.

## Project Scope

The proposed application supports the following capabilities:

- User registration and identity document submission.
- Email and phone number verification.
- Password-based and device biometric authentication.
- Loan eligibility validation.
- Loan application submission and status monitoring.
- Outstanding loan balance and monthly installment monitoring.
- Loan approval notifications through email and SMS.

The maximum loan amount is IDR 12,000,000, with a maximum tenor
of 12 months.

Loan disbursement, repayment execution, credit scoring, and internal
lending decision mechanisms are outside the detailed design scope.

## Documentation

| No. | Document | Description |
|---|---|---|
| 1 | [Requirement Analysis](docs/01-requirement-analysis/requirement-analysis.md) | Functional and non-functional requirements, business rules, and design assumptions. |
| 2 | [High-Level Design Architecture](docs/02-architecture/high-level-architecture.md) | Architecture decisions, system context, component responsibilities, and security considerations. |
| 3 | [System Design](docs/03-system-design/system-design.md) | Screen flow, entity relationships, and data integrity constraints. |
| 4 | [API Design](docs/04-api-design/api-design.md) | API inventory, specifications, validation, error handling, and integration design. |
| 5 | [Screen Behavior](docs/05-screen-design/screen-behavior.md) | Screen components, user interactions, system responses, and navigation behavior. |

## Design Diagrams

| Diagram | Preview | Editable Source |
|---|---|---|
| Use Case Diagram | [SVG](diagrams/uml/use-case-diagram.svg) | [Draw.io](diagrams/uml/use-case-diagram.drawio) |
| High-Level Business Process | [SVG](diagrams/process-flow/high-level-business-process.svg) | [Draw.io](diagrams/process-flow/high-level-business-process.drawio) |
| System Context Diagram | [SVG](diagrams/architecture/system-context-diagram.svg) | [Draw.io](diagrams/architecture/system-context-diagram.drawio) |
| High-Level Architecture Diagram | [SVG](diagrams/architecture/high-level-architecture.svg) | [Draw.io](diagrams/architecture/high-level-architecture.drawio) |
| Screen Flow Diagram | [SVG](diagrams/process-flow/screen-flow-diagram.svg) | [Draw.io](diagrams/process-flow/screen-flow-diagram.drawio) |
| Entity Relationship Diagram | [SVG](diagrams/data-model/entity-relationship-diagram.svg) | [Draw.io](diagrams/data-model/entity-relationship-diagram.drawio) |
| SD-01 – Registration and Account Verification | [SVG](diagrams/uml/registration-sequence.svg) | [Draw.io](diagrams/uml/registration-sequence.drawio) |
| SD-02 – Loan Application Submission | [SVG](diagrams/uml/loan-application-sequence.svg) | [Draw.io](diagrams/uml/loan-application-sequence.drawio) |
| SD-03 – Loan Decision and Notification | [SVG](diagrams/uml/loan-decision-sequence.svg) | [Draw.io](diagrams/uml/loan-decision-sequence.drawio) |

## Architecture Summary

| Aspect | Proposed Design |
|---|---|
| System Architecture | Client-Server |
| Backend Architecture | Modular Monolith |
| API Communication | REST API over HTTPS |
| Database | Relational Database |
| Document Storage | Private Object Storage |
| External Integration | Service-Oriented Integration via Adapters |
| Scalability | Horizontal Scaling Readiness |
| Deployment | Single Backend Deployment Unit |

## Design Considerations

The proposed solution is based on the assignment requirements and
documented design assumptions.

Technology selections, external integration contracts, and detailed
operational configurations remain subject to further stakeholder
confirmation.

This repository contains solution design documentation only and does
not include application implementation.

## Project Status

Completed — Technical Assessment Design Deliverables.

- [x] High-Level Design Architecture
- [x] Screen Flow and Entity Relationship Diagram
- [x] API Design
- [x] Screen Behavior

## Author

**Rory Rinaldo**

Technical Assessment – Solution Analyst