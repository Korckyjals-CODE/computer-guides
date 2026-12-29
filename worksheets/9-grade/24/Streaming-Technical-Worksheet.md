# Streaming: Technical Worksheet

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

**What you will learn:** **Streaming** delivers media data in small portions for playback as they arrive, instead of requiring every byte before playback starts. Some systems can also save a complete local copy. Playback depends on delivery speed, decoding and temporary storage.

**Do this:**

1. Circle the better example of streaming: playback starts after an initial portion arrives · playback waits for the complete file.

2. State a possible benefit of streaming a long spoken announcement.

   _________________________

---

## Part 2 – Bitrate and transfer (about 5 minutes)

**Bitrate** is the amount of encoded media data per second. A constant audio bitrate of 64 kilobits per second (kb/s) uses 64 × 10 = 640 kilobits over 10 seconds, excluding network overhead. Divide kilobits by 8 for kilobytes (kB).

**Do this:**

1. Calculate data used by these examples.

   | Rate (kb/s) | Time (s) | Data (kilobits) | Data (kB) |
   | --- | --- | --- | --- |
   | 64 | 20 | _____ | _____ |
   | 128 | 20 | _____ | _____ |

2. Which uses more data for the same duration?

   _________________________

---

## Part 3 – Track the buffer (about 5 minutes)

A **buffer** holds media data that has arrived but has not yet played. In this simplified model, playback consumes 2 chunks per second and each row shows chunks arriving during one second. Start with 4 chunks. In this simplified model each second’s arriving chunks become available before that second’s playback. Remaining = prior buffer + arrivals − 2. The examples never require consumption beyond the data available.

**Do this:**

1. Complete the buffer at the end of each second.

   | Second | Arriving chunks | Chunks remaining |
   | --- | --- | --- |
   | 1 | 3 | _____ |
   | 2 | 1 | _____ |
   | 3 | 0 | _____ |
   | 4 | 2 | _____ |

2. Identify whether the buffer ever runs out in this sequence.

   _________________________

---

## Part 4 – Adjust the rate (about 5 minutes)

An **adaptive system** can choose a lower encoded bitrate when estimated **throughput** (delivered data per second) falls. Real systems also leave spare capacity for overhead and variation. In this paper model, choose the largest rate strictly below the stated throughput from 48, 96 and 160 kb/s.

**Do this:**

1. Choose the highest allowed rate for each estimate. Explain why leaving spare capacity can reduce interruptions.

   | Available throughput | Chosen rate |
   | --- | --- |
   | 200 kb/s | _____ |
   | 120 kb/s | _____ |
   | 70 kb/s | _____ |

   Spare capacity helps because: _________________________

2. Explain why a lower encoded bitrate may preserve less audio detail, even if it helps avoid interruptions.

   _________________________

---

## Part 5 – Design a trace (about 5 minutes)

A streaming path includes a source, encoded portions, network delivery, a playback buffer, a decoder and output. A sudden loss of throughput may deplete the buffer before the system adapts.

**Do this:**

1. Sketch the path for an invented spoken weather update: source → encoded chunks → network → playback buffer → decoder → audio output. Mark the player requesting a lower rate if throughput falls. In a test start with 4 chunks, receive no new chunks, and consume 2 per second; state when the buffer reaches zero.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Interruption test result: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish streaming from downloading first.
- [ ] I can calculate data transferred at a given bitrate.
- [ ] I can explain buffer behavior.
- [ ] I can compare adaptive rates with available throughput.
- [ ] I can design a simple streaming trace.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Streaming (Technical). Central topic: Streaming. Main technology area: Audio streaming and network delivery.*
