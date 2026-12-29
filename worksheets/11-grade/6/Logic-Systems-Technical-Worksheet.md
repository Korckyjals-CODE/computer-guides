# Logic Systems: Technical Worksheet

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

**What you will learn:** A **logic system** represents true/false states, often as 1 and 0. A logic gate produces an output from inputs. AND gives 1 only if both inputs are 1; inclusive OR gives 1 if either or both are 1; NOT reverses 1 and 0.

**Do this:**

1. Evaluate 1 AND 0, 1 OR 0, NOT 1, and NOT 0.

   _________________________

   _________________________

---

## Part 2 – Combine gates (about 5 minutes)

For X = A AND B and Y = X OR C, calculate intermediate X first, then final Y.

**Do this:**

1. Complete the table.

   | A | B | C | X | Y |
   | --- | --- | --- | --- | --- |
   | 1 | 0 | 0 | _____ | _____ |
   | 1 | 1 | 0 | _____ | _____ |
   | 0 | 0 | 1 | _____ | _____ |

---

## Part 3 – Truth table (about 5 minutes)

A complete two-input Boolean truth table lists all four input combinations (00, 01, 10, 11). Consider N = NOT(A AND B).

**Do this:**

1. Complete.

   | A | B | A AND B | N |
   | --- | --- | --- | --- |
   | 0 | 0 | _____ | _____ |
   | 0 | 1 | _____ | _____ |
   | 1 | 0 | _____ | _____ |
   | 1 | 1 | _____ | _____ |

---

## Part 4 – Equivalence (about 5 minutes)

De Morgan’s rule: NOT(A AND B) = (NOT A) OR (NOT B). First negate each input, then combine with OR; compare with N on the same inputs.

**Do this:**

1. Evaluate (NOT A) OR (NOT B) for 00, 01, 10, 11 in order. State whether all four outputs match N.

   _________________________

   _________________________

   _________________________

---

## Part 5 – Design a circuit (about 5 minutes)

A gate diagram can use labeled boxes for operators, arrows for inputs and outputs, and intermediate labels. To model a fictional approval output, use (A OR B) AND NOT C.

**Do this:**

1. Draw an OR box on A/B, a NOT box on C and an AND box combining them; label intermediate results and final output. Below, trace inputs (A,B,C)=(1,0,0) and (1,0,1).

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish inputs and outputs.
- [ ] I can trace logic gates.
- [ ] I can build a truth table.
- [ ] I can test equivalent expressions.
- [ ] I can represent a small logic circuit.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Logic Systems (Technical). Central topic: Logic Systems. Main technology area: Logic systems and gates.*
