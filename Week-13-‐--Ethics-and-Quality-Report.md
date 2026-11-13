
# Section F: Ethics and Quality Report

**Project:** LAAM Express  
**Course:** CBE205 — Software Engineering  
**Scope:** Sprint 1–2 (US01–US03)  
**Assessment:** Pre-Release Quality and Risk Evaluation  
**Responsible Owner:** LAAM Express Development Team  
**Status:** Quality Assessment Completed — Release Decision Proposed

---

## 1. Objective

The objective of this report is to evaluate software quality, identify unresolved risks, and make a responsible release decision based on available testing evidence.

The assessment considers a hypothetical race condition discovered one day before release, where multiple riders may be assigned to the same pickup task.

## 2. Ethical Scenario and Release Decision

### Scenario: Concurrent Pickup Assignment Conflict

One day before the planned release, the development team discovers a potential race condition in the pickup assignment process.

Two simultaneous assignment requests could result in conflicting assignments for the same pickup task.

This could cause:
- Multiple riders traveling to the same pickup location.
- Customer confusion and conflicting pickup information.
- Wasted transportation resources.
- Inconsistent assignment records.

### Release Decision: DEFER

The team should defer the release of the affected functionality until the race condition is mitigated and verified.

Releasing software with a known reliability risk could negatively affect customers, riders, and business operations.

The team should prioritize system reliability, data consistency, and user trust over meeting the original deadline.

**Note:** This is a hypothetical release scenario based on Section C. The race condition has not been confirmed in the current Sprint 2 implementation.

## 3. Tested Requirements and Results

The following results are based on Sprint 1 automated testing and Continuous Integration activities.

| Tested Area | Test Result | Status |
|---|---|---|
| Parcel tracking and valid tracking numbers | Existing parcel requests returned expected tracking data | PASS |
| Tracking information and history processing | Existing automated assertions passed | PASS |
| Invalid tracking-number handling | Negative and maximum-length boundary checks passed | PASS |
| API error handling | Repository failures returned safe error responses | PASS |
| Selected API security controls | Rate limiting, CORS, and public-field filtering checks passed | PASS |
| Static code analysis | ESLint reported 0 errors and 0 warnings | PASS |
| Continuous Integration | Initial pass, deliberate failure, and successful correction demonstrated | PASS |
| Sprint 2 — US02 and US03 | Features remain under development | NOT FULLY TESTED |

**Automated Testing Summary:**
- Total automated test blocks: 6
- Passed: 6
- Failed: 0
- Testing framework: Node.js Built-in Test Runner
- CI platform: GitHub Actions

## 4. Unresolved Risks

| Identified Risk | Potential Impact | Proposed Mitigation |
|---|---|---|
| Concurrent pickup assignment | Two riders assigned to the same task | Atomic conditional database operation and unique constraint |
| Database unavailability | Assignment operation cannot be confirmed | Timeout, safe error response, and logging |
| Duplicate assignment requests | Repeated assignments or side effects | Idempotency mechanism and safe retry |
| Incomplete Sprint 2 testing | Undetected functional or access-control problems | Additional automated and integration testing |

These risks cannot be considered resolved solely because the existing CI pipeline passes.

## 5. Stakeholders and Required Evidence

### Stakeholders to Inform

- **Development Team:** Investigate and resolve the identified problem.
- **Team Lead / Project Coordinator:** Coordinate risk assessment, mitigation, and release planning.
- **Project Supervisor / Client Representative:** Review the risk and approve the release decision.
- **Relevant Operations Staff:** Understand possible effects on pickup assignments and delivery operations.

### Evidence Required Before Release

- Reproducible concurrency test results.
- Verification of atomic database operations and unique constraints.
- Successful automated regression and integration tests.
- Updated risk assessment and defect-resolution record.
- Confirmation that the affected requirements and acceptance criteria are satisfied.

## 6. Recommendation and Responsibility

**Recommendation:** Defer the affected functionality until concurrency safeguards are implemented and verified.

Unaffected functionality may be considered for a separate release if it can be safely isolated and approved.

**Responsible Owner:** LAAM Express Development Team.

**Technical Responsibility:** Backend and database developers implement and verify the necessary safeguards.

**Release Responsibility:** The team lead coordinates the final review with the project supervisor or client representative.

## 7. Conclusion

LAAM Express Sprint 1 Parcel Tracking has supporting automated testing and CI evidence, with six passing automated tests and successful ESLint checks.

However, these results do not guarantee that the entire system is ready for production, especially while Sprint 2 functionality remains under development.

The hypothetical concurrent pickup assignment risk demonstrates the importance of responsible release decisions.

The team should defer the affected release until the risk is mitigated, verified, and reviewed by the appropriate stakeholders.

**Final Release Recommendation: DEFER AFFECTED RELEASE — Pending mitigation, testing, and approval.**
