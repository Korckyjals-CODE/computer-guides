# CPU & Memory: Technical Worksheet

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

**What you will learn:** The **CPU** executes instructions. Registers and caches provide small, fast working storage; RAM supports active programs and is typically volatile (loses its contents without power); persistent storage retains saved files. A memory hierarchy balances speed, capacity and cost.

**Do this:**

1. Circle the volatile working memory: RAM · Saved SSD file.

2. Name one smaller, faster storage level used by a CPU.

   _________________________

---

## Part 2 – Trace an operation (about 5 minutes)

A conceptual CPU loads two values into registers, performs an arithmetic operation and writes a result. Start with R1, R2 and R3 empty. Load 8 into R1, 3 into R2, then store R1−R2 in R3.

**Do this:**

1. Record results.

   | Action | Result |
   | --- | --- |
   | Load R1 | _____ |
   | Load R2 | _____ |
   | Subtract into R3 | _____ |

---

## Part 3 – Compare latency (about 5 minutes)

In an illustrative model, cache access takes 2 ns and RAM access takes 60 ns. In this simplified model, ns means nanoseconds. A cache hit finds requested data in the cache. Assume 100 independent cache hits (2 ns each) and 10 direct RAM accesses (60 ns each), sequentially with no overlap or extra overhead. Multiply count by latency, then sum both groups.

**Do this:**

1. Calculate illustrative times.

   | Access group | Total time (ns) |
   | --- | --- |
   | 100 cache accesses | _____ |
   | 10 RAM accesses | _____ |
   | Combined | _____ |

---

## Part 4 – Consider limits (about 5 minutes)

RAM normally loses current data when powered off; storage retains saved files. A cache holds copies of recently or predictably accessed data to reduce time spent accessing slower levels.

**Do this:**

1. Circle a correct conclusion: More RAM always makes every operation instantaneous · A cache hit can reduce access latency.

2. Explain why this illustrative calculation is not a measured benchmark of real hardware.

   _________________________

---

## Part 5 – Map the hierarchy (about 5 minutes)

A simplified hierarchy orders registers and cache near the CPU, followed by RAM and persistent storage. Different sizes and speeds serve different functions.

**Do this:**

1. Draw four levels from fastest/smallest to typically slowest/largest: registers, cache, RAM and persistent storage. Label the capacity and access-speed trends.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one factor that may change performance besides the CPU clock rate.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain CPU and memory roles.
- [ ] I can trace a simplified operation.
- [ ] I can compare memory speed and capacity.
- [ ] I can identify volatile and persistent data.
- [ ] I can estimate memory access time in a simplified model.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on CPU & Memory (Technical). Central topic: CPU & Memory. Main technology area: CPU operations and memory hierarchy.*
