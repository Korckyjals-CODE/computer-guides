# Image Data: Technical Worksheet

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

**What you will learn:** Raster **image data** stores pixel values in a grid. A bit has two possible values, 0 or 1. Bit depth describes how many bits represent a pixel in a simple model.

**Do this:**

1. How many values can one bit represent?

   _________________________

2. Name the two values.

   _________________________

---

## Part 2 – Bits and color values (about 5 minutes)

With n bits, a code has 2 raised to n possible values. A 1-bit image can represent two values; a 2-bit code has four. This simplified model does not define real image file formats.

**Do this:**

1. Complete the table.

   | Bits per pixel | Possible pixel values |
   | --- | --- |
   | 1 | _____ |
   | 2 | _____ |
   | 3 | _____ |
   | 4 | _____ |

2. Explain why assigning colors to codes needs an agreed mapping.

   _________________________

---

## Part 3 – Estimate raw image size (about 5 minutes)

Assume no header, padding or compression. Raw bits = width × height × bits per pixel. Eight bits make one byte.

**Do this:**

1. Calculate ideal raw size.

   | Dimensions | Bits/pixel | Total bits | Bytes |
   | --- | --- | --- | --- |
   | 8×8 | 1 | _____ | _____ |
   | 8×8 | 8 | _____ | _____ |
   | 10×10 | 24 | _____ | _____ |

2. Which example stores the most bytes?

   _________________________

---

## Part 4 – Reconstruct exact values (about 5 minutes)

In a 2-bit grayscale code, 00=white, 01=light gray, 10=dark gray, 11=black. Each row uses four pixel codes separated by spaces.

**Do this:**

1. Draw and shade a 4×2 grid using rows 00 01 10 11 and 11 10 01 00. Label it.

   ```
   +-------------------------------------------+
   |                                           |
   +-------------------------------------------+
   ```

2. Count the black and white pixels.

   _________________________

---

## Part 5 – Design and test data (about 5 minutes)

A data representation needs dimensions, bit depth, code mapping and row order. Without that information, a bit sequence can be ambiguous.

**Do this:**

1. Draw a 4×4 two-value image and write a row code for each row. Define what 0 and 1 mean.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a reconstruction test for a classmate using only your codes and rules.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain pixel data.
- [ ] I can distinguish bit depth and dimensions.
- [ ] I can calculate ideal uncompressed size.
- [ ] I can represent a simple image code.
- [ ] I can test reconstruction.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Image Data (Technical). Central topic: Image Data. Main technology area: Image data and representation.*
