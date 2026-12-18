<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-tinfoilpiano-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Tin Foil Piano: Practice and Going Further

This deck goes with the in-class [Tin Foil Piano with the micro:bit](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-tinfoilpiano.md) slides. Exercises 1 to 3 work in the [MakeCode simulator](https://makecode.microbit.org/): click the P1 pin (while holding GND) with your mouse, and the simulator plays sound through your computer speakers. Exercise 4 is more fun with real foil and alligator clips. The code is MakeCode Python for the micro:bit, so it does not run in this viewer.

## Exercise 1 (Warm-Up)

Using a calculator (not the micro:bit), find the frequency one half step *above* Concert A (440 Hz) and one half step *below* it. Round to the nearest whole number.

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
# One half step up:   440 * 1.05946309436**1  = 466 Hz (A-sharp)
# One half step down: 440 * 1.05946309436**-1 = 415 Hz (A-flat)
```

Multiplying by the constant moves up. Using an exponent of -1 (which divides by the constant) moves down. You can check these against a note-frequency table. They match A#4 and G#4.

</details>

## Exercise 2

Add a second key: make P2 play a note that is always 4 half steps above whatever P1 plays (musicians call this interval a "major third"). You will want a second frequency variable, computed inside the same `calculate_frequency` function.

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
def calculate_frequency():
    global frequency, frequency2
    frequency = base * 1.05946309436 ** step
    frequency2 = base * 1.05946309436 ** (step + 4)

def on_pin_pressed_p2():
    music.play_tone(frequency2, music.beat(BeatFraction.QUARTER))
input.on_pin_pressed(TouchPin.P2, on_pin_pressed_p2)
```

Because both frequencies are computed in one function, pressing A or B moves *both* keys together, and P2 stays exactly 4 half steps above P1. That is the payoff of putting shared logic in a function.

</details>

## Exercise 3

Use a loop to play a 10-note rising scale (a "crescendo" of pitch) when A+B are pressed together: repeat 10 times, each time adding 1 to `step`, recalculating, and playing the tone.

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
def on_button_pressed_ab():
    global step
    for index in range(10):
        step = step + 1
        calculate_frequency()
        music.play_tone(frequency, music.beat(BeatFraction.QUARTER))
input.on_button_pressed(Button.AB, on_button_pressed_ab)
```

The loop body runs 10 times, and each pass climbs one half step, so you hear the pitch stair-step upward. Without a loop you would need 30 lines of copy-pasted code to do the same thing.

</details>

## Exercise 4 (Hardware)

Build the physical piano: clip one piece of foil to GND and one each to P1 and P2. Then add a "beat" feature: create a `beat` variable starting at 0.125 (one-eighth), and on shake, add one-eighth to it, unless it has reached 2, in which case wrap it back to one-eighth. Use `beat` as the duration when you play tones. (Hint: this wrap-around needs an `if`/`else`.)

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
beat = 0.125

def on_gesture_shake():
    global beat
    if beat >= 2:
        beat = 0.125
    else:
        beat = beat + 0.125
input.on_gesture(Gesture.SHAKE, on_gesture_shake)

def on_pin_pressed_p1():
    music.play_tone(frequency, 1000 * beat)
input.on_pin_pressed(TouchPin.P1, on_pin_pressed_p1)
```

The `if` checks the wrap-around case first (reset to one-eighth), and the `else` handles the normal case (add one-eighth). We multiply `beat` by 1000 because `play_tone` measures time in milliseconds, and one full beat is about one second.

</details>
