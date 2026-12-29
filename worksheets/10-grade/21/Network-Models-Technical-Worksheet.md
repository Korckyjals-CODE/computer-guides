# Network Models: Technical Worksheet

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

**What you will learn:** A layered network model groups communication functions. The conceptual **OSI** (Open Systems Interconnection) model has seven layers. A common four-layer **TCP/IP** (Transmission Control Protocol/Internet Protocol) model uses application, transport, Internet and link; correspondences are approximate.

**Do this:**

1. Explain one benefit of grouping network functions into layers.

   _________________________

2. Name the four TCP/IP layers in top-to-bottom order.

   _________________________

---

## Part 2 – Match functions (about 5 minutes)

The application layer defines rules for services such as HTTP web requests; transport supports communication between programs (such as TCP’s reliable byte stream); the Internet layer uses IP to address and forward packets; the link layer sends local frames, such as over Wi-Fi.

**Do this:**

1. Match each function to the TCP/IP layer.

   | Function | Layer |
   | --- | --- |
   | Web request semantics | _____ |
   | TCP byte stream | _____ |
   | IP packet forwarding | _____ |
   | Wi-Fi local frame transmission | _____ |

2. Explain why a browser's HTTP request still needs lower layers.

   _________________________

---

## Part 3 – Compare models (about 5 minutes)

OSI layers from top: application, presentation, session, transport, network, data link, physical. In a common mapping the top three relate to TCP/IP application, OSI transport to transport, network to Internet, and the bottom two to link.

**Do this:**

1. Fill the mapping.

   | OSI | TCP/IP layer |
   | --- | --- |
   | Application/presentation/session | _____ |
   | Transport | _____ |
   | Network | _____ |
   | Data link/physical | _____ |

2. Is this mapping always exact? Explain.

   _________________________

---

## Part 4 – Encapsulation and faults (about 5 minutes)

**Encapsulation** adds protocol information as data passes down layers. A response moves through networking layers at the receiver. A disconnected cable can stop higher-layer services without proving they are broken.

**Do this:**

1. If the physical link is disconnected, identify the bottom-layer issue.

   _________________________

2. Explain why reinstalling the browser would not necessarily fix it.

   _________________________

---

## Part 5 – Trace a conceptual model (about 5 minutes)

Use the four-layer model to show a web request from a client (requesting device) to a server (service-providing device). This is simplified; physical transmission and real implementations vary.

**Do this:**

1. Draw four stacked boxes on each side. Label layers, connect link-to-link, and show send down and receive up.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Name a protocol or function for each layer in your example.

   Application: _________________________

   Transport: _________________________

   Internet: _________________________

   Link: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain layering.
- [ ] I can distinguish the OSI and TCP/IP models.
- [ ] I can match functions to layers.
- [ ] I can reason about a fault by layer.
- [ ] I can trace a message through a layered model.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Network Models (Technical). Central topic: Network Models. Main technology area: Layered network models.*
