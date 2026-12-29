# Protocol Idea: Technical Worksheet

**Grade 6 · Worksheet · About 25 minutes**\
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

**What you will learn:** A **protocol** is an agreed set of rules for communication. It defines how devices format, send and interpret messages. Agreed rules allow separate systems to understand the same information.

**Do this:**

1. Circle a protocol rule: Every message starts with a type · Every computer must be blue.

2. Give one everyday example of an agreed rule.

   _________________________

---

## Part 2 – Follow a format (about 5 minutes)

A fictional message format is TYPE:CONTENT. The type NOTE means a notice and REQ means a request. The colon separates the two **fields** (parts of the message). Example: REQ:MAP asks for a map.

**Do this:**

1. Identify the two fields.

   | Message | Type | Content |
   | --- | --- | --- |
   | NOTE:HELLO | _____ | _____ |
   | REQ:BOOK | _____ | _____ |
   | NOTE:READY | _____ | _____ |

---

## Part 3 – Check confirmations (about 5 minutes)

In this pretend protocol, every valid NOTE or REQ message gets an ACK response with the same content value. For example, NOTE:3 receives ACK:3. The content can be a number or a word; ACK means the message was received. An ACK itself does not require another ACK. This is an acknowledgement of receipt, not a guarantee the message was understood.

**Do this:**

1. Fill the expected acknowledgement.

   | Sent message | Expected response |
   | --- | --- |
   | NOTE:7 | _____ |
   | REQ:9 | _____ |
   | NOTE:4 | _____ |

2. Write what ACK means in this model.

   _________________________

---

## Part 4 – Handle an invalid message (about 5 minutes)

A receiver using TYPE:CONTENT cannot reliably interpret a message with no colon. A protocol can specify an error response rather than guessing. In this model, a message without a colon gets ERR:FORMAT, not ACK. Systems should agree how to handle invalid input.

**Do this:**

1. Circle valid format: NOTE:START · NOTESTART.

2. Explain in writing why both devices should agree on the field separator.

   _________________________

---

## Part 5 – Design an exchange (about 5 minutes)

A protocol can describe message order, acknowledgement and an error response. A two-device diagram can show the rules clearly.

**Do this:**

1. Draw devices A and B. A sends REQ:LIST to B. B acknowledges it and then sends NOTE:LIST back. A acknowledges that notice. Label all four directed message arrows. In a separate line, show B’s response if A sends NOTESTART.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Error response: _________________________

2. Write one rule both devices must follow.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define protocol.
- [ ] I can apply a message format.
- [ ] I can interpret a confirmation.
- [ ] I can identify an invalid message format.
- [ ] I can design a simple protocol.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Protocol Idea (Technical). Central topic: Protocol Idea. Main technology area: Protocols and communication rules.*
