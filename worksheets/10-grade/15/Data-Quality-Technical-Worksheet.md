# Data Quality: Technical Worksheet

**Grade 10 · Worksheet · About 25 minutes**<br>
*Work with pen and paper. Use color pencils if you like. You do not need a computer or the internet.*

---

**Name:** _________________________<br>
**Grade/Section:** _________________________<br>
**Date:** _________________________

---

## How to use this worksheet

- Do the parts **in order** from top to bottom.
- Each part has a **time** so you know how long to spend.
- Read every instruction before you write. You can do this on your own.

---

## Part 1 – What you will learn (about 3 minutes)

**What you will learn:** **Data quality** describes how well data fits its purpose. Key dimensions are **accuracy**, **completeness**, **consistency**, **timeliness**, **validity** and **uniqueness**. Poor quality leads to poor decisions.

**Do this:**

1. **Name** one decision that depends on reliable data.

   _________________________

2. **Circle** the data quality dimension for missing values: Completeness · Timeliness

---

## Part 2 – Dimensions of quality (about 5 minutes)

**Accuracy**: values are correct. **Completeness**: all required values present. **Consistency**: values agree across records and follow shared conventions. **Timeliness**: up to date. **Validity**: follows rules. **Uniqueness**: no unintended duplicate records for the same entity.

**Real-life scenario:** A table lists age = -5, a blank required email and the same student listed twice by mistake.

**Discuss with a partner or reflect in writing:** Which dimensions fail?

_________________________________________

**Do this:** Match each problem to the dimension most directly tested by the stated rule.

| Problem | Dimension |
|---|---|
| Age violates permitted range (−5) | Accuracy · Completeness · Validity · Uniqueness |
| Required email is blank | Accuracy · Completeness · Validity · Uniqueness |
| The same student appears twice | Accuracy · Completeness · Validity · Uniqueness |
| Phone field violates digits-only rule | Accuracy · Completeness · Validity · Uniqueness |

---

## Part 3 – Finding errors (about 5 minutes)

**Profiling** counts blanks, duplicates and unusual values. **Validation rules** such as “age between 3 and 100” reject entries that break stated rules; valid-looking values can still be incorrect.

**Real-life scenario:** A form accepts the date 31 February.

**Critical thinking:** What validation rule would prevent this?

_________________________________________

**Word bank:** Range · Format · Completeness

**Do this:** Match the tool to its use.

| Tool | Use |
|---|---|
| Check ages between 3 and 100 | _____ |
| Require name@domain | _____ |
| Count blank cells | _____ |

---

## Part 4 – Cleaning data (about 5 minutes)

Cleaning includes **checking duplicates**, **fixing formats**, **flagging missing information** and **documenting changes**. Keep the original data and verify any new values.

**Real-life scenario:** A column has USA, U.S.A. and United States.

**Discuss with a partner or reflect in writing:** How would you standardize it?

_________________________________________

**Do this:**

1. **Write** one cleaning step and why it is safe.

   _________________________

2. **Circle** the safer practice: Keep a copy of the raw data · Overwrite without backup

---

## Part 5 – Quality dashboard (about 5 minutes)

Data quality describes whether information is accurate, complete, consistent and useful for its purpose.

**Do this:** Draw three quality indicators for 20 fictional records: 18 complete, 16 valid, 19 unique. Compute each percentage as count ÷ 20 × 100.

```
+-------------------------------------------+
|                                           |
|                                           |
+-------------------------------------------+
```

Explain which one needs attention first.

_________________________

---

## Part 6 – Check what you learned (about 2 minutes)

**Checklist.** Put a ✓ in the box when it is true for you.

- [ ] I know **six quality dimensions**.
- [ ] I can spot **errors**.
- [ ] I can write a **validation rule**.
- [ ] I know to keep **raw data**.
- [ ] I can plan a cleaning step.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Data Quality (Technical). Central topic: Measuring and improving data quality. Main technology area: Data management and analytics.*
