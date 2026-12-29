# Signal processing: Technical Worksheet

**Grade 12 · Worksheet · About 25 minutes**\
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

**What you will learn:** **Signal processing** transforms measured values to extract information or modify a signal. Sampling makes a sequence of values; filtering can reduce or emphasize selected changes.

**Do this:**

1. Name a sensor and describe one quantity it measures.

   _________________________

---

## Part 2 – A simple sampled signal (about 5 minutes)

A sampled signal records values at separate times. With equal time steps, measurements form an ordered sequence. A **moving average** replaces a value with the mean of nearby samples: add the selected values and divide by their count.

**Real-life scenario:** A fictional vibration sensor takes five readings at equal time steps.

| Sample | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Value | 2 | 4 | 9 | 5 | 5 |

**Do this:**

1. Find the highest original value.

   _________________________

2. Compute the mean of samples 1, 2 and 3.

   _________________________

---

## Part 3 – Apply a filter (about 5 minutes)

A centered three-point moving average uses the sample before, the sample itself, and the sample after. For this exercise, keep the first and last samples unchanged and round to one decimal.

**Do this:**

1. Calculate output values for samples 2, 3 and 4 from Part 2 original values.

   _________________________

   _________________________

   _________________________

2. Explain how averaging changes the spike.

   _________________________

---

## Part 4 – Sampling limits (about 5 minutes)

A sampled sequence may miss fast changes. **Aliasing** occurs when sampling too slowly makes a fast change appear to be a different, slower one. For ideal signals containing only frequencies up to f, use a sample rate greater than 2f samples per second. Frequency in hertz (Hz) means cycles per second; sampling rate in Hz means samples per second.

**Do this:**

1. For a 40 Hz highest frequency, choose a sufficient sample rate: 50 Hz · 80 Hz · 100 Hz.

2. Explain why increasing the sample rate can preserve more detail but increase data size.

   _________________________

---

## Part 5 – Compare processing results (about 5 minutes)

Choose processing to fit a goal. A smooth estimate may reduce random noise, but too much smoothing can hide a genuine event.

**Do this:**

1. Draw original and filtered values on axes labeled Sample number (1–5) and Value (0–10). Plot both five-point sequences, keep endpoints from Part 3, and distinguish them with different symbols or line styles.

   ```
   +-------------------------------------+
   |                                     |
   |                                     |
   |                                     |
   +-------------------------------------+
   ```

2. State one situation where keeping an unsmoothed signal matters.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can describe a sampled signal.
- [ ] I can compute a moving average.
- [ ] I can explain effects of smoothing.
- [ ] I can apply a sampling-rate condition.
- [ ] I can compare original and filtered signals and explain when to retain the original.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Signal processing (Technical). Central topic: Signal processing. Main technology area: Discrete signals and signal processing.*
