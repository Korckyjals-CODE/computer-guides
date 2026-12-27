# Game Loops: Technical Worksheet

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

**What you will learn:** A **game loop** repeats a sequence: read input, update state according to rules, and render (display) the current result. The next repetition starts with the state produced by the previous one.

**Do this:**

1. Put the following three stages in order: render, read input, update state.

   _________________________

---

## Part 2 – Trace repeated updates (about 5 minutes)

In a simplified grid game, a cursor starts at position 2. Right increases position by one; Left decreases it by one; Wait leaves it unchanged. Each row represents one repetition of the loop. Assume all positions in this trace are inside the grid.

**Do this:**

1. Complete the state after each input.

   | Tick | Input | Position after update |
   | --- | --- | --- |
   | 1 | Right | _____ |
   | 2 | Right | _____ |
   | 3 | Wait | _____ |
   | 4 | Left | _____ |

2. Explain which stage should show the new position.

   _________________________

---

## Part 3 – Check an edge condition (about 5 minutes)

A **boundary rule** prevents a position from moving outside the allowed range. Suppose positions 0 through 4 are allowed. At position 4, an attempted Right leaves the position at 4. Start at 3.

**Do this:**

1. Complete each update in order.

   | Input | Position after update |
   | --- | --- |
   | Right | _____ |
   | Right | _____ |
   | Left | _____ |
   | Left | _____ |

2. Explain why the second input does not produce position 5.

   _________________________

---

## Part 4 – Compare loop frequency (about 5 minutes)

A **tick** is one update in this paper model. If the game updates at 5 ticks per second, it performs 20 ticks in 4 seconds. A render may occur after each tick or at another rate, depending on design.

**Do this:**

1. Calculate the number of updates at 10 ticks per second for 3 seconds, and at 8 ticks per second for 5 seconds.

   | Ticks per second | Seconds | Total ticks |
   | --- | --- | --- |
   | 10 | 3 | _____ |
   | 8 | 5 | _____ |

2. Explain why two games can display the same scene but run different numbers of updates.

   _________________________

---

## Part 5 – Draw the loop (about 5 minutes)

A loop can end when a condition is reached. In an original maze puzzle, the game checks whether the player reached the exit after updating position. If not, it renders the new state and repeats; if so, it shows the finished state and stops accepting movement.

**Do this:**

1. Draw a flowchart for that loop: input, update, exit check, render and repeat or show completion. Label the arrows from the decision Yes and No.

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

- [ ] I can explain how a game loop works.
- [ ] I can distinguish an update from a render.
- [ ] I can trace state across repeated loop steps.
- [ ] I can apply a boundary rule.
- [ ] I can diagram a game loop and its stopping condition.

When all boxes are checked, you have reviewed the main ideas from this worksheet.

---

*Worksheet on Game Loops (Technical). Central topic: Game Loops. Main technology area: Game loops, updates and rendering.*
