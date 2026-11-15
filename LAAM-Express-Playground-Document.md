
# LAAM Express — Database Playground Test Cases & Use Cases

**Version:** 1.1  
**Date:** 15 November 2026  
**Project:** LAAM Express  
**Scope:** FR-01 to FR-10  
**Related Business Rules:** BR-01 to BR-17  
**Status:** Test Planning & Implementation Preparation

---

## 1. Overview

This document defines the Test Cases and Use Cases for the LAAM Express Database Playground.

The Playground is designed to demonstrate the integration between the Frontend, Backend, and PostgreSQL Database while verifying that the system follows its Functional Requirements, Business Rules, and Database Design.

The Playground provides:

- Functional Requirement selection
- Use Case demonstration
- Test Case execution
- Actual request and database query results
- Expected versus actual result comparison
- PASS / FAIL verification
- Execution evidence

### Test Classification

**Existing Database Tests:** TC-01 to TC-12 and TC-02A, based on the existing `database/tests.sql` and Database Test Plan.

**Additional FR Tests:** TC-13 to TC-32, proposed to cover missing or incomplete Functional Requirement testing.

**Use Cases:** UC-FR01 to UC-FR10, describing the expected end-to-end workflow.

---

## 2. Functional Requirement — Test Case Mapping

| FR ID | Functional Requirement | Related BR | Related Test Cases |
|---|---|---|---|
| FR-01 | Track a parcel using its tracking number | BR-02, BR-07, BR-08 | TC-02A, TC-10 (Supporting), TC-13, TC-14 |
| FR-02 | View scheduled pickup appointments | BR-05 | TC-05 (Supporting), TC-15, TC-16 |
| FR-03 | Access contact details for assigned deliveries or pickups | BR-17 | TC-10 (Supporting), TC-17, TC-18 |
| FR-04 | Update parcel delivery status | BR-07, BR-08 | TC-07, TC-08, TC-19 |
| FR-05 | Confirm successful delivery | BR-09 | TC-06, TC-20 |
| FR-06 | Validate special parcel services | BR-04 | TC-04, TC-12, TC-21 |
| FR-07 | Manage COD transactions | BR-11, BR-12, BR-13 | TC-09, TC-22, TC-23, TC-24, TC-25 |
| FR-08 | Apply coupon discounts | BR-14, BR-15 | TC-26, TC-27, TC-28 |
| FR-09 | View employees working at each branch | BR-17 | TC-29, TC-30 |
| FR-10 | Record parcel payments | BR-03 (Indirect) | TC-31, TC-32 |

**Notes:**

- TC-01, TC-03, and TC-11 are classified as General Database Integrity Tests.
- TC-02 is retained as a historical test with limited evidence.
- Supporting tests verify related database properties but do not fully demonstrate the associated FR.
- All additional tests require implementation and actual execution.

---

## 3. Existing Database Test Cases

These tests originate from the existing Database Test Plan.

| Test ID | Related FR | Test Scenario / Input | Expected Result | Test Type |
|---|---|---|---|---|
| TC-01 | General DB | Count the 11 required tables in the public schema. | All 11 tables exist. | Structure |
| TC-02 | FR-01 (Limited) | Insert a parcel using duplicate tracking number LAAM001 and duplicate order_id. | Insert is rejected; original test does not independently prove tracking uniqueness. | Negative / Integrity |
| TC-02A | FR-01 | Change LAAM003's tracking number to LAAM001. | UNIQUE constraint rejects the duplicate tracking number. | Negative / Integrity |
| TC-03 | General DB | Set an existing order's shipping_fee to -10. | CHECK constraint rejects negative shipping fee. | Negative / Integrity |
| TC-04 | FR-06 | Change a Standard-service parcel to Chilled. | Trigger rejects the invalid parcel-service combination. | Negative / BR |
| TC-05 | FR-02 (Supporting) | Confirm pickup while inspection_status = Pending. | CHECK constraint rejects successful pickup without passed inspection. | Negative / Integrity |
| TC-06 | FR-05 | Mark a delivery as Delivered without proof_of_delivery. | CHECK constraint rejects the update. | Negative / BR |
| TC-07 | FR-04 | Attempt an invalid parcel status transition. | Trigger rejects the transition. | Negative / BR |
| TC-08 | FR-04 | Execute update_parcel_status() with valid input. | Parcel current status updates and one history record is added. | Positive / Function |
| TC-09 | FR-07 | Set a COD record to Settled without settlement_date. | CHECK constraint rejects the update. | Negative / Integrity |
| TC-10 | FR-01, FR-03 (Supporting) | Inspect tracking-reader and pickup-rider table permissions. | Tracking reader can SELECT but not UPDATE parcel; pickup rider has no direct table-level SELECT on orders. | Security / Permission |
| TC-11 | General DB | Insert an order referencing a nonexistent customer_id. | Foreign key rejects the insert. | Negative / Integrity |
| TC-12 | FR-06 | Change an Express order to Standard when its parcel is Chilled. | Trigger rejects the service change. | Negative / BR |

