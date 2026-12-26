# Compression: Technical Worksheet

**Grade 6 · Worksheet · About 25 minutes**\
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

**What you will learn:** **Compression** reduces the amount of data needed to represent information. Lossless compression lets the original data be recovered exactly; lossy compression may discard detail to reduce size.

**Do this:**

1. Which method can recover every original value: lossless or lossy?

   _________________________

2. Name one reason to use compression.

   _________________________

---

## Part 2 – Lossless example (about 5 minutes)

Run-length encoding can replace a consecutive run of repeated symbols with a count and the symbol. Example: AAAABB → 4A2B. This is a paper model; real file encodings use precise formats.

**Do this:**

1. Encode each string.

   | Input | Run-length code |
   | --- | --- |
   | CCCCDD | _____ |
   | AAABAAA | _____ |
   | BBBBBB | _____ |

2. Decode 3X2Y.

   _________________________

---

## Part 3 – Compare sizes (about 5 minutes)

Percentage saving = (original size − compressed size) ÷ original size × 100. File A starts at 100 KB and becomes 40 KB; B starts at 200 KB and becomes 150 KB.

**Do this:**

1. Compute savings in KB and percentage.

   | File | Savings KB | Savings % |
   | --- | --- | --- |
   | A | _____ | _____ |
   | B | _____ | _____ |

2. Which saves a higher percentage of its original size?

   _________________________

---

## Part 4 – Lossy tradeoffs (about 5 minutes)

Lossy image compression can reduce file size by removing some detail. Repeated lossy encoding may further change an image. A working original should be preserved.

**Do this:**

1. Choose a suitable approach for an editable original: lossless · repeated lossy saves.

2. Explain a reason to keep a smaller copy for viewing.

   _________________________

---

## Part 5 – Design a comparison (about 5 minutes)

A test compares results using the same input and intended output. Keep the original, compare file size and inspect the result.

**Do this:**

1. Draw a compression test flow from original to lossless copy and lossy copy. Add checks for file size, visual clarity and exact recovery where required.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. State which property determines whether a method was lossless.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain why compression is used.
- [ ] I can distinguish lossless and lossy compression.
- [ ] I can encode simple repeated values.
- [ ] I can calculate size savings.
- [ ] I can select and evaluate a compression method.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Compression (Technical). Central topic: Compression. Main technology area: Image compression.*
