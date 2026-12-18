<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-tinfoilpiano.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Tin Foil Piano with the micro:bit

We turn tin foil into piano keys. You touch a pad, the micro:bit senses it and plays a note. Along the way we use loops, functions and the micro:bit pins.

> There's nothing remarkable about (the piano). All one has to do is hit the right keys at the right time and the instrument plays itself.
>
> - Johann Sebastian Bach

**By the end of today you can:**

- Use the micro:bit pins to read the world outside the device
- Put the note formula in a function, so it is written once and reused
- Use a loop to repeat an action, such as a rising scale
- Change a program with buttons, a shake and an `if`/`else`

<details><summary>Speaker notes</summary>

The gold pins along the bottom edge of the micro:bit let your program sense things. When you touch foil on P1 while you also touch the ground foil, a tiny, completely safe current flows through your body, and the micro:bit notices. It fires an event, just like pressing the A button. That is the whole trick: each foil pad is a key, and touching it triggers a "pin pressed" event.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Build the key | Clip foil to GND and P1 and play a sound on touch |
| The pitch formula | Calculate note frequencies, then find the notes they match |
| A function for the math | Turn the formula into one function |
| Buttons, loops and a second key | Raise and lower the note, play a scale, add P2 |
| Rhythm | Change the beat with a shake |

**Do:** Move to your team. One person wires, one person codes, and one person checks the safety rule below. Rotate each part.

<details><summary>Speaker notes</summary>

Teachers can set up a MakeCode Classroom environment by activating the template linked on the last slide. If students do not have foil and clips, the MakeCode simulator works for the first four parts: click the P1 pin with your mouse. The simulator plays sound through your computer speakers. Anything we do not finish is in the practice deck.

</details>

## Wiring the Key

The micro:bit has five pins: P0, P1, P2, a 3-volt connection (3V) and an electrical ground (GND). We can measure the current on P0, P1 and P2 against ground.

![Pinout for the micro:bit to use headphones and alligator clips to tin foil pads](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-tinfoilpiano/pinout.png)

**Be very careful never to connect the 3V pad to ground. Only connect the P0, P1 and P2 pads to ground.**

**Discuss:** Why do you need to keep one hand on the ground foil while you touch the P1 foil?

**Do:** With alligator clips, connect one piece of tin foil to GND and another to P1. When the P1 pin is pressed (you touch the P1 foil while touching the ground foil), play a sound. You can use headphones, but the micro:bit v2 has a speaker built in.

<details><summary>Speaker notes</summary>

The circuit needs a complete loop. If you touch only the P1 foil, no current flows and nothing happens. Say the safety rule out loud: never connect the 3V pad to GND. Check each team's wiring before they plug in power.

</details>

## What Note Is That?

A note's **pitch** is its frequency, measured in Hertz (Hz), which means vibrations per second. A higher frequency is a higher pitch.

Notes are spaced in **half steps**. Each half step multiplies the frequency by the same constant, $2^{1/12} \approx 1.0595$. From a base note, the note `step` half steps away is:

$$
pitch = base \times (2^{\frac{1}{12}})^{step} = base \times 1.05946309436^{step}
$$

A positive `step` moves up the keyboard. A negative `step` moves down.

**Discuss:** Using a calculator, what is the frequency of the note right above Middle C (262 Hz)? And the note right below it?

**Do:** Work through these:

