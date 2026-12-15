# Screen Behavior
## Fintech Mobile Lending Application – PT XYZ

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Document Status | Design Baseline |
| Prepared by | Rory Rinaldo |
| Document Purpose | Technical Assessment – Solution Analyst |
| Requirement Reference | [Requirement Analysis](../01-requirement-analysis/requirement-analysis.md) |
| System Design Reference | [System Design](../03-system-design/system-design.md) |
| API Reference | [API Design](../04-api-design/api-design.md) |

---

## 1. Overview

This document defines the expected behavior of each mobile application screen, including user interactions, input validation, system responses, API interactions, and navigation.

The screen specifications follow the Screen Flow Diagram and API Design baseline.

![Screen Flow Diagram](../../diagrams/process-flow/screen-flow-diagram.svg)

*Figure 1. Mobile Lending Application Screen Flow.*

## 2. General Screen Behavior

| Condition | Expected Behavior |
|---|---|
| Loading | Display a loading indicator while processing requests. |
| Successful action | Display confirmation or navigate to the appropriate screen. |
| Validation error | Display relevant field-level validation messages. |
| Duplicate submission | Prevent repeated actions while a request is being processed. |
| Empty data | Display an appropriate empty-state message. |
| Connection failure | Display an error and provide a retry option where appropriate. |
| Session expiration | Redirect the user to Login. |
| Unauthorized access | Prevent access and display appropriate feedback. |
| Back navigation | Return to the previous screen while preserving applicable non-sensitive input. |

Sensitive information must not be displayed unnecessarily or stored in insecure local storage.

Backend validation remains authoritative regardless of client-side validation.

## 3. Authentication Screens

### 3.1 SCR-01 — Login

| Aspect | Specification |
|---|---|
| Purpose | Authenticate the user. |
| Components | Email, password, Login button, biometric login option, Forgot Password link, Register link. |
| API Reference | API-005 |
| Requirement Reference | FR-004, FR-005 |

| User Action / Condition | System Behavior |
|---|---|
| Enter email and password | Validate required fields and email format. |
| Select Login | Submit authentication credentials. |
| Authentication successful | Establish an authenticated session and navigate to SCR-06. |
| Pending registration | Obtain a restricted registration token and navigate to SCR-03. |
| Invalid credentials | Display an authentication error. |
| Select biometric login | Request device biometric authentication and retrieve securely stored session credentials. |
| Biometric authentication unavailable or unsuccessful | Provide password-based login as an alternative. |
| Select Forgot Password | Navigate to SCR-04. |
| Select Register | Navigate to SCR-02. |

Biometric login is available only on supported devices where the feature has previously been enabled and valid session credentials remain available.

### 3.2 SCR-02 — Registration

| Aspect | Specification |
|---|---|
| Purpose | Collect user information and identity documents. |
| Components | Multi-step registration form, document upload controls, Back, Next, Register buttons. |
| API Reference | API-001 |
| Requirement Reference | FR-001, FR-002, FR-003 |

| Step | Input Fields |
|---|---|
| Personal Information | Full name, NIK, date of birth, address. |
| Account Credentials | Email, phone number, password, password confirmation. |
| Identity Documents | Personal photo and KTP photo. |

| User Action / Condition | System Behavior |
|---|---|
| Select Next | Validate the current step before proceeding. |
| Select Back | Return to the previous registration step. |
| Upload identity documents | Validate permitted file type and size and display a preview. |
| Select Register | Submit registration information and identity documents. |
| Registration accepted | Receive a registration token and navigate to SCR-03. |
| Duplicate account | Display appropriate registration error feedback. |
| Invalid information | Highlight the relevant fields and prevent submission. |

All fields are mandatory. NIK must contain 16 numeric digits. Password confirmation must match the entered password and is validated locally.

Password and document restrictions follow the configured security policies.

### 3.3 SCR-03 — Contact Verification

