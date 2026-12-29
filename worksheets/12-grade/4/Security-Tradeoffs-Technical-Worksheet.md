# Security Tradeoffs: Technical Worksheet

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

**What you will learn:** Security engineering balances **confidentiality** (limit unauthorized disclosure), **integrity** (accurate, authorized changes), and **availability** (authorized access when needed) with usability and cost. A stronger control can have disadvantages.

**Do this:**

1. Explain why denying every user access may reduce disclosure through that access route but harm availability.

   _________________________

   _________________________

---

## Part 2 – Compare options (about 5 minutes)

In a fictional document system, candidate policies already meet mandatory safety and privacy requirements. A uses extra checks at every request; B extra checks for sensitive changes; C shorter session times. Estimated security benefit and usability burden are rated 1–5 (higher = more). Net score = benefit − cost; higher net is preferred in this model, not proof of real quality.

**Do this:**

1. Compute each net score and state the highest-scoring option.

   | Option | Benefit | Cost | Net |
   | --- | --- | --- | --- |
   | A | 5 | 4 | _____ |
   | B | 4 | 1 | _____ |
   | C | 3 | 2 | _____ |

---

## Part 3 – Challenge assumptions (about 5 minutes)

Weights express priorities. If security benefit counts twice, score = 2× benefit − cost. Different assumptions may change a ranking; ties remain possible.

**Do this:**

1. Recompute A, B and C with the new score. Which ranking changes, if any?

   _________________________

   _________________________

   _________________________

---

## Part 4 – Layered controls (about 5 minutes)

Defense in depth combines different safeguards: account verification, role restrictions, backups and monitoring. Each addresses a different weakness.

**Do this:**

1. Match account verification, role restrictions, backups and monitoring to a protective purpose. Explain why combining controls matters.

   _________________________

   _________________________

   _________________________

   _________________________

---

## Part 5 – Defend a design (about 5 minutes)

A good recommendation states goals, limits, evidence and likely adverse effects. Design controls around a fictional school document system.

**Do this:**

1. Draw a decision chart comparing two candidates from Part 2: criteria, scores, a way to reduce one burden without weakening mandatory safeguards, remaining risk and a conditional choice.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish security objectives.
- [ ] I can calculate a simple tradeoff score.
- [ ] I can identify assumptions.
- [ ] I can compare layered controls.
- [ ] I can defend a reasoned design choice.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Security Tradeoffs (Technical). Central topic: Security Tradeoffs. Main technology area: Security tradeoffs and system design.*
