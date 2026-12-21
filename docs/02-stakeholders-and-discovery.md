# Stakeholders and Discovery

All roles and findings are assumed for this case study.

| Stakeholder | Cares about | Influence | How I would engage them |
|---|---|---|---|
| New Business Director (sponsor) | Cost and results | High | Weekly decision review |
| Underwriting Lead | Keeping decision authority | High | Design reviews twice a week |
| Operations Lead | Less rework | High | Working sessions twice a week |
| Compliance Officer | Evidence and privacy | High | Weekly control review |
| Product Owner | Backlog and acceptance | High | Weekly refinement |
| Technology Lead | Integration and security | Medium | Weekly technical review |
| Agent representative | Ease of use | Low | Prototype review every two weeks |

## RACI (key decisions)
| Activity | Responsible | Accountable | Consulted |
|---|---|---|---|
| Scope and funding | Product Owner | Sponsor | Underwriting, Ops, Compliance, Tech |
| Intake rules | Product Owner | Ops Lead | Underwriting, Compliance, Agent |
| Routing rules | Operations Lead | Underwriting Lead | Compliance, Product Owner |
| UAT | Ops and Underwriting | Product Owner | Compliance, Tech, Agent |

## Likely pain points to confirm
| Who | Concern | Idea |
|---|---|---|
| Operations | Same driver details typed twice | Transfer data automatically |
| Underwriting | A complete file may still need judgement | Show why a file was referred |
| Compliance | Cannot see who changed what | Keep an audit log |

## Assumed file sample
100 files, 30 NIGO: missing document 12, mismatched driver details 9, missing consent 6, unreadable document 3. Too small to prove anything; it only suggests where to look.

## Conflicts to resolve
| Conflict | Proposed decision | Owner |
|---|---|---|
| Ops wants incomplete files closed, agents want to fix them | Keep them open and show what is missing | Ops |
| Ops wants all complete files passed, Underwriting wants referrals | Route by agreed rules; underwriters decide | Underwriting |
| Tech wants small logs, Compliance wants evidence | Log who, what and when, not document contents | Compliance |