| Aspect | Specification |
|---|---|
| Purpose | Verify the registered email and phone number. |
| Components | Email verification status, phone verification status, OTP input, Send OTP, Verify, Resend OTP, Refresh Status. |
| API Reference | API-002, API-003, API-004 |
| Requirement Reference | FR-003 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Retrieve current registration and verification status. |
| Select Send OTP | Request an OTP for the selected unverified channel. |
| Enter OTP and select Verify | Submit the OTP and update verification status upon success. |
| Invalid or expired OTP | Display an error and allow another valid attempt or resend. |
| Select Resend OTP | Request a new OTP subject to rate limits. |
| Select Refresh Status | Retrieve the current registration status. |
| Verification prerequisites remain pending | Display the pending status. |
| Registration prerequisites fail | Display appropriate feedback. |
| Account becomes ACTIVE | Display registration confirmation and navigate to SCR-01. |

Both contact channels and applicable identity verification prerequisites must be satisfied before registration is completed.

An expired registration token requires the user to authenticate again to resume registration.

### 3.4 SCR-04 — Forgot Password

| Aspect | Specification |
|---|---|
| Purpose | Request password recovery. |
| Components | Email input, Send Recovery Request button, Back to Login link. |
| API Reference | API-006 |
| Requirement Reference | FR-006 |

| User Action / Condition | System Behavior |
|---|---|
| Enter email | Validate required input and email format. |
| Select Send Recovery Request | Submit the password recovery request. |
| Request accepted | Display a generic confirmation instructing the user to check their email. |
| Open recovery link or provide valid recovery credentials | Navigate to SCR-05. |
| Select Back to Login | Navigate to SCR-01. |

The response must not disclose whether the submitted email belongs to a registered account.

### 3.5 SCR-05 — Reset Password

| Aspect | Specification |
|---|---|
| Purpose | Allow the user to establish a new password. |
| Components | New password, password confirmation, Reset Password button. |
| API Reference | API-007 |
| Requirement Reference | FR-006 |

| User Action / Condition | System Behavior |
|---|---|
| Enter new password | Validate applicable password policies and confirmation. |
| Select Reset Password | Submit the recovery credential and new password. |
| Password reset successful | Display confirmation and navigate to SCR-01. |
| Invalid or expired recovery credential | Display an error and provide access to SCR-04. |

Successful password recovery invalidates existing authentication sessions.

## 4. Main Navigation Screen

### 4.1 SCR-06 — Dashboard

| Aspect | Specification |
|---|---|
| Purpose | Provide access to the main application functionalities. |
| Components | Apply for Loan, Application Status, Loan Information, Account Settings. |
| API Reference | API-009 |
| Requirement Reference | FR-007, FR-012, FR-013 |

| User Action / Condition | System Behavior |
|---|---|
| Open Dashboard | Retrieve and display loan application eligibility. |
| Select Apply for Loan | Check current eligibility before entering the application flow. |
| Eligible user | Navigate to SCR-07. |
| Ineligible user | Display the applicable eligibility restriction. |
| Eligibility unavailable | Prevent application submission and provide retry feedback. |
| Select Application Status | Navigate to SCR-09. |
| Select Loan Information | Navigate to SCR-10. |
| Select Account Settings | Navigate to SCR-12. |

Loan application restrictions must not prevent access to application status or existing loan information.

## 5. Loan Application Screens

### 5.1 SCR-07 — Loan Application

| Aspect | Specification |
|---|---|
| Purpose | Allow eligible users to select loan parameters. |
| Components | Loan amount input, tenor selector, estimated monthly installment, available pricing details, Continue button. |
| API Reference | API-010, API-011 |
| Requirement Reference | FR-007, FR-008, FR-009 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Retrieve permitted loan amount and tenor options. |
| Select loan amount | Validate against configured lending limits. |
| Select tenor | Validate against available tenor options. |
| Change loan amount or tenor | Invalidate the previous estimate and retrieve updated pricing. |
| Estimate available | Display installment estimates and available pricing details. |
| Select Continue | Navigate to SCR-08 using the selected parameters and valid pricing reference. |
| Invalid parameters or unavailable estimate | Prevent continuation and display appropriate feedback. |

The maximum loan amount is IDR 12,000,000 and the maximum tenor is 12 months.

