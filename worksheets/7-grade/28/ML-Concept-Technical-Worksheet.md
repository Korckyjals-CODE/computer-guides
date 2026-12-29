# ML Concept: Technical Worksheet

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

**What you will learn:** **Machine learning (ML)** uses data to fit models that can make predictions or discover patterns. In a **classification** task (assigning things to categories), a **feature** is an input property and a **label** is the category associated with an example. A trained model does not necessarily classify every new example correctly.

**Do this:**

1. For a fictional tile classifier choosing Triangle or Square, identify one useful feature (a property that helps distinguish the two) and the two possible labels.

   _________________________

   _________________________

---

## Part 2 – Separate training and testing (about 5 minutes)

**Training data** are used to fit a model; **test data** are used afterward to evaluate its performance on examples not used for fitting. Testing the same examples used for fitting may overstate how well the model works on new examples. Keep test examples separate and do not adjust the model using them as training data.

**Do this:**

1. Classify these uses as Training or Testing.

   | Activity | Use of data |
   | --- | --- |
   | Use 12 labeled tiles to fit a rule | _____ |
   | Check the rule on 6 labeled tiles not used in training | _____ |
   | Adjust the rule using additional training examples | _____ |

2. Explain why evaluating only the training examples may be misleading.

   _________________________

---

## Part 3 – Trace a simple classifier (about 5 minutes)

A fictional classifier sorts paper strips into Short or Long using their lengths. The training examples are 2 cm and 4 cm labeled Short, and 6 cm and 8 cm labeled Long. A **threshold** is a value where a rule changes. Many rules could fit these four training examples; in this paper model, use 5 cm: predict Long when length is at least 5 cm; otherwise Short.

**Do this:**

1. Apply the model to new examples.

   | Length | Predicted label |
   | --- | --- |
   | 7 cm | _____ |
   | 3 cm | _____ |
   | 5 cm | _____ |

2. State what happens at the threshold value itself.

   _________________________

---

## Part 4 – Calculate accuracy (about 5 minutes)

**Accuracy** measures the proportion of predictions matching known labels. To calculate accuracy as a percentage, divide correct predictions by total test examples, then multiply by 100. Example: 3 matches out of 4 gives (3 ÷ 4) × 100 = 75%.

**Do this:**

1. Write Yes or No in each row to show whether prediction matches the provided actual label.

   | Prediction | Actual label | Correct? |
   | --- | --- | --- |
   | Long | Long | _____ |
   | Short | Short | _____ |
   | Long | Short | _____ |
   | Short | Short | _____ |
   | Long | Long | _____ |

2. Write the accuracy percentage for the five test examples.

   _________________________

---

## Part 5 – Test generalization (about 5 minutes)

A model's **generalization** is how well it performs on new examples from the intended use conditions. A small test with lengths far from the threshold might not reveal errors near 5 cm or with unusual strips. The test should include labeled examples not used for training, including cases close to 5 cm.

**Do this:**

1. Sketch the plan: training examples → model rule → predictions on separate test examples → compare predictions with provided labels. Choose two new lengths close to 5 cm, one below and one above; write the model’s predicted label for each. Explain why a larger independent test is needed.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Below 5 cm: _________________________

   Above 5 cm: _________________________

   Why more tests: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can explain features and target labels.
- [ ] I can distinguish training and test examples.
- [ ] I can apply a classification threshold, including its boundary.
- [ ] I can calculate test accuracy.
- [ ] I can assess a model's limitations and propose a new test.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on ML Concept (Technical). Central topic: ML Concept. Main technology area: Machine learning concepts and classification.*
