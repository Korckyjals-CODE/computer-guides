# Sorting: Technical Worksheet

**Grade 10 · Worksheet · About 25 minutes**\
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

**What you will learn:** **Sorting** rearranges items according to a key, such as a number or date. It should preserve every item and its associated information.

**Do this:**

1. Give a sorting key for names and one for timestamps.

   _________________________

---

## Part 2 – Adjacent exchanges (about 5 minutes)

An ascending bubble-sort pass compares neighbors from left to right, swapping only when the left key is greater. Use the current list after every comparison; the largest remaining item moves to the end of the pass. Start with 4, 2, 3, 1.

**Do this:**

1. Write the list after each of the three comparisons, starting at the first pair. Then write the item at the final position.

   _________________________

   _________________________

   _________________________

   _________________________

---

## Part 3 – Complete sorting (about 5 minutes)

After one full ascending pass, the largest item is fixed at the end. Repeat on the unfixed prefix, reducing its length by one after each pass.

**Do this:**

1. Start with unfixed prefix 2, 3, 1 and fixed final value 4. Trace the next two comparisons, then state the last comparison needed to finish.

   _________________________

   _________________________

   _________________________

---

## Part 4 – Stability (about 5 minutes)

A stable sort preserves the original order of records with equal keys. In this adjacent-exchange method, swapping only when the left key is greater preserves the order of equal keys.

**Do this:**

1. Sort A(2), B(1), C(2) by number using stable order. List the final record labels.

   _________________________

---

## Part 5 – Test a method (about 5 minutes)

Sorting correctness means ordered keys and no items lost or added. Boundary tests include a one-item list, repeated keys and already sorted data.

**Do this:**

1. Draw a trace table for 3, 1, 2 using the same shrinking-prefix passes: input, each comparison and resulting list, final output. Write one check that all original items remain.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain sorting keys.
- [ ] I can trace adjacent exchanges.
- [ ] I can complete successive sorting passes.
- [ ] I can describe stability.
- [ ] I can trace and test a simple sorting process.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Sorting (Technical). Central topic: Sorting. Main technology area: Sorting methods and order invariants.*