### Existing Test Evidence

The original Database Test Plan records execution using isolated PostgreSQL 18.6 through PGlite 0.5.16.

| Item | Existing Result |
|---|---|
| Original Test Blocks | 12 |
| Blocks Reporting PASSED | 12 |
| Original Tests with Sufficient Evidence | 11 |
| Limited Evidence | TC-02 |
| Additional Tracking Uniqueness Test | TC-02A passed |
| Database Restoration | All rows matched their pre-test state after ROLLBACK |

**Important:** These results are historical evidence from PGlite, not new execution results from the team's development PostgreSQL database.

---

## 4. Additional Functional Requirement Test Cases

The following tests are proposed additions for the Database Playground.

Their execution status is **Not Yet Tested**.

| Test ID | Related FR | Related BR | Test Scenario / Input | Expected Result | Test Type |
|---|---|---|---|---|---|
| TC-13 | FR-01 | BR-02 | Search for an existing parcel using tracking number LAAM001. | Correct parcel information and current status are returned. | Positive / Integration |
| TC-14 | FR-01 | BR-07, BR-08 | Retrieve a parcel containing multiple tracking history records. | History is displayed chronologically with timestamp, location, and employee information. | Positive / Integration |
| TC-15 | FR-02 | BR-05 | Retrieve scheduled pickups assigned to an employee. | Correct pickup appointments, dates, and times are returned. | Positive / Integration |
| TC-16 | FR-02 | BR-05 | Retrieve the schedule of an employee with no pickup assignments. | An empty schedule is returned without a server error. | Boundary / Integration |
| TC-17 | FR-03 | BR-17 | Authorized rider requests contact details for an assigned task. | Permitted customer contact information is returned. | Positive / Security |
| TC-18 | FR-03 | BR-17 | Rider A requests contact information from Rider B's assignment. | Access is denied without disclosing protected customer information. | Negative / Security |
| TC-19 | FR-04 | BR-07, BR-08 | Unauthorized user attempts to update parcel status. | Request is rejected; parcel status and history remain unchanged. | Negative / Security |
| TC-20 | FR-05 | BR-09 | Confirm delivery with valid proof and delivery date. | Delivery is successfully recorded. | Positive / Integration |
| TC-21 | FR-06 | BR-04 | Submit a Chilled parcel with Express Delivery. | Valid service combination is accepted. | Positive / Integrity |
| TC-22 | FR-07 | BR-11 | Retrieve COD information for an existing COD order. | Correct COD amount, collection information, and settlement status are returned. | Positive / Integration |
| TC-23 | FR-07 | BR-11 | Record a valid COD collection and settlement update. | Valid COD information is stored with required fields. | Positive / Integrity |
| TC-24 | FR-07 | BR-13 | Record a final unsuccessful delivery for a COD order. | Applicable COD cancellation logic is executed and verified. | Negative / Trigger |
| TC-25 | FR-07 | BR-12 | Validate COD settlement timing after successful delivery. | Settlement satisfies the two-business-day rule or the violation is identified. | Business Rule / Time |
| TC-26 | FR-08 | BR-14 | Apply one valid coupon to an eligible order. | Coupon is accepted and associated with the correct order. | Positive / Integration |
| TC-27 | FR-08 | BR-14 | Attempt to apply a second simultaneous coupon to one order. | System prevents multiple simultaneous coupons. | Negative / BR |
| TC-28 | FR-08 | BR-15 | Apply an eligible coupon with a membership discount. | Both permitted discounts are represented and calculated according to policy. | Positive / BR |
| TC-29 | FR-09 | BR-17 | Retrieve employees belonging to a selected branch. | Correct branch employees are returned. | Positive / Integration |
| TC-30 | FR-09 | BR-17 | Unauthorized role requests branch employee information. | Request is denied. | Negative / Security |
| TC-31 | FR-10 | BR-03 (Indirect) | Record a valid payment for an existing order. | Payment is stored and linked to the correct order. | Positive / Integration |
| TC-32 | FR-10 | BR-03 (Indirect) | Attempt to record a negative payment amount. | CHECK constraint rejects the invalid payment. | Negative / Integrity |

