# Your glucose went up. But why?

> **This is the plan, not a finished app.** The noticing part has been tested on my own recorded data. The rest comes next.

**A glucose sensor shows you every rise. It can't tell you what caused it, or what to change. I'm planning an app that finds out what works for your body, one change at a time.**

The whole plan in under three minutes, with sound:



https://github.com/user-attachments/assets/6a5fac84-6dcc-40b9-8d41-d0fae33f1c0a



<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/day-dark.svg">
  <img alt="Glucose through one real day, with five points where the app would ask whether I had just eaten." src="figures/day-light.svg" width="100%">
</picture>

*By Arjun Srikanth, GP registrar (family medicine trainee) and mathematician. Built with Claude Code.*

## Why I'm doing this

I'm a medical doctor and I wear a continuous glucose monitor (CGM), a small sensor on the arm that reads my glucose every few minutes. It's good at telling me something happened. To learn anything from it, I'd have to log every meal by hand, so I don't.

Even then, I'd be guessing. If my glucose stays flat after a walk, was it the walk, or just a good day?

## The plan

### 1. Do the logging for you

- **Notice.** When glucose climbs by 0.8 mmol/L within 45 minutes, the app asks "Did you just eat?"
- **Log.** Tap one of your usual meals, or just say what it was.
- **Guess.** Over time it learns what each meal does to your glucose. Then it guesses the meal, and you say yes or fix it.
- **Nudge.** If you've just eaten and your glucose goes above 7 mmol/L, it tells you to go for a walk.

### 2. Run experiments on you

This is the big idea: a personal A/B test. Change one thing at a time and keep everything else the same.

- Is a walk better before lunch, or after?
- Is the same meal better at breakfast?

The answer for you could be the opposite for someone else. Days come in pairs, and a coin picks which day of each pair gets the change. The coin matters, because otherwise you'd walk on your easy days. Doctors call this an n-of-1 trial: a proper experiment on one person.

### 3. Build a map of what works

You also rate your mood and energy, to see if glucose explains how you feel. Bit by bit, that builds a map of what works for your body, across food, sleep and exercise.

### 4. Further out

- **Diabetes.** Look at glucose, meals and medication together, the way a diabetes educator does.
- **No logging at all.** A small camera could confirm the meal.
- **Our own sensor,** one that lasts 30 days instead of 15.

## What I know so far

### The noticing part works on my own data

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/rises-dark.svg">
  <img alt="Big rises noticed out of 45. The climb rule 44, typically 25 minutes before the peak. A simple high alarm 25, 10 minutes before." src="figures/rises-light.svg" width="100%">
</picture>

I ran it on 45 days of my own readings (10,379 of them). It noticed 44 of 45 big rises, typically 25 minutes before the peak. That's early enough to go for a walk. A simple alarm at 7.0 mmol/L noticed 25.

The cost is about 3 questions a day. Only a third of them (44 of 128) came before a big rise, so getting that number down is part of the work.

### One good day proves nothing

The same meal can affect the same person about 31% differently from one day to the next. So I worked out how many pairs of days a fair test needs, for an 80% chance of spotting a real effect:

| If the change cuts the rise by | Pairs of days needed |
|---|---|
| 50% | 6 |
| 40% | 8 |
| 30% | 14 |
| 20% | More than 26 |

Small effects take too long for most people. The app should say so before you start, not after.

## What's done and what's next

| | |
|---|---|
| ✅ Done | The noticing rule, tested on 45 days of recorded data |
| ✅ Done | A clickable demo and a one-tap meal logger (prototypes) |
| ⏳ Next | Label my own meals and check the rule on new days |
| ⏳ Next | Live readings from the sensor |
| ⏳ Next | The first real experiment, on me |
| 💡 Later | Guessing the meal, the map, diabetes, the camera and the sensor |

## How far you can trust it

- It's one person's data. Mine.
- I tuned the rule on the same 45 days I tested it on, so expect it to do worse on new days.
- Those days have no meal labels. A big rise is probably a meal, but I can't prove it yet.
- The experiments in the video are examples. No real one has been run.

<sub>31%: reported by Levels from a 2022 study of 394 people. Not medical advice, and not for making decisions about diabetes treatment.</sub>
