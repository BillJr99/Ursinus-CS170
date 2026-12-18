<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-microbitprng-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The micro:bit and PRNGs: Practice

Work these in the [MakeCode simulator](https://makecode.microbit.org/). No hardware is needed: click the on-screen A button. Try each one before you open the solution.

## Exercise 1 (Warm-Up)

By hand (no computer!), trace the LCG with `a = 3`, `c = 1`, `m = 10` and seed `X = 4` for three steps. What three numbers do you get?

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
# Step 1: (3 * 4 + 1) % 10 = 13 % 10 = 3
# Step 2: (3 * 3 + 1) % 10 = 10 % 10 = 0
# Step 3: (3 * 0 + 1) % 10 =  1 % 10 = 1
# The sequence is 3, 0, 1
```

Each step feeds its answer back in as the new `X`. Because we're taking `mod 10`, every number in the sequence is a single digit from 0 to 9.

</details>

## Exercise 2

Type the worked example from class into MakeCode and run it in the simulator. Then change only the seed (`current`) to a different starting value and press A a few times. Does the sequence change? Now change it back to `7`. Do you get 6, 1, 8 again?

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
multiplier = 5
adder = 3
modulus = 16
current = 12  # try a new seed here

basic.show_number(current)

def on_button_pressed_a():
    global current
    current = (multiplier * current + adder) % modulus
    basic.show_number(current)
input.on_button_pressed(Button.A, on_button_pressed_a)
```

With seed 12 you get 63 % 16 = 15, then 78 % 16 = 14, and so on - a different sequence. Returning the seed to 7 reproduces 6, 1, 8 exactly, which demonstrates why these numbers are "pseudo" random: the same seed always gives the same sequence.

</details>

## Exercise 3

Our generator produces numbers from 0 to 15, but suppose you want to simulate a six-sided die (numbers 1 through 6). Modify the button handler so that, after computing `current`, it shows `(current % 6) + 1` instead. Why do we add the 1?

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
def on_button_pressed_a():
    global current
    current = (multiplier * current + adder) % modulus
    basic.show_number((current % 6) + 1)
input.on_button_pressed(Button.A, on_button_pressed_a)
```

`current % 6` gives a remainder between 0 and 5, so adding 1 shifts the range to 1 through 6, just like a real die. Without the `+ 1`, you could roll a zero - and never roll a six!

</details>

## Exercise 4 (Challenge)

Every micro:bit running the same program produces the same sequence - not very useful for games! Add an `on shake` event that changes the seed, for example by setting `current` to `input.running_time() % modulus` (the number of milliseconds since the program started). Why does this make the sequence hard to predict?

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
def on_gesture_shake():
    global current
    current = input.running_time() % modulus
    basic.show_icon(IconNames.DIAMOND)
input.on_gesture(Gesture.SHAKE, on_gesture_shake)
```

Nobody can predict the exact millisecond at which you'll shake the device, so the seed - and therefore the entire sequence that follows - is different every run. This is exactly how real programs seed their PRNGs: they grab something unpredictable from the outside world, like the clock.

</details>
