# System Design: Technical Worksheet

**Grade 9 · Worksheet · About 25 minutes**\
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

**What you will learn:** **System design** describes components, how they exchange information and how the whole system achieves a goal. A clear boundary distinguishes the system from its environment.

**Do this:**

1. Circle a system component: Database · A random wall color.

2. Name a system and its goal.

   _________________________

---

## Part 2 – Identify components (about 5 minutes)

A school booking system can include interface, server, database and authentication. Each has a role.

**Do this:**

1. Match components to roles.

   | Role | Component |
   | --- | --- |
   | Shows available slots | _____ |
   | Checks booking rules | _____ |
   | Stores confirmed records | _____ |
   | Checks identity | _____ |

---

## Part 3 – Trace information (about 5 minutes)

A booking request travels from interface to server; the server checks availability and stores a valid reservation. It returns a confirmation to the interface.

**Do this:**

1. Order the steps.

   | Step | Order |
   | --- | --- |
   | Store reservation | _____ |
   | Submit request | _____ |
   | Return confirmation | _____ |
   | Check availability | _____ |

---

## Part 4 – Test failure cases (about 5 minutes)

If the network fails, the system should not claim the booking was saved. If a slot is already taken, it should report conflict.

**Do this:**

1. Write the expected response.

   | Case | Response |
   | --- | --- |
   | Network unavailable before save | _____ |
   | Slot taken | _____ |
   | Valid free slot | _____ |

---

## Part 5 – Sketch a system (about 5 minutes)

A system diagram helps show dependencies and error paths. Plan a booking system using fictional data.

**Do this:**

1. Draw four components and arrows for request, validation, storage and response.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Discuss or reflect: Why should a server check availability even if the page shows it as free?

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify components.
- [ ] I can understand input and output.
- [ ] I can map dependencies.
- [ ] I can test failure scenarios.
- [ ] I can explain a design choice.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on System Design (Technical). Central topic: System Design. Main technology area: System design and architecture.*
