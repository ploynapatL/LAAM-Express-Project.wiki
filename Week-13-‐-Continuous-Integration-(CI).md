
# Section E: Continuous Integration

**Project:** LAAM Express  
**Course:** CBE205 — Software Engineering  
**Scope:** Sprint 1 — US01 (Parcel Tracking)  
**Branch:** `test-automatedTestingW13`  
**CI Platform:** GitHub Actions  
**Workflow:** `.github/workflows/quality.yml`  
**Status:** Completed — Verified on GitHub Actions

---

## 1. Objective

The objective of this activity is to implement Continuous Integration (CI) for the LAAM Express backend using GitHub Actions.

The workflow automatically checks code quality and executes automated tests whenever changes are pushed or a pull request is created.

This activity also demonstrates how CI can detect a deliberately introduced code defect, report a failed workflow, and verify that the quality checks pass again after correction.

## 2. Existing and New GitHub Workflows

Before this activity, LAAM Express already had a GitHub Actions workflow named `static.yml`, which was used to deploy the frontend website to GitHub Pages.

For Section E, a separate workflow named `quality.yml` was created.

| Workflow | Purpose | Main Function |
|---|---|---|
| `static.yml` | Frontend Deployment | Deploy static frontend content to GitHub Pages |
| `quality.yml` | Backend Quality Verification | Run ESLint and automated tests |

The existing deployment workflow was preserved without modification.

## 3. CI Workflow Implementation

### 3.1 Workflow Location

The new workflow was added at:

```text
.github/workflows/quality.yml
```

### 3.2 Workflow Configuration

```yaml
name: Backend Quality Checks

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  checks:
    name: Lint and Test
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: server

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: npm
          cache-dependency-path: server/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run automated tests
        run: npm test
```

### 3.3 Workflow Explanation

| Component | Purpose |
|---|---|
| `push` | Automatically triggers the workflow when code is pushed. |
| `pull_request` | Automatically triggers the workflow when a pull request event occurs. |
| `ubuntu-latest` | Provides the GitHub-hosted runner environment. |
| `actions/checkout@v4` | Retrieves repository source code. |
| `actions/setup-node@v4` | Configures the Node.js environment. |
| `working-directory: server` | Executes npm commands inside the backend directory. |
| `npm ci` | Installs dependencies based on the committed lockfile. |
| `npm run lint` | Performs static code analysis using ESLint. |
| `npm test` | Runs automated tests using Node.js's built-in test runner. |

## 4. Initial Successful CI Execution

After creating `quality.yml`, the file was committed and pushed to the testing branch.

GitHub Actions automatically triggered the first workflow execution.

### Run #1 — Initial Verification

| Field | Result |
|---|---|
| Workflow | Backend Quality Checks |
| Run Number | #1 |
| Trigger | Push |
| Branch | `test-automatedTestingW13` |
| Commit | `c1b5341` |
| Status | PASS |
| Duration | 14 seconds |

The workflow completed successfully, demonstrating that GitHub Actions could install dependencies and execute the configured backend quality checks.

**Evidence:**

