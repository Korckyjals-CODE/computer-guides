# Distributed Systems: Technical Worksheet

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

**What you will learn:** A **distributed system** contains cooperating components on multiple networked computers. They communicate by messages and may fail independently; a service is not automatically reliable just because it has multiple nodes.

**Do this:**

1. Name one example of cooperating components in a fictional document service.

   _________________________

2. Explain why losing one node may not mean all nodes failed.

   _________________________

---

## Part 2 – Represent data placement (about 5 minutes)

**Replication** stores copies of the same data on multiple nodes. **Partitioning** splits data between nodes. For example, replication can preserve another readable copy after a failure, but needs extra storage and coordination when data changes. A system may use both.

**Do this:**

1. Classify each design.

   | Design | Replication or partitioning |
   | --- | --- |
   | A and B both store all 10 fictional records | _____ |
   | A stores 1–5, B stores 6–10 | _____ |

2. Explain a benefit and a cost of replication.

   _________________________

   _________________________

---

## Part 3 – Reason about failure (about 5 minutes)

Assume two read-only replicated nodes A and B hold identical records, with automatic **failover** (switching service to an available alternative) to B if A stops. In a partitioned alternative, A holds 1–5 and B holds 6–10 only.

**Do this:**

1. If A stops, which records remain readable in each design?

   _________________________

   _________________________

2. Explain why the replication example assumes copies were already synchronized.

   _________________________

---

## Part 4 – Updates and consistency (about 5 minutes)

**Consistency** concerns whether copies follow the same agreed view of data; **availability** concerns whether a service responds. When both replicas can accept updates, they may temporarily disagree if messages are delayed. A design may wait for coordination before confirming an update, or allow local writes and reconcile (resolve conflicting versions) later.

**Do this:**

1. A stores fictional count 9, B stores 10 after delayed synchronization. Explain one risk of displaying the two values as final.

   _________________________

2. Describe one tradeoff between waiting and reconciling later.

   _________________________

---

## Part 5 – Design a testable model (about 5 minutes)

A proposal should specify the role of each node, where data lives, what happens if messages fail, and how a user knows a result is confirmed.

**Do this:**

1. Sketch two replicas and a client, show an update and a delayed message. Mark confirmed vs pending behavior according to your chosen rule.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write two test cases (normal and node or link failure) with expected results. Use fictional data only.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define a distributed system.
- [ ] I can distinguish replication and partitioning.
- [ ] I can describe partial failure.
- [ ] I can reason about consistency and availability.
- [ ] I can design a test for a simple model.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Distributed Systems (Technical). Central topic: Distributed Systems. Main technology area: Distributed systems.*
