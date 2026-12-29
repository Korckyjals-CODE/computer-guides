# Global Systems: Technical Worksheet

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

**What you will learn:** **Global digital systems** connect devices and services across many networks and regions. Routing moves data through interconnected networks. A service may use distributed resources and alternative paths to manage demand and failures. A model simplifies real systems.

**Do this:**

1. Circle a relevant component: Interconnected networks · A single disconnected desktop.

2. Name one service used across regions.

   _________________________

---

## Part 2 – Map a distributed service (about 5 minutes)

A user device accesses a local network; interconnected networks carry requests to a service. The service may have multiple locations, each serving users or storing approved data. Routing and service logic affect where a request goes. A client application creates the request and displays the answer; networks carry it; a service server handles it.

**Do this:**

1. Match each role to a component.

   | Role | Component |
   | --- | --- |
   | Creates a request | _____ |
   | Carries request between regions | _____ |
   | Handles a service request | _____ |
   | Shows the response | _____ |

---

## Part 3 – Compare latency (about 5 minutes)

In a fictional model, end-to-end one-way **latency** (time delay) is the sum of delays along a path. Route A has delays of 12, 35 and 18 ms. Route B has 20, 20 and 20 ms. Neglect processing and queueing not included in these numbers.

**Do this:**

1. Calculate modeled latency.

   | Route | Total (ms) |
   | --- | --- |
   | A | _____ |
   | B | _____ |

2. Circle the lower modeled latency: A · B.

---

## Part 4 – Reason about shared dependencies (about 5 minutes)

Two regional service sites may look independent but rely on a shared authentication service (which verifies identity) or network link. A shared failure can affect both. **Redundancy** means providing an alternative component or path that can serve when another fails. It is useful only if the alternate service meets requirements and can be reached.

**Do this:**

1. Circle a shared dependency: Both sites need one unavailable login service · One user changes screen brightness.

2. Explain in writing: why is lower latency not the only criterion for global resilience?

   _________________________

---

## Part 5 – Design a global service model (about 5 minutes)

A useful technical model labels user regions, networks, service locations, shared dependencies and alternative paths. Testing uses synthetic requests and includes normal and failure cases.

**Do this:**

1. Draw a fictional service serving two user regions from two sites. Mark one shared dependency, one independent fallback that meets authorization requirements and where you would measure latency and successful access.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one resilience test and its expected outcome.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can describe global system components.
- [ ] I can model latency across links.
- [ ] I can compare route performance.
- [ ] I can explain shared dependencies.
- [ ] I can design a global-system test.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Global Systems (Technical). Central topic: Global Systems. Main technology area: Global communication systems and resilience.*
