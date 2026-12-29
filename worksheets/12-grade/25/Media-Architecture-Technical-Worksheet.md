# Media architecture: Technical Worksheet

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

**What you will learn:** **Media architecture** describes how components are arranged and communicate. A design can separate capture, processing, storage and delivery so that each stage meets its own constraints.

**Do this:**

1. State one advantage of separating media processing from delivery.

   _________________________

---

## Part 2 – Choose processing placement (about 5 minutes)

A device can process media locally, or send it to a service. Local processing can reduce transmission and continue without a network; remote processing can use shared capacity but requires a reliable connection.

| Requirement | Likely placement |
| --- | --- |
| Continue without internet | _____ |
| Several studios share one powerful processor | _____ |
| Avoid transferring sensitive raw records | _____ |

**Do this:**

1. Choose local or remote for each case; name one condition that could change a choice.

   _________________________

---

## Part 3 – Size an architecture (about 5 minutes)

A queue holds jobs waiting for processing. If 18 jobs arrive each minute and a busy worker completes 12, the waiting queue grows by 6 per minute. Treat arrivals and completions as continuous rates in this model. Parallel independent workers add their capacities when no other bottleneck limits them.

**Real-life scenario:** A fictional animation service processes identical tasks continuously; ignore startup effects.

**Do this:**

1. Compute backlog after 4 minutes when the queue starts empty.

   _________________________

2. If a second identical worker is added, calculate combined capacity and decide if it exceeds arrivals.

   _________________________

   _________________________

---

## Part 4 – Separate services and recovery (about 5 minutes)

A durable source store, a processing queue and output delivery serve different roles. Services should handle retry without confusing incomplete outputs with valid results. Use a stable job ID, incomplete/pending status, verify a completed output before publishing, and enforce one approved final record per job ID.

**Real-life scenario:** A worker stops halfway through converting a training video.

**Do this:**

1. Describe how to label an incomplete output so delivery does not publish it as complete.

   _________________________

2. Suggest one way to retry processing while preventing duplicate final records.

   _________________________

---

## Part 5 – Draw an architecture with tradeoffs (about 5 minutes)

Architecture decisions relate constraints to components. Mark data flows, queue limits, storage and the point where a completed output becomes available.

**Do this:**

1. Sketch a capture → queue → worker → verified output → viewer design. Add a retry route, source store and a gate that publishes only verified complete output.

   ```
   +-------------------------------------+
   |                                     |
   |                                     |
   |                                     |
   +-------------------------------------+
   ```

2. Explain one risk if processing and delivery share the same overloaded service.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain media architecture.
- [ ] I can compare local and remote processing.
- [ ] I can calculate queue growth.
- [ ] I can plan retries and verification.
- [ ] I can link design to constraints.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Media architecture (Technical). Central topic: Media architecture. Main technology area: Media system architecture and design constraints.*
