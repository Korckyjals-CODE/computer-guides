# Media infra: Technical Worksheet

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

**What you will learn:** **Media infrastructure** consists of servers, networks and storage that deliver media to users. Capacity, caching and redundancy affect performance and reliability.

**Do this:**

1. Name two infrastructure components needed to send a video file from a server to a viewer.

   _________________________

---

## Part 2 – Trace a request (about 5 minutes)

An **origin** stores the source media file. A **cache** holds a copy closer to viewers and may answer a request without fetching the file again from the origin. A network carries the response.

**Real-life scenario:** Three learners request the same public instructional clip. The first request fills a nearby cache; subsequent valid requests can use the copy.

**Do this:**

1. A **cache hit** means the requested valid copy is already in the cache. Identify the component that serves a hit and the one that supplies a missing copy.

   _________________________

   _________________________

---

## Part 3 – Estimate network capacity (about 5 minutes)

For independent simultaneous streams at the same constant bit rate, total useful rate = number of streams × rate per stream. Mb/s means megabits per second. Actual demand may include overhead (extra data required by delivery).

| Viewers | Each (Mb/s) | Combined (Mb/s) |
| --- | --- | --- |
| 5 | 3 | _____ |
| 8 | 3 | _____ |
| 12 | 3 | _____ |

**Do this:**

1. Calculate the combined bit rate for each row.

2. With a 30 Mb/s link, which row already exceeds it before overhead?

   _________________________

---

## Part 4 – Recover from failure (about 5 minutes)

**Redundancy** means having separate components that can take over when one fails. A **backup** is a separate verified copy that helps restore lost information. A **failover** component may restore service quickly by taking over an unavailable component’s role.

**Real-life scenario:** A media service has two delivery servers and stores its original media on one disk.

**Do this:**

1. Explain why an extra delivery server alone is not a backup of the master files.

   _________________________

2. Suggest a recovery check after a server fails.

   _________________________

---

## Part 5 – Draw an infrastructure plan (about 5 minutes)

A plan should show where requests travel, where media is stored and what happens when a component fails. Capacity and redundancy address different problems.

**Do this:**

1. Draw viewers, a cache, an origin, a backup location and an alternate delivery route for the service in Part 4. Label each role and the request path.

   ```
   +-------------------------------------+
   |                                     |
   |                                     |
   |                                     |
   +-------------------------------------+
   ```

2. Mark one bottleneck and one recovery measure.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can describe media infrastructure.
- [ ] I can distinguish origin and cache.
- [ ] I can estimate concurrent data rates.
- [ ] I can distinguish redundancy from backups.
- [ ] I can sketch a delivery plan.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Media infra (Technical). Central topic: Media infra. Main technology area: Media delivery infrastructure.*
