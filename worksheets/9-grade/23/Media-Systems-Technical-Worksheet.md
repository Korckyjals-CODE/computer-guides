# Media Systems: Technical Worksheet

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

**What you will learn:** A **media system** captures or creates media. It encodes it (represents it as data), stores or delivers it, then decodes it (interprets the data) and presents it. Components work together to deliver an image, sound or video.

**Do this:**

1. Order the stages: present, capture, encode, deliver, decode.

   _________________________

2. Name one input device for creating an image.

   _________________________

---

## Part 2 – Map functions (about 5 minutes)

**Encoding** represents media in a format; **decoding** interprets its stored representation. Presentation uses the decoded data to display or play the media. Storage holds data, while a transmission path carries it.

**Do this:**

1. Match each function to a stage.

   | Function | Stage |
   | --- | --- |
   | File format created | _____ |
   | File saved | _____ |
   | File sent to viewer | _____ |
   | Player interprets the encoded file | _____ |
   | Screen displays decoded images | _____ |

2. Explain why a player must support the encoded representation.

   _________________________

---

## Part 3 – Compare delivery rates (about 5 minutes)

A fictional video plays encoded data at 4 Mb/s (megabits per second) and the connection supplies 3 Mb/s. A **buffer** temporarily stores data ready for playback. Assume constant rates, no overhead and an initially full buffer, with video continuing.

**Do this:**

1. Compute the rate shortfall.

   _________________________

2. Explain whether uninterrupted playback can continue forever under these assumptions.

   _________________________

---

## Part 4 – Analyze a buffer (about 5 minutes)

The buffer temporarily holds data ahead of playback. With an initial 12-megabit buffer and a **deficit** of 1 Mb/s (consumption minus supply), ideal time to empty = buffer ÷ deficit.

**Do this:**

1. Calculate seconds until empty.

   _________________________

2. If supply becomes 5 Mb/s while consumption stays 4, state whether the buffer grows or shrinks when not full.

   _________________________

---

## Part 5 – Draw and diagnose (about 5 minutes)

A system model can show media capture, encoding, server storage, network, decoding and playback. Observe the failing stage before proposing a change.

**Do this:**

1. Draw the six listed components and data arrows for the 4 Mb/s video from Part 3. Mark the 3 Mb/s connection and add a lower-rate 2 Mb/s copy as an alternative. Label which change affects the buffer.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. State an expected observation after a change and a quality check.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can model capture, encoding, storage and delivery.
- [ ] I distinguish input and output.
- [ ] I can calculate a rate shortfall and reason about playback.
- [ ] I can reason about buffering.
- [ ] I can trace faults through a media pipeline.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Media Systems (Technical). Central topic: Media Systems. Main technology area: Media systems and data flow.*
