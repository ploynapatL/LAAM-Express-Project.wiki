
# Week 13 — Section C: Reliability and Fault Analysis

**Project:** LAAM Express  
**Course:** CBE205 — Software Engineering  
**Scope:** Sprint 2 — US02 (Scheduled Pickup Assignments)  
**Analysis Scenario:** Concurrent Pickup Assignment Conflict  
**Status:** Proposed Reliability Analysis

---

## 1. Objective

The objective of this analysis is to identify potential reliability risks in LAAM Express and propose appropriate solutions to prevent inconsistent data and operational failures.

The analysis focuses on a possible race condition where two pickup riders are assigned to the same pickup task.

The proposed solutions include atomic database operations, unique constraints, error handling, timeouts, logging, safe retry, and idempotency.

**Scope Note:** US02 currently focuses on allowing riders to view their scheduled pickup assignments. The assignment allocation process discussed in this report is an upstream operation used as a hypothetical reliability scenario, not a confirmed Sprint 2 implementation.

## 2. Concurrency Scenario

### Scenario: Two Riders Assigned to the Same Pickup Task

Assume LAAM Express has a pickup task, `P101`, which has not yet been assigned to a rider.

Two assignment requests occur almost simultaneously:

1. Rider A is selected for pickup task P101.
2. Rider B is also selected for pickup task P101.
3. Both requests read the task as available.
4. Both requests attempt to assign their respective rider to the task.
5. Without concurrency protection, both requests might be reported as successful.

This situation is called a **race condition**, where the final result depends on the timing of concurrent operations.

### Potential Impact

- Two riders may travel to the same pickup location.
- The customer may receive conflicting pickup information.
- Delivery resources and transportation costs may be wasted.
- Assignment records may become inconsistent.
- Customer confidence in LAAM Express may decrease.

## 3. Fault → Erroneous State → Failure

| Stage | Description |
|---|---|
| **Fault** | The assignment process checks task availability and updates the assignment without an atomic operation or sufficient concurrency protection. |
| **Erroneous State** | Two assignment requests are treated as successful, resulting in conflicting assignment records or confirmations for the same pickup task. |
| **Failure** | Two riders receive pickup confirmations and may attempt to collect the same parcel, causing operational confusion and wasted resources. |

### Explanation

The fault originates from an unsafe assignment process that allows multiple operations to act on the same resource without proper coordination.

This can create an incorrect internal state where the system treats one pickup task as assigned to multiple riders.

When the incorrect state affects riders or customers, it becomes an externally observable failure.

## 4. Proposed Database Protection

### 4.1 Atomic Conditional Allocation

To prevent simultaneous assignment conflicts, LAAM Express should use an atomic database operation.

For a PostgreSQL implementation, the assignment can be updated only if the pickup task is still available.

**Illustrative SQL:**

```sql
UPDATE pickup_tasks
SET assigned_rider_id = $1,
    status = 'Assigned'
WHERE task_id = $2
  AND status = 'Available'
  AND assigned_rider_id IS NULL
RETURNING task_id, assigned_rider_id;
```

**Explanation:**

- `$1` represents the rider ID.
- `$2` represents the pickup task ID.
- The task can be assigned only if its status is `Available`.
- The task must not already have an assigned rider.
- The database performs the conditional update atomically.

If two requests attempt to assign the same task, only one can successfully change the available task to assigned.

If the second request finds that the task is no longer available, it must not overwrite the existing assignment.

The application should verify the number of rows updated:

- **1 row:** Assignment was successful.
- **0 rows:** The task was not available, did not exist, or failed the assignment conditions.

The application should distinguish these outcomes before generating its response.

### 4.2 Unique Constraint

If pickup assignments are stored in a separate assignment table, LAAM Express should enforce a database-level constraint to prevent multiple active assignments for the same pickup task.

**Illustrative PostgreSQL SQL:**

```sql
CREATE UNIQUE INDEX unique_active_pickup_assignment
ON pickup_assignments (task_id)
WHERE status = 'Active';
```

This prevents two active assignment records from referencing the same pickup task.

