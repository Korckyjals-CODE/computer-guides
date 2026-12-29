# Scaling Networks: Technical Worksheet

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

**What you will learn:** **Scaling** a network means adapting its capacity and design as users, devices or data demand grow. A **bottleneck** is a component whose limited capacity constrains the overall service. More devices do not automatically mean higher useful capacity.

**Do this:**

1. Circle a scaling question: Does capacity meet peak demand? · What color are the network cables?

2. Name one component that could limit traffic.

   _________________________

---

## Part 2 – Model aggregate demand (about 5 minutes)

In a simplified model, each simultaneous user needs 3 Mb/s. Aggregate demand equals user count multiplied by per-user rate. Mb/s means megabits per second.

**Do this:**

1. Calculate demand.

   | Users | Demand (Mb/s) |
   | --- | --- |
   | 10 | _____ |
   | 20 | _____ |
   | 40 | _____ |

---

## Part 3 – Calculate utilization (about 5 minutes)

**Utilization percentage** equals actual carried traffic divided by link capacity times 100. **Offered load** is demand divided by capacity times 100. A fictional 100 Mb/s link can face demand beyond 100%, but actual utilization cannot exceed capacity.

**Do this:**

1. Calculate offered-load percentages.

   | Offered demand (Mb/s) | Demand / capacity (%) |
   | --- | --- |
   | 60 | _____ |
   | 95 | _____ |
   | 120 | _____ |

2. Identify which load exceeds capacity.

   _________________________

3. For that load, can actual utilization exceed 100%? Can you determine exactly how much traffic is carried from demand alone? Explain.

   _________________________

   _________________________

---

## Part 4 – Find the bottleneck (about 5 minutes)

Consider a path through a 100 Mb/s local link, a 40 Mb/s uplink and an 80 Mb/s downstream link. Neglect other overhead. Each data unit traverses all three links, so the smallest capacity limits the ideal path.

**Do this:**

1. Identify the bottleneck and ideal maximum rate.

   _________________________

2. Explain in writing: why might upgrading the 100 Mb/s link alone not improve that path?

   _________________________

---

## Part 5 – Design a scaling test (about 5 minutes)

A test should measure representative loads, response times and failures. It may compare added capacity, reduced peak demand or load distribution. Synthetic tests avoid disturbing users.

**Do this:**

1. Draw the Part 4 fictional path (100, 40 and 80 Mb/s) serving an increasing group of devices. Label the suspected bottleneck, two possible changes and a metric for evaluating each change.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one condition you would hold constant when comparing changes.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain scaling.
- [ ] I can distinguish capacity from demand.
- [ ] I can calculate offered load and distinguish it from actual utilization.
- [ ] I can identify bottlenecks.
- [ ] I can propose capacity tests.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Scaling Networks (Technical). Central topic: Scaling Networks. Main technology area: Network scaling and capacity.*
