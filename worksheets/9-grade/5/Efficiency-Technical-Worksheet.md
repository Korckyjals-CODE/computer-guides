# Efficiency: Technical Worksheet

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

**What you will learn:** **Efficiency** compares the resources used by correct algorithms. Two correct methods may need different amounts of time or memory.

**Do this:**

1. Explain why a fast method that returns the wrong answer is not a better solution.

   _________________________

---

## Part 2 – Count comparisons (about 5 minutes)

A linear scan checks items one at a time. For a target at position k, it makes k comparisons; an absent target requires n comparisons for n items.

**Do this:**

1. For a list of 10 items, count comparisons for a target first, seventh and absent.

   _________________________

---

## Part 3 – Growth (about 5 minutes)

Method A compares every pair of adjacent items once, requiring n−1 comparisons. Method B compares every unordered pair, requiring n(n−1)/2.

**Do this:**

1. Calculate comparisons for n=5 and n=10 for both methods.

   | n | A | B |
   | --- | --- | --- |
   | 5 | _____ | _____ |
   | 10 | _____ | _____ |

---

## Part 4 – Limits (about 5 minutes)

Comparisons are a simplified measure. Real performance also depends on hardware, input distribution and how much memory the method needs.

**Do this:**

1. Name two reasons one operation-count comparison might not predict exact runtime.

   _________________________

   _________________________

---

## Part 5 – Choose a method (about 5 minutes)

An efficient choice should match the problem; checking adjacent pairs cannot answer every all-pairs question.

**Do this:**

1. Draw a comparison of adjacent-only and all-pairs checks for four objects. Label when each is appropriate and which uses fewer checks for its own task.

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

- [ ] I can distinguish correctness and efficiency.
- [ ] I can count primitive steps.
- [ ] I can compare growth in work.
- [ ] I can interpret limits of a comparison.
- [ ] I can defend an efficient method.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Efficiency (Technical). Central topic: Efficiency. Main technology area: Algorithm efficiency.*
