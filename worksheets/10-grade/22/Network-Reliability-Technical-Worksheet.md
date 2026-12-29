# Network Reliability: Technical Worksheet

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

**What you will learn:** **Network reliability** describes how consistently a network delivers the intended service. Useful measures include delivery success, availability and time to recover after a failure. A single observation is not a guarantee of future performance.

**Do this:**

1. Circle a reliability measure: Successful deliveries over attempts · Device case color.

2. Name one network service that needs reliable access.

   _________________________

---

## Part 2 – Compare delivery success (about 5 minutes)

Success percentage equals successful attempts divided by total attempts times 100. Loss percentage equals failed attempts divided by total attempts times 100. Suppose each attempt has exactly one outcome. Failed attempts = total − successful attempts.

**Do this:**

1. Calculate success and loss rates.

   | Link | Total | Successful | Success (%) | Loss (%) |
   | --- | --- | --- | --- | --- |
   | A | 200 | 196 | _____ | _____ |
   | B | 50 | 47 | _____ | _____ |
   | C | 100 | 99 | _____ | _____ |

---

## Part 3 – Measure availability (about 5 minutes)

Availability during an observation is time the service was usable divided by total observation time times 100. In the fictional example, all minutes are accounted for. Available minutes = observed minutes − unavailable minutes.

**Do this:**

1. Calculate availability for each test.

   | Test | Observed (min) | Unavailable (min) | Available (%) |
   | --- | --- | --- | --- |
   | A | 100 | 4 | _____ |
   | B | 200 | 10 | _____ |

2. Write one limitation of comparing observations of different duration.

   _________________________

---

## Part 4 – Reason about redundancy (about 5 minutes)

**Redundancy** means having an alternative component or route available. A backup route can carry traffic if a primary route fails, provided the backup works and the system detects the fault. Routes sharing a failed component may both stop working.

**Do this:**

1. Circle the more independent backup: A second route through different equipment · A second route sharing the same failed link.

2. Explain in writing: why is a backup that has never been tested insufficient evidence of reliability?

   _________________________

---

## Part 5 – Design a resilience test (about 5 minutes)

A network test defines the expected service, records results and separates observations from assumptions. A safe synthetic test can verify alternative routes without affecting real users.

**Do this:**

1. Draw a fictional network connecting a client and server with primary and alternative links. Mark a simulated primary-link fault, expected backup path and two measurements for assessing recovery.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one normal-case control test.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define reliability.
- [ ] I can calculate success and loss rates.
- [ ] I can calculate availability and compare observations.
- [ ] I can model a redundant route.
- [ ] I can propose meaningful tests.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Network Reliability (Technical). Central topic: Network Reliability. Main technology area: Network reliability and metrics.*
