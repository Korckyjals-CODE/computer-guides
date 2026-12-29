# Debugging Methods: Technical Worksheet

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

**What you will learn:** **Debugging** is the process of finding and fixing errors in instructions or programs. A good method reproduces a bug, traces the logic, tests a single fix and checks for new errors.

**Do this:**

1. Expected output is what the program should produce; actual output is what it produces. Explain the difference in a simple example.

   _________________________\
   _________________________

2. Circle a useful practice: Change code randomly · Save a test case.

---

## Part 2 – Reproduce the issue (about 5 minutes)

A **test case** has an input and expected result. Reproduce the problem with the same input before changing anything. Imagine an algorithm meant to add two numbers but it multiplies them.

**Do this:**

1. Fill the expected and actual output (actual rule: multiply; expected rule: add).

   | Input | Expected | Actual |
   | --- | --- | --- |
   | 2 and 3 | _____ | _____ |
   | 4 and 1 | _____ | _____ |
   | 0 and 5 | _____ | _____ |

---

## Part 3 – Trace step by step (about 5 minutes)

A **trace table** records the value of a variable after each instruction. For this pseudocode: total = 0; total = total + 3; total = total - 1; show total. The intended instructions add 3 and then add 1; expected final total is 4.

**Do this:**

1. Trace the instructions.

   | Instruction | Total |
   | --- | --- |
   | Set total to 0 | _____ |
   | Add 3 | _____ |
   | Subtract 1 | _____ |

2. Which instruction would you examine if the goal is 4?

   _________________________\
   _________________________

---

## Part 4 – Isolate and fix (about 5 minutes)

Change only the instruction that explains the failing output. If a minus sign should be plus, change it and repeat the same test. Avoid modifying unrelated code.

**Do this:**

1. Choose a focused fix: Change -1 to +1 · Rewrite everything.

2. Discuss with a partner or reflect on your own: Predict the corrected total and explain why.

   _________________________\
   _________________________

---

## Part 5 – Regression testing (about 5 minutes)

A **regression test** checks that a fix did not break behavior that already worked. After a fix, test normal inputs and **edge cases**, unusual inputs such as zero. Plan expected outputs, then record observed outputs when tests actually run.

**Do this:**

1. For an addition rule, create two further tests including zero.

   | Input | Expected output |
   | --- | --- |
   | _____ | _____ |
   | _____ | _____ |

2. Sketch the debugging cycle from reproduce to verify.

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

- [ ] I can describe how to reproduce a bug.
- [ ] I can compare expected and actual output.
- [ ] I can trace values.
- [ ] I can predict the result of a focused fix.
- [ ] I can design regression tests.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Debugging Methods (Technical). Central topic: Debugging Methods. Main technology area: Programming and debugging.*