1. Look up your two frequencies in [this note table](https://web.archive.org/web/20170720171942/https://pages.mtu.edu/~suits/notefreqs.html). What notes are they?
2. Open the [online pitch detector](https://www.onlinemictest.com/tuners/pitch-detector/) and sing "do-re-mi" into the computer. If you are not in the mood for singing, use this [online piano](https://www.musicca.com/piano) instead. What notes do you hear, and what frequencies are they? Do higher frequencies sound higher or lower in pitch?

<details><summary>Speaker notes</summary>

Let the teams do the arithmetic and find the notes themselves. The point is to see that equal steps in pitch are multiplications, not additions. This is a great job for a function: we write the formula once and call it whenever step changes, instead of copying the math everywhere.

</details>

## One Function for the Math

Here is a program with one foil key on P1. The A and B buttons move the note down or up one half step from Middle C. Touching the P1 foil plays the current note.

```python
base = 262  # Middle C, in Hz
step = 0
frequency = base

def calculate_frequency():
    global frequency
    frequency = base * 1.05946309436 ** step

def on_button_pressed_a():
    global step
    step = step - 1
    calculate_frequency()
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    global step
    step = step + 1
    calculate_frequency()
input.on_button_pressed(Button.B, on_button_pressed_b)

def on_pin_pressed_p1():
    basic.show_icon(IconNames.EIGHTH_NOTE)
    music.play_tone(frequency, music.beat(BeatFraction.QUARTER))
input.on_pin_pressed(TouchPin.P1, on_pin_pressed_p1)
```

This is MakeCode Python for the micro:bit, so it does not run here. Paste it into [MakeCode](https://makecode.microbit.org/).

**Discuss:** Who changes `step`, and who plays the sound? Why keep those two jobs separate?

**Do:** Create a variable called `frequency`. On start, set it to a note such as Middle C or Concert A (440 Hz). Play that note when P1 is pressed. Then make `step` go up by 1 when you press B and down by 1 when you press A, and compute `frequency` with the formula.

<details><summary>Speaker notes</summary>

Buttons only change the settings. Sound only happens when the P1 event fires. Separating "change the state" from "use the state" is a pattern you will see in almost every interactive program. Trace a short session on the board: press B twice, touch, press A three times, touch. Ask what step and frequency are at each point. Two common mistakes: forgetting global, so the new value never leaves the function, and using ^ for exponents, which is not "to the power of" in Python. You need **.

</details>

## Loops and a Second Key

**Discuss:** What would you write to play ten rising notes at once, without ten copies of the same lines?

**Do:** Work through these:

1. Modify the program to play a crescendo of 10 notes when A+B is pressed. Use a loop: set `step` to `step + 1`, call `calculate_frequency`, and play the tone.
2. Modify the program to play a second, different note when P2 is pressed. You will need a new variable to keep track of the frequency and step.

<details><summary>Speaker notes</summary>

For the loop, ask what changes on every pass and what stays the same. For the second key, there are two ways to do it: a second set of variables, or one function that computes both. The second way keeps both keys moving together when you press A or B. You do not need to settle that today, but ask teams which they chose.

</details>

## Changing the Beat

**Discuss:** How could the program "wrap around" a value, so that it goes up by one-eighth each time and then starts over?

**Do:** Let the user change the beat, for example by shaking the micro:bit. Start with a one-eighth beat. Each shake adds one-eighth until the beat reaches 2, and then it goes back to one-eighth. Hint: use an `if` statement for the wrap-around, and an `else` for the normal case. Use the beat as the length of the tone.

<details><summary>Speaker notes</summary>

The if checks the wrap-around case first, and the else handles the normal case. When we use the beat as a duration, remember play_tone measures time in milliseconds. Point to the practice deck for a worked version, but try first.

</details>

## Common Mistakes

- **Not touching GND.** The circuit needs a complete loop.
- **Forgetting `global`.** Without `global frequency`, the new value never leaves the function.
- **Doing the math in ten places.** One function, called everywhere, is easier to fix.
- **Using `^` for exponents.** Python needs `**`.

**Discuss:** Which of these would be the hardest to spot?

**Do:** Check your program against this list before you move on.

<details><summary>Speaker notes</summary>

Wrap up by pointing at the practice deck: four exercises with solutions you open only after trying. Teachers: the MakeCode Classroom template is linked on the next slide.

</details>

## After Class

- [Tin Foil Piano: Practice and Going Further](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-tinfoilpiano-practice.md): four exercises with solutions
- Teachers: [MakeCode Classroom template](https://billjr99.github.io/Ursinus-CS170/files/activity-tinfoilpiano/tinfoilpiano-20220705-0334-microbit-classroom-resume-activity.html)
