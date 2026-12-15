# API Design
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Prepared by | Rory Rinaldo |
| Document Purpose | Technical Assessment – Solution Analyst |
| Requirement Reference | [Requirement Analysis](../01-requirement-analysis/requirement-analysis.md) |
| Architecture Reference | [High-Level Design Architecture](../02-architecture/high-level-architecture.md) |
| System Design Reference | [System Design](../03-system-design/system-design.md) |

---

## 1. API Design Overview

The API design defines communication between the mobile application and the Modular Monolith backend, including integration with external software systems.

The APIs support registration, authentication, account verification, password recovery, loan applications, application status monitoring, and loan information retrieval.

### 1.1 API Standards

| Aspect | Specification |
|---|---|
| API Style | REST |
| Communication | HTTPS |
| Base Path | /api/v1 |
| Data Format | JSON |
| File Upload | multipart/form-data |
| Authentication | Bearer Token |
| Naming Convention | snake_case |
| Date and Time | ISO 8601 |
| Currency | IDR |
| Local Resource Identifier | UUID |

### 1.2 Authentication and Authorization

| Access Level | Description |
|---|---|
| Public | No authenticated session required. |
| Registration | Requires a valid, short-lived registration token. |
| Authenticated | Requires a valid access token associated with an active account. |

Registration and access tokens are transmitted through the Authorization header.

```http
Authorization: Bearer {token}
```

Registration tokens cannot access protected lending APIs. Authenticated APIs must enforce session validity and resource ownership.

### 1.3 Response Structure

Success response:

```json
{
  "data": {
    "id": "resource-id",
    "status": "PROCESSING"
  }
}
```

Error response:

```json
{
  "error": {
    "code": "LOAN_NOT_ELIGIBLE",
    "message": "The user is not eligible to submit a new loan application."
  }
}
```

Validation errors may include field-level details. HTTP 204 responses do not contain a response body.

## 2. API Inventory

All endpoints are relative to the base path `/api/v1`.

### 2.1 Identity and Account Module

| API ID | Method | Endpoint | Access | Screen | Requirement |
|---|---|---|---|---|---|
| API-001 | POST | /registrations | Public | SCR-02 | FR-001, FR-002, FR-003 |
| API-002 | GET | /registrations/me | Registration | SCR-03 | FR-003 |
| API-003 | POST | /registrations/otp | Registration | SCR-03 | FR-003 |
| API-004 | POST | /registrations/verify | Registration | SCR-03 | FR-003 |
| API-005 | POST | /auth/login | Public | SCR-01 | FR-004, FR-005 |
| API-006 | POST | /auth/password/forgot | Public | SCR-04 | FR-006 |
| API-007 | POST | /auth/password/reset | Public | SCR-05 | FR-006 |
| API-008 | DELETE | /auth/session | Authenticated | SCR-12 | FR-004, FR-005 |

### 2.2 Lending Module

| API ID | Method | Endpoint | Access | Screen | Requirement |
|---|---|---|---|---|---|
| API-009 | GET | /loan-eligibility | Authenticated | SCR-06 | FR-007 |
| API-010 | GET | /loan-options | Authenticated | SCR-07 | FR-008 |
| API-011 | POST | /loan-estimates | Authenticated | SCR-07, SCR-08 | FR-009 |
| API-012 | POST | /loan-applications | Authenticated | SCR-08 | FR-007, FR-010 |
| API-013 | GET | /loan-applications | Authenticated | SCR-09 | FR-012 |
| API-014 | GET | /loan-applications/{id} | Authenticated | SCR-09 | FR-011, FR-012 |
| API-015 | GET | /loans/current | Authenticated | SCR-10 | FR-013 |
| API-016 | GET | /loans/{id}/installments | Authenticated | SCR-11 | FR-013 |

The Notification Module operates internally without exposing public mobile API endpoints (FR-014).

Biometric authentication uses device-level security and securely stored session credentials without transmitting raw biometric data.

## 3. API Specification

Request parameters are mandatory unless explicitly marked as optional.

### 3.1 Identity and Account APIs

| API ID | Description | Request Parameters | Success Response Data | HTTP Status |
|---|---|---|---|---|
| API-001 | Create pending registration | full_name: string; nik: string; date_of_birth: date; address: string; email: string; phone_number: string; password: string; personal_photo: file; ktp_photo: file | user_id, registration_token, expires_at, status | 201 |
| API-002 | Retrieve registration status | None | status, email_verified, phone_verified, identity_verification_status | 200 |
| API-003 | Request or resend OTP | channel: enum (EMAIL, SMS) | challenge_id, expires_at | 202 |
| API-004 | Verify contact channel | challenge_id: UUID; otp: string | email_verified, phone_verified, registration_status | 200 |
| API-005 | Authenticate user | email: string; password: string | user_id, status, access_token or registration_token, expires_at | 200 |
| API-006 | Request password recovery | email: string | message | 202 |
| API-007 | Reset password | recovery_token: string; new_password: string | message | 200 |
| API-008 | Revoke current session | None | No response body | 204 |

