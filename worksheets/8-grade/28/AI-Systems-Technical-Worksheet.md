# AI Systems: Technical Worksheet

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

**What you will learn:** An **artificial intelligence (AI) system** may combine input data, a trained model, processing rules and an **interface** (the part people interact with) that presents predictions. A **classifier** assigns an input to a category. A **trained model** uses patterns learned from examples. The model produces an output based on patterns in data; a human review process can help correct uncertain or mistaken decisions.

**Do this:**

1. Name one suitable input and output for a fictional classifier that identifies reusable paper cards by their category.

   _________________________

   _________________________

---

## Part 2 – Trace a system (about 5 minutes)

Imagine a classifier that reads printed geometric symbols and predicts Circle or Not circle. It produces a model score from 0 to 1 for Circle. A processing rule assigns scores below 0.55 to Not circle and scores at or above 0.55 to Circle. These illustrative **model scores** indicate the model’s output for Circle, not necessarily the actual probability of being a circle. The boundary value 0.55 is the decision **threshold**.

**Do this:**

1. Apply the stated processing rule.

   | Model score | Assigned category |
   | --- | --- |
   | 0.70 | _____ |
   | 0.30 | _____ |
   | 0.55 | _____ |

2. State the assigned category at the threshold value.

   _________________________

---

## Part 3 – Examine errors (about 5 minutes)

For this model, Circle is the positive category. A **false positive** means it predicts Circle for a card that is not a circle. A **false negative** means the system predicts Not circle for an actual circle. These definitions depend on which category is designated positive.

**Do this:**

1. Classify each outcome as Correct, False positive or False negative.

   | Assigned category | Actual category | Outcome |
   | --- | --- | --- |
   | Circle | Not circle | _____ |
   | Not circle | Not circle | _____ |
   | Not circle | Circle | _____ |
   | Circle | Circle | _____ |

---

## Part 4 – Measure accuracy (about 5 minutes)

**Accuracy** = correct predictions ÷ all examples. Multiply by 100 to express it as a percentage. Example: 3 correct out of 4 gives 75%. Suppose a test includes 20 cards with known labels. System A correctly predicts 16; System B correctly predicts 18. A higher overall accuracy alone does not show which categories receive more errors.

**Do this:**

1. Calculate accuracy as a percentage.

   | System | Correct out of 20 | Accuracy % |
   | --- | --- | --- |
   | A | 16 | _____ |
   | B | 18 | _____ |

2. Name the category-specific error count needed to know which system misses fewer actual circles. Assume both were tested on the same 20 cards.

   _________________________

---

## Part 5 – Review uncertain outputs (about 5 minutes)

A workflow can include a separate review rule. For example, route scores from 0.50 through 0.60 inclusive to human review instead of automatic assignment. Outside that interval, use the Part 2 rule. Review should not be described as a guarantee of correctness.

**Do this:**

1. Draw the workflow from model score to review or automatic category, then to an output labeled as automatic prediction or human-reviewed category. Mark the expected paths for 0.53 and 0.75. Explain why keeping the model score and reviewed category separate helps investigate errors. Use only the fictional card scores.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Why record separately: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can identify inputs, model, output and review stages.
- [ ] I can trace decisions using a stated score threshold.
- [ ] I can distinguish false positives and false negatives.
- [ ] I can calculate accuracy and identify its limitations.
- [ ] I can design a system workflow with human review.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on AI Systems (Technical). Central topic: AI Systems. Main technology area: AI system components, outputs and review.*
