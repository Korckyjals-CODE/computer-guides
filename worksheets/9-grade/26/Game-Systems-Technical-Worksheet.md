# Game Systems: Technical Worksheet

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

**What you will learn:** A **game system** models rules, controls, state and feedback together. A **state machine** represents distinct modes (**states**) and changes between them (**transitions**) caused by events. For example, a puzzle may move from Ready to Playing, Paused or Finished according to defined rules.

**Do this:**

1. Name two connected states of a fictional puzzle and an event that changes the first state to the second.

   _________________________

   _________________________

---

## Part 2 – Trace transitions (about 5 minutes)

In this simplified system, Start changes Ready to Playing; Pause changes Playing to Paused; Resume changes Paused to Playing; Complete changes Playing to Finished. An event not permitted in the current state leaves that state unchanged. Start at Ready.

**Do this:**

1. Trace the state after each event.

   | Event | Resulting state |
   | --- | --- |
   | Start | _____ |
   | Pause | _____ |
   | Complete | _____ |
   | Resume | _____ |
   | Complete | _____ |

2. Identify the event that is ignored while the game is paused.

   _________________________

---

## Part 3 – Check an invariant (about 5 minutes)

An **invariant** is a condition that must remain true after every valid event. In a tile puzzle, inventory must never be negative, and spending a token is allowed only if at least one token is available. Start with 1 token; Add increases inventory by 1; Spend decreases it by 1 if permitted.

**Do this:**

1. Complete the inventory count.

   | Event | Tokens after event |
   | --- | --- |
   | Spend | _____ |
   | Spend | _____ |
   | Add | _____ |
   | Spend | _____ |

2. Explain how the rule preserves the invariant during the second event.

   _________________________

---

## Part 4 – Specify event order (about 5 minutes)

When multiple events are processed in one **tick** (one update step), order can affect the result. Suppose inventory starts at 0. The game can process Add and Spend in a single tick; each follows the same rules as Part 3, and an unsuccessful Spend is not repeated automatically.

**Do this:**

1. Compute final tokens for both processing orders.

   | Order | Final tokens |
   | --- | --- |
   | Add, then Spend | _____ |
   | Spend, then Add | _____ |

2. Explain why defining the order explicitly helps testing and predictable behavior.

   _________________________

---

## Part 5 – Design state tests (about 5 minutes)

A useful system model specifies modes, allowed transitions and observable output. Test normal paths, ignored events and edge conditions to check that the rules produce predictable state changes.

**Do this:**

1. Draw a state machine for the Part 2 Ready, Playing, Paused and Finished puzzle with labeled valid transitions. Test 1 starts Ready and receives Start, Complete. Test 2 starts Ready and receives Start, Pause, Complete. Write the expected final state of each.

   ```
   +-------------------------------------------+
   |                                           |
   |                                           |
   |                                           |
   +-------------------------------------------+
   ```

   Test 1 final state: _________________________

   Test 2 final state: _________________________

---

## Part 6 – Check what you learned (about 2 minutes)

Put a ✓ in the box when the statement is true for you.

- [ ] I can define a game-system state.
- [ ] I can trace valid state transitions.
- [ ] I can identify rules that prevent invalid states.
- [ ] I can reason about conflicting events.
- [ ] I can model a game system and predict test results.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Game Systems (Technical). Central topic: Game Systems. Main technology area: Game systems, state machines and event order.*