#### Validation and Business Rules

- Registration requires complete personal information and both identity documents.
- NIK must contain 16 numeric digits. NIK, email, and phone number must be unique.
- Identity documents must satisfy configured file restrictions and be stored in private object storage.
- Registration is completed only after both contact channels are verified and applicable identity verification prerequisites are satisfied.
- OTP and recovery credentials must be single-use, time-limited, securely stored, and subject to rate limits.
- Only active accounts receive normal access tokens. Pending accounts may receive restricted registration tokens after successful password verification.
- Passwords must be securely hashed.
- Password recovery responses must not disclose whether an account exists.
- Successful password recovery revokes existing authentication sessions.
- Expired or revoked sessions require reauthentication.

### 3.2 Lending APIs

| API ID | Description | Request Parameters | Success Response Data | HTTP Status |
|---|---|---|---|---|
| API-009 | Check eligibility | None | eligible, reason_code | 200 |
| API-010 | Retrieve loan options | None | minimum_amount, maximum_amount, amount_increment, available_tenors | 200 |
| API-011 | Retrieve pricing estimate | requested_amount: decimal; tenor_months: integer | estimated_installment, pricing_reference, available pricing details | 200 |
| API-012 | Submit loan application | requested_amount: decimal; tenor_months: integer; pricing_reference: string; Idempotency-Key header | application_id, status, submitted_at | 202 or 200 for existing submission |
| API-013 | Retrieve application history | page: integer (optional); page_size: integer (optional) | Application records, pagination | 200 |
| API-014 | Retrieve application details | id: UUID (path) | application_id, requested_amount, tenor_months, estimated_installment, status, submitted_at, decided_at | 200 |
| API-015 | Retrieve current loan | None | loan_id, outstanding_balance, currency, loan_status; null if no current loan exists | 200 |
| API-016 | Retrieve installments | id: string (path) | Installment records | 200 |

Application records include the application identifier, requested amount, tenor, status, and submission date.

Installment records include the installment number, due date, installment amount, outstanding installment amount, and payment status, subject to available servicing information.

#### Validation and Business Rules

- The maximum loan amount is IDR 12,000,000.
- The maximum loan tenor is 12 months.
- Loan parameters must be positive and comply with configured lending options.
- Users with ongoing applications, approved applications awaiting disbursement, or unpaid loans cannot submit new applications.
- Eligibility must be checked before entering the loan application flow and revalidated before submission.
- Submission must be blocked when eligibility cannot be established.
- Pricing references must be validated against authoritative lending information. Changed or expired pricing requires user reconfirmation.
- Existing idempotency keys must be checked before evaluating eligibility for a new submission.
- Transactional concurrency control must prevent overlapping applications.
- Applications must be persisted locally before external submission.
- Pending or uncertain external submissions must be recoverable and reconciled using a stable application reference.
- Application and loan information must be restricted to authorized resource owners.
- Outstanding balances and installments are retrieved from the Lending Management System.
- Confirmed absence of a current loan returns HTTP 200 with `{"data": null}`. Integration failures return HTTP 503.

### 3.3 API Examples

#### 3.3.1 User Registration

**API ID:** API-001

**Endpoint:** POST /api/v1/registrations

**Content-Type:** multipart/form-data

| Field | Example |
|---|---|
| full_name | Example Customer |
| nik | [16-digit NIK] |
| date_of_birth | 1998-05-20 |
| address | Example address |
| email | customer@example.com |
| phone_number | [Phone number] |
| password | [Password] |
| personal_photo | personal-photo.jpg |
| ktp_photo | ktp-photo.jpg |

Success response: 201 Created

```json
{
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "registration_token": "{registration_token}",
    "expires_at": "2026-12-15T11:00:00Z",
    "status": "PENDING"
  }
}
```

The account remains pending until all registration prerequisites are satisfied.

#### 3.3.2 Loan Application Submission

**API ID:** API-012

**Endpoint:** POST /api/v1/loan-applications

Request headers:

```http
Authorization: Bearer {access_token}
Content-Type: application/json
Idempotency-Key: {unique_request_key}
```

Request body:

```json
{
  "requested_amount": 6000000,
  "tenor_months": 6,
  "pricing_reference": "PRICE-001"
}
```

Success response: 202 Accepted

```json
{
  "data": {
    "application_id": "550e8400-e29b-41d4-a716-446655440002",
    "status": "PROCESSING",
    "submitted_at": "2026-12-15T10:30:00Z"
  }
}
```

The response confirms local application receipt, not loan approval or disbursement.

