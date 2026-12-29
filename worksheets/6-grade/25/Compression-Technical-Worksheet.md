# Compression: Technical Worksheet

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

**What you will learn:** **Video compression** reduces the amount of data needed to represent moving images. A **frame** is one picture in a video. Similar image areas may repeat from one frame to the next. A compressed representation can exploit repetition rather than storing all the information again.

**Do this:**

1. Name one reason a device might need a smaller video file.

   _________________________

---

## Part 2 – Lossless and lossy (about 5 minutes)

**Lossless compression** allows every source value to be recovered exactly. **Lossy compression** may remove or change details to make a smaller file. For example, similar colors may be represented together in lossy video.

**Do this:**

1. A fictional animation has tiny labels on each frame. Choose lossless or lossy compression for its **editing master** (preserved original used for later editing), which must keep every source value including small labels. Explain your choice.

   _________________________

2. Name one possible benefit of a smaller viewing copy.

   _________________________

---

## Part 3 – Represent a frame change (about 5 minutes)

In this paper model each frame has four positions, read left to right. The first frame is A, A, B, B. A following frame is A, C, B, B. Record only the change as (position 2, C). The **decoder** reconstructs a frame by reading the previous frame and applying each recorded change.

**Do this:**

1. Write the change record (position, new value) for each new frame, using the preceding frame. Positions are numbered 1–4 from left to right.

   | Previous frame | New frame | Change record |
   | --- | --- | --- |
   | A, C, B, B | A, C, D, B | _____ |
   | A, C, D, B | E, C, D, B | _____ |

2. Explain why the decoder must know the first complete frame.

   _________________________

---

## Part 4 – Compare storage (about 5 minutes)

Assume each complete frame uses 4 data units. A change frame with one changed position uses 2 units: its position and new value. Four frames are made: the first is complete, and each later frame changes exactly one position. Ignore **headers** (extra data describing the file).

**Do this:**

1. Calculate total data units when all four frames are stored completely, and when the first is complete and the other three are change frames.

   | Method | Data units |
   | --- | --- |
   | Four complete frames | _____ |
   | One complete plus three change frames | _____ |

2. Calculate the number of units saved.

   _________________________

---

## Part 5 – Inspect a result (about 5 minutes)

A compression test requires the same original frames, a known method and checks on the reconstructed result. A small file is not useful if essential content is unreadable.

**Do this:**

1. Consider a dot at positions 1, 2, 3 and 4 in four consecutive frames. Draw a test flow from those original frames to a compressed file and then decoded frames. Mark where you would measure the file size and compare the recovered dot positions with the original sequence.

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

- [ ] I can explain why video is compressed.
- [ ] I can distinguish lossless and lossy compression.
- [ ] I can represent changes between frames.
- [ ] I can compare simplified file sizes.
- [ ] I can plan a video-compression test.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Compression (Technical). Central topic: Compression. Main technology area: Video compression and frame changes.*