### Additional Test Notes

1. TC-13 to TC-32 are proposed tests and have not been executed.
2. Security tests must use actual backend or database authorization mechanisms.
3. Database writes must use isolated test records or a safe rollback/reset mechanism.
4. TC-24 must follow the final failed-delivery policy.
5. TC-25 requires verification of the two-business-day settlement condition.
6. TC-27 must distinguish coupon replacement from applying multiple coupons simultaneously.
7. BR-03 is only indirectly related to FR-10's payment-recording function.

---

# 5. Use Case Specifications

Each Functional Requirement has one primary Use Case describing its expected integration workflow.

## UC-FR01 — Track Parcel

| Field | Description |
|---|---|
| Use Case ID | UC-FR01 |
| Related FR | FR-01 |
| Related BR | BR-02, BR-07, BR-08 |
| Actor | Customer / Authorized User |
| Preconditions | A parcel with a valid tracking number exists. |
| Main Flow | 1. User enters tracking number. 2. Frontend sends API request. 3. Backend validates input. 4. PostgreSQL retrieves parcel and tracking history. 5. Backend returns results. 6. Frontend displays tracking information. |
| Alternative Flow | Nonexistent tracking number returns a not-found response. |
| Expected Outcome | Correct parcel status and tracking history are displayed. |
| Related Tests | TC-02A, TC-13, TC-14 |
| Evidence | Request, response, parcel query, tracking history |

---

## UC-FR02 — View Scheduled Pickup Appointments

| Field | Description |
|---|---|
| Use Case ID | UC-FR02 |
| Related FR | FR-02 |
| Related BR | BR-05 |
| Actor | Pickup Rider / Authorized Employee |
| Preconditions | Employee identity is established and pickup records are available. |
| Main Flow | 1. Rider requests pickup schedule. 2. Backend identifies the rider. 3. PostgreSQL retrieves permitted pickup records. 4. Backend returns appointment information. 5. Frontend displays the schedule. |
| Alternative Flow | No assigned pickups returns an empty schedule. |
| Expected Outcome | Correct scheduled pickups, dates, and times are displayed. |
| Related Tests | TC-15, TC-16 |
| Supporting Test | TC-05 |
| Evidence | API response, employee assignment, pickup schedule query |

---

## UC-FR03 — Access Assigned Contact Details

| Field | Description |
|---|---|
| Use Case ID | UC-FR03 |
| Related FR | FR-03 |
| Related BR | BR-17 |
| Actor | Pickup Rider / Delivery Rider |
| Preconditions | Rider has an assigned pickup or delivery task. |
| Main Flow | 1. Rider selects an assigned task. 2. Frontend requests contact details. 3. Backend verifies rider identity and assignment. 4. PostgreSQL retrieves permitted customer information. 5. Frontend displays the result. |
| Alternative Flow | Unassigned rider requests are denied. |
| Expected Outcome | Only authorized contact details are disclosed. |
| Related Tests | TC-17, TC-18 |
| Supporting Test | TC-10 |
| Evidence | Authorization result, assignment query, sanitized response |

