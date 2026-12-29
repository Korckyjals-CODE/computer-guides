# Limits: Technical Worksheet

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

**What you will learn:** Computing has **limits**: time, memory, available data and the suitability of an algorithm (a set of steps to solve a problem). Some tasks become impractical as inputs grow.

**Do this:**

1. Explain why an algorithm that works for ten items may not be feasible for a million items.

   _________________________

   _________________________

---

## Part 2 – Scaling (about 5 minutes)

Here n is the number of items. A modeled linear process uses n operations (one per item); a quadratic process uses n² (one per ordered pair, including self-pairs). These simplified counts illustrate growth, not actual runtime.

**Do this:**

1. Compute counts.

   | Items (n) | Linear (n) | Quadratic (n²) |
   | --- | --- | --- |
   | 10 | _____ | _____ |
   | 100 | _____ | _____ |
   | 1000 | _____ | _____ |

---

## Part 3 – Trade precision and cost (about 5 minutes)

Exact optimization may demand more resources than approximate methods. A heuristic is a practical rule that may find a useful solution without proving it is best. A school room schedule may use a heuristic to reduce unused time, but every accepted booking must still satisfy no-overlap and capacity constraints.

**Do this:**

1. Explain why an approximate objective (unused time) may be acceptable but overlap and capacity must still be checked exactly.

   _________________________

   _________________________

---

## Part 4 – Test assumptions (about 5 minutes)

An operation count alone does not reveal memory use, input quality or real hardware performance. A simplified model must be checked.

**Do this:**

1. List two assumptions when estimating runtime from these operation counts, then describe one fictional comparable timing test.

   _________________________

   _________________________

   _________________________

---

## Part 5 – Defend a bounded approach (about 5 minutes)

A system can set time or memory limits, report partial results honestly and request further work when necessary.

**Do this:**

1. Draw a decision chart for this fictional scheduling task: input size, required constraint checks, time limit and choice of exact or heuristic search. If no feasible result is found, report that honestly rather than booking an unchecked room.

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

- [ ] I can distinguish finite resource limits.
- [ ] I can compare simple growth rates.
- [ ] I can explain exact versus approximate solutions.
- [ ] I can identify an assumption.
- [ ] I can defend a bounded approach.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Limits (Technical). Central topic: Limits. Main technology area: Computational limits and algorithmic scaling.*
