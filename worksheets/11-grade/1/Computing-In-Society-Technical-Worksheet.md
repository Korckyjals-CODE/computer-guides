# Computing In Society: Technical Worksheet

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

**What you will learn:** Computing in society includes systems that support healthcare, learning, business and transport. A typical service receives inputs through an interface, applies rules on a server, stores records in a database and produces information to support a task.

**Do this:**

1. Circle a system input: An authorized appointment request · A displayed schedule.

2. Name one technical component of an online service.

   _________________________

---

## Part 2 – Trace a transaction (about 5 minutes)

A **transaction** is a group of steps treated as a consistent operation. In a fictional room-booking system, an authorized user submits a room, date and time. The service validates it and atomically checks availability and saves the reservation (no other request can take the same slot between the check and save). Then it returns confirmation; occupied or invalid requests are not saved.

**Do this:**

1. Complete the flow for a valid, free booking in this model.

   | Stage | Example |
   | --- | --- |
   | Input | _____ |
   | Rule or process | _____ |
   | Stored result | _____ |
   | Output | _____ |

---

## Part 3 – Measure technical performance (about 5 minutes)

Fictional service A handles 120 requests; 114 complete correctly. Success rate = successful ÷ total × 100. Service B handles 200 requests; 190 complete correctly. Assume comparable tasks and reporting periods.

**Do this:**

1. Compute success rates.

   | Service | Rate (%) |
   | --- | --- |
   | A | _____ |
   | B | _____ |

2. Compare the rates and the number of requests.

   _________________________

---

## Part 4 – Map dependencies (about 5 minutes)

A shared service may depend on electricity, the network, application code, a database and staff procedures. One component failing can block transactions.

**Do this:**

1. Circle the more informative failure report: “The internet connection is unavailable” · “All information is lost.”

2. Explain why a connectivity failure does not establish that stored records were lost.

   _________________________

---

## Part 5 – Model a useful service (about 5 minutes)

A technical design identifies the input, processing, storage, output and test criteria. A fallback may reduce disruption.

**Do this:**

1. Draw a fictional public-service booking model: interface, validation, database, confirmation, network dependency. If the network fails, show an approved assisted request route with later reconciliation; do not confirm an unchecked slot.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one fictional performance test: number of requests, what counts as success and expected success rate.

   _________________________

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify information system components.
- [ ] I can trace transactions.
- [ ] I can calculate a basic performance measure.
- [ ] I can identify system dependencies.
- [ ] I can assess technical evidence.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Computing In Society (Technical). Central topic: Computing In Society. Main technology area: Computing applications and systems in society.*
