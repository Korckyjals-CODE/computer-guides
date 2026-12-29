# Digital Media Systems: Technical Worksheet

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

**What you will learn:** A digital **media system** may combine creation tools, ingestion (accepting and validating source files), encoding (representing media in a file format), storage, metadata (data about files), distribution and playback. Different components can fail independently. A model should specify assumptions and boundaries.

**Do this:**

1. Name an input and expected output for ingestion and encoding.

   _________________________

   _________________________

---

## Part 2 – Represent sources and derivatives (about 5 minutes)

A **source** is the original media; a **derivative** is a processed copy for a particular purpose. Metadata can identify format, duration, version and authorized use. A catalog references files and their relevant metadata.

**Do this:**

1. Complete two fictional examples.

   | Artifact | Purpose | Metadata field |
   | --- | --- | --- |
   | Source image | _____ | _____ |
   | Small viewing copy | _____ | _____ |

2. Explain why a processed copy should not silently replace the source.

   _________________________

---

## Part 3 – Calculate delivery demand (about 5 minutes)

Assume 20 simultaneous viewers each receive one constant 3 Mb/s stream; 10 others use constant 1 Mb/s streams. Mb/s means megabits per second. Ignore overhead (extra data needed for delivery). Aggregate demand is the sum of rates.

**Do this:**

1. Calculate each group's demand and total Mb/s.

   _________________________

   _________________________

   _________________________

2. A connection supports 60 Mb/s. Calculate demand shortfall and explain why a lower-rate alternative might help.

   _________________________

---

## Part 4 – Analyze dependencies (about 5 minutes)

Two media servers can provide **redundancy** (a working alternative to one failing component) but may share the same storage or authentication service. A failure of a shared dependency may interrupt both. A cached authorized copy may serve limited requests while a source is offline.

**Do this:**

1. Name one shared dependency and one failure test.

   _________________________

2. Explain why redundancy is not a guarantee of availability.

   _________________________

---

## Part 5 – Design an architecture (about 5 minutes)

Specify source protection, derivative generation, catalog, distribution, user access, quality checks and test conditions. Synthetic content avoids exposing personal media.

**Do this:**

1. Draw a system with source store, encoder, derivative store, authorized delivery and player. Add a catalog linked to the files, an alternative authorized distribution path and a review checkpoint.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Define one load-test threshold, one content check and a fallback condition.

   _________________________

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish media system components.
- [ ] I can reason about encoded copies and metadata.
- [ ] I can calculate delivery demand.
- [ ] I can analyze availability and bottlenecks.
- [ ] I can design a testable system.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Digital Media Systems (Technical). Central topic: Digital Media Systems. Main technology area: Digital media system architecture.*
