
# Week 13 — Section B: Test Design and Automation

**Project:** LAAM Express  
**Course:** CBE205 — Software Engineering  
**Scope:** Sprint 1 — US01 (Parcel Tracking)  
**Branch:** `test-automatedTestingW13`  
**Testing Framework:** Node.js Built-in Test Runner  
**Static Analysis Tool:** ESLint  
**Test File:** `server/test/tracking.test.js`  
**Status:** Automated Testing Completed

---

## 1. Objective

The objective of this activity is to verify the functionality and reliability of the LAAM Express Parcel Tracking feature through automated testing.

The tests evaluate valid tracking requests, invalid inputs, boundary conditions, tracking history, error handling, and selected security-related behaviors.

The activity also demonstrates how automated testing can detect a deliberately introduced software defect and verify that the expected behavior is restored after correction.

## 2. Testing Environment

| Component | Description |
|---|---|
| Application | LAAM Express |
| Feature | US01 — Parcel Tracking |
| Backend | Node.js with Express.js |
| Testing Framework | Node.js Built-in Test Runner (`node:test`) |
| Assertions | `node:assert/strict` |
| Static Analysis | ESLint |
| Test File | `server/test/tracking.test.js` |
| Application File | `server/app.js` |
| Data Source | Demo parcel repository / injected mock repository |
| Git Branch | `test-automatedTestingW13` |

The tests create temporary Express server instances using the `createApp()` function.

This allows the tracking API to be tested without manually starting the backend server or requiring a live PostgreSQL connection.

## 3. Automated Test Implementation

Six automated test blocks were already implemented in the Sprint 1 backend.

The existing tests cover the following functionality:

| Automated Test | Test Description | Expected Result |
|---|---|---|
| AT01 | Verify existing tracking numbers and the public API contract | Existing parcels return HTTP 200 and valid tracking data. |
| AT02 | Verify tracking-number normalization and invalid input handling | Valid normalized inputs succeed, nonexistent numbers return HTTP 404, and malformed inputs return HTTP 400. |
| AT03 | Verify tracking history processing and sensitive data exclusion | Latest parcel status and location are derived correctly, and private fields are excluded. |
| AT04 | Verify request rate limiting | Requests exceeding the configured limit return HTTP 429 and retry instructions. |
| AT05 | Verify repository error handling | Repository errors return a safe HTTP 500 JSON response without exposing internal information. |
| AT06 | Verify CORS, read-only tracking, health, and starter API endpoints | API access restrictions, health responses, and starter endpoints behave as expected. |

### Relationship to Section A Test Cases

The automated tests provide coverage for several test cases identified in the Section A traceability matrix.

| Section A Test Case | Requirement | Implementation Coverage |
|---|---|---|
| TC01 — Existing Tracking Number | REQ01 | Covered by AT01 |
| TC02 — Current Parcel Information | REQ02 | Covered by AT01 and AT03 |
| TC03 — Chronological Tracking History | REQ03 | Partially covered by AT03 |
| TC04 — Nonexistent Tracking Number | REQ04 | Covered by AT02 |
| TC05 — Empty Tracking Number | REQ05 | Not explicitly covered |
| TC06 — Tracking Number Exceeding Maximum Length | REQ05 | Covered by AT02 |

AT03 verifies that the latest history event determines the current parcel state. However, an additional assertion checking the chronological order of every returned history record would provide stronger coverage for TC03.

TC05 has not yet been implemented as a dedicated automated test.

The existing automated suite also includes additional reliability and security checks beyond the six Section A test cases.

## 4. Initial Automated Test Execution

The existing test suite was executed using:

```bash
cd server
npm test
```

### Initial Results

| Measurement | Result |
|---|---|
| Total automated tests | 6 |
| Passed | 6 |
| Failed | 0 |
| Skipped | 0 |
| Execution duration | 312.8197 ms |
| Overall result | PASS |

All six automated test blocks passed during the initial execution.

The test suite also deliberately simulated a repository exception (`DB unavailable`) to verify safe error handling. This message was expected and did not indicate a test failure.

**Evidence:**  
[Insert Screenshot B1 — Initial Automated Test Results]

## 5. Simulated Regression and Failed Test

### 5.1 Purpose

A controlled regression was introduced to demonstrate that the automated tests could detect incorrect boundary validation.

The selected scenario corresponds to:

**TC06 — Reject a tracking number exceeding the maximum allowed length.**

### 5.2 Original Implementation

The tracking API validates tracking numbers using a regular expression in `server/app.js`.

Original validation:

```javascript
if (!/^[A-Z0-9-]{4,64}$/.test(trackingNumber))
```

This restricts tracking numbers to 4–64 characters containing letters, numbers, or hyphens.

### 5.3 Deliberately Introduced Defect

For demonstration purposes, the maximum accepted length was temporarily changed from 64 to 65 characters.

Modified validation:

```javascript
if (!/^[A-Z0-9-]{4,65}$/.test(trackingNumber))
```

This change incorrectly allows a 65-character tracking number to pass input validation.

### 5.4 Failed Test Execution

The test suite was executed again using:

```bash
npm test
```

The existing boundary test submitted:

```javascript
'A'.repeat(65)
```

The test expected the API to reject this input with HTTP 400.

However, the modified validation accepted the format and proceeded to the repository lookup. Since the tracking number was not found, the API returned HTTP 404.

### Failed Test Result

| Field | Result |
|---|---|
| Related Test Case | TC06 |
| Test Type | Boundary / Negative |
| Input | 65-character tracking number |
| Expected Result | HTTP 400 Bad Request |
| Actual Result | HTTP 404 Not Found |
| Test Status | FAIL |
| Cause | Maximum accepted tracking-number length incorrectly increased to 65 |

