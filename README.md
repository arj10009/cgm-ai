# Your glucose went up. But why?

> [!IMPORTANT]
> **This is a prototype, not a finished app.** The noticing part has been tested on my own recorded data. The rest comes next.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/banner-dark.svg">
  <img alt="Big glucose rises noticed, out of 45. A simple high alarm noticed 25. My climb rule noticed 44." src="figures/banner-light.svg" width="100%">
</picture>

**A glucose sensor shows you every rise. It can't tell you what caused it, or what to change. I'm building an app that finds out what works for your body, one change at a time.**

The whole plan in under three minutes, with sound:

https://github.com/user-attachments/assets/6a5fac84-6dcc-40b9-8d41-d0fae33f1c0a

*By Arjun Srikanth, GP registrar (family medicine trainee) and mathematician. Built with Claude Code.*

## Why I'm doing this

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/day-dark.svg">
  <img alt="Glucose through one day, with five points where the app would ask whether I had just eaten." src="figures/day-light.svg" width="100%">
</picture>

I'm a medical doctor and I wear a continuous glucose monitor (CGM), a small sensor on the arm. It's good at telling me something happened. To learn anything from it, I have to log every meal myself.

## The plan

### 1. Do the logging for you

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/logging-dark.svg">
  <img alt="Three drawings of the plan. 1: a notification says your glucose is climbing and asks, did you just eat? 2: you tap one of your usual meals, or say it. 3: your glucose goes above 7, so it suggests a walk." src="figures/logging-light.svg" width="100%">
</picture>

Over time it learns what each meal does to your glucose. Then it guesses the meal, and you say yes or fix it.

### 2. Run experiments on you

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/experiment-dark.svg">
  <img alt="One pair of days. Day A: lunch, then no walk. Day B: the same lunch, then a walk. A coin decides which day comes first. The curves are examples, not real results." src="figures/experiment-light.svg" width="100%">
</picture>

This is the big idea: a personal A/B test. Change one thing, keep everything else the same, and let a coin pick which day gets the change. Otherwise you'd walk on your easy days. Doctors call this an n-of-1 trial.

### 3. Build a map of what works for you

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/map-dark.svg">
  <img alt="The map covers food, sleep, exercise, and mood and energy." src="figures/map-light.svg" width="100%">
</picture>

### 4. Further out

- **Diabetes.** Look at glucose, meals and medication together, the way a diabetes educator does.
- **No logging at all.** A small camera could confirm the meal.
- **Our own sensor,** one that lasts 30 days instead of 15.

## What I know so far

### The noticing part works on my own data

I ran it on 45 days of my own readings. It noticed 44 of 45 big rises, typically 25 minutes before the peak. That's early enough to go for a walk.

The cost is about 3 questions a day, and more than half were false alarms. There's more on that below.

### One good day proves nothing

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/pairs-dark.svg">
  <img alt="Pairs of days needed for a fair test. A change that cuts the rise by 50% needs 6, by 40% needs 8, by 30% needs 14, and by 20% needs more than 26." src="figures/pairs-light.svg" width="100%">
</picture>

The same meal can affect the same person about 31% differently from one day to the next. So small effects take too long to test for most people, and the app should say so before you start.

## Where it's up to

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/road-dark.svg">
  <img alt="Done: the noticing rule, tested on 45 days and my own meals, a clickable demo and a one-tap meal logger. Next: fewer false alarms, then test on new days, live sensor readings, and the first experiment, on me. Later: guessing the meal, the map, diabetes, camera and sensor." src="figures/road-light.svg" width="100%">
</picture>

## The false alarms

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/false-alarms-dark.svg">
  <img alt="One dot per alert. My climb rule gave 128 alerts: 49 after I had just eaten, 72 false alarms, and 7 I can’t tell. A simple high alarm gave 36: 20 after I had just eaten, 13 false alarms, and 3 I can’t tell." src="figures/false-alarms-light.svg" width="100%">
</picture>

I matched every alert to my own food log. A false alarm means I hadn't logged any food in the 2 hours before it.

My rule still noticed more meals than the simple alarm: 41 of 80, against 15. But it spots a climb, and a climb isn't always food.

### Lying on the sensor

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/false-lows-dark.svg">
  <img alt="My glucose on the night of 14 November. It sits near 5, drops sharply under 3.9 twice, at about 1:45am and 4:10am, and snaps back both times. Each snap back set off a false alarm." src="figures/false-lows-light.svg" width="100%">
</picture>

When I sleep on my arm, I think I squash the sensor, and it reads a low that isn't real. Then I roll over, the reading snaps back, and my rule thinks I've eaten.

My glucose read under 3.9 on 23 occasions, and 22 of them were between 1am and 10am. The snap back set off 16 of the 72 false alarms. Taking those out loses none of the alerts it got right.

| | False alarms | Alerts it got right |
|---|---|---|
| Every alert | 72 | 49 |
| Without those 16 | 56 | 49 |

**The plan.** Ignore any climb that starts from a false low. Then test it on new days, and let it learn from every yes and no.

## How far you can trust it

- It's one person's data. Mine.
- I tuned the rule on the same 45 days I tested it on, so expect it to do worse on new days.
- A big rise isn't always a meal. About half of the 45 had no food logged in the 2 hours before the peak.
- I haven't proved those lows were false. It's my best explanation, from their shape and timing.
- The meals come from my own food log. If I forgot a snack, it counts as a false alarm.
- The experiments in the video and pictures are examples. No real one has been run.

<details>
<summary><b>The numbers in detail</b></summary>

- The rule asks "Did you just eat?" when glucose climbs by 0.8 mmol/L within 45 minutes. I ran it on 10,379 readings.
- The simple high alarm goes off at 7.0 mmol/L. It noticed 25 of 45, typically 10 minutes before the peak.
- I counted a false low as any reading under 3.9 mmol/L in the 45 minutes before the alert. 12 of the 23 lows came in the last day before a gap in the readings, so some could be the sensor failing instead.
- 8 of the 45 big rises were the snap back from a false low. Without them, the climb rule noticed 36 of 37, and the simple alarm 25 of 37.
- If I allow 3 hours after food instead of 2, the climb rule's false alarms go from 72 to 58, and the simple alarm's from 13 to 10.
- The 80 meals are the ones with a noted time and sensor readings after them. Some are low in carbs, so they may barely move my glucose.
- The pairs of days are for an 80% chance of spotting a real effect.
- 31% was reported by Levels from a 2022 study of 394 people.

</details>

<sub>Nothing here uses my sleep times yet. Later I'll add my actual sleep, corrected with [my sleep formula](https://github.com/arj10009/withings-sleep), and see how that does.</sub>

<sub>Not medical advice, and not for making decisions about diabetes treatment.</sub>
