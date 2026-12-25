# Data Ethics: Technical Worksheet

**Grade 12 · Worksheet · About 25 minutes**\
*Work with pen and paper. Use color pencils if you like. You do not need a computer or the internet.*

---

**Name:** _________________________\
**Grade/Section:** _________________________\
**Date:** _________________________

---

## How to use this worksheet

- Do the parts **in order** from top to bottom.
- Each part has a **time** so you know how long to spend.
- Read every instruction before you write. You can do this on your own.

---

## Part 1 – What you will learn (about 3 minutes)

**What you will learn:** **Data ethics** can be built into technical systems through validation, least-privilege access, retention limits and meaningful audit records. A safeguard must actually address a risk.

**Do this:**

1. Circle a safeguard: Restrict access by role · Publish all records.

2. Name one sensitive field.

   _________________________

---

## Part 2 – Minimize records (about 5 minutes)

A fictional booking system needs ID, time and status. Contact details should be included only if necessary; credentials never belong in ordinary booking records.

**Do this:**

1. Classify fields.

   | Field | Required for booking? |
   | --- | --- |
   | Room ID | _____ |
   | Start and end time | _____ |
   | Account password | _____ |

---

## Part 3 – Set role permissions (about 5 minutes)

Role-based access gives people only permissions needed for their job. A visitor may see availability; an administrator may edit authorized reservations.

**Do this:**

1. Write permitted action.

   | Role | Permission |
   | --- | --- |
   | Visitor | _____ |
   | Authorized booker | _____ |
   | Administrator correcting an error | _____ |

---

## Part 4 – Validate and audit (about 5 minutes)

Validation rejects records that violate known rules. An audit trail can record the action, time and responsible role without leaking secrets.

**Do this:**

1. Choose the invalid time range: 10:00–11:00 · 11:00–10:00.

2. Discuss or reflect: Why should an audit log omit passwords?

   _________________________

---

## Part 5 – Plan safeguards (about 5 minutes)

A responsible design documents purpose, field minimization, access, validation, retention and incident review.

**Do this:**

1. Sketch data flow from request through validation to storage, with an access check and audit event.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a test that checks unauthorized editing is rejected.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify sensitive fields.
- [ ] I can set role-based permissions.
- [ ] I can test validation rules.
- [ ] I can compare retention choices.
- [ ] I can design audit safeguards.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Data Ethics (Technical). Central topic: Data Ethics. Main technology area: Data governance and technical safeguards.*
