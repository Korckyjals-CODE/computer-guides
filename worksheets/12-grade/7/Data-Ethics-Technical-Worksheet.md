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

**What you will learn:** **Data ethics** concerns responsible data use. Technical safeguards include validation (checking rules), least privilege (only needed access), retention (how long data are kept) and audit records (records of actions).

**Do this:**

1. Circle a safeguard: Restrict access by role · Publish all records.

2. Name one sensitive field.

   _________________________

---

## Part 2 – Minimize records (about 5 minutes)

A fictional same-day room booking needs room ID, start/end time and status. An authorized account links the record to the booker; contact details only if necessary. Credentials never belong in booking records.

**Do this:**

1. Classify fields.

   | Field | Required for booking? |
   | --- | --- |
   | Room ID | _____ |
   | Start and end time | _____ |
   | Account password | _____ |

---

## Part 3 – Set role permissions (about 5 minutes)

Role-based access gives only permissions needed for a role. A visitor sees availability only; an authorized booker requests and views their own bookings; a designated administrator corrects reservations within assigned responsibility. Other record access is denied.

**Do this:**

1. Write permitted action.

   | Role | Permission |
   | --- | --- |
   | Visitor | _____ |
   | Authorized booker | _____ |
   | Administrator correcting an error | _____ |

---

## Part 4 – Validate and audit (about 5 minutes)

Validation rejects records that violate known rules. Here bookings are within one day and start must be before end. Authorization and availability are checked before saving. A restricted audit trail can record action, time, authorized actor or role and result without passwords or unnecessary personal details.

**Do this:**

1. Choose the invalid time range: 10:00–11:00 · 11:00–10:00.

2. Explain why an audit log should omit passwords.

   _________________________

---

## Part 5 – Plan safeguards (about 5 minutes)

A responsible design documents purpose, field minimization, access, validation, retention and incident review.

**Do this:**

1. Sketch data flow from request through access check and validation to storage with restricted audit events for allowed and denied changes. Include a retention step that removes records when their approved purpose expires.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a fictional test with a synthetic visitor attempting to edit a synthetic booking; state the expected decision and record outcome.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify sensitive fields.
- [ ] I can set role-based permissions.
- [ ] I can test validation rules.
- [ ] I can include a retention limit in a data flow.
- [ ] I can design audit safeguards.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Data Ethics (Technical). Central topic: Data Ethics. Main technology area: Data governance and technical safeguards.*
