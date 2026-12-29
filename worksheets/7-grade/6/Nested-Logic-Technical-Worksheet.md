# Nested Logic: Technical Worksheet

**Grade 7 · Worksheet · About 25 minutes**\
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

**What you will learn:** **Nested logic** puts a decision inside another decision. The outer decision is checked first. The inner decision runs only if the program enters the branch containing it; e.g., only check room availability after a valid booking request.

**Do this:**

1. Explain why an inner test might not run for some inputs.

   _________________________

---

## Part 2 – Trace nested decisions (about 5 minutes)

A program checks loggedIn (is the person signed in?). If false, output Sign in. If true and viewing the document is already authorized, check canEdit (may the person edit?): True gives Edit, False gives View. All signed-in users in this fictional example have viewing permission.

**Do this:**

1. Complete outcomes.

   | loggedIn | canEdit | Output |
   | --- | --- | --- |
   | False | True | _____ |
   | True | False | _____ |
   | True | True | _____ |

---

## Part 3 – Outer condition (about 5 minutes)

Consider “if x > 0, then if x > 10 display Large, else Small; otherwise display Not positive.” Distinguish the two conditions.

**Do this:**

1. Trace x = −2, 5 and 12. Explain why the inner condition does not run for −2.

   _________________________

   _________________________

   _________________________

   _________________________

---

## Part 4 – Boundary tests (about 5 minutes)

Nested paths may need combinations of inputs and boundary values. Tests should reach every defined outcome.

**Do this:**

1. For the x rule, use −1, 0, 1 and 9, 10, 11. Write the expected output for each.

   _________________________

   _________________________

   _________________________

   _________________________

   _________________________

   _________________________

---

## Part 5 – Draw logic (about 5 minutes)

A flowchart makes nested paths easier to inspect. Each branch needs a clear condition and result.

**Do this:**

1. Draw the loggedIn/canEdit nested flow with three output paths and a common end. Label all Yes and No arrows.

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

- [ ] I can explain a nested decision.
- [ ] I can trace inner and outer branches.
- [ ] I can identify reachable paths.
- [ ] I can test boundary combinations.
- [ ] I can diagram a nested rule.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Nested Logic (Technical). Central topic: Nested Logic. Main technology area: Nested conditional logic.*
