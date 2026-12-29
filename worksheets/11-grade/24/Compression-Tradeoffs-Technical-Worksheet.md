# Compression tradeoffs: Technical Worksheet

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

**What you will learn:** **Compression** reduces data size by representing information more efficiently. **Lossless** methods recover the exact original; **lossy** methods discard some information.

**Do this:**

1. Name a file for which exact recovery is important and explain why.

   _________________________

---

## Part 2 – Lossless and lossy choices (about 5 minutes)

Lossless is appropriate when every value must survive. Lossy can be useful when small differences are acceptable. Neither is automatically best.

| Requirement | Method |
| --- | --- |
| Fictional measurement values must stay exact | _____ |
| Small preview image; minor detail loss allowed | _____ |
| Text archive must reopen exactly | _____ |

**Do this:**

1. Choose lossless or lossy for each requirement.

2. Explain one choice.

   _________________________

---

## Part 3 – Compare size and quality (about 5 minutes)

**Compression ratio** = original size ÷ compressed size. A larger ratio means more size reduction, but does not by itself prove higher quality.

**Real-life scenario:** The same fictional image is tested. The original is 24 MB; quality scores range from 1 (poor) to 5 (best).

| Variant | Size MB | Quality |
| --- | --- | --- |
| A | 12 | 5 |
| B | 6 | 4 |
| C | 3 | 2 |

**Do this:**

1. Compute each original-to-compressed ratio. Write each answer in the form n:1 (for example, a different file reduced from 30 MB to 10 MB has ratio 3:1).

   _________________________

   _________________________

   _________________________

2. If a file must be 6 MB or less and quality at least 4, select a valid option.

   _________________________

---

## Part 4 – Test a tradeoff (about 5 minutes)

A fair test uses the same source and intended use. Check important features after compression: small labels, fine edges or exact values.

**Do this:**

1. Design one test for a compressed diagram with small labels.

   _________________________

   _________________________

2. State a rejection condition.

   _________________________

---

## Part 5 – Choose under constraints (about 5 minutes)

A suitable result meets mandatory limits before optional improvements are compared. Keep an original because discarded information cannot be recovered simply by decompressing.

**Do this:**

1. Draw a decision tree for choosing a compression method: exact recovery required? If so, use lossless. For either method check size limit and quality, then accept or revise.

   ```
   +-------------------------------------+
   |                                     |
   |                                     |
   |                                     |
   +-------------------------------------+
   ```

2. Explain why the highest compression ratio may be rejected.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish lossless and lossy compression.
- [ ] I can compute a compression ratio.
- [ ] I can apply size and quality limits.
- [ ] I can describe a fair test.
- [ ] I can explain why keeping an original matters.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Compression tradeoffs (Technical). Central topic: Compression tradeoffs. Main technology area: Data compression and quality constraints.*