The automated test reported:

```text
AssertionError [ERR_ASSERTION]:
Expected values to be strictly equal:

404 !== 400

actual: 404
expected: 400
```

### Execution Summary

| Measurement | Result |
|---|---|
| Total automated tests | 6 |
| Passed | 5 |
| Failed | 1 |
| Overall result | FAIL |

**Evidence:**  
[Insert Screenshot B2 — Failed Automated Test]

**Note:** This defect was deliberately introduced for testing purposes. It was not a pre-existing defect discovered in the original Sprint 1 implementation.

## 6. Code Correction and Successful Rerun

### 6.1 Code Correction

The tracking-number validation was restored to its original maximum length of 64 characters.

Corrected code:

```javascript
if (!/^[A-Z0-9-]{4,64}$/.test(trackingNumber))
```

This ensures that tracking numbers exceeding 64 characters are rejected before the repository lookup occurs.

### 6.2 Final Test Execution

After restoring the correct validation, the automated test suite was executed again:

```bash
npm test
```

### Final Results

| Measurement | Result |
|---|---|
| Total automated tests | 6 |
| Passed | 6 |
| Failed | 0 |
| Skipped | 0 |
| Execution duration | 249.4386 ms |
| Overall result | PASS |

All six automated tests passed after the correction.

**Evidence:**  
[Insert Screenshot B3 — Successful Automated Test Rerun]

### 6.3 Verification Summary

| Stage | Test Result | Description |
|---|---|---|
| Initial execution | PASS | All six tests passed with the original implementation. |
| Simulated regression | FAIL | One boundary test detected the incorrect maximum length. |
| Code correction | — | The original 64-character validation limit was restored. |
| Final execution | PASS | All six tests passed after correction. |

This demonstrates the value of regression testing: automated tests can detect unintended changes in existing functionality.

## 7. ESLint Configuration and Static Analysis

### 7.1 Purpose

ESLint was introduced to perform static code analysis and detect potential JavaScript problems without executing the application.

The following development dependency was installed:

```bash
npm install --save-dev eslint
```

A lint script was added to `server/package.json`:

```json
"lint": "eslint ."
```

A configuration file was created:

```text
server/eslint.config.mjs
```

### 7.2 Initial ESLint Findings

The initial ESLint execution reported:

| File | Finding | Severity |
|---|---|---|
| `server/app.js` | `_next` parameter defined but unused | Warning |
| `server/repositories/tracking-repository.js` | `structuredClone` not recognized as a configured global | Error |

The `structuredClone` issue was resolved by adding the built-in function to the ESLint globals configuration.

The `_next` warning was addressed by configuring ESLint to ignore intentionally unused function parameters beginning with an underscore.

These changes improved the lint configuration without modifying the application's functional behavior.

### 7.3 Final ESLint Execution

The following command was executed:

```bash
npm run lint
```

Final result:

| Measurement | Result |
|---|---|
| Errors | 0 |
| Warnings | 0 |
| Overall result | PASS |

**Evidence:**  
[Insert Screenshot B4 — Successful ESLint Execution]

## 8. Why Code Coverage Alone Is Insufficient

Code coverage measures how much of the source code is executed during automated testing, but it does not guarantee that the program behaves correctly.

A test suite may achieve high code coverage while still missing important edge cases, incorrect outputs, security issues, or concurrency-related problems.

For example, the tracking API might execute its validation code during testing without checking whether a 65-character tracking number is correctly rejected.

Therefore, code coverage should be considered together with meaningful assertions, boundary testing, negative testing, and realistic test scenarios.

## 9. Git Version Control

ESLint configuration changes were committed to the dedicated testing branch.

| Field | Information |
|---|---|
| Branch | `test-automatedTestingW13` |
| Commit | `b59253e` |
| Commit Message | `chore: configure ESLint for Week 13 quality checks` |
| Files Changed | `server/package.json`, `server/package-lock.json`, `server/eslint.config.mjs` |

The simulated regression was temporary. The original tracking validation was restored after the demonstration.

The final Git status confirmed no remaining modifications to tracked application files.

## 10. Conclusion

The Sprint 1 Parcel Tracking backend was verified using six existing automated tests implemented with Node.js's built-in test runner.

All six tests passed during baseline execution.

A deliberately introduced tracking-number boundary defect caused one automated test to fail. After restoring the correct validation, all six tests passed again.

ESLint was also configured and executed successfully, reporting zero errors and zero warnings.

These activities demonstrate automated testing, boundary validation, regression detection, static analysis, and evidence-based verification of the Sprint 1 tracking functionality.

## Evidence Checklist

- [ ] Screenshot B1 — Initial automated test results (6/6 passed)
<img width="1508" height="970" alt="Screenshot 2026-11-13 235123" src="https://github.com/user-attachments/assets/82043e2d-547c-4f08-9bf9-14c5f1659b3c" />

- [ ] Screenshot B2 — Simulated regression test failure (5/6 passed)
<img width="1508" height="970" alt="Screenshot 2026-11-14 002527" src="https://github.com/user-attachments/assets/69dd4cd3-8c4b-4add-93d8-236ea6475d84" />

- [ ] Screenshot B3 — Successful rerun (6/6 passed)
<img width="1508" height="970" alt="Screenshot 2026-11-14 002724" src="https://github.com/user-attachments/assets/3c082aa4-18c6-4e4f-ae42-cbdf46b253cc" />

- [ ] Screenshot B4 — Successful ESLint execution
<img width="1508" height="970" alt="Screenshot 2026-11-14 000813" src="https://github.com/user-attachments/assets/90cd16c1-698d-496b-804a-a69eedcbcc5c" />

- [x] Link to `server/test/tracking.test.js`
- [x] Link to ESLint configuration commit
