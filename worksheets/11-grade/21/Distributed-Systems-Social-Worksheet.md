# Distributed Systems: Social Worksheet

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

**What you will learn:** A **distributed service** uses several cooperating computers, called nodes. **Partial failure** means some components stop or become unreachable while others keep working.

**Do this:**

1. A fictional schedule service shows an old availability value on one device. Describe a possible effect on a user.

   _________________________

2. Explain why no error screen does not prove data is current.

   _________________________

---

## Part 2 – Communicate state (about 5 minutes)

When data may be **stale** (out of date), users need clear status: pending, last synchronized, or confirmed. A service should avoid representing uncertainty as a final answer.

**Do this:**

1. Choose a better label for an unsynchronized change: pending synchronization · confirmed.

2. Write a helpful notice for someone waiting for confirmation.

   _________________________

---

## Part 3 – Compare service outcomes (about 5 minutes)

Pilot A correctly confirms 45 of 50 fictional requests; B 47 of 50. B has a longer average wait. For accuracy percentage, divide correct by total, then multiply by 100. A percentage-point difference is the larger percentage minus the smaller.

**Do this:**

1. Calculate the rates and percentage-point difference.

   _________________________

   _________________________

   _________________________

2. Identify the tradeoff and one context in which a slower correct confirmation matters.

   _________________________

---

## Part 4 – Protect replicated data (about 5 minutes)

**Replication** means keeping copies of the same data on separate nodes. Extra copies may improve recovery, but they also expand the places where data must be protected. Access should be limited to authorized roles and retention (how long records are kept) should follow an approved policy; protect copies and remove those no longer needed according to that policy.

**Do this:**

1. List two safeguards for fictional backup records and one risk of unnecessary copies.

   _________________________

   _________________________

   _________________________

---

## Part 5 – Design a user-centered policy (about 5 minutes)

A responsible service explains status, avoids duplicate consequences, records corrections, and provides an alternative during an outage.

**Do this:**

1. Sketch a workflow for a fictional room request when nodes disagree: pending state, reconciliation (checking and resolving conflicting versions), confirmed result or help.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Propose a success metric for correctness and a clear condition to pause automatic confirmations.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify human effects of partial failure.
- [ ] I can reason about stale information.
- [ ] I can compare correctness and waiting time.
- [ ] I can protect records in replicated services.
- [ ] I can propose a responsible outage policy.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Distributed Systems (Social). Central topic: Distributed Systems. Main technology area: Distributed systems and user trust.*
