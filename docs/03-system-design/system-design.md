# System Design
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Prepared by | Rory Rinaldo |
| Requirement Reference | [Requirement Analysis](../01-requirement-analysis/requirement-analysis.md) |
| Architecture Reference | [High-Level Design Architecture](../02-architecture/high-level-architecture.md) |

---

## 1. Design Overview

The system design translates the functional requirements and architecture baseline into mobile application screen flows and a logical data model.

The design covers account registration, authentication, loan applications, application status monitoring, loan information, and biometric settings. Loan disbursement and repayment execution remain outside the detailed design scope.

## 2. Screen Flow Diagram

The Screen Flow Diagram illustrates navigation between application screens, including the main user journeys and relevant navigation conditions.

![Screen Flow Diagram](../../diagrams/process-flow/screen-flow-diagram.svg)

*Figure 1. Mobile Lending Application Screen Flow.*

[View editable diagram source](../../diagrams/process-flow/screen-flow-diagram.drawio)

### 2.1 Screen Inventory

| Screen ID | Group | Screen Name | Purpose | Requirement Reference |
|---|---|---|---|---|
| SCR-01 | Authentication | Login | Authenticate using email and password or previously enabled biometrics. | FR-004, FR-005 |
| SCR-02 | Authentication | Registration | Collect personal information, credentials, personal photo, and KTP photo in multiple steps. | FR-001, FR-002, FR-003 |
| SCR-03 | Authentication | Contact Verification | Verify the registered email address and phone number using OTPs. | FR-003 |
| SCR-04 | Authentication | Forgot Password | Request password recovery through the registered email address. | FR-006 |
| SCR-05 | Authentication | Reset Password | Set a new password using valid recovery credentials. | FR-006 |
| SCR-06 | Main Navigation | Dashboard | Provide access to loan application, status monitoring, loan information, and account settings. | FR-007, FR-012, FR-013 |
| SCR-07 | Loan Application | Loan Application | Select a permitted loan amount and tenor and view available estimates. | FR-007, FR-008, FR-009 |
| SCR-08 | Loan Application | Application Review | Review loan details and confirm submission. | FR-009, FR-010 |
| SCR-09 | Loan Application | Loan Application Status | Display the current application status and available decision outcome. | FR-011, FR-012 |
| SCR-10 | Loan Monitoring | Loan Information | Display outstanding loan balance and available loan information. | FR-013 |
| SCR-11 | Loan Monitoring | Monthly Installments | Display monthly installment information. | FR-013 |
| SCR-12 | Account Management | Account Settings | Enable or disable biometric authentication on supported devices. | FR-005 |

### 2.2 Main Navigation Flows

| Flow | Screen Sequence | Navigation Condition |
|---|---|---|
| Registration | SCR-01 → SCR-02 → SCR-03 → SCR-01 | Registration data is valid, both contact channels are verified, and registration prerequisites are satisfied. |
| Resume Registration | SCR-01 → SCR-03 → SCR-01 | Password authentication succeeds for a pending account. The user resumes verification until registration is completed. |
| Authentication | SCR-01 → SCR-06 | Authentication succeeds for an active account. |
| Password Recovery | SCR-01 → SCR-04 → SCR-05 → SCR-01 | Valid recovery credentials are presented and the password is successfully reset. |
| Loan Application | SCR-06 → SCR-07 → SCR-08 → SCR-09 | Eligibility is established, loan parameters are valid, and submission is successful. |
| Application Status | SCR-06 → SCR-09 | The user selects application status monitoring. |
| Loan Monitoring | SCR-06 → SCR-10 → SCR-11 | The user accesses loan information and available monthly installments. |
| Biometric Settings | SCR-06 → SCR-12 | The user accesses account settings. Enabling biometrics requires a supported device and successful password-based authentication. |

### 2.3 Navigation Rules

- Protected screens require an authenticated session. Session expiry returns the user to Login.
- Registration is completed only after both contact channels are verified and applicable registration prerequisites are satisfied.
- Users with pending registrations are redirected to Contact Verification after successful password authentication to resume the registration process.
- Loan eligibility is checked before entering the application flow and revalidated by the backend at submission.
- Ineligible users or users whose eligibility cannot be established receive appropriate feedback and cannot proceed with submission.
- Successful submission navigates to Loan Application Status and displays confirmation of receipt, not loan approval or disbursement.
- Application status remains accessible independently of the submission flow. Approval notifications are delivered through email and SMS.
- Validation errors, empty states, and integration failures are handled within the relevant screens rather than represented as separate screens.
- Back navigation returns to the preceding screen; Application Review allows users to edit loan parameters before submission.

