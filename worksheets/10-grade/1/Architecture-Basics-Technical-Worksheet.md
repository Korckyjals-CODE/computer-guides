# Architecture Basics: Technical Worksheet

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

**What you will learn:** **Architecture** is how a computer's components are organized. In a stored-program system the central processing unit (CPU) fetches instructions from memory, decodes them, obtains any operands needed and executes operations. RAM holds active code and data.

**Do this:**

1. Circle the hardware that executes instructions: CPU · Saved spreadsheet file.

2. Name a component that stores working data.

   _________________________

---

## Part 2 – Organize the architecture (about 5 minutes)

RAM holds active data and code; long-term storage retains files. A bus or interconnect carries data and control signals between components. Input/output (I/O) connects devices that send or receive information.

**Do this:**

1. Complete the roles.

   | Component | Primary role |
   | --- | --- |
   | RAM | _____ |
   | Storage | _____ |
   | Bus/interconnect | _____ |
   | Input/output | _____ |

---

## Part 3 – Follow an instruction cycle (about 5 minutes)

A simplified CPU fetches instructions, decodes what to do, executes the operation and stores a result. Registers are small, fast storage locations inside the CPU. In this simplified model, registers A and B already contain 4 and 6; the instruction ADD A, B into C means add those values and store the sum in register C.

**Do this:**

1. Fill the cycle.

   | Stage | What happens? |
   | --- | --- |
   | Fetch | _____ |
   | Decode | _____ |
   | Execute | _____ |
   | Result in C | _____ |

---

## Part 4 – Analyze a bottleneck (about 5 minutes)

In an idealized uninterrupted file transfer, a storage interface transfers 50 MB each second (MB means megabytes). Time in seconds = size ÷ transfer rate. The same file may take longer in reality.

**Do this:**

1. Calculate ideal times.

   | Size (MB) | Time (s) |
   | --- | --- |
   | 100 | _____ |
   | 250 | _____ |
   | 500 | _____ |

2. Explain why observed time may be longer than this estimate (e.g., other tasks or transfer setup).

   _________________________

---

## Part 5 – Map the architecture (about 5 minutes)

A block diagram shows relationships between CPU, memory, storage and input/output. The actual hardware may be more complex.

**Do this:**

1. Draw a block model showing user input to open a document, storage → RAM, CPU/program processing the data, and output to display; label data paths and interconnect.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. A bottleneck limits overall performance. Name one possible bottleneck in opening the document and one measurement to test it under comparable conditions.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish processor, memory and storage.
- [ ] I can describe bus and I/O roles.
- [ ] I can model fetch, decode and execute.
- [ ] I can estimate a storage transfer time.
- [ ] I can analyze a bottleneck.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Architecture Basics (Technical). Central topic: Architecture Basics. Main technology area: Computer architecture and instruction execution.*
