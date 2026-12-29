# Complex Systems: Technical Worksheet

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

**What you will learn:** A **complex system** has many connected parts, and the effect of a change may depend on interactions. A model simplifies the system to examine possible outcomes.

**Do this:**

1. Circle a complex-system example: Users, servers, network and demand interacting · An empty box.

2. Name two interacting components.

   _________________________

---

## Part 2 – Trace a bottleneck (about 5 minutes)

A bottleneck is a part that limits the entire system. A fictional service can receive 30 requests per minute, validate 20 and store 25. Assume all requests pass through the three independent stages once, work can flow continuously, and enough requests are available. Maximum steady-state throughput equals the capacity of the slowest stage.

**Do this:**

1. Read these hypothetical stage capacities.

   | Stage | Requests/min |
   | --- | --- |
   | Receive | 30 |
   | Validate | 20 |
   | Store | 25 |

2. Name the bottleneck and write the maximum steady-state completed requests per minute.

   _________________________

   _________________________

---

## Part 3 – Calculate a backlog (about 5 minutes)

Assume 28 requests arrive and exactly 20 are completed per minute for three minutes, initially no backlog. Ignore startup/transition delays. Backlog grows by arrivals minus completed.

**Do this:**

1. Calculate backlog after each minute.

   | Minute | Backlog |
   | --- | --- |
   | 1 | _____ |
   | 2 | _____ |
   | 3 | _____ |

---

## Part 4 – Examine feedback (about 5 minutes)

A growing backlog can increase waiting; users may retry and create more requests. A change such as clear progress feedback can reduce unnecessary retries.

**Do this:**

1. Write one intervention and how it could affect the loop.

   _________________________

   _________________________

2. Explain why increasing the Store stage capacity above 25 requests/min will not raise overall throughput while Validate remains at 20.

   _________________________

---

## Part 5 – Design a monitoring plan (about 5 minutes)

A system model identifies assumptions and measures, such as arrival rate, completed requests and waiting. Use results to test an intervention.

**Do this:**

1. Draw Receive → Validate → Store with the stated capacities; mark the bottleneck, waiting queue, and duplicate-retry feedback. Label one monitoring measure.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one assumption that could fail in a real service and how it might change the model’s estimate.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify interacting components.
- [ ] I can distinguish constraints and feedback.
- [ ] I can trace a causal chain.
- [ ] I can calculate a simple system limit.
- [ ] I can propose monitoring.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Complex Systems (Technical). Central topic: Complex Systems. Main technology area: Complex systems and modeling.*