### 5.2 SCR-08 — Application Review

| Aspect | Specification |
|---|---|
| Purpose | Allow the user to review and confirm a loan application. |
| Components | Requested amount, tenor, estimated installment, available pricing details, Edit button, Submit Application button. |
| API Reference | API-011, API-012 |
| Requirement Reference | FR-009, FR-010 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Display the selected loan parameters and pricing estimate. |
| Select Edit | Return to SCR-07. |
| Select Submit Application | Submit the application with a unique idempotency key. |
| Submission successful | Navigate to SCR-09 and display submission confirmation. |
| Eligibility rejected | Display the applicable restriction and prevent a new submission. |
| Pricing changed or expired | Retrieve updated pricing and require user reconfirmation. |
| Submission outcome uncertain | Allow a safe retry using the same idempotency key and unchanged parameters. |
| Request in progress | Disable repeated submission actions. |

Successful submission indicates application receipt, not loan approval or disbursement.

### 5.3 SCR-09 — Loan Application Status

| Aspect | Specification |
|---|---|
| Purpose | Display application records and decision outcomes. |
| Components | Application history, application details, status indicator, refresh control. |
| API Reference | API-013, API-014 |
| Requirement Reference | FR-011, FR-012 |

| User Action / Condition | System Behavior |
|---|---|
| Open from Dashboard | Retrieve the user's application history. |
| Open after successful submission | Display the submitted application's details and status. |
| Select application record | Retrieve and display the selected application details within the screen. |
| Select Refresh | Retrieve the latest application status. |
| No application records | Display an appropriate empty state. |

| Application Status | Display Behavior |
|---|---|
| PROCESSING | Inform the user that the application is being processed. |
| APPROVED | Inform the user that the application has been approved. |
| REJECTED | Inform the user that the application has been rejected. |

Approval notifications are delivered independently through registered email and phone number (FR-014).

An approved application does not necessarily indicate completed disbursement.

## 6. Loan Monitoring Screens

### 6.1 SCR-10 — Loan Information

| Aspect | Specification |
|---|---|
| Purpose | Display outstanding loan balance and available loan information. |
| Components | Outstanding balance, loan status, View Installments button. |
| API Reference | API-015 |
| Requirement Reference | FR-013 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Retrieve current loan information. |
| Loan information available | Display outstanding balance in IDR and the loan lifecycle status. |
| No current loan | Display an appropriate empty-state message. |
| Select View Installments | Navigate to SCR-11 using the current loan identifier. |
| Integration unavailable | Display an error and provide a retry option. |

Unavailable loan information must not be displayed as a zero balance.

### 6.2 SCR-11 — Monthly Installments

| Aspect | Specification |
|---|---|
| Purpose | Display monthly installment obligations. |
| Components | Installment number, due date, installment amount, outstanding installment amount, payment status. |
| API Reference | API-016 |
| Requirement Reference | FR-013 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Retrieve installment information for the selected loan. |
| Installment records available | Display available monthly installment details. |
| No installment records | Display an appropriate empty state. |
| Retrieval failure | Display an error and provide a retry option. |
| Select Back | Return to SCR-10. |

This screen provides installment monitoring only. Repayment transaction processing is outside the design scope.

## 7. Account Management Screen

### 7.1 SCR-12 — Account Settings

| Aspect | Specification |
|---|---|
| Purpose | Manage device biometric authentication and the current session. |
| Components | Biometric authentication toggle, Logout button. |
| API Reference | API-005, API-008 |
| Requirement Reference | FR-004, FR-005 |

| User Action / Condition | System Behavior |
|---|---|
| Open screen | Check device biometric capability and local biometric settings. |
| Enable biometrics | Require successful password-based authentication and device biometric verification before securely enabling the feature. |
| Device does not support biometrics | Disable the biometric option and display appropriate information. |
| Disable biometrics | Remove biometric access to locally stored session credentials. |
| Select Logout | Request session revocation, clear local authentication credentials, and navigate to SCR-01. |

Biometric settings are device-specific. Raw biometric data is never transmitted to or stored by the backend.

---

**End of Document**