# Protocols (Idea): Technical Worksheet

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

**What you will learn:** A **protocol** is an agreed set of rules for communication. It specifies how participants format, interpret and respond to messages. Internet protocols work together to exchange data.

**Do this:**

1. Write one problem if two devices use different message formats.

   _________________________

2. Choose the rule that helps: agreed fields · random field order with no agreement.

   _________________________

---

## Part 2 – Specify message format (about 5 minutes)

A protocol can define **fields** (parts of a message): type tells what kind of message it is, source identifies the sender, destination identifies the receiver, and message ID labels the request. Example: REQ/A/B/01. REQ means request; **ACK** means acknowledgement (confirmation of receipt in this toy protocol). Slashes separate fields in this paper model.

| Message | Type | Source | Destination | ID |
| --- | --- | --- | --- | --- |
| REQ/A/B/01 | _____ | _____ | _____ | _____ |
| ACK/B/A/01 | _____ | _____ | _____ | _____ |

**Do this:**

1. Complete the blank fields, then identify which message acknowledges the request.

   _________________________

---

## Part 3 – Roles of familiar protocols (about 5 minutes)

**IP (Internet Protocol)** addresses identify network interfaces for packet delivery. **HTTP (Hypertext Transfer Protocol)** defines how web requests and responses are interpreted. **TCP (Transmission Control Protocol)** provides reliable, ordered byte streams over a working connection. **UDP (User Datagram Protocol)** sends individual datagrams (messages) without built-in guarantees of delivery or order.

**Do this:**

1. Match the goal to TCP, UDP or HTTP (assume the named behavior is required).

   | Goal | Protocol |
   | --- | --- |
   | Web request semantics | _____ |
   | Reliable ordered byte stream | _____ |
   | Datagrams without built-in delivery guarantee | _____ |

---

## Part 4 – Trace retry logic (about 5 minutes)

For this toy protocol, the sender waits for ACK with the same request ID. A **timeout** is the agreed waiting limit. After timeout it checks status and may retry with the same ID. The receiver keeps a record of processed request IDs for that sender during this exchange; it does not repeat work for an already processed request, but sends another ACK. An ACK never requires another ACK.

**Do this:**

1. REQ 02 arrives twice but ACK was lost. How many times should the receiver process ID 02?

   _________________________

2. Explain how the ID prevents duplicate work.

   _________________________

---

## Part 5 – Design a toy protocol (about 5 minutes)

Agree fields, permitted types, expected response and timeout behavior. A message type not defined by the rules may receive ERR (error) without performing unknown work. This is a paper model, not a replacement for real Internet protocols.

**Do this:**

1. Draw devices A and B exchanging REQ/A/B/03. B processes it once and sends ACK/B/A/03, which is lost. Show timeout/check, retry of REQ with the same ID, and B sending the final ACK without processing twice. Label directions.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write a rule for unknown message types.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define a protocol.
- [ ] I can identify fields in a message format and match protocols to goals.
- [ ] I can trace requests and responses.
- [ ] I can explain acknowledgements and retries.
- [ ] I can design a simple protocol.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Protocols (Idea) (Technical). Central topic: Protocols (Idea). Main technology area: Communication protocols.*
