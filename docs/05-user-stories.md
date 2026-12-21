# User Stories

**US-01** As an agent, I want missing fields highlighted so I can fix them before submitting.
- Given consent is missing, when I submit, then submission is blocked and consent is highlighted
- Given an incomplete draft, when I save and reopen it, then my entries are still there

**US-02** As an agent, I want a document checklist so I know what is missing.
- Given a driver has no document, when I open the checklist, then it shows Missing with an Upload button
- Given a file is unreadable, when it is checked, then I am asked to replace it

**US-03** As an operations analyst, I want data transferred automatically so I do not re-type it.
- Given a complete application, when the policy system accepts it, then the confirmation is saved against it
- Given an invalid field, when transfer is attempted, then it is held and the field is named

**US-04** As an underwriter, I want to see why a file is in my queue so I can prioritise.
- Given no referral flags, when routing runs, then the file goes to Standard
- Given a lapse or mismatch, when routing runs, then it goes to Referral with the reason

**US-05** As a compliance reviewer, I want an audit trail so I can see what happened.
- Given a routed file, when I open its history, then I see who, when, which rule version and the result
- Given an unauthorised user, when they request it, then access is denied

**US-06** As an operations analyst, I want safe retries so failures do not create duplicates.
- Given the system accepted a file but the reply was lost, when I retry, then no second record is created
- Given retry keeps failing, when I choose manual entry, then the owner is recorded
