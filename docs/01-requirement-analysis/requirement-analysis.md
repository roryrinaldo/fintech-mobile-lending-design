# Requirement Analysis
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Project Type | Mobile Application – Online Lending |
| Prepared by | Rory Rinaldo |
| Document Purpose | Technical Assessment – Solution Analyst |

---

## 1. Project Overview

PT XYZ is a fintech company seeking to expand its customer reach through the development of a mobile-based online lending application.

The proposed application will enable users to register, authenticate, submit loan applications, monitor outstanding loan balances, and view monthly installment information.

Users will be able to apply for loans with a maximum principal amount of IDR 12,000,000 and a maximum repayment term of 12 months.

The system must enforce loan eligibility rules to prevent users from submitting new loan applications while an existing application is being processed or an existing loan has not been fully repaid.

## 2. Project Objectives

The primary objectives of the proposed solution are to:

1. Provide users with a mobile platform to access online lending services.
2. Enable users to register by providing personal and identification information.
3. Provide password-based and supported biometric authentication.
4. Enable users to submit loan applications within the defined lending limits.
5. Provide visibility into loan application outcomes, outstanding loan balances, and monthly installments.
6. Notify users when their loan applications are approved.
7. Enforce business rules to prevent overlapping loan applications and outstanding loans.

## 3. Project Scope

### 3.1 In Scope

The following functionalities are included in the proposed solution:

- User registration and identity information submission.
- User photo and identity card (KTP) submission.
- Password-based authentication.
- Biometric authentication on supported mobile devices.
- Loan application eligibility validation.
- Loan application submission.
- Loan application processing and outcome handling.
- Loan application status monitoring.
- Outstanding loan balance monitoring.
- Monthly installment information.
- Loan approval notifications through registered email and phone number.

### 3.2 Out of Scope

The following functionalities are not explicitly defined in the assignment and will not be designed in detail unless required to support the core solution:

- Credit scoring algorithms.
- Detailed loan approval decision mechanisms.
- Detailed identity verification mechanisms.
- Loan disbursement execution.
- Loan repayment transaction processing.
- Payment gateway integration.
- Debt collection and recovery.
- Administrative and back-office application interfaces.
- Financial reconciliation and accounting.
- Detailed regulatory compliance workflows.

Relevant interfaces and data dependencies may be represented at a high level where necessary to support the proposed mobile application.

## 4. Stakeholders and Actors

| ID | Stakeholder / Actor | Role and Responsibility |
|---|---|---|
| ST-001 | PT XYZ | Business owner and provider of online lending services. |
| ACT-001 | Mobile Application User | Registers, authenticates, submits loan applications, and monitors loan information. |

Additional supporting systems or actors responsible for loan decisions, loan servicing, identity verification, and notification delivery will be identified during solution architecture design.

## 5. Functional Requirements

### 5.1 User Registration

| ID | Requirement |
|---|---|
| FR-001 | The system shall allow users to register by providing personal information. |
| FR-002 | The system shall allow users to provide an email address during registration. |
| FR-003 | The system shall allow users to provide a phone number during registration. |
| FR-004 | The system shall allow users to submit a personal photo. |
| FR-005 | The system shall allow users to submit a photo of their identity card (KTP). |

### 5.2 User Authentication

| ID | Requirement |
|---|---|
| FR-006 | The system shall allow registered users to authenticate using a password. |
| FR-007 | The system shall allow users to authenticate using biometrics when supported by their mobile devices. |

### 5.3 Loan Application

| ID | Requirement |
|---|---|
| FR-008 | The system shall allow eligible users to submit a loan application. |
| FR-009 | The system shall allow users to specify the requested loan amount. |
| FR-010 | The system shall allow users to specify the requested loan tenor. |
| FR-011 | The system shall validate the requested loan amount against the maximum permitted loan amount. |
| FR-012 | The system shall validate the requested loan tenor against the maximum permitted loan tenor. |
| FR-013 | The system shall prevent users with an ongoing loan application from submitting a new loan application. |
| FR-014 | The system shall prevent users with an outstanding unpaid loan from submitting a new loan application. |

### 5.4 Loan Application Processing

| ID | Requirement |
|---|---|
| FR-015 | The system shall support the processing of submitted loan applications. |
| FR-016 | The system shall support approved and rejected loan application outcomes. |
| FR-017 | The system shall allow users to view their loan application status. |

### 5.5 Loan Monitoring

| ID | Requirement |
|---|---|
| FR-018 | The system shall allow users to view their outstanding loan balance, if applicable. |
| FR-019 | The system shall allow users to view their monthly installment information, if applicable. |

### 5.6 Notifications

| ID | Requirement |
|---|---|
| FR-020 | The system shall send a notification to the user's registered email address when a loan application is approved. |
| FR-021 | The system shall send a notification through the user's registered phone number when a loan application is approved. |

## 6. Non-Functional Requirements

