# Requirement Analysis
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Prepared by | Rory Rinaldo |
| Document Purpose | Technical Assessment – Solution Analyst |

---

## 1. Project Overview

PT XYZ is a fintech company seeking to expand its customer reach through a mobile-based online lending application.

The proposed application enables users to register, authenticate, submit loan applications, receive approval notifications, and monitor outstanding loan balances and monthly installments.

Users can apply for loans with a maximum amount of IDR 12,000,000 and a maximum tenor of 12 months, subject to applicable loan eligibility rules.

## 2. Project Objectives

- Provide mobile access to online lending services.
- Enable secure user registration and authentication.
- Facilitate loan applications and decision outcome handling.
- Provide visibility into loan status and repayment obligations.
- Prevent overlapping loan applications and outstanding unpaid loans.

## 3. Project Scope

### 3.1 In Scope

- User registration and identity document submission.
- Account verification, authentication, and password recovery.
- Loan eligibility validation and application submission.
- Loan application processing and status monitoring.
- Outstanding balance and monthly installment monitoring.
- Loan approval notifications.

### 3.2 Out of Scope

- Detailed identity verification and KYC mechanisms.
- Credit scoring and internal loan approval mechanisms.
- Loan pricing and installment calculation mechanisms.
- Loan disbursement mechanisms and execution.
- Loan repayment transaction processing.
- Administrative and back-office interfaces.

## 4. Stakeholders and Actors

| Stakeholder / Actor | Role |
|---|---|
| PT XYZ | Business owner and online lending service provider. |
| Mobile Application User | Registers, authenticates, submits loan applications, and monitors loan information. |

## 5. Functional Requirements

The following requirements are derived from the assignment and the design assumptions defined in Section 9.

| ID | Module | Requirement |
|---|---|---|
| FR-001 | Registration | The system shall allow users to register with personal information, email address, phone number, and password. |
| FR-002 | Registration | The system shall require users to submit a personal photo and KTP photo. |
| FR-003 | Registration | The system shall validate account uniqueness and verify email addresses and phone numbers using OTPs. |
| FR-004 | Authentication | The system shall support authentication using email and password. |
| FR-005 | Authentication | The system shall support optional biometric authentication on supported devices. |
| FR-006 | Authentication | The system shall support password recovery through registered email addresses. |
| FR-007 | Loan Application | The system shall evaluate user eligibility before accepting a loan application. |
| FR-008 | Loan Application | The system shall allow eligible users to select a loan amount and tenor within permitted lending parameters. |
| FR-009 | Loan Application | The system shall display available loan pricing and installment estimates before submission. |
| FR-010 | Loan Application | The system shall validate and accept loan applications according to applicable business rules. |
| FR-011 | Loan Processing | The system shall support loan application processing and record approved or rejected outcomes. |
| FR-012 | Loan Monitoring | The system shall allow users to view their loan application status. |
| FR-013 | Loan Monitoring | The system shall display outstanding loan balances and monthly installment information, if applicable. |
| FR-014 | Notification | The system shall send an email and SMS notification when a loan application is approved. |
| FR-015 | Error Handling | The system shall provide appropriate validation, eligibility, empty-state, and error feedback. |

### 5.1 Use Case Diagram

![Use Case Diagram](../../diagrams/uml/use-case-diagram.svg)

*Figure 1. Mobile Lending System Use Case Diagram.*

[View editable diagram source](../../diagrams/uml/use-case-diagram.drawio)

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Security | The system shall enforce authentication and authorization for protected functionalities and user information. |
| NFR-002 | Data Protection | Sensitive personal information, identity documents, and credentials shall be securely protected during transmission and storage. |
| NFR-003 | Reliability | The system shall prevent duplicate and overlapping loan applications, including concurrent submissions. |
| NFR-004 | Data Integrity | The system shall maintain consistent and accurate user, application, and loan information. |
| NFR-005 | Usability | The application shall provide clear navigation, validation feedback, and understandable loan status information. |
| NFR-006 | Performance | The system shall support responsive user interactions without blocking users during loan application processing. |
| NFR-007 | Maintainability | The solution shall maintain a clear separation of responsibilities between its components. |
| NFR-008 | Auditability | Significant authentication and loan application events shall be traceable. |

Quantitative performance and availability targets remain subject to further clarification.

## 7. Business Rules