---

## UC-FR04 — Update Parcel Delivery Status

| Field | Description |
|---|---|
| Use Case ID | UC-FR04 |
| Related FR | FR-04 |
| Related BR | BR-07, BR-08 |
| Actor | Authorized Employee |
| Preconditions | Parcel exists and the employee is authorized. |
| Main Flow | 1. Select parcel. 2. Select new status. 3. Submit update. 4. Backend validates request and permission. 5. PostgreSQL executes status update. 6. Database validates transition and records history. 7. Frontend displays result. |
| Alternative Flow | Invalid transition or unauthorized update is rejected. |
| Expected Outcome | Current status and history remain consistent. |
| Related Tests | TC-07, TC-08, TC-19 |
| Evidence | Request, status function, trigger outcome, before/after records |

---

## UC-FR05 — Confirm Successful Delivery

| Field | Description |
|---|---|
| Use Case ID | UC-FR05 |
| Related FR | FR-05 |
| Related BR | BR-09 |
| Actor | Delivery Rider / Authorized Employee |
| Preconditions | Delivery record exists and actor has permission. |
| Main Flow | 1. Select delivery. 2. Provide proof. 3. Confirm delivery. 4. Backend validates input. 5. PostgreSQL checks constraints and stores the result. 6. Frontend displays confirmation. |
| Alternative Flow | Missing proof causes rejection. |
| Expected Outcome | Successful delivery requires valid proof. |
| Related Tests | TC-06, TC-20 |
| Evidence | Delivery record, proof validation, constraint result |

---

## UC-FR06 — Validate Special Parcel Services

| Field | Description |
|---|---|
| Use Case ID | UC-FR06 |
| Related FR | FR-06 |
| Related BR | BR-04 |
| Actor | Counter Staff / Authorized User |
| Preconditions | Order and parcel data exist. |
| Main Flow | 1. Select parcel type. 2. Select delivery service. 3. Submit request. 4. Backend processes input. 5. PostgreSQL validates service combination. 6. Frontend displays result. |
| Alternative Flow | Chilled/Frozen with Standard service is rejected. |
| Expected Outcome | Chilled/Frozen parcels require Express Delivery. |
| Related Tests | TC-04, TC-12, TC-21 |
| Evidence | Input values, trigger response, stored record |

---

## UC-FR07 — Manage COD Transactions

| Field | Description |
|---|---|
| Use Case ID | UC-FR07 |
| Related FR | FR-07 |
| Related BR | BR-11, BR-12, BR-13 |
| Actor | Finance Staff / Authorized Employee |
| Preconditions | COD-enabled order exists. |
| Main Flow | 1. Select COD order. 2. Retrieve collection information. 3. Review settlement status. 4. Submit authorized update when applicable. 5. PostgreSQL validates and stores information. 6. Frontend displays results. |
| Alternative Flow | Invalid settlement or final failed delivery triggers applicable rejection or cancellation behavior. |
| Expected Outcome | COD collection and settlement records remain consistent. |
| Related Tests | TC-09, TC-22, TC-23, TC-24, TC-25 |
| Evidence | COD query, settlement data, constraint/trigger result |

---

## UC-FR08 — Apply Coupon Discounts

| Field | Description |
|---|---|
| Use Case ID | UC-FR08 |
| Related FR | FR-08 |
| Related BR | BR-14, BR-15 |
| Actor | Customer / Counter Staff |
| Preconditions | Eligible order and coupon exist. |
| Main Flow | 1. Select order. 2. Enter/select coupon. 3. Backend checks eligibility. 4. PostgreSQL stores the permitted coupon association. 5. Frontend displays discount information. |
| Alternative Flow | Invalid coupon or prohibited multiple-coupon application is rejected. |
| Expected Outcome | Maximum one coupon per order; eligible membership discounts may be combined. |
| Related Tests | TC-26, TC-27, TC-28 |
| Evidence | Coupon validation, order coupon_id, discount calculation |

---

## UC-FR09 — View Branch Employees

