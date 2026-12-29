# Modeling: Technical Worksheet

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

**What you will learn:** A **data model** represents a real situation using entities, attributes and relationships. It includes relevant information, not every detail of reality.

**Do this:**

1. Circle an entity for an inventory: Equipment item · A random screen color.

2. Name a system that could be modeled.

   _________________________

---

## Part 2 – Select attributes (about 5 minutes)

An entity represents a type of object; attributes describe it. A key identifies one record uniquely, such as Room ID. For a room reservation model, a Room entity could have Room ID and capacity.

**Do this:**

1. Suggest useful attributes.

   | Entity | Attribute 1 | Attribute 2 |
   | --- | --- | --- |
   | Room | _____ | _____ |
   | Reservation | _____ | _____ |

---

## Part 3 – Relate entities (about 5 minutes)

A room may have zero or many reservations; a reservation belongs to exactly one room. Use unique IDs to link records without duplicating room details. Room A has ID A; Room B has ID B.

**Do this:**

1. Complete links for examples.

   | Reservation | Room ID |
   | --- | --- |
   | R01 uses Room A | _____ |
   | R02 uses Room B | _____ |
   | R03 uses Room A | _____ |

---

## Part 4 – Test constraints (about 5 minutes)

A data model defines constraints that the saving system must enforce. A reservation needs a known Room ID and valid start/end times. For bookings on the same date in the same room, one cannot overlap another; ending exactly when another starts is allowed.

**Do this:**

1. Circle invalid data: Room A booked 9–10 and 10–11 · Room A booked 9–10 and 9:30–10:30.

2. Explain what the reservation service must check when saving a new booking to enforce the modeled constraints.

   _________________________

---

## Part 5 – Sketch a model (about 5 minutes)

A diagram helps communicate data entities and relationships. Show keys, attributes, and the one-to-many relationship.

**Do this:**

1. Draw Room (unique Room ID, capacity) and Reservation (unique Reservation ID, Room ID, date, start/end). Label each key and the link from one Room to zero or many Reservation records.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

2. Write one limitation if the model does not include room closures.

   _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify entities.
- [ ] I can select useful attributes.
- [ ] I can define relationships.
- [ ] I can test a model.
- [ ] I can describe a model's limits.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Modeling (Technical). Central topic: Modeling. Main technology area: Data modeling and representation.*
