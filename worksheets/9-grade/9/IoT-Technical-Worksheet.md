# IoT: Technical Worksheet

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

**What you will learn:** The **Internet of Things (IoT)** connects physical devices to exchange data with other devices or services. An IoT device can be part of a larger system. A fictional school energy system combines temperature sensors, local controllers and a remote dashboard.

**Do this:**

1. Name two kinds of readings a fictional school energy system might use and one benefit of combining them.

   _________________________

   _________________________

   _________________________

---

## Part 2 – Divide the jobs (about 5 minutes)

A sensor measures; a local controller applies rules inside a building; a dashboard presents information. In this fictional system, room sensors send readings to a local controller, which decides whether to adjust heat and sends periodic summaries to the dashboard through a network.

**Do this:**

1. Choose Sensor, Local controller or Dashboard for each job in this model.

   | Job | Component |
   | --- | --- |
   | Measure room temperature | _____ |
   | Decide heat adjustment using target | _____ |
   | Show room summaries to authorized staff | _____ |

2. Explain one benefit of sending a periodic summary instead of every raw reading.

   _________________________

---

## Part 3 – Depend on the right link (about 5 minutes)

A **dependency** exists when one part needs another. The local controller in this example runs with power and local sensor readings even when its internet link fails. The remote dashboard receives no new data until reconnecting and should mark its display outdated (not current). Basic building functions must not depend on remote services.

**Do this:**

1. Decide whether the following fictional functions must remain local or can wait for the internet; explain why.

   | Function | Local or wait? | Reason |
   | --- | --- | --- |
   | Maintain approved temperature settings | _____ | _____ |
   | Send yesterday’s energy summary to dashboard | _____ | _____ |
   | Update local lighting from approved controls | _____ | _____ |

---

## Part 4 – Use shared meanings (about 5 minutes)

**Interoperability** means devices can work together when their interfaces, message formats and meanings are agreed. A usable reading identifies its source, measurement or status, unit if needed, and time. An unknown value is not zero.

**Do this:**

1. Assume all messages are from the same date and the sensor labels are known. Mark each as Complete or Missing details for a room-temperature dashboard; describe what is missing.

   | Message | Status | Missing? |
   | --- | --- | --- |
   | Room A, 21°C, 16:05 | _____ | _____ |
   | Sensor 7: 1 | _____ | _____ |
   | 22°C, 16:15 | _____ | _____ |

---

## Part 5 – Map and test (about 5 minutes)

A diagram makes dependencies visible. When internet access fails, local control should continue, while remote summaries are marked outdated until a fresh update arrives.

**Do this:**

1. Draw sensor → local controller → local heater and controller → internet link → remote dashboard. Mark the internet link interrupted and what still works. Label one reading and one summary.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write an outage test with its expected local and dashboard results.

   _________________________

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain IoT and a benefit of combined readings.
- [ ] I can assign sensing, control and dashboard roles.
- [ ] I can distinguish local functions from remote dependencies.
- [ ] I can identify what a shared data message needs.
- [ ] I can diagram and plan an outage test.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on IoT (Technical). Central topic: IoT. Main technology area: Connected systems and networks.*