| ID | Business Rule | Source |
|---|---|---|
| BR-001 | The maximum loan amount is IDR 12,000,000. | Assignment |
| BR-002 | The maximum loan tenor is 12 months. | Assignment |
| BR-003 | Users cannot submit a new loan application while an existing application is being processed. | Assignment |
| BR-004 | Users cannot submit a new loan application while an existing loan has not been fully repaid. | Assignment |
| BR-005 | A completed loan assessment shall produce an approved or rejected outcome. | Assignment |
| BR-006 | Approved loan applications shall trigger notifications through registered email and phone numbers. | Assignment |
| BR-007 | Users cannot submit a new loan application while an approved application is awaiting disbursement. | Design Assumption |
| BR-008 | Registered NIK, email addresses, and phone numbers must each be unique, and both contact channels must be verified before registration is completed. | Design Assumption |

Loan eligibility and lending limits shall be enforced by the backend at submission. If eligibility cannot be reliably established, submission shall be temporarily prevented.

Loan approval does not necessarily indicate successful loan disbursement.

## 8. High-Level Business Process

![High-Level Business Process Diagram](../../diagrams/process-flow/high-level-business-process.svg)

*Figure 2. High-Level Business Process Diagram.*

[View editable diagram source](../../diagrams/process-flow/high-level-business-process.drawio)

### 8.1 Registration and Authentication

1. New users complete registration, submit identity documents, and verify their contact information.
2. Registered users authenticate using email and password or previously enabled biometric authentication.
3. Authenticated users access the application dashboard.

### 8.2 Loan Application

1. The user initiates a loan application.
2. The system evaluates loan eligibility.
3. Eligible users select a loan amount and tenor and review available loan estimates.
4. The user submits the application.
5. The backend validates the application and rechecks eligibility.
6. The accepted application is processed for a lending decision.
7. The system records the approved or rejected outcome.
8. If approved, the system triggers email and SMS notifications.
9. The user can view the application status independently.

The proposed loan application process ends with decision outcome handling and approval notification. Subsequent disbursement activities are outside the detailed design scope.

### 8.3 Loan Monitoring

1. The user accesses the loan information screen.
2. The system retrieves available loan information.
3. The application displays outstanding balances and monthly installments, or an appropriate empty or error state.

## 9. Design Assumptions

The following assumptions are adopted to support the completion of the solution design where the assignment does not provide sufficient detail.

| ID | Assumption |
|---|---|
| ASM-001 | Registration requires full name, NIK, date of birth, address, email address, phone number, password, personal photo, and KTP photo. |
| ASM-002 | NIK, email address, and phone number are unique. Email and phone number verification use OTPs. |
| ASM-003 | Users authenticate using email and password. Password recovery is performed through registered email addresses. |
| ASM-004 | Biometric authentication is optional, uses device-level security mechanisms, and is enabled after successful password-based authentication. Raw biometric data is not stored in the backend. |
| ASM-005 | Minimum loan amount, amount increments, and available tenor options are configurable within the maximum lending limits. |
| ASM-006 | Identity verification, lending decisions, and loan pricing are represented through logical supporting capabilities without defining their internal mechanisms. |
| ASM-007 | Outstanding balances, installment information, and lifecycle information required for eligibility are provided by a lending or loan servicing component. |
| ASM-008 | Approved applications awaiting disbursement prevent new applications, regardless of the eventual disbursement mechanism. |
| ASM-009 | Loan approval notifications are delivered through email and SMS. |

These assumptions establish the design baseline for the assessment and remain subject to stakeholder confirmation.

## 10. Open Questions

| Topic | Open Question | Design Treatment |
|---|---|---|
| Identity Verification | What verification checks and eligibility prerequisites are required? | Abstracted |
| Lending Policy | What minimum loan amount, tenor options, interest rates, and fees apply? | Configurable parameters and abstracted pricing |
| Loan Approval | How are lending decisions made, and can approved terms differ from requested terms? | Abstracted |
| Loan Disbursement and Agreement | Is disbursement automatic or user-initiated, and how are final loan agreements accepted? | Deferred |
| Loan Servicing | How are repayments processed and loan balances and lifecycle states updated? | Data dependency represented; execution deferred |
| Operational Requirements | What performance, availability, regulatory, and data retention requirements apply? | Subject to further clarification |

The proposed solution uses documented assumptions and logical supporting capabilities to address unresolved requirements without prescribing unsupported business processes.

---

**End of Document**