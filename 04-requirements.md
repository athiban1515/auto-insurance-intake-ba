# Requirements

All are "Must have" for the pilot. Nice-to-haves were left out to keep it small.

| Business requirement | Objective | Functional requirement |
|---|---|---|
| BR-01 Help agents submit complete applications | BO-01, BO-05 | FR-01 Check required fields and consent; allow saving drafts |
| BR-02 Show document status | BO-01 | FR-02 Show a document checklist; allow replacing files |
| BR-03 Stop double entry | BO-02 | FR-03 Send checked data to the policy system |
| BR-04 Route files correctly | BO-03 | FR-04 Assign standard or referral queue and show the reason |
| BR-05 Show who did what | BO-04 | FR-05 Record changes and routing in an audit log |
| BR-06 Recover from failures | BO-02, BO-03 | FR-06 Retry failed transfers without duplicates, or go manual |

## Non-functional
- NFR-01: 95% of form checks finish within 2 seconds with 50 users
- NFR-02: Only authorised roles can open documents and audit records

## Business rules
1. Name, date of birth, address, VIN, coverage choice and consent are required.
2. Each added driver needs a readable driver document.
3. A prior insurance lapse or a data mismatch sends the file to referral. If both apply, mismatch is shown first and both are logged.
4. Sending the same submission again must not create a second record.
5. No consent means no submission. If the audit log cannot be written, the step waits.
6. Vehicles with non-standard VINs go to manual review.

## Key data fields
| Field | Rule |
|---|---|
| application_id | Unique, never changes |
| date_of_birth | Valid past date |
| vehicle_id | 17-character VIN |
| consent_at | Time consent was given |
| document_status | Missing, received, unreadable, verified |
| route_reason | Standard, prior lapse, mismatch |
| transfer_status | Pending, accepted, failed |