The following non-functional requirements are proposed design considerations. Specific quality targets are subject to further business and technical clarification.

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Security | The system shall require authentication before granting access to protected user information and lending functionalities. |
| NFR-002 | Authorization | The system shall ensure that users can access only their authorized personal and loan information. |
| NFR-003 | Data Protection | Sensitive information shall be protected during transmission and storage. |
| NFR-004 | Credential Security | User passwords shall be stored using secure password hashing mechanisms. |
| NFR-005 | Biometric Security | Biometric authentication shall utilize supported device-level authentication mechanisms without storing raw biometric data in the application backend. |
| NFR-006 | Data Integrity | The system shall maintain the consistency and integrity of user, loan application, and loan information. |
| NFR-007 | Reliability | The system shall prevent duplicate loan applications caused by repeated or concurrent submission requests. |
| NFR-008 | Auditability | Significant authentication, loan application, and loan status events shall be traceable. |
| NFR-009 | Usability | The mobile application shall provide clear navigation, validation feedback, and understandable application status information. |
| NFR-010 | Maintainability | The solution shall maintain a clear separation of responsibilities between its major components. |
| NFR-011 | Compatibility | Password-based authentication shall remain available on devices that do not support biometric authentication. |

## 7. Business Rules

| ID | Business Rule | Source |
|---|---|---|
| BR-001 | The maximum loan principal amount is IDR 12,000,000. | Assignment |
| BR-002 | The maximum loan tenor is 12 months. | Assignment |
| BR-003 | A user cannot submit a new loan application while an existing loan application is being processed. | Assignment |
| BR-004 | A user cannot submit a new loan application while an existing loan has not been fully repaid. | Assignment |
| BR-005 | A loan application shall have an approved or rejected decision outcome. | Assignment |
| BR-006 | An approved loan application shall trigger notifications through the user's registered email address and phone number. | Assignment |
| BR-007 | Biometric authentication shall only be available when supported by the user's mobile device. | Assignment |
| BR-008 | A user cannot submit a new loan application while an approved loan is awaiting disbursement. | Design Assumption |

### 7.1 Loan Application Eligibility

The following eligibility rules establish a preliminary baseline for the proposed solution.

| Existing Application or Loan Condition | Eligible to Apply |
|---|---|
| No ongoing application and no outstanding loan | Yes |
| Application submitted or under review | No |
| Application rejected, with no other blocking condition | Yes |
| Application approved but awaiting disbursement | No |
| Active loan with an outstanding balance | No |
| Previous loan fully repaid, with no ongoing application | Yes |

Loan application eligibility shall be evaluated against all applicable conditions.

The detailed application and loan lifecycle states will be defined during system design.

## 8. High-Level Business Process

### 8.1 User Registration and Authentication

1. The user accesses the mobile application.
2. The user provides the required registration information.
3. The user submits a personal photo and KTP photo.
4. The system processes the registration information.
5. Following successful registration and credential setup, the user authenticates using a password or supported biometric authentication.
6. The authenticated user accesses the application dashboard.

### 8.2 Loan Application Process

1. The user initiates a loan application.
2. The system evaluates the user's loan application eligibility.
3. If eligible, the user specifies the requested loan amount and tenor.
4. The system validates the application information and applicable business rules.
5. The user submits the loan application.
6. The application is processed for a lending decision.
7. The application receives an approved or rejected outcome.
8. The user can view the application status.
9. If approved, the system triggers notifications through the registered communication channels.

### 8.3 Loan Monitoring Process

1. The authenticated user accesses the loan information screen.
2. The system retrieves the user's loan information.
3. The application displays the outstanding loan balance and monthly installment information, if available.

## 9. Assumptions

The following assumptions are introduced to establish a workable design baseline where the assignment does not provide sufficient detail.

| ID | Assumption |
|---|---|
| ASM-001 | Users must complete registration before accessing authenticated lending services. |
| ASM-002 | Users have an established password credential before performing password-based authentication. |
| ASM-003 | Biometric authentication is handled through supported mobile device authentication mechanisms. |
| ASM-004 | The detailed lending decision mechanism is outside the mobile application's design scope. The proposed solution will support the integration or handling of its decision outcomes. |
| ASM-005 | An approved loan application awaiting disbursement prevents the user from submitting a new loan application. |
| ASM-006 | Outstanding loan balances and monthly installment information are available from a lending or loan servicing component. |
| ASM-007 | Loan application eligibility and lending limits are enforced by the backend system rather than solely by the mobile application. |
| ASM-008 | The requested loan amount and loan tenor represent user-selected application parameters within the permitted lending limits. |

These assumptions are subject to stakeholder confirmation and do not represent formally approved business requirements.

## 10. Open Questions

The following items require further clarification before production-level implementation.

| Topic | Open Question |
|---|---|
| Registration | What personal information must users provide during registration? |
| Identity Verification | What identity verification process is required for the submitted personal photo and KTP? |
| Account Verification | Is email or phone number verification mandatory? |
| Authentication | Which user identifier is used for password-based authentication? |
| Account Recovery | What password reset and account recovery mechanisms are required? |
| Loan Amount | What is the minimum permitted loan amount and allowed amount increment? |
| Loan Tenor | What repayment tenor options are available to users? |
| Loan Pricing | What interest rates, fees, and installment calculation rules apply? |
| Loan Approval | Is loan approval performed manually, automatically, or through an external lending system? |
| Loan Disbursement | What process and system are responsible for disbursing approved loans? |
| Loan Repayment | How are repayment transactions processed and outstanding balances updated? |
| Notifications | Which phone-based communication channel should be used: SMS, WhatsApp, or another mechanism? |
| Loan Lifecycle | What additional application and loan lifecycle states are required? |
| Performance | What are the expected transaction volumes, concurrent users, and response time targets? |
| Availability | What are the required service availability and recovery targets? |
| Compliance | What regulatory, privacy, security, and data retention requirements apply? |

Unresolved requirements shall be documented and addressed through explicit design assumptions where necessary to complete the technical assessment.

---

**End of Document**