
# LAAM Express — Test Cases (Sprint 1–2)


### Sprint 2 Scope and Assumptions

Sprint 2 focuses on:
- US02: Viewing scheduled pickup assignments.
- US03: Accessing customer contact information associated with pickup assignments.

Login, user registration, and the implementation of a complete
authentication system are outside the scope of Sprint 2.

For demonstration and testing, the environment will provide a
preconfigured rider identity and assignment data.

The application is expected to correctly associate pickup
assignments and customer contact information with the rider
identity supplied by this environment.

These assumptions do not imply that production authentication
and authorization mechanisms have been implemented or verified.


## Scope
This document defines 15 test cases for requirements REQ01–REQ12.

Test categories:
- Positive: Valid operations that should succeed.
- Negative: Invalid or unauthorized operations that should be rejected.
- Boundary: Edge conditions that could cause unexpected behavior.

## Test Case Table

| Test Case ID | User Story | Requirement ID | Test Scenario / Input | Expected Result | Test Type |
|---|---|---|---|---|---|
| TC01 | US01 | REQ01 | Search using an existing tracking number. | The system finds the matching parcel. | Positive |
| TC02 | US01 | REQ02 | Request tracking details for an existing parcel. | Current status, latest location, and update time are displayed correctly. | Positive |
| TC03 | US01 | REQ03 | Retrieve a parcel containing multiple tracking history records. | The complete history is displayed in chronological order. | Positive |
| TC04 | US01 | REQ04 | Search using a well-formed but nonexistent tracking number. | The system returns a not-found response (HTTP 404). | Negative |
| TC05 | US01 | REQ05 | Submit an empty tracking number. | The system rejects the request with a validation error. | Boundary / Negative |
| TC06 | US01 | REQ05 | Submit a tracking number exceeding the supported maximum length. | The system rejects the request without retrieving parcel data. | Boundary / Negative |
| TC07 | US02 | REQ06 | Configure the demo environment with Rider A and request their pickup schedule. | Only Rider A's assigned pickups are returned. | Positive |
| TC08 | US02 | REQ07 | View an assigned pickup with a scheduled date and time. | The correct pickup date and time are displayed. | Positive |
| TC09 | US02 | REQ08 | Request the schedule for a rider with zero assigned pickups. | The system returns an empty schedule without an error. | Boundary |
| TC10 | US02 | REQ09 | Configure the environment as Rider A while pickup assignments for Rider B also exist. | Rider B's assignments are excluded from Rider A's results. | Negative / Data Isolation |
| TC11 | US02 | REQ06 | Configure two pickup assignments with different scheduled dates and times. | Each assignment displays its corresponding scheduled date and time correctly. | Positive |
| TC12 | US03 | REQ10 | An authorized pickup rider requests contact information for an assigned pickup. | The correct customer's permitted contact information is returned. | Positive |
| TC13 | US03 | REQ11 | Configure Rider A with multiple assigned pickups containing different customer contact records. | Each pickup displays the correct customer contact information without mixing records. | Positive |
| TC14 | US03 | REQ11 | Configure the environment as Rider A and attempt to retrieve contact information for Rider B's assigned pickup. | The system does not disclose Rider B's customer contact information. | Negative / Data Isolation |
| TC15 | US03 | REQ12 | Request contact details when an assigned customer's contact information is missing. | The system handles missing information safely without crashing or returning incorrect data. | Boundary / Negative |

## Testing Notes
- TC01–TC06: US01 Parcel Tracking.
- TC07–TC11: US02 Pickup Schedule.
- TC12–TC15: US03 Customer Contact Information.
- Expected results are defined before executing the tests.
- Actual results, pass/fail status, and execution evidence will be recorded during testing.
- HTTP 401 assumes authentication is required by the relevant API.
- US02–US03 authorization rules and missing-data behavior must be checked against their accepted scope before implementation.
