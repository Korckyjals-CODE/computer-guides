# Ethics: Technical Worksheet

**Grade 11 · Worksheet · About 25 minutes**\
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

**What you will learn:** Ethics guides technical decisions about how systems treat people and information. **Authentication** checks who a user is; **authorization** defines which actions they may take. Good systems use technical safeguards alongside policies.

**Do this:**

1. Circle an authorization decision: Can this account edit the record? · What color is the screen?

2. Name a category of information needing care.

   _________________________

---

## Part 2 – Define access rules (about 5 minutes)

Least privilege means giving each role only the access needed. In a fictional learning app, authenticated students view only their own work, authorized teachers review only assigned work and authorized administrators manage roles. Other actions are denied.

**Do this:**

1. Classify allowed or not allowed.

   | Role and action | Allowed? |
   | --- | --- |
   | Student reads own work | _____ |
   | Student sees another student's private work | _____ |
   | Teacher reviews assigned work | _____ |
   | Anonymous visitor changes roles | _____ |

---

## Part 3 – Minimize information (about 5 minutes)

Data minimization means collecting only information necessary for a stated purpose. A fictional event register sends confirmations and needs the event date and an approved contact. An account password must not be stored in the event record.

**Do this:**

1. Classify fields.

   | Field | Needed or not |
   | --- | --- |
   | Event date | _____ |
   | Contact for confirmation | _____ |
   | Online account password | _____ |

---

## Part 4 – Record accountable actions (about 5 minutes)

An audit record can note actions and their results, time and an authorized actor identifier or role without storing unnecessary secrets. Review must be authorized; logs also need protection.

**Do this:**

1. Circle the appropriate record: Plaintext password · Authorized role changed a setting at a recorded time.

2. Explain how even an authorized audit log could reveal someone’s activity or routines.

   _________________________

---

## Part 5 – Design controls (about 5 minutes)

A safeguard should connect to a specific risk, be testable and maintain needed user access. A system can combine login, role checks and minimal logging.

**Do this:**

1. Draw the fictional learning app flow: authenticate, then authorize the requested action for that account and record permitted/denied outcomes in a restricted audit log without credentials. Show one permitted and one refused example.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one synthetic two-account test and expected denial (without private data disclosure). Do not use real accounts.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify sensitive data and access.
- [ ] I can distinguish authentication and authorization.
- [ ] I can evaluate a minimization rule.
- [ ] I can identify appropriate content for an audit record.
- [ ] I can design safeguards in a system.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Ethics (Technical). Central topic: Ethics. Main technology area: Technical mechanisms that support computing ethics.*
