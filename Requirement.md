
# LAAM Express — Requirements (Sprint 1–2)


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
This document defines testable requirements for:
- US01: Parcel Tracking (Sprint 1)
- US02: View Scheduled Pickup Times (Sprint 2)
- US03: Access Customer Contact Information (Sprint 2)

These requirements form the basis of the Week 13 verification and testing activities.

## Requirements Table

| Requirement ID | User Story | Requirement Description | Type | Priority |
|---|---|---|---|---|
| REQ01 | US01 | The system shall allow users to search for a parcel using its tracking number. | Functional | Critical |
| REQ02 | US01 | The system shall display the parcel's current status, latest location, and last update time when a valid tracking number is found. | Functional | Critical |
| REQ03 | US01 | The system shall display the parcel's tracking history in chronological order. | Functional | High |
| REQ04 | US01 | The system shall return a not-found response when the tracking number does not exist. | Validation | High |
| REQ05 | US01 | The system shall reject empty or malformed tracking numbers without performing an invalid lookup. | Validation | High |
| REQ06 | US02 | The system shall display pickup assignments associated with the rider identity provided by the demo environment. | Functional | Critical |
| REQ07 | US02 | The system shall display the scheduled pickup date and time for each assigned pickup. | Functional | Critical |
| REQ08 | US02 | The system shall display an appropriate empty state when no pickups are scheduled for the rider. | Functional | Medium |
| REQ09 | US02 | The system shall filter pickup assignments using the rider identity provided by the environment, so that assignments belonging to other riders are not displayed. | Functional | Critical |
| REQ10 | US03 | The system shall display customer contact information associated with the pickup assignment selected by the current rider. | Functional | Critical |
| REQ11 | US03 | The system shall only return customer contact information associated with the current rider's assigned pickup tasks. | Data Access | Critical |
| REQ12 | US03 | The system shall handle missing customer contact information without crashing or displaying incorrect data. | Validation | High |

## Notes
- Critical: Essential functionality or security requirement.
- High: Important behavior needed for reliable operation.
- Medium: Supporting functionality that improves usability.
- REQ01–REQ05 cover parcel tracking.
- REQ06–REQ09 cover pickup scheduling.
- REQ10–REQ12 cover customer contact access.
- Sprint 2 authorization and missing-data behavior are proposed testable requirements, subject to confirmation against the final user-story acceptance criteria.
