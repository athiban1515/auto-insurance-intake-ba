# Traceability and UAT

## Traceability matrix
| Objective | BR | FR / NFR | Story | Tests |
|---|---|---|---|---|
| BO-01, BO-05 | BR-01 | FR-01, NFR-01 | US-01 | UAT-01, 02, 13 |
| BO-01 | BR-02 | FR-02 | US-02 | UAT-03, 04 |
| BO-02 | BR-03 | FR-03 | US-03 | UAT-05, 06 |
| BO-03 | BR-04 | FR-04 | US-04 | UAT-07, 08 |
| BO-04 | BR-05 | FR-05, NFR-02 | US-05 | UAT-09, 10 |
| BO-02, BO-03 | BR-06 | FR-06 | US-06 | UAT-11, 12 |

## Test cases (designed, not executed)
| ID | Type | Scenario | Expected result |
|---|---|---|---|
| UAT-01 | Negative | Submit without consent | Blocked with message |
| UAT-02 | Boundary | Save a half-filled draft and reopen | Entries restored |
| UAT-03 | Negative | Added driver, no document | Shows Missing |
| UAT-04 | Negative | Upload unreadable file | Replacement requested |
| UAT-05 | Positive | Send a complete application | One record, confirmation saved |
| UAT-06 | Negative | Send an invalid field | Held, no record created |
| UAT-07 | Positive | File with no flags | Standard queue |
| UAT-08 | Boundary | Lapse and mismatch together | Referral, both logged |
| UAT-09 | Negative | Unauthorised user opens documents | Denied |
| UAT-10 | Failure | Audit log unavailable | Step waits |
| UAT-11 | Failure | Reply lost, then retry | No duplicate |
| UAT-12 | Failure | Retry keeps failing | Manual handover recorded |
| UAT-13 | Performance | 50 users for 10 minutes | 95% within 2 seconds |

## Exit criteria
All tests passed, no open critical or high defects, owners for the rest, Compliance approval and sponsor sign-off.
