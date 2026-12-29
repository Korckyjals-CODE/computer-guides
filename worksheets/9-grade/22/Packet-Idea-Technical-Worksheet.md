# Packet Idea: Technical Worksheet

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

**What you will learn:** A **packet** is a small unit of data sent through a network. A packet usually contains data and control information. Dividing a message into units allows transfer over network links; receivers or higher-level protocols may reconstruct the message.

**Do this:**

1. Circle the packet idea: Divide a large message into smaller units · Send only a file name with no data.

2. Name one kind of data transferred through a network.

   _________________________

---

## Part 2 – Identify packet fields (about 5 minutes)

A fictional packet **header** holds control information: destination, sequence number (position in the message) and length. The **payload** holds the message data. Real header fields depend on the protocol.

**Do this:**

1. Classify each field as header or payload.

   | Field | Part |
   | --- | --- |
   | Destination address | _____ |
   | Piece of an image | _____ |
   | Sequence number | _____ |
   | Length of data | _____ |

---

## Part 3 – Reassemble a message (about 5 minutes)

An illustrative message has three packets. Each has a sequence number and a piece of text. The receiver puts them in order to rebuild the message. A missing piece must be handled by the protocol or application.

**Do this:**

1. Read the received pieces.

   | Row | Sequence | Payload |
   | --- | --- | --- |
   | A | 3 | DAY |
   | B | 1 | SUN |
   | C | 2 | NY |

2. Write the row letters in sequence order.

   _________________________

3. Write the reconstructed word by joining the payloads without spaces.

   _________________________

---

## Part 4 – Calculate overhead (about 5 minutes)

In a simplified design, one packet carries a 100-byte payload and a 20-byte header. **Overhead** is extra data needed to manage delivery, such as these headers. Total size equals payload plus header. More packets can add more repeated headers.

**Do this:**

1. Calculate total transmitted bytes.

   | Packets | Total payload (bytes) | Total header (bytes) | Total (bytes) |
   | --- | --- | --- | --- |
   | 1 | 100 | 20 | _____ |
   | 2 | 200 | 40 | _____ |
   | 5 | 500 | 100 | _____ |

2. Explain why header information is necessary even though it adds bytes.

   _________________________

---

## Part 5 – Model packet delivery (about 5 minutes)

A network diagram can show packets taking different paths and arriving in an unexpected order. Sequence information helps a receiver reassemble them. Not every packet protocol guarantees recovery from loss.

**Do this:**

1. Draw a sender transmitting the three numbered SUNNYDAY pieces from the earlier example through two paths. Show packets 1 and 3 arriving while packet 2 is missing. Show a reliable protocol requesting packet 2 again, then reconstructing the original message after it arrives.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one test of successful reassembly.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain why a message may be split into packets.
- [ ] I can distinguish header and payload.
- [ ] I can reorder packets.
- [ ] I can calculate total transmitted bytes from payload and overhead.
- [ ] I can model loss and reassembly.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Packet Idea (Technical). Central topic: Packet Idea. Main technology area: Packets and message reassembly.*
