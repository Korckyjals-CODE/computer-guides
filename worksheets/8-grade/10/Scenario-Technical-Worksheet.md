# Scenario: Technical Worksheet

**Grade 8 · Worksheet · About 25 minutes**\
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

**What you will learn:** A **scenario** describes a situation with inputs, actions and an expected result. Test scenarios help developers check whether a program behaves correctly.

**Do this:**

1. Circle a testable scenario: Book a free slot and expect confirmation · Use an app sometime.

2. Name one user task.

   _________________________

---

## Part 2 – Identify input and outcome (about 5 minutes)

Imagine a booking service. A user submits required date, room, start and end time; the service rejects missing or invalid fields, then checks availability. It confirms only a valid, free slot, otherwise offers another time.

**Do this:**

1. Complete the expected outcomes.

   | Scenario | Expected outcome |
   | --- | --- |
   | Free slot and valid request | _____ |
   | Occupied slot | _____ |
   | Missing date | _____ |

---

## Part 3 – Test boundaries (about 5 minutes)

Assume all bookings are for the same room on the same date, with valid start/end times. A booking from 10:00 to 11:00 does not overlap a new booking starting at 11:00. A request starting at 10:30 does overlap. Same-room bookings must not overlap.

**Do this:**

1. Classify requests.

   | Proposed request | Conflict? |
   | --- | --- |
   | 09:00–10:00 | _____ |
   | 10:30–11:30 | _____ |
   | 11:00–12:00 | _____ |

---

## Part 4 – Document evidence (about 5 minutes)

A test record includes the scenario, expected result and actual result. If actual differs, report the difference so it can be reproduced.

**Do this:**

1. In a fictional test, a valid request for an occupied slot is incorrectly confirmed. Write the input scenario, expected outcome and observed outcome.

   _________________________

   _________________________

   _________________________

2. Explain why reports should omit private credentials.

   _________________________

---

## Part 5 – Build a scenario map (about 5 minutes)

Show a user request, condition, outcome and a path for an invalid input. Use fictional details.

**Do this:**

1. Draw a test diagram: validate the request first; invalid → explain the missing or invalid field. Valid → check availability; free → confirm, occupied → offer another time. Label branches.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write an extra boundary test, including the expected outcome.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define a scenario.
- [ ] I can identify inputs.
- [ ] I can predict expected outcomes.
- [ ] I can test alternative paths.
- [ ] I can document results.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Scenario (Technical). Central topic: Scenario. Main technology area: Scenario-based testing and software behavior.*
