# Streaming Systems: Technical Worksheet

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

**What you will learn:** A **streaming system** sends encoded media to a player in portions called **segments**. The player stores upcoming segments in a **buffer** and decodes them for display. A **content delivery network (CDN)** may serve stored segments from locations closer to viewers, reducing delay and load on the source system.

**Do this:**

1. Name the component that temporarily stores arrived segments before playback.

   _________________________

2. Identify one reason a CDN may help deliver media efficiently.

   _________________________

---

## Part 2 – Estimate segment size (about 5 minutes)

**Bitrate** is the encoded data per second. For a constant-rate video-only segment, data in megabits (Mb) = bitrate (Mb/s, megabits per second) × duration in seconds. A 4-second segment at 2 Mb/s uses 8 Mb. Ignore overhead.

**Do this:**

1. Calculate each segment size.

   | Bitrate (Mb/s) | Duration (s) | Size (Mb) |
   | --- | --- | --- |
   | 1 | 4 | _____ |
   | 2 | 4 | _____ |
   | 3 | 4 | _____ |

2. State how much more data the largest segment uses than the smallest.

   _________________________

---

## Part 3 – Track playout buffer (about 5 minutes)

Assume a buffer initially holds 6 seconds of video. Each second of playback consumes 1 second of buffered video; a new segment adds its full duration when it arrives. In the table, events are separate and ordered, and none require playback beyond available data.

**Do this:**

1. Complete the remaining amount after each event.

   | Event | Buffer seconds remaining |
   | --- | --- |
   | Play 3 seconds | _____ |
   | Receive 4-second segment | _____ |
   | Play 5 seconds | _____ |
   | Receive 2-second segment | _____ |

2. Identify the smallest remaining buffer in the trace.

   _________________________

---

## Part 4 – Select a sustainable rate (about 5 minutes)

An **adaptive player** may choose between encoded quality levels based on recent **throughput** (data delivered per second) and buffer state. This simplified policy requires the selected bitrate to be no more than half estimated sustainable throughput. Available rates: 1, 2 and 3 Mb/s.

**Do this:**

1. Choose the highest rate allowed by the policy for each estimate.

   | Throughput (Mb/s) | Chosen bitrate (Mb/s) |
   | --- | --- |
   | 6 | _____ |
   | 5 | _____ |
   | 2 | _____ |

2. Explain one reason a real player may switch to a lower rate even before the buffer is empty.

   _________________________

---

## Part 5 – Trace delivery from cache (about 5 minutes)

A CDN **cache** stores copies of previously available segments. A **cache hit** returns a segment already stored there; a **cache miss** may require fetching it from the **origin server**, where the original encoded segments are available. Network delays and available data can affect buffering.

**Do this:**

1. Draw a path from original encoded segments to origin server, CDN cache, viewer device, buffer and decoder. For a missing segment S3, show the viewer requesting it from the CDN cache, the cache fetching it from origin on a miss, and the segment returning through the cache to the player buffer and decoder. Mark one possible delay that may empty the buffer.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify components of a streaming system.
- [ ] I can calculate segment data size.
- [ ] I can explain buffering from arrival and playback times.
- [ ] I can select sustainable encoded rates.
- [ ] I can trace delivery during a cache miss.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Streaming Systems (Technical). Central topic: Streaming Systems. Main technology area: Video streaming systems and delivery infrastructure.*
