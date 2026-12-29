# Data Architecture: Technical Worksheet

**Grade 12 · Worksheet · About 25 minutes**<br>
*Work with pen and paper. Use color pencils if you like. You do not need a computer or the internet.*

---

**Name:** _________________________<br>
**Grade/Section:** _________________________<br>
**Date:** _________________________

---

## How to use this worksheet

- Do the parts **in order** from top to bottom.
- Each part has a **time** so you know how long to spend.
- Read every instruction before you write. You can do this on your own.

---

## Part 1 – What you will learn (about 3 minutes)

**What you will learn:** **Data architecture** is the blueprint for how data is collected, stored, integrated, and delivered. Core pieces: **sources**, **pipelines (ETL: extract, transform, load)**, **databases**, **data warehouses** and **lakes**, and **access layers**.

**Do this:**

1. **Name** one system whose data you would connect to another.

   _________________________

2. **Circle** the process that Extracts, Transforms, and Loads data: ETL · FTP

---

## Part 2 – Core components (about 5 minutes)

**Sources** produce data. **ETL pipelines** extract, transform and load data. **Warehouses** typically organize structured data for analysis, while **data lakes** can hold data in many raw or processed formats.

**Real-life scenario:** A store sends sales data through an ETL pipeline into a warehouse.

**Discuss with a partner or reflect in writing:** Why clean data before loading it?

_________________________________________

**Do this:** Match each role to a component. Circle one.

| Role | Component |
|---|---|
| Produces data | Source · Pipeline · Warehouse · Lake |
| Moves and cleans data | Source · Pipeline · Warehouse · Lake |
| Stores structured data for analysis | Source · Pipeline · Warehouse · Lake |

---

## Part 3 – Design principles (about 5 minutes)

Good architecture is **scalable** (grows with demand), **secure** (protects data and services), **reliable** (works as expected), and **governed** (managed with clear rules and responsibility). Trade-offs include cost versus speed.

**Real-life scenario:** A company must handle ten times more data next year.

**Critical thinking:** Which principle matters most here?

_________________________________________

**Word bank:** *Scalable* · *Secure* · *Reliable* · *Governed*

**Do this:** Write the principle that matches.

| Need | Principle |
|---|---|
| Grow with demand | _____ |
| Protect from attacks | _____ |
| Continue serving essential tasks when a component fails | _____ |

---

## Part 4 – Integration and quality (about 5 minutes)

Combining systems needs shared **definitions** (common meanings), **master data** (authoritative core records), and **quality checks** so reports agree.

**Real-life scenario:** Sales and finance report different customer counts.

**Discuss with a partner or reflect in writing:** How would architecture help?

_________________________________________

**Do this:**

1. **Write** one step to make two systems agree on customer data.

   _________________________

2. **Circle** the stronger fix: A governed authoritative record per customer · Two unrelated inconsistent lists

---

## Part 5 – Architecture diagram (about 5 minutes)

Data architecture connects sources, storage, processing and users so information flows reliably.

**Do this:** Draw a diagram with two sources, a pipeline, a warehouse, and a dashboard.

```
+-------------------------------------------+
|                                           |
|                                           |
+-------------------------------------------+
```

Write one risk and how you would reduce it.

_________________________

---

## Part 6 – Check what you learned (about 2 minutes)

**Checklist.** Put a ✓ in the box when it is true for you.

- [ ] I know **ETL**.
- [ ] I know **warehouse** versus **lake**.
- [ ] I know key **principles**.
- [ ] I can plan **integration**.
- [ ] I can draw an **architecture**.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Data Architecture (Technical). Central topic: Designing data architecture. Main technology area: Data engineering and enterprise systems.*
