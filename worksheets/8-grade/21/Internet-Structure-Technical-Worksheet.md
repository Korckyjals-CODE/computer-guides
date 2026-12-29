# Internet Structure: Technical Worksheet

**Grade 8 · Worksheet · About 25 minutes**\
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

**What you will learn:** The Internet is a **network of networks**. **Endpoints** are devices that send or receive data. **Routers** forward **packets** (small units of data) between networks. For the diagram, A and B are endpoints and an R label indicates a router.

**Do this:**

1. Identify the endpoints and routers in A → R1 → R2 → B.

   _________________________

2. Write the return path from B to A using arrows, assuming every link works in both directions.

   _________________________

---

## Part 2 – Trace a path (about 5 minutes)

Each router forwards packets toward their destination using available routing information. Different paths can exist between networks. In this simplified graph each drawn link works in both directions. A graph represents devices as points and links as connections.

**Do this:**

1. In a fictional graph, links are A—R1, R1—R2, R2—B, R1—R3, R3—B. Draw the graph and trace two possible A-to-B paths.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

---

## Part 3 – Count links (about 5 minutes)

A **hop** here means crossing one link in the drawn model. A route A→R1→R2→B crosses three links.

**Do this:**

1. Count links in each route. For route 3 only, assume that the graph includes an extra R2—R3 link.

   | Route | Link count |
   | --- | --- |
   | A→R1→R2→B | _____ |
   | A→R1→R3→B | _____ |
   | A→R1→R2→R3→B | _____ |

2. Which two routes have equal link counts?

   _________________________

---

## Part 4 – Handle a failure (about 5 minutes)

If a link fails and an alternate route exists, routing may adapt. A **redundant path** is another available path that may help packets reach the destination if a link fails, but cannot guarantee delivery.

**Do this:**

1. If R1—R2 breaks, trace an available path using the original graph.

   _________________________

2. Explain why a broken A—R1 link would isolate A in that graph.

   _________________________

---

## Part 5 – Model an Internet request (about 5 minutes)

A request and response may follow different paths. A simplified diagram can show networks, endpoints and routers without depicting the entire Internet.

**Do this:**

1. Draw endpoint A (browser) in one network and endpoint B (web server) in another. Include two alternative router paths, A→R1→B and A→R2→B, in this simplified model. Mark A—R1 as failed and show the working request path.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Describe a possible response path from B to A that avoids the failed link.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain the Internet as linked networks.
- [ ] I can identify routers and endpoints.
- [ ] I can trace packet paths.
- [ ] I can explain alternative routes.
- [ ] I can model request and response.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Internet Structure (Technical). Central topic: Internet Structure. Main technology area: Internet structure and routing.*