| Field | Description |
|---|---|
| Use Case ID | UC-FR09 |
| Related FR | FR-09 |
| Related BR | BR-17 |
| Actor | Manager / Authorized Administrator |
| Preconditions | Branch and employee records exist. |
| Main Flow | 1. Select branch. 2. Frontend requests employee list. 3. Backend checks permission. 4. PostgreSQL retrieves employees assigned to the branch. 5. Frontend displays permitted employee information. |
| Alternative Flow | Unauthorized user receives an access-denied response. |
| Expected Outcome | Correct employee records are shown to permitted users. |
| Related Tests | TC-29, TC-30 |
| Evidence | Branch–Employee JOIN, authorization result, API response |

---

## UC-FR10 — Record Parcel Payments

| Field | Description |
|---|---|
| Use Case ID | UC-FR10 |
| Related FR | FR-10 |
| Related BR | BR-03 (Indirect) |
| Actor | Counter Staff / Finance Staff |
| Preconditions | Valid order exists and actor has payment-recording permission. |
| Main Flow | 1. Select order. 2. Enter payment details. 3. Submit payment request. 4. Backend validates input and permission. 5. PostgreSQL inserts payment record. 6. Frontend displays stored payment information. |
| Alternative Flow | Negative amount, invalid payment method, or nonexistent order is rejected. |
| Expected Outcome | Valid payments are stored and associated with the correct order. |
| Related Tests | TC-31, TC-32 |
| Evidence | Request/response, payment record, order–payment relationship, constraint result |

---

# 6. Playground Execution & Evidence

Every FR must provide:

1. Functional Requirement details
2. Related Business Rules
3. Use Case information
4. Test Case selection
5. Test input or prepared scenario
6. Actual Frontend → Backend → PostgreSQL execution
7. Request and response evidence
8. Actual database result or error
9. Expected versus actual comparison
10. Test verdict and repeatability support

## Standard Test Result Format

| Field | Description |
|---|---|
| Execution ID | Unique test execution reference |
| Test Case ID | Executed test |
| FR ID | Related Functional Requirement |
| Timestamp | Execution date and time |
| HTTP Method | GET, POST, PUT, PATCH, etc. |
| Endpoint | Actual API endpoint |
| Input | Request parameters/body |
| Expected Result | Defined before execution |
| Actual Result | Captured from real execution |
| Database Evidence | Query result, changed row, constraint error, or permission result |
| Operation Result | ALLOWED / DENIED / SUCCEEDED / REJECTED |
| Test Verdict | PASS / FAIL / ERROR / NOT RUN |

**Important:** A correctly denied request can produce a PASS verdict when denial is expected.

---

# 7. Testing Safety & Limitations

- Use prepared demonstration records.
- Avoid modifying unrelated application data.
- Reset or roll back state-changing tests when appropriate.
- Do not expose database passwords or sensitive customer information.
- Do not substitute simulated output for real integration evidence.
- Use actual authenticated or securely established identities for authorization tests.
- Verify database changes with read-back queries when relevant.
- Preserve original test IDs to maintain traceability.
- Keep existing PGlite results separate from new local PostgreSQL results.

---

# 8. Implementation Status

| Component | Status |
|---|---|
| Functional Requirements FR-01 to FR-10 | Defined |
| Business Rules BR-01 to BR-17 | Defined |
| Existing Database Tests TC-01 to TC-12 | Documented; historical PGlite results available |
| Supplementary Test TC-02A | Documented; historical PGlite result available |
| Additional Tests TC-13 to TC-32 | Proposed / Not Yet Tested |
| Use Cases UC-FR01 to UC-FR10 | Proposed / Not Yet Verified |
| Live API Integration | Pending verification |
| PostgreSQL Evidence Integration | Pending verification |
| Playground Test Execution | Pending implementation and validation |

---

# 9. Development Reference

This document will serve as the Test Case and Use Case baseline for developing the LAAM Express Database Playground.

The actual implementation must be checked against the existing database schema, backend APIs, functions, triggers, access controls, and queries before any test is marked as implemented or passed.

**Document Version: 1.1**
