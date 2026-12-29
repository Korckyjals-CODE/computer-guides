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

A linear scan checks list items from the first onward, stopping at the first match. If the first match is at position k, it makes k comparisons; if absent it checks all n items.

**Do this:**

1. For a list of 10 items, count comparisons when the first match is in position 1, in position 7, or absent.

   _________________________

   _________________________

   _________________________

---

## Part 3 – Growth (about 5 minutes)

For n items, Method A checks every adjacent pair once: n−1 comparisons. Method B checks every unordered pair once: n(n−1)/2, since A-B and B-A are one pair. Four items need 3 adjacent checks or 6 all-pairs checks.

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

An efficient choice must still answer the same question. Fewer comparisons for a different task do not prove that method solves the all-pairs task.

**Do this:**

1. Draw the adjacent-only and all-pairs checks for objects A, B, C, D in that order. Label counts, show which is sufficient to check whether neighboring items are different, and which is needed to check every pair.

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
