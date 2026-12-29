# Internet Architecture: Technical Worksheet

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

**What you will learn:** Internet **architecture** is a system of interconnected networks, endpoints and routers using shared protocols. Endpoints run applications; routers move packets between networks.

**Do this:**

1. Distinguish an endpoint's role from a router's forwarding role.

   _________________________

---

## Part 2 – Resolve and connect (about 5 minutes)

**DNS** (Domain Name System) resolves names to information such as IP addresses; **IP** (Internet Protocol) supports addressing and forwarding. In a simplified HTTPS-over-TCP example, a browser resolves a name if needed, establishes **TCP** (Transmission Control Protocol, reliable byte-stream transport) and **TLS** (Transport Layer Security, encryption and authenticated server identity when validated), then exchanges **HTTP** (Hypertext Transfer Protocol) requests and responses.

**Do this:**

1. Write the letters in connection order (assume no cache and a new connection): A Exchange protected HTTP messages; B Resolve domain name; C Establish TCP connection; D Establish TLS.

   _________________________

2. Explain why establishing TLS matters before exchanging private web messages.

   _________________________

3. Match each role to DNS, IP or TCP: name lookup / addressing and forwarding / reliable transport.

   _________________________

---

## Part 3 – Model paths (about 5 minutes)

A fictional graph connects Client—R1, R1—R2, R2—Server, R1—R3, R3—Server. Each link is bidirectional. A route may vary depending on network conditions.

**Do this:**

1. Draw both candidate client-to-server routes and count each route's links.

   ```
   +-------------------------------------------+
   |                                           |
   +-------------------------------------------+
   ```

2. If R1—R2 breaks and all other links work, identify an alternate path.

   _________________________

---

## Part 4 – Evaluate latency (about 5 minutes)

In a simplified model assume sequential per-link delay, no other delay, and independent of data size for this exercise. A millisecond (ms) is one thousandth of a second. Route A has link delays 5, 10, 7 ms; B has 5, 15, 5 ms.

**Do this:**

1. Calculate each one-way sum and difference.

   | Route | Total ms |
   | --- | --- |
   | A | _____ |
   | B | _____ |
   | Difference | _____ |

2. Explain why real response time also depends on factors skipped by the model.

   _________________________

---

## Part 5 – Design for reliability (about 5 minutes)

A design proposal should include an architecture diagram, assumptions, failure cases and measurement criteria. Redundancy helps only where an alternate working path exists.

**Do this:**

1. Sketch the two possible routes from Part 3 between a client network and service network. Label client, server, routers and one failed link. Add a separate arrow from client to DNS for the name lookup.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a normal and outage test with an acceptable outcome for each, and one limitation. Use fictional requests only.

   _________________________

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish endpoint and router functions.
- [ ] I can explain DNS, IP and transport roles.
- [ ] I can trace a simplified web request.
- [ ] I can compare route latency and reason about redundancy.
- [ ] I can propose an architecture with measurable tests.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Internet Architecture (Technical). Central topic: Internet Architecture. Main technology area: Internet architecture.*