Detailed screen behavior, field validations, and API interactions are documented in the subsequent design deliverables.

## 3. Entity Relationship Diagram (ERD)

The Entity Relationship Diagram represents the logical data model of the Mobile Lending System using Crow's Foot Notation.

The data model supports account management, identity document submission, contact verification, authentication, loan applications, and approval notifications.

![Entity Relationship Diagram](../../diagrams/data-model/entity-relationship-diagram.svg)

*Figure 2. Mobile Lending System Entity Relationship Diagram.*

[View editable diagram source](../../diagrams/data-model/entity-relationship-diagram.drawio)

### 3.1 Entity Definitions

| Entity | Description | Requirement Reference |
|---|---|---|
| users | Stores personal information, account credentials, account status, and verification information. | FR-001, FR-003, FR-004 |
| identity_documents | Stores metadata and private object storage references for personal photos and KTP images. | FR-002 |
| verification_challenges | Stores secure verification and password recovery challenges, including expiration and consumption information. | FR-003, FR-006 |
| auth_sessions | Manages authentication sessions, token digests, expiration, and session revocation. | FR-004, FR-005 |
| loan_applications | Stores loan application details, pricing estimates, submission status, decision outcomes, and external references. | FR-007, FR-008, FR-009, FR-010, FR-011, FR-012 |
| notification_jobs | Stores asynchronous loan approval notification jobs and delivery processing information. | FR-014 |

### 3.2 Entity Relationships

| Parent Entity | Child Entity | Cardinality | Description |
|---|---|---|---|
| users | identity_documents | 1 : 0..N | A user may have multiple identity document records. |
| users | verification_challenges | 1 : 0..N | A user may have multiple verification and recovery challenges over time. |
| users | auth_sessions | 1 : 0..N | A user may have multiple authentication sessions. |
| users | loan_applications | 1 : 0..N | A user may have multiple historical loan applications, subject to eligibility rules. |
| loan_applications | notification_jobs | 1 : 0..N | A loan application may generate notification jobs following approval. |

### 3.3 Data Integrity Constraints

| Entity | Constraint | Purpose |
|---|---|---|
| users | UNIQUE (nik) | Prevents duplicate registered identities. |
| users | UNIQUE (email) | Prevents duplicate registered email addresses. |
| users | UNIQUE (phone_number) | Prevents duplicate registered phone numbers. |
| users | UNIQUE (external_customer_id) | Prevents duplicate external customer references when assigned. |
| identity_documents | UNIQUE (user_id, document_type) | Maintains one current document per document type for each user. |
| auth_sessions | UNIQUE (token_digest) | Ensures unique session credentials. |
| loan_applications | UNIQUE (external_application_id) | Prevents duplicate external application references when assigned. |
| loan_applications | UNIQUE (user_id, idempotency_key) | Prevents duplicate processing of the same submission request. |
| notification_jobs | UNIQUE (loan_application_id, channel) | Prevents duplicate approval notification jobs for the same channel. |

External identifiers are nullable until assigned by the external system.
Uniqueness applies to non-null external identifiers.

The following additional data integrity rules apply:

- Primary keys uniquely identify entity records, while foreign keys enforce referential integrity.
- Registration requires both contact channels to be verified and applicable registration prerequisites to be satisfied.
- Loan amounts must be positive and must not exceed IDR 12,000,000.
- Loan tenor must be positive and must not exceed 12 months.
- Loan eligibility and concurrent submissions are controlled through backend validation and transactional mechanisms.
- Approved applications awaiting disbursement prevent new applications.
- Approval outcomes and corresponding email and SMS notification jobs are recorded within the same local database transaction.
- Passwords, verification credentials, and session credentials are stored using secure hashing or digest mechanisms.
- Raw biometric data is not stored in the backend database.

### 3.4 Data Ownership and External Dependencies

The Mobile Lending System owns user account records, identity document metadata, verification challenges, authentication sessions, loan application records, and notification jobs.

Sensitive identity files are stored in private object storage, while their metadata and storage references are retained in the relational database.

The Lending Management System provides lending decisions, pricing estimates, outstanding balances, installment information, and loan lifecycle information.

Outstanding balances and monthly installment schedules are retrieved through external integration rather than maintained as authoritative local records. Relevant external references are retained to support integration and data correlation.

Loan approval status is maintained separately from the subsequent loan lifecycle. Eligibility cannot be established solely from the local application decision and requires current loan lifecycle information.

The internal data models of external software systems, loan disbursement, and repayment execution remain outside the detailed design scope.

The proposed data types are technology-independent and may be refined during physical database design.

---

**End of Document**