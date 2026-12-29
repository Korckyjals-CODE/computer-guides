# Encoding: Technical Worksheet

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

**What you will learn:** **Encoding** represents information using a defined set of codes. Digital audio stores measurements of a changing sound signal as numbers. Each measurement is a **sample**. An **encoder** represents the values as codes; a **decoder** uses the rules to read the stored values.

**Do this:**

1. Circle the representation a computer can store directly: a sound wave in the air · a sequence of coded numbers.

2. Name one everyday type of sound that could be encoded.

   _________________________

---

## Part 2 – Match sample codes (about 5 minutes)

In this simplified paper model, four levels are allowed: level 0 = 00, level 1 = 01, level 2 = 10, level 3 = 11. A recorded measurement in this model is assigned the nearest permitted level. Example: a measurement of 1.2 uses level 1 (code 01).

**Do this:**

1. Encode the sequence of levels 3, 1, 0, 2 and decode the code sequence 01 11 00 10.

   | Task | Your sequence |
   | --- | --- |
   | Encode | _____ |
   | Decode | _____ |

---

## Part 3 – Count the levels (about 5 minutes)

A **bit** is a binary digit, 0 or 1. **Bit depth** refers to the number of bits used for each sample. With 2 bits there are 4 possible codes; with 3 bits there are 8. More levels can represent small differences more precisely within the same signal range.

**Do this:**

1. Complete the number of codes. Each extra bit doubles the possibilities.

   | Bits per sample | Possible codes |
   | --- | --- |
   | 1 | 2 |
   | 2 | 4 |
   | 3 | _____ |
   | 4 | _____ |

2. Explain why two close measurements could receive the same level when the permitted levels are far apart.

   _________________________

---

## Part 4 – Estimate data size (about 5 minutes)

In this uncompressed model with one stream of audio samples, total bits = number of samples × bits per sample. A record of 10 samples at 4 bits each occupies 40 bits before any file information is added.

**Do this:**

1. Calculate the size for 8 samples at 2 bits and 8 samples at 3 bits.

   | Samples | Bits per sample | Total bits |
   | --- | --- | --- |
   | 8 | 2 | _____ |
   | 8 | 3 | _____ |

2. Identify which encoding uses more bits, and how many more.

   _________________________

---

## Part 5 – Follow the signal (about 5 minutes)

An encoder converts measured values into codes. A decoder interprets those codes as values. With this paper model, an original measurement between allowed levels is rounded to the nearest level before encoding. Only stored levels can be recovered exactly. The decoded numbers can be used to create an approximate output sound.

**Do this:**

1. Draw and label the path for a fictional door chime: changing sound signal → samples → rounding to permitted levels → encoder (codes) → decoder (stored levels) → approximate output sound. Mark where a difference between original measurements might be lost.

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

- [ ] I can explain how audio is encoded.
- [ ] I can match sample values to binary codes.
- [ ] I can identify bit depth and level count.
- [ ] I can calculate a simple uncompressed data size.
- [ ] I can describe encoding and decoding.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Encoding (Technical). Central topic: Encoding. Main technology area: Digital audio encoding.*
