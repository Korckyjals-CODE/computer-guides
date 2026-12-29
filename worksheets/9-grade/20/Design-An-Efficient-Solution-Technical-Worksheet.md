# Design An Efficient Solution: Technical Worksheet

**Grade 9 · Worksheet · About 25 minutes**\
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

**What you will learn:** An **efficient solution** meets a goal while using fewer relevant resources, such as time or repeated operations. Accuracy still matters.

**Do this:**

1. Two methods correctly sort 24 cards in 36 and 24 steps. Compute the difference in steps.

   _________________________

2. Write one reason a method with fewer steps might not always be better.

   _________________________

---

## Part 2 – Model resource use (about 5 minutes)

A **cost model** counts a clearly defined operation. A **linear search** inspects items one by one, making one comparison per item, until it finds the target or reaches the end.

**Do this:**

1. For a list of 8 labels, fill comparison counts starting at position 1.

   | Target position | Comparisons |
   | --- | --- |
   | 1 | _____ |
   | 5 | _____ |
   | 8 | _____ |
   | Absent | _____ |

2. Explain how an absent case ends.

   _________________________

---

## Part 3 – Consider a shortcut (about 5 minutes)

An organized index lists labels with their locations. It may reduce searches, but building or updating it takes work. For 10 searches, method A uses 60 comparisons. Method B uses 10 preparation steps and 20 comparisons. Treat every step as equal cost for this exercise.

**Do this:**

1. Find total steps for A, total steps for B (preparation plus comparisons), and steps saved by B.

   _________________________

   _________________________

   _________________________

2. State the assumption behind the calculation.

   _________________________

---

## Part 4 – Evaluate correctness (about 5 minutes)

A shortcut that ignores unclear input may be quick but wrong. Test a normal case, a **boundary case** at a limit, an absent case, and an invalid input.

**Do this:**

1. For a sorted list of IDs 1–8, the method accepts any integer ID, reports Found if present and Not found if absent; non-integer input is invalid. Propose normal, boundary, absent and invalid test inputs with expected results.

   _________________________

   _________________________

   _________________________

   _________________________

2. Explain why the absent case matters.

   _________________________

---

## Part 5 – Design an efficient approach (about 5 minutes)

An efficient method should include a trace, cost estimate and correction path.

**Do this:**

1. Draw a process for finding a label among 12 uniquely labeled boxes. Build an index mapping each label to its box; look up the target, verify the box label, and report Not found if absent. Include a path for a mismatched or outdated entry. Explain why repeated lookups may save steps.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Give one test and one condition under which the simpler method might be preferable.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define efficiency relative to a goal.
- [ ] I can compare counts of operations.
- [ ] I can state an assumption in a cost comparison.
- [ ] I can propose test cases for a method.
- [ ] I can design a justified solution.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Design An Efficient Solution (Technical). Central topic: Design An Efficient Solution. Main technology area: Efficient algorithms.*
