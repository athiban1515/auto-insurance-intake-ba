# Process and Root Cause

## As-is
```mermaid
flowchart TD
  A[Agent enters data and uploads files] --> B{Ops: complete?}
  B -- No --> C[Ops emails agent for corrections] --> B
  B -- Yes --> D[Ops re-types data into policy system]
  D --> E[Underwriter reviews and decides]
```

## To-be
```mermaid
flowchart TD
  A[Agent uses guided form and checklist] --> B{Complete?}
  B -- No --> C[Agent fixes missing items] --> B
  B -- Yes --> D{Transfer accepted?}
  D -- No --> E[Retry, or Ops enters manually] --> F
  D -- Yes --> F{Referral flag?}
  F -- No --> G[Standard queue]
  F -- Yes --> H[Referral queue with reason]
  G --> I[Underwriter decides]
  H --> I
```
Every step is written to the audit log.

## 5 Whys (hypothesis)
1. Why are files returned? Information is missing or does not match.
2. Why? Agents find out what is required only after submitting.
3. Why? The portal does not show the checklist.
4. Why? Rules sit in separate team guides.
5. Why? No one owns keeping them consistent.

## Gaps
| Area | Gap | Fix |
|---|---|---|
| People | Agents and Ops read the rules differently | One shared checklist |
| Process | Corrections travel by email | Saved, pending application |
| Technology | Data typed twice | Automatic transfer |
| Governance | No clear owner for routing rules | Underwriting Lead owns them |
