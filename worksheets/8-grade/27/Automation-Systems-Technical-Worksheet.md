# Automation Systems: Technical Worksheet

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

**What you will learn:** An **automation system** performs tasks according to rules with less repeated human action. A **sensor** measures a condition, such as temperature. A timed system follows a schedule; a sensor-based system measures a condition and may change its output according to new readings.

**Do this:**

1. Classify these examples as timed or sensor-based: lights turn off at 6 p.m.; a fictional display changes when measured temperature exceeds a limit.

   _________________________

---

## Part 2 – Identify a control path (about 5 minutes)

The input of a fictional greenhouse display is temperature. The **controller** applies a decision rule to the reading. The **output** is a message shown on the display. The next measurement lets the controller reconsider the message.

**Do this:**

1. Complete the stages.

   | Stage | Information or function |
   | --- | --- |
   | Input | _____ |
   | Rule processing | _____ |
   | Output | _____ |
   | Next sensor reading | _____ |

2. Explain why the controller cannot confidently update its message from a new measurement if that reading is unavailable.

   _________________________

---

## Part 3 – Trace a threshold (about 5 minutes)

A **threshold** is a value that marks when a decision changes. In a fictional display, if temperature is above 28 °C, show Warm; otherwise show Normal.

**Do this:**

1. Write the display in each case.

   | Reading | Displayed result |
   | --- | --- |
   | 28 °C | _____ |
   | 29 °C | _____ |
   | 25 °C | _____ |

2. Explain how above 28 differs from at least 28.

   _________________________

---

## Part 4 – Separate switching thresholds (about 5 minutes)

A **deadband** is a range in which the last state does not change. Separate switching thresholds can prevent rapid switching when the temperature fluctuates near a boundary. In this paper model, readings are whole numbers. Show Warm when a reading is at least 30; switch to Normal when it is at most 28; keep the previous message at 29. Start with Normal.

**Do this:**

1. Trace the message after each reading.

   | Reading | Message after update |
   | --- | --- |
   | 30 | _____ |
   | 29 | _____ |
   | 28 | _____ |
   | 29 | _____ |

2. Explain how the rule behaves differently at 29 depending on the previous message.

   _________________________

---

## Part 5 – Design a test (about 5 minutes)

A sensor-based rule can be tested with ordinary values, boundary values and missing readings. If a reading is missing, show Sensor unavailable without overwriting the last valid Warm or Normal state; when a reading returns, apply the rule using that retained state.

**Do this:**

1. Draw a flowchart for the Part 4 display model. Label the three reading cases and an additional Sensor unavailable message for missing input, leaving the last valid state unchanged. Test a valid reading of 29 after Warm, then a missing reading. Write each displayed output and the retained Warm/Normal state.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Reading 29 (previous Warm): _________________________

   Missing reading: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can distinguish timed and sensor-based automation.
- [ ] I can identify input, rule and output stages.
- [ ] I can trace threshold-based decisions.
- [ ] I can explain why separate thresholds reduce frequent switching.
- [ ] I can diagram an automation rule and predict test outcomes.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Automation Systems (Technical). Central topic: Automation Systems. Main technology area: Automation systems and sensor-based control.*
