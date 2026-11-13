
#  Section D: Maintainability and Refactoring

**Project:** LAAM Express  
**Course:** CBE205 — Software Engineering  
**Scope:** Sprint 1 — US01 (Parcel Tracking)  
**Branch:** `test-automatedTestingW13`  
**Source File:** `server/app.js`  
**Refactoring Commit:** `84c4ab0`  
**Status:** Completed — Locally Verified

---

## 1. Objective

The objective of this activity is to improve the maintainability and readability of the LAAM Express Parcel Tracking backend without changing its intended behavior.

Generative AI was used to review the existing source code and identify two code smells:

1. Long Method / Multiple Responsibilities
2. Magic Numbers

The identified code smells were addressed through refactoring techniques, followed by automated testing and static code analysis to verify that existing functionality remained consistent.

## 2. Code Smell Identification

| ID | Code Smell | Location | Identified Problem | Refactoring Technique |
|---|---|---|---|---|
| CS01 | Long Method / Multiple Responsibilities | `server/app.js` — `createApp()` | Tracking history processing and response formatting were mixed with the Express route logic. | Extract Function |
| CS02 | Magic Numbers | `server/app.js` — Rate-limiting logic | Numeric literals were used without descriptive names, reducing configuration readability. | Replace Magic Number with Named Constant |

Both code smells mainly affected maintainability rather than directly causing incorrect application behavior.

## 3. Refactoring #1 — Long Method / Multiple Responsibilities

### 3.1 Original Problem

The `createApp()` function was responsible for several operations, including application setup, routing, rate limiting, tracking validation, repository access, and response formatting.

In particular, the parcel tracking route contained logic for:

- Selecting public tracking fields.
- Sorting tracking history.
- Deriving the latest parcel status and location.
- Constructing the JSON response.

Combining these responsibilities made the route handler longer and more difficult to maintain.

### 3.2 Before Refactoring

The tracking route directly processed the history and constructed the response.

```javascript
const history = (
  Array.isArray(parcel.history) ? parcel.history : []
)
  .map(event => ({
    status: event.status,
    location: event.location ?? null,
    timestamp: event.timestamp ?? null
  }))
  .sort(
    (a, b) =>
      (Date.parse(b.timestamp) || 0) -
      (Date.parse(a.timestamp) || 0)
  );

const latest = history[0];

res.json({
  trackingNumber: parcel.trackingNumber,
  currentStatus: latest?.status ?? parcel.currentStatus,
  latestLocation: latest?.location ?? parcel.latestLocation ?? null,
  updatedAt: latest?.timestamp ?? parcel.updatedAt ?? null,
  serviceType: parcel.serviceType ?? null,
  origin: parcel.origin ?? null,
  destination: parcel.destination ?? null,
  history
});
```

### 3.3 Refactoring Applied

**Technique:** Extract Function

A separate function named `formatTrackingResponse(parcel)` was created to handle tracking history processing and public API response formatting.

```javascript
function formatTrackingResponse(parcel) {
  // Include only public tracking history fields.
  const history = (
    Array.isArray(parcel.history) ? parcel.history : []
  )
    .map(event => ({
      status: event.status,
      location: event.location ?? null,
      timestamp: event.timestamp ?? null
    }))
    .sort(
      (a, b) =>
        (Date.parse(b.timestamp) || 0) -
        (Date.parse(a.timestamp) || 0)
    );

  const latest = history[0];

  return {
    trackingNumber: parcel.trackingNumber,
    currentStatus: latest?.status ?? parcel.currentStatus,
    latestLocation: latest?.location ?? parcel.latestLocation ?? null,
    updatedAt: latest?.timestamp ?? parcel.updatedAt ?? null,
    serviceType: parcel.serviceType ?? null,
    origin: parcel.origin ?? null,
    destination: parcel.destination ?? null,
    history
  };
}
```

The original response formatting block was replaced with:

```javascript
res.json(formatTrackingResponse(parcel));
```

### 3.4 Improvement

| Before | After |
|---|---|
| Response formatting mixed with HTTP route handling | Response formatting isolated in a dedicated function |
| Longer and more complex route handler | Shorter and easier-to-read handler |
| Processing logic harder to locate | Formatting logic centralized |
| Multiple responsibilities combined | Improved separation of concerns |

The change improved code organization while preserving the existing response structure and intended behavior.

## 4. Refactoring #2 — Magic Numbers

### 4.1 Original Problem

Several numeric literals were used directly in the rate-limiting logic.

These values controlled the number of permitted requests, the rate-limit time window, and the maximum number of tracked IP addresses.

Without descriptive names, the purpose of these values was less obvious to developers.

### 4.2 Before Refactoring

```javascript
function createApp({
  repository = createDemoRepository(),
  rateLimit = 60,
  windowMs = 60000,
  // Other configuration...
} = {}) {
```

The request limit condition also included:

```javascript
if (
  bucket.count >= rateLimit ||
  (!requests.has(ip) && requests.size >= 10000)
) {
  // Reject excessive requests
}
```

### 4.3 Refactoring Applied

**Technique:** Replace Magic Number with Named Constant

Three descriptive constants were introduced:

```javascript
const DEFAULT_RATE_LIMIT = 60;
const RATE_LIMIT_WINDOW_MS = 60_000;
const MAX_TRACKED_IPS = 10_000;
```

The default parameters were updated:

```javascript
rateLimit = DEFAULT_RATE_LIMIT,
windowMs = RATE_LIMIT_WINDOW_MS,
```

