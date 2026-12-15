# High-Level Design Architecture
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Prepared by | Rory Rinaldo |
| Document Purpose | Technical Assessment – Solution Analyst |
| Requirement Reference | [Requirement Analysis](../01-requirement-analysis/requirement-analysis.md) |

---

## 1. Architecture Overview

The proposed solution adopts a Client-Server Architecture with a Modular Monolith backend.

The mobile application handles user interactions, while the backend manages business logic, security, data persistence, and external system integration.

The backend consists of three business modules:

- Identity and Account Module
- Lending Module
- Notification Module

The architecture supports PT XYZ's business expansion objectives while maintaining data consistency, maintainability, and manageable operational complexity.

## 2. Architecture Decisions and Trade-offs

| Aspect | Design Decision | Rationale |
|---|---|---|
| System Architecture | Client-Server | Separates user interaction from centralized business logic and data management. |
| Backend Architecture | Modular Monolith | Maintains clear module boundaries without unnecessary distributed system complexity. |
| API Communication | REST API over HTTPS | Provides consistent and secure client-server communication. |
| Database | Relational Database | Supports structured data, relationships, and transactional consistency. |
| Document Storage | Private Object Storage | Supports scalable and controlled storage of sensitive identity documents. |
| External Integration | Service-Oriented Integration | Integrates external systems through defined interfaces while maintaining loose coupling. |
| Scalability Strategy | Horizontal Scaling | Supports future growth by increasing backend instances when required. |
| Deployment | Single Backend Deployment Unit | Simplifies deployment, testing, and operational management. |

### 2.1 Architecture Alternatives

| Criteria | Modular Monolith | Microservices |
|---|---|---|
| Deployment | Single deployment unit | Independent service deployments |
| Scalability | Application-level scaling | Service-level scaling |
| Data Consistency | Simpler local transactions | Potential cross-service coordination |
| Communication | In-process interfaces | Network-based interfaces |
| Fault Isolation | Shared application runtime | Potential service-level isolation |
| Operational Complexity | Lower | Higher |

Modular Monolith is selected because the current requirements do not establish a need for independent service deployment or scaling.

The architecture supports horizontal scaling through stateless backend instances, shared persistent storage, and load balancing when required. Migration to microservices may be considered if future business and operational requirements justify it.

## 3. System Context Diagram

The System Context Diagram follows C4 Model Level 1 to illustrate the system boundary and its interactions with users and external software systems.

![System Context Diagram](../../diagrams/architecture/system-context-diagram.svg)

*Figure 1. Mobile Lending System Context Diagram.*

[View editable diagram source](../../diagrams/architecture/system-context-diagram.drawio)

| Element | C4 Element Type | Responsibility |
|---|---|---|
| Customer | Person | Uses mobile lending functionalities. |
| Mobile Lending System | Software System | Provides account management, loan application, loan monitoring, and notifications. |
| Identity Verification System | External Software System | Verifies customer identity information and documents. |
| Lending Management System | External Software System | Provides lending decisions, pricing estimates, loan balances, installments, and lifecycle information. |
| Email and SMS Provider | External Software System | Delivers verification, password recovery, and approval messages. |

External software systems represent proposed logical integration boundaries. Their actual implementation, ownership, and vendor selection remain subject to stakeholder confirmation.

The detailed design focuses on the Mobile Lending System, while external software systems are considered only from an integration perspective.

## 4. High-Level Architecture Diagram

The High-Level Architecture Diagram uses a C4-inspired logical architecture approach to illustrate the mobile application, Modular Monolith backend, internal components, data storage, and external system integrations.

![High-Level Architecture Diagram](../../diagrams/architecture/high-level-architecture.svg)

*Figure 2. Mobile Lending High-Level Architecture.*

[View editable diagram source](../../diagrams/architecture/high-level-architecture.drawio)

The architecture applies the following principles:

- The mobile application communicates with the backend through REST APIs over HTTPS.
- Backend modules communicate through defined internal interfaces.
- Integration adapters separate business logic from external integration mechanisms.
- Loan eligibility is revalidated at submission, with transactional control to prevent concurrent applications that violate business rules. Submission is blocked when eligibility cannot be reliably established.
- Loan approval outcomes and corresponding notification jobs are recorded within the same local database transaction, while notification delivery is processed asynchronously.
- Structured application data is stored in the relational database, while sensitive identity documents are stored in private object storage.

## 5. Component Responsibilities

| Component | Responsibility |
|---|---|
| Mobile Application | Handles user interfaces, navigation, user input, and device-level biometric authentication. |
| API Layer | Exposes REST APIs, validates requests, and enforces authentication and authorization. |
| Identity and Account Module | Manages registration, identity documents, account verification, authentication, and password recovery. |
| Lending Module | Manages loan eligibility, loan parameters, pricing estimates, application submission, decision handling, and loan monitoring. |
| Notification Module | Coordinates OTP, password recovery, and loan approval message delivery, including asynchronous notification processing. |
| Integration Adapters | Encapsulate external system communication through the Identity Verification Adapter, Lending Management Adapter, and Messaging Adapter. |
| Relational Database | Stores account data, loan application records, document metadata, and notification jobs. |
| Private Object Storage | Stores personal photos and KTP images with restricted access. |

The backend manages user accounts and loan application records. Lending decisions, pricing estimates, and loan servicing information are obtained through the proposed Lending Management System.

Loan disbursement and repayment execution remain outside the detailed design scope.

## 6. Security Considerations

| Area | Design Approach |
|---|---|
| Authentication and Authorization | Token-based authentication and backend resource-level access control. |
| Credential Security | Secure password hashing, credential expiration, single-use verification credentials, and rate limiting. |
| Biometric Authentication | Device-level biometric authentication to authorize access to securely stored authentication credentials. Raw biometric data is not stored in the backend. |
| Data Protection | Secure network communication and encryption at rest for sensitive data. |
| Identity Documents | Private object storage with backend-controlled access. |
| Audit and Logging | Traceable authentication, loan application, and decision activities without exposing credentials or sensitive personal information. |

Technology selection, infrastructure sizing, service-level targets, and detailed regulatory requirements remain subject to further clarification.

---

**End of Document**