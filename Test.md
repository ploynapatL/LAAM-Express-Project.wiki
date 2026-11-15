# Database Testing — LAAM Express

## 1. Test Plan

| Item | Description |
|---|---|
| Objective | Verify database structure, data integrity, business rules, and basic role permissions. |
| Target Database | PostgreSQL — laam_express_dev |
| Verification Environment | Isolated PostgreSQL 18.6 through PGlite 0.5.16 (WebAssembly). These results are not a new execution on the team's development database. |
| Test Date | 15 November 2026 |
| Test Script | database/tests.sql |
| Prerequisites | Apply schema.sql, seed.sql, and access_control.sql before testing. |
| Setup Correction | In the test copy of schema.sql, replace the invalid // comment on line 101 with --. No test blocks were changed. |
| Test Data | Fresh sample records from seed.sql, including LAAM001–LAAM003. |
| Method | Execute the complete tests.sql script, capture its output, and compare actual behavior with expected results. Perform an additional check to isolate tracking-number uniqueness. |
| Test Isolation | Run tests inside a transaction and use ROLLBACK to restore test changes. |
| Pass Criteria | The database accepts valid operations or rejects invalid operations for the expected reason. |
| Scope Limitation | These tests cover the database. They do not verify the complete UI/API workflow or application authentication. |

## 2. Test Cases

| Test ID | Related FR | Test Scenario | Test Input / Action | Expected Result |
|---|---|---|---|---|
| TC-01 | — | Verify required tables | Count the 11 named tables in the public schema. | All 11 required tables exist. |
| TC-02 | FR-01 | Reject duplicate tracking number | Insert a parcel with order_id = 3 and tracking_number = LAAM001. | Reject the insert because the tracking number already exists. The original input also duplicates order_id; see TC-02A. |
| TC-03 | — | Reject negative shipping fee | Set shipping_fee = -10 for order_id = 1. | A CHECK constraint rejects the update. |
| TC-04 | FR-06 | Reject Chilled parcel on Standard service | Set parcel_type = Chilled for LAAM001, whose order uses Standard. | A trigger rejects the update because Chilled/Frozen parcels require Express. |
| TC-05 | FR-02 (partial) | Require inspection before successful pickup | Set pickup_id = 2 to Successful while inspection_status = Pending. | A CHECK constraint rejects the update. Successful pickup requires inspection_status = Passed. |
| TC-06 | FR-05 | Require delivery proof | Set delivery_id = 1 to Delivered with a delivery date but proof_of_delivery = NULL. | A CHECK constraint rejects the update because proof is required. |
| TC-07 | FR-04 | Reject invalid status transition | Change LAAM003 directly to Delivered from its seeded status. | A trigger rejects the update with an Invalid status transition message. |
| TC-08 | FR-04 | Update status and record history | Call update_parcel_status() for LAAM003 with Picked Up, Nonthaburi Branch, and employee_id = 1. | Current status becomes Picked Up and the history count increases by exactly one. |
| TC-09 | FR-07 | Require settlement date | Set cod_id = 1 to Settled with settlement_date = NULL. | A CHECK constraint rejects the update. |
| TC-10 | FR-01, FR-03 (partial) | Verify basic role permissions | Check tracking-reader SELECT/UPDATE permissions on parcel and pickup-rider table-level SELECT permission on orders. | Tracking reader can SELECT but cannot UPDATE parcel. Pickup rider has no table-level SELECT permission on orders. |
| TC-11 | FR-09 | Reject nonexistent customer | Insert an order with customer_id = -99999 and service_type = Standard. | A foreign key rejects the insert because the customer does not exist. |
| TC-12 | FR-06 | Protect Express service for Chilled parcels | Set LAAM002 to Chilled, then change its order's service_type to Standard. | A trigger rejects the service change because Chilled/Frozen parcels require Express. |
| TC-02A | FR-01 | Verify tracking-number uniqueness separately | Within a transaction, change LAAM003's tracking_number to LAAM001, then roll back. | Reject the update specifically through parcel_tracking_number_key. |

### Test Case Notes

- FR references identify related requirements; they do not mean that an entire FR is covered.
- TC-01 checks database structure.
- TC-03 checks the business rule that shipping fees cannot be negative.
- TC-02 duplicates both order_id and tracking_number. An additional diagnostic run identified order_id as the rejected constraint.
- TC-02A independently verifies tracking-number uniqueness without changing the original test script.
- TC-05 verifies pickup inspection, not the complete pickup scheduling workflow.
- TC-09 checks settlement information completeness, not the two-business-day settlement deadline.
- TC-10 checks database privileges, not application login or assignment-based row filtering.
- TC-08 and TC-12 include valid changes. Use an outer BEGIN and ROLLBACK when running them individually.

## 3. Test Results

| Test ID | Actual Result / Evidence | Status |
|---|---|---|
| TC-01 | TEST 1 PASSED: 11 tables exist. | Pass |
| TC-02 | TEST 2 PASSED: Duplicate tracking rejected. A diagnostic run identified SQLSTATE 23505 on parcel_order_id_key, so this original case alone does not prove tracking-number uniqueness. | Limited evidence |
| TC-03 | TEST 3 PASSED: Negative fee rejected. | Pass |
| TC-04 | TEST 4 PASSED: Express rule enforced. | Pass |
| TC-05 | TEST 5 PASSED: Inspection required. | Pass |
| TC-06 | TEST 6 PASSED: Delivery proof required. | Pass |
| TC-07 | TEST 7 PASSED: Invalid transition rejected. | Pass |
| TC-08 | TEST 8 PASSED: Status and history updated. | Pass |
| TC-09 | TEST 9 PASSED: COD settlement validated. | Pass |
| TC-10 | TEST 10 PASSED: Basic role permissions verified. | Pass |
| TC-11 | TEST 11 PASSED: Invalid customer rejected. | Pass |
| TC-12 | TEST 12 PASSED: Order service protected. | Pass |
| TC-02A | Duplicate tracking update rejected with SQLSTATE 23505 on parcel_tracking_number_key. | Pass |

## 4. Test Summary

| Item | Result |
|---|---|
| Original test blocks executed | 12 |
| Original blocks printing PASSED | 12 |
| Original cases with sufficient evidence for their stated purpose | 11 |
| Original case with limited evidence | TC-02 |
| Supplementary tracking-uniqueness check | TC-02A passed |
| Data restoration | All rows in the 11 tables matched their pre-test snapshots after ROLLBACK. |
| Overall Result | The original script completed successfully. Tracking-number uniqueness was independently confirmed by TC-02A. |

