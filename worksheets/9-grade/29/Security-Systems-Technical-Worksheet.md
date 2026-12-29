# Security Systems: Technical Worksheet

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

**What you will learn:** A **security system** combines rules, safeguards, monitoring and recovery to protect information and services. **Authentication** checks an identity claim; **authorization** determines which actions an authenticated identity may perform. **Confidentiality** limits data access to permitted people; **integrity** protects accuracy and prevents unwanted changes; **availability** keeps needed resources accessible to authorized people.

**Do this:**

1. Explain why confirming someone's identity does not automatically give them permission to change every document.

   _________________________

---

## Part 2 – Trace a defensive rule (about 5 minutes)

In a fictional shared folder, an editing request is allowed only when the operation verifies the requester’s authenticated identity and the verified account’s assigned Editor role. If either condition is false, the system denies editing and offers a support route. The role column refers to the requested account’s assigned role, not proof that the requester owns that account. This is a paper model.

**Do this:**

1. Complete the outcomes.

   | Authenticated? | Editor role? | Edit result |
   | --- | --- | --- |
   | Yes | No | _____ |
   | No | Yes | _____ |
   | Yes | Yes | _____ |
   | No | No | _____ |

2. Explain why neither condition is enough on its own.

   _________________________

---

## Part 3 – Apply role permissions (about 5 minutes)

The **principle of least privilege** means giving authorized people only the permissions needed for their work. In a fictional class guide, assume an authenticated identity with a verified Viewer or Editor role. Viewer can read but not edit; Editor can read and edit; neither role manages accounts.

**Do this:**

1. Determine allowed actions under the stated policy.

   | Role | Requested action | Allowed? |
   | --- | --- | --- |
   | Viewer | Read guide | _____ |
   | Editor | Manage accounts | _____ |
   | Editor | Edit guide | _____ |
   | Viewer | Edit guide | _____ |

2. Explain one benefit of separating document editing from account management.

   _________________________

---

## Part 4 – Measure defensive performance (about 5 minutes)

A review compares system outcomes with known test conditions. Consider 20 authorized editing requests and 20 unauthorized requests. The system allowed 18 authorized requests and blocked 19 unauthorized requests. Incorrect count = 20 − correct responses for each group; correct rate = correct responses ÷ 20 × 100. These are fictional test results, not a guarantee of future performance.

**Do this:**

1. Calculate the number of authorized requests wrongly denied and unauthorized requests wrongly allowed. Calculate each correct outcome rate as a percentage of its own group.

   | Group | Total | Correct result | Incorrect results | Correct % |
   | --- | --- | --- | --- | --- |
   | Authorized | 20 | 18 | _____ | _____ |
   | Unauthorized | 20 | 19 | _____ | _____ |

2. Explain why both result types matter.

   _________________________

---

## Part 5 – Map a complete system (about 5 minutes)

A defensive design combines identity checks, permission rules, event review and recovery. A **backup** is a separate verified copy for restoring damaged or lost data, not a permission control. The security system should provide help when an authorized user cannot complete a legitimate request and avoid granting permissions automatically without review.

**Do this:**

1. Draw an access flow for the fictional class guide. Include identity check, editing role check, allowed or denied result, event review and a support route. Label where a verified backup supports recovery from accidental file damage.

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

- [ ] I can distinguish authentication from authorization.
- [ ] I can trace a defensive authorization rule.
- [ ] I can identify why different permissions matter.
- [ ] I can interpret a simple system evaluation.
- [ ] I can diagram a safe access and recovery review.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Security Systems (Technical). Central topic: Security Systems. Main technology area: Security system design, authorization and evaluation.*