The rate-limiting condition was also updated:

```javascript
if (
  bucket.count >= rateLimit ||
  (!requests.has(ip) && requests.size >= MAX_TRACKED_IPS)
) {
  // Reject excessive requests
}
```

### 4.4 Improvement

| Before | After |
|---|---|
| `60` | `DEFAULT_RATE_LIMIT` |
| `60000` | `RATE_LIMIT_WINDOW_MS` |
| `10000` | `MAX_TRACKED_IPS` |
| Numeric values require interpretation | Descriptive names explain their purposes |
| Configuration values embedded in logic | Default values organized in one location |

The refactoring improved code readability and reduced the risk of misunderstanding configuration values during future maintenance.

The original numeric values were preserved, so the intended rate-limiting behavior remained unchanged.

## 5. Automated Test Verification

### 5.1 Baseline Testing

Before refactoring, the existing Sprint 1 automated tests were executed using:

```bash
npm test
npm run lint
```

Both commands completed successfully.

This established a baseline for comparing behavior before and after the code changes.

### 5.2 Verification After Refactoring #1

After extracting `formatTrackingResponse()`, both checks were executed again.

| Check | Result |
|---|---|
| Automated tests | 6 passed, 0 failed |
| ESLint | Passed without reported errors or warnings |

The existing tests did not detect any behavioral changes following the extraction.

**Evidence:**  
[Insert Screenshot D1 — Results After Refactoring #1]

### 5.3 Verification After Refactoring #2

After replacing the numeric literals with named constants, both checks were executed again.

| Check | Result |
|---|---|
| Automated tests | 6 passed, 0 failed |
| ESLint | Passed without reported errors or warnings |
| Execution duration | 250.7776 ms |

**Evidence:**  
[Insert Screenshot D2 — Results After Refactoring #2]

### 5.4 Final Verification Summary

| Stage | Automated Tests | ESLint |
|---|---|---|
| Before refactoring | PASS | PASS |
| After Refactoring #1 | 6/6 PASS | PASS |
| After Refactoring #2 | 6/6 PASS | PASS |

These results provide evidence that the refactoring preserved the behavior covered by the existing automated tests.

## 6. How Automated Tests Protect Refactoring

Automated tests help protect refactoring by checking whether existing functionality continues to produce the expected results after internal code changes.

In LAAM Express, the automated tests verify tracking responses, input validation, tracking history, rate limiting, error handling, and selected API security behaviors.

After the response-formatting logic was extracted into a separate function, the tests confirmed that the tracking API continued returning the expected information.

Similarly, after replacing magic numbers with named constants, the rate-limiting test confirmed that the existing request-limit behavior still worked.

If a refactoring unintentionally changed an expected output or API behavior, the relevant automated test could detect the regression.

However, passing tests do not guarantee that every possible behavior remains unchanged. They provide evidence only for the scenarios and assertions covered by the test suite.

Therefore, automated tests should be combined with code review and static analysis to support safe refactoring.

## 7. Git Version Control

Both refactoring improvements were saved in a dedicated Git commit.

| Field | Information |
|---|---|
| Branch | `test-automatedTestingW13` |
| Commit | `84c4ab0` |
| Commit Message | `refactor: improve tracking response formatting and rate limit readability` |
| Modified File | `server/app.js` |
| Commit Summary | 68 insertions, 17 deletions |
| Verification | Automated tests and ESLint passed |

The changes were committed locally and are ready to be pushed to GitHub during the Continuous Integration activity in Section E.

**Evidence:**  
[Insert Screenshot D3 — Git Commit and Status]

## 8. Conclusion

Two code smells were identified in the LAAM Express Sprint 1 Parcel Tracking backend using generative AI.

The first code smell, Long Method / Multiple Responsibilities, was addressed by extracting tracking response formatting into a separate function.

The second code smell, Magic Numbers, was addressed by replacing rate-limiting numeric literals with descriptive constants.

Both refactorings improved maintainability and readability without intentionally changing application functionality.

Automated tests and ESLint were executed before and after the changes. All six automated tests passed, and ESLint reported no errors or warnings.

These results support the conclusion that the refactoring preserved the existing tested behavior while improving the structure of the backend code.

---

## Evidence Checklist

- [X] Screenshot - Before Refactoring
<img width="1508" height="970" alt="SectionD(1)" src="https://github.com/user-attachments/assets/e704f457-5eaf-4b8a-9d1a-b7f48bf3e41a" />


- [X] Screenshot D1 — Test Results After Refactoring #1
<img width="1920" height="1080" alt="Screenshot 2026-11-14 012134" src="https://github.com/user-attachments/assets/98faadad-9de3-445e-9885-1f11e9f50408" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 012231" src="https://github.com/user-attachments/assets/079f6830-ffd6-4f62-9877-df703f432ef2" />


- [X] Screenshot D2 — Test Results After Refactoring #2
<img width="1920" height="1080" alt="Screenshot 2026-11-14 013009" src="https://github.com/user-attachments/assets/b256e6d2-396f-4df7-a8d8-13bd96d9d691" />


- [X] Screenshot D3 — Git Commit and Status
<img width="1920" height="1080" alt="Screenshot 2026-11-14 013429" src="https://github.com/user-attachments/assets/2359b6e0-18b9-4a8c-8744-5d1cf7c8709b" />

- [x] Link to Refactored `server/app.js`
- [x] Link to Refactoring Commit `84c4ab0`
