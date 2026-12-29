# Robotics Basics: Technical Worksheet

**Grade 7 · Worksheet · About 25 minutes**\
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

**What you will learn:** A **robot** is a machine that can carry out actions in the physical world under programmed or guided control. Many educational robots use **sensors** to collect information, **controllers** to apply instructions and **actuators** to move or operate parts. A motor is an actuator that can turn a wheel.

**Do this:**

1. Identify which component might turn a wheel: a distance sensor, a controller or a motor. Explain your choice.

   _________________________

---

## Part 2 – Compare inputs and outputs (about 5 minutes)

A sensor detects or measures a condition such as an object’s presence. An **actuator** takes an action such as moving a wheel. The **controller** uses instructions to decide an action based on available information.

**Do this:**

1. Classify the components as sensor, controller or actuator.

   | Component | Role |
   | --- | --- |
   | Controller board | _____ |
   | Wheel motor | _____ |
   | Light sensor | _____ |

2. Write one reason a controller needs an input before deciding whether to move.

   _________________________

---

## Part 3 – Trace a decision rule (about 5 minutes)

In a fictional educational model that sorts colored paper shapes, the robot reads a color label. Rule: if the label is Blue, show Box A; if Green, show Box B; otherwise show Ask for help. The model displays the result instead of moving anything.

**Do this:**

1. Complete the display results.

   | Color label | Displayed result |
   | --- | --- |
   | Green | _____ |
   | Unknown | _____ |
   | Blue | _____ |

2. Explain why the unknown label should not be treated as Blue or Green.

   _________________________

---

## Part 4 – Move on a paper grid (about 5 minutes)

In a 4-column by 3-row paper grid, columns are numbered 1 to 4 left to right and rows 1 to 3 bottom to top. A position (column, row) names a square. Right increases column by 1; Up increases row by 1. Moves that stay within columns 1–4 and rows 1–3 are legal. Start at (1,1).

**Do this:**

1. Use the printed grid to trace the route. Draw a path from Start, then write the position (column, row) after each instruction.

   | Row | Col 1 | Col 2 | Col 3 | Col 4 |
   | --- | --- | --- | --- | --- |
   | 3 | _____ | _____ | _____ | _____ |
   | 2 | _____ | _____ | _____ | _____ |
   | 1 | Start | _____ | _____ | _____ |

   | Instruction | Position (column,row) |
   | --- | --- |
   | Right | _____ |
   | Up | _____ |
   | Right | _____ |
   | Up | _____ |

2. Write one different legal route from (1,1) to the same final location using only Right and Up.

   _________________________

---

## Part 5 – Model feedback (about 5 minutes)

A classroom robotics model can collect an input, apply a decision, display a response and check a new input. Testing known examples and unfamiliar ones helps identify rule mistakes.

**Do this:**

1. Draw a repeated cycle for the Part 3 paper-shape model: color reading → rule → displayed result → next reading. A display can inform a human before selecting the next shape. Write the expected result for Blue and Unknown as two separate test cases.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Blue test: _________________________

   Unknown test: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify common robot components.
- [ ] I can distinguish sensor, controller and actuator roles.
- [ ] I can trace a simplified robot decision rule.
- [ ] I can follow a grid movement sequence.
- [ ] I can model a robot's feedback and test a decision.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Robotics Basics (Technical). Central topic: Robotics Basics. Main technology area: Robotics components, rules and motion models.*