Historical completed or cancelled assignments may still be preserved, depending on the final database design.

**Note:** The table names, columns, and statuses above are proposed examples. They must be adapted to the actual PostgreSQL schema before implementation.

### 4.3 Expected Conflict Response

If the assignment is already taken, the system should reject the conflicting request.

Example:

```json
{
  "error": "Pickup task is no longer available"
}
```

A suitable HTTP response is:

`409 Conflict`

This informs the requester that the task's current state conflicts with the attempted assignment.

## 5. Database Unavailability and Fault Recovery

Database failures must be handled safely to prevent incorrect assignments or misleading confirmations.

| Area | Proposed Handling |
|---|---|
| **Meaningful Error Response** | Return HTTP 503 Service Unavailable when the database cannot process the request. |
| **Timeout** | Apply connection and query timeouts to prevent requests from waiting indefinitely. |
| **Logging** | Record the error type, timestamp, request ID, and pickup task ID for troubleshooting. |
| **Safe Retry** | Retry only when the operation can be repeated safely, after checking the assignment result when possible. |
| **Idempotency** | Prevent repeated requests from creating duplicate assignments or duplicate side effects. |

### 5.1 Meaningful Error Response

When the database is unavailable, the application should avoid confirming a successful assignment.

Example:

```json
{
  "error": "Pickup assignment service is temporarily unavailable. Please try again later."
}
```

HTTP Status: `503 Service Unavailable`

The application should not expose database credentials, internal SQL statements, or sensitive customer information.

If the outcome of a database write is uncertain, the system should report that the assignment could not be confirmed rather than claiming it failed or succeeded.

### 5.2 Timeout

The system should configure appropriate connection and query timeouts.

If the database does not respond within the configured limit, the application should stop waiting and return a controlled error response.

Timeout values should be selected based on operational requirements and testing results.

### 5.3 Logging

The system should record information necessary to investigate failures.

Suggested log fields:

- Request ID
- Pickup task ID
- Timestamp
- Error category
- Operation outcome, if known

Sensitive customer contact information and database credentials should not appear in application logs.

## 6. Retry vs. Idempotency

**Retry** means attempting an operation again after a failure or timeout.

**Idempotency** means repeating the same logical operation does not create additional unintended effects.

### Example

1. Rider A's assignment request is submitted.
2. The database successfully assigns task P101 to Rider A.
3. The network connection fails before the application receives confirmation.
4. Rider A's request is submitted again.
5. The system recognizes that the task is already assigned to Rider A and avoids creating a duplicate assignment.

### Proposed Approach

LAAM Express can use a request-specific idempotency key to recognize repeated submissions of the same logical operation.

The backend should persist the idempotency key and associated result transactionally, ensuring the same request is not processed as a new assignment.

Database constraints provide an additional safeguard against duplicate active assignments.

Retry mechanisms must also avoid duplicate notifications or other side effects.

## 7. Reliability Assessment

| Identified Risk | Potential Impact | Proposed Mitigation |
|---|---|---|
| Concurrent pickup assignment | Multiple riders assigned to one pickup | Atomic conditional update |
| Duplicate active assignment records | Inconsistent assignment data | Database unique constraint |
| Database unavailable | Assignment operations cannot be confirmed | HTTP 503, timeout, logging |
| Uncertain result after timeout | Duplicate or conflicting retry attempts | Assignment status verification and idempotency |
| Sensitive information exposed in errors | Privacy and security risk | Sanitized responses and logs |

## 8. Conclusion

The concurrent pickup assignment scenario demonstrates how an unprotected read-and-update process can create race conditions and inconsistent records.

To improve reliability, LAAM Express should use atomic conditional database operations and database-level unique constraints to protect pickup assignment consistency.

The system should also handle database unavailability using meaningful error responses, timeouts, safe logging, and carefully designed retries.

Idempotency mechanisms can further prevent repeated assignment requests from causing duplicate effects.

These solutions are proposed design safeguards. They have not been implemented or verified through concurrent database testing in the current Sprint 2 scope.

Before production deployment, concurrency tests against the actual PostgreSQL database would be necessary to verify their effectiveness.
