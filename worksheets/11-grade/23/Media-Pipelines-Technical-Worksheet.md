# Media Pipelines: Technical Worksheet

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

**What you will learn:** A **pipeline** is an ordered chain of stages. In a media pipeline, capture, processing, encoding, storage and delivery can overlap across successive files. A bottleneck limits sustainable throughput.

**Do this:**

1. Name two stages and describe the output of each.

   _________________________

   _________________________

---

## Part 2 – Establish capacities (about 5 minutes)

Assume independent stages work simultaneously on different files, ample demand and no other delays. One stage handles one file at a time. Capacity in files/minute = 60 ÷ seconds per file.

| Stage | Seconds/file | Capacity files/min |
| --- | --- | --- |
| Read | 3 | _____ |
| Encode | 6 | _____ |
| Store | 4 | _____ |

**Do this:**

1. Calculate each capacity and identify the bottleneck.

   _________________________

   _________________________

---

## Part 3 – Compare improvement (about 5 minutes)

A second identical encoder is added with perfect splitting. Encode capacity doubles; read and store stay the same. Sustainable throughput is the minimum stage capacity.

**Do this:**

1. Compute old and new system capacity.

   _________________________

2. Identify the limiting stage after the change and explain why encoding capacity alone is not the whole system rate.

   _________________________

   _________________________

---

## Part 4 – Validate pipeline output (about 5 minutes)

A pipeline must preserve correctness. A retry after an uncertain response can create duplicate outputs unless work has a unique ID and duplicate processing is avoided.

**Do this:**

1. Describe how to use a fictional file ID and check status before retrying.

   _________________________

   _________________________

2. Name one quality check for output media.

   _________________________

---

## Part 5 – Create a pipeline test (about 5 minutes)

A technical model labels inputs, stage capacities, outputs, failure responses and normal/failure tests. Keep original media protected.

**Do this:**

1. Draw a read → encode → store pipeline with the parallel encoder and retry/review path. Label capacities.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a normal and failed-stage test with expected results.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can model a media pipeline.
- [ ] I can identify stage inputs and outputs.
- [ ] I calculate throughput from stage times.
- [ ] I can distinguish parallelism and bottlenecks.
- [ ] I can specify tests and recovery.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Media Pipelines (Technical). Central topic: Media Pipelines. Main technology area: Media processing pipelines.*