[GitHub Actions Run #1 — Initial Success](https://github.com/ploynapatL/LAAM-Express-Project/actions/runs/43486871201)

[Insert Screenshot E1 — Initial Successful Workflow]

## 5. Deliberately Introduced CI Failure

### 5.1 Purpose

To demonstrate that CI can detect code quality problems, a temporary lint error was deliberately introduced into `server/app.js`.

The error was created only for the Week 13 assignment and was not part of the intended production implementation.

### 5.2 Deliberate Code Defect

The following statement was temporarily added:

```javascript
const week13LintDemo = undefinedVariableForCITest;
```

The variable `undefinedVariableForCITest` was not defined anywhere in the application.

This violates ESLint's `no-undef` rule.

### 5.3 Local Verification

The command below was executed:

```bash
npm run lint
```

ESLint reported:

```text
warning  'week13LintDemo' is assigned a value but never used
error    'undefinedVariableForCITest' is not defined

2 problems (1 error, 1 warning)
```

This confirmed that the deliberately introduced defect could be detected by static analysis.

### 5.4 Failed GitHub Actions Execution

The modified code was committed and pushed to the testing branch.

GitHub Actions automatically started another workflow.

### Run #2 — Deliberate Failure

| Field | Result |
|---|---|
| Workflow | Backend Quality Checks |
| Run Number | #2 |
| Trigger | Push |
| Branch | `test-automatedTestingW13` |
| Commit | `db4830a` |
| Status | FAIL |
| Duration | 27 seconds |
| Failure Location | `server/app.js`, line 6 |
| Error | Undefined variable (`no-undef`) |
| Process Exit Code | 1 |

The `Run ESLint` step failed after identifying the undefined variable.

Because the workflow stopped at the failed lint step, the automated test step did not execute in this run.

This demonstrates that GitHub Actions can detect code quality violations and prevent the quality pipeline from completing successfully.

**Evidence:**

[GitHub Actions Run #2 — Deliberate Failure](https://github.com/ploynapatL/LAAM-Express-Project/actions/runs/43487954040)

[Insert Screenshot E2 — Failed Workflow]

[Insert Screenshot E3 — ESLint Error Details]

## 6. Code Correction and Successful Rerun

### 6.1 Correction

After recording the failed workflow, the temporary lint-error statement was removed from `server/app.js`.

The intended application logic and previous refactoring improvements were preserved.

### 6.2 Local Verification

The following commands were executed:

```bash
npm test
npm run lint
```

Results:

| Quality Check | Result |
|---|---|
| Automated tests | 6 passed, 0 failed |
| ESLint | 0 errors, 0 warnings |
| Overall local verification | PASS |

### 6.3 Successful GitHub Actions Rerun

The correction was committed and pushed to the same branch.

GitHub Actions automatically executed the workflow again.

### Run #3 — Successful Correction

| Field | Result |
|---|---|
| Workflow | Backend Quality Checks |
| Run Number | #3 |
| Trigger | Push |
| Branch | `test-automatedTestingW13` |
| Commit | `be413a1` |
| Status | PASS |
| Duration | 18 seconds |

The workflow completed successfully after the deliberate error was removed.

**Evidence:**

[GitHub Actions Run #3 — Successful Correction](https://github.com/ploynapatL/LAAM-Express-Project/actions/runs/43488324528)

[Insert Screenshot E4 — Final Successful Workflow]

## 7. CI Execution Summary

| Run | Description | Result | Duration |
|---|---|---|---|
| #1 | Initial workflow verification | PASS | 14 seconds |
| #2 | Deliberately introduced lint error | FAIL | 27 seconds |
| #3 | Corrected code and rerun | PASS | 18 seconds |

The results demonstrate that the quality workflow can automatically detect a lint error and return to a passing state after correction.

## 8. Why a Green Pipeline Is a Quality Gate but Not Deployment Approval

A green CI pipeline indicates that the application passed the automated checks configured in the workflow.

For LAAM Express, the quality workflow runs ESLint and the existing Sprint 1 automated tests.

These checks help detect coding errors and regressions before code changes are merged or released.

However, a green pipeline does not guarantee that the entire application is ready for production deployment.

Some risks may remain outside the current automated test coverage, including:

- Database concurrency and transaction consistency.
- Incomplete or untested Sprint 2 functionality.
- Authentication and authorization mechanisms.
- Performance and scalability under real workloads.
- Security vulnerabilities not detected by existing tests.
- User acceptance and operational readiness.

Therefore, CI acts as a **quality gate** by checking defined technical standards, but deployment approval requires additional review of system requirements, test evidence, unresolved risks, and release readiness.

A successful workflow should support the release decision rather than replace professional judgment.

## 9. Additional Observations

The workflow produced warnings concerning GitHub Actions' Node.js runtime deprecation and the future migration of the `ubuntu-latest` runner image.

These warnings did not cause the demonstrated workflow failure.

The deliberately introduced undefined variable was the confirmed reason for Run #2 failing.

The workflow was verified using `push` events. The `pull_request` trigger is configured but was not separately demonstrated during this activity.

## 10. Conclusion

Continuous Integration was successfully configured for the LAAM Express backend using GitHub Actions.

The new `quality.yml` workflow automatically executes ESLint and automated tests when code is pushed or a pull request event occurs.

Three workflow runs demonstrated the CI process:

1. An initial successful quality check.
2. A deliberately introduced lint failure detected by GitHub Actions.
3. A successful rerun after correcting the error.

These results confirm that the configured quality workflow can detect code quality issues and verify corrections automatically.

However, CI success alone does not guarantee production readiness. Additional testing, risk assessment, and release approval remain necessary.

---

## Evidence Checklist

- [x] Screenshot E1 — Initial Successful Workflow (#1)
<img width="1920" height="1080" alt="Screenshot 2026-11-14 014927" src="https://github.com/user-attachments/assets/8b728eab-de81-4c56-8978-62ebc570b245" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 015442" src="https://github.com/user-attachments/assets/6a4ddbe7-04c6-4d35-a093-976926e27cfd" />


- [x] Screenshot E2 — Failed Workflow (#2)
<img width="1920" height="1080" alt="Screenshot 2026-11-14 015858" src="https://github.com/user-attachments/assets/27676307-bfc7-4f7d-8d01-1cc22bd3976a" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 020003" src="https://github.com/user-attachments/assets/4078dbf5-2812-4814-b246-d91bfc84feac" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 020043" src="https://github.com/user-attachments/assets/814d47b4-de59-4bf0-a4e0-c6dd33773415" />

- [x] Screenshot E3 — ESLint Error Details
<img width="1920" height="1080" alt="Screenshot 2026-11-14 020054" src="https://github.com/user-attachments/assets/7aee4931-0fd1-4a88-b7e1-5a1077208419" />

- [x] Screenshot E4 — Final Successful Workflow (#3)
<img width="1920" height="1080" alt="Screenshot 2026-11-14 021036" src="https://github.com/user-attachments/assets/de443eee-51ff-4c14-86c7-ab41d1dadddc" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 021046" src="https://github.com/user-attachments/assets/1a2cdd98-ac36-4bfc-9101-ba653577870a" />
<img width="1920" height="1080" alt="Screenshot 2026-11-14 021053" src="https://github.com/user-attachments/assets/9131f899-eab7-4a2a-94b3-a7dfa1ac004a" />

- [x] Link to `quality.yml`
- [x] Link to GitHub Actions Run #1
- [x] Link to GitHub Actions Run #2
- [x] Link to GitHub Actions Run #3