Repeated requests with identical parameters and the same idempotency key return the existing application with HTTP 200. Reusing the key with different parameters returns HTTP 409.

All example values are illustrative.

### 3.4 Loan Application Status

| Status | Description |
|---|---|
| PROCESSING | Application has been accepted locally and is awaiting external submission or a lending decision. |
| APPROVED | Application has received a confirmed approval decision. |
| REJECTED | Application has received a confirmed rejection decision. |

Applications transition from PROCESSING to APPROVED or REJECTED based on confirmed lending decisions.

Application decision status is separate from the subsequent loan lifecycle. Integration failures do not constitute rejection decisions.

### 3.5 Error Handling

| Error Code | HTTP Status | Description |
|---|---|---|
| INVALID_REQUEST | 400 | Malformed request |
| INVALID_CREDENTIALS | 401 | Invalid authentication credentials |
| INVALID_SESSION | 401 | Invalid, expired, or revoked session |
| INVALID_REGISTRATION_TOKEN | 401 | Invalid or expired registration token |
| ACCESS_FORBIDDEN | 403 | Operation not permitted |
| ACCOUNT_NOT_VERIFIED | 403 | Required account verification is incomplete |
| RESOURCE_NOT_FOUND | 404 | Resource not found or unavailable to the user |
| DUPLICATE_ACCOUNT | 409 | Registration information already exists |
| LOAN_NOT_ELIGIBLE | 409 | Lending eligibility requirements not satisfied |
| ACTIVE_APPLICATION_EXISTS | 409 | An ongoing application exists |
| ACTIVE_LOAN_EXISTS | 409 | An unpaid loan exists |
| AWAITING_DISBURSEMENT | 409 | An approved application is awaiting disbursement |
| PRICING_CHANGED | 409 | Pricing requires reconfirmation |
| IDEMPOTENCY_CONFLICT | 409 | Idempotency key reused with different parameters |
| VALIDATION_ERROR | 422 | Invalid request parameters |
| INVALID_OTP | 422 | Invalid or consumed OTP |
| OTP_EXPIRED | 422 | OTP has expired |
| INVALID_RECOVERY_TOKEN | 422 | Invalid, expired, or consumed recovery token |
| RATE_LIMIT_EXCEEDED | 429 | Request limit exceeded |
| INTERNAL_SERVER_ERROR | 500 | Unexpected server error |
| INTEGRATION_UNAVAILABLE | 503 | Required external service unavailable |

Error responses support appropriate screen feedback (FR-015) without exposing sensitive information or internal system details.

## 4. External System Integration

| External System | Integration Adapter | Integration Purpose |
|---|---|---|
| Identity Verification System | Identity Verification Adapter | Submit identity information and documents and obtain verification outcomes. |
| Lending Management System | Lending Management Adapter | Retrieve lending options, eligibility, pricing, decisions, loan balances, and installments; submit loan applications. |
| Email and SMS Provider | Messaging Adapter | Deliver verification credentials, password recovery messages, and loan approval notifications. |

### 4.1 Integration Principles

- External communication is encapsulated through integration adapters.
- External data is mapped to internal data structures.
- External requests require appropriate authentication, timeout, and error handling mechanisms.
- Retries are limited to safe or idempotent operations.
- Loan decisions are synchronized through the agreed integration mechanism.
- Approval outcomes and email and SMS notification jobs are persisted within the same local database transaction.
- Approval notifications are processed asynchronously with controlled retries and duplicate prevention.
- Notification failures do not change the loan approval decision.

External API contracts, authentication mechanisms, configuration values, and synchronization mechanisms remain subject to stakeholder and provider confirmation.

## 5. Sequence Diagrams

The following UML Sequence Diagrams illustrate the principal API interactions, business rule validation, data persistence, and external system integration.

| Diagram ID | Diagram | API Reference |
|---|---|---|
| SD-01 | Registration and Account Verification | API-001 to API-004 |
| SD-02 | Loan Application Submission | API-009 to API-012 |
| SD-03 | Loan Decision and Notification | Internal integration, API-014 |

### 5.1 Registration and Account Verification

![Registration and Account Verification](../../diagrams/uml/registration-sequence.svg)

*Figure 1. Registration and Account Verification Sequence Diagram.*

[View editable diagram source](../../diagrams/uml/registration-sequence.drawio)

### 5.2 Loan Application Submission

![Loan Application Submission](../../diagrams/uml/loan-application-sequence.svg)

*Figure 2. Loan Application Submission Sequence Diagram.*

[View editable diagram source](../../diagrams/uml/loan-application-sequence.drawio)

### 5.3 Loan Decision and Notification

![Loan Decision and Notification](../../diagrams/uml/loan-decision-sequence.svg)

*Figure 3. Loan Decision and Notification Sequence Diagram.*

[View editable diagram source](../../diagrams/uml/loan-decision-sequence.drawio)

---

**End of Document**