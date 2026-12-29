# Formats: Technical Worksheet

**Grade 8 · Worksheet · About 25 minutes**\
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

**What you will learn:** A video **container** organizes streams of image or sound data and related information, such as duration, into a file. A video **codec** defines a method for encoding and decoding video frames. Container and codec are different; a file name **extension** (such as .mp4) does not prove that a player can decode its contents.

**Do this:**

1. Identify the item that describes how frames are encoded: container · codec.

2. Name one other property a video file can store besides image data.

   _________________________

---

## Part 2 – Read a format matrix (about 5 minutes)

MP4 and WebM are examples of containers. H.264, VP9 and AV1 are examples of video codecs. A device must support the container and the encoded video. In the fictional player below, only the combinations marked Yes are supported.

**Do this:**

1. Inspect the player support table.

   | Candidate | Container | Codec | Supported? |
   | --- | --- | --- | --- |
   | A | MP4 | H.264 | Yes |
   | B | WebM | VP9 | Yes |
   | C | MP4 | AV1 | No |

2. List the two playable candidates and explain why MP4 alone is insufficient to predict playback.

   _________________________

   _________________________

---

## Part 3 – Estimate a file size (about 5 minutes)

For a video-only clip at a constant **bitrate** (encoded data per second), data in kilobits = bitrate (kb/s) × seconds; divide by 8 to get kilobytes (kB). Ignore file overhead. A 10-second clip at 800 kb/s requires 1000 kB.

**Do this:**

1. Calculate the data size of each silent clip.

   | Bitrate (kb/s) | Duration (s) | Size (kB) |
   | --- | --- | --- |
   | 400 | 10 | _____ |
   | 800 | 20 | _____ |

2. Explain which clip uses more data and why.

   _________________________

---

## Part 4 – Remuxing versus transcoding (about 5 minutes)

**Remuxing** copies encoded streams into another compatible container without re-encoding them. **Transcoding** changes the encoded stream, often by decoding and encoding again. Rename alone changes neither component.

**Do this:**

1. A fictional player rejects AV1, but supports H.264 in MP4. Choose whether renaming, remuxing AV1 alone, or transcoding to H.264 with an MP4 container addresses the unsupported codec. Explain.

   _________________________

   _________________________

---

## Part 5 – Design an export test (about 5 minutes)

Compatibility should be verified with the actual player and the intended video file. Preserve the source, select supported container and codec, and check playback duration and clarity.

**Do this:**

1. Draw a workflow from candidate C (MP4 with AV1, 20 seconds, visible labels) to a supported H.264/MP4 viewing copy. Preserve the original and choose an encoding step that changes the unsupported codec. Include a compatibility check, encoding stage if needed, and tests for duration, readable labels and visual clarity.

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

- [ ] I can explain container and codec roles.
- [ ] I can interpret video compatibility information.
- [ ] I can calculate simplified video data size.
- [ ] I can identify what conversion can change.
- [ ] I can plan a compatible export and verification.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Formats (Technical). Central topic: Formats. Main technology area: Video containers, codecs and compatibility.*
