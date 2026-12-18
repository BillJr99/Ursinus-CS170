<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-socialvicinity-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Social Vicinity Tracking: Practice

This deck goes with the in-class [Social Vicinity Tracking](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-socialvicinity.md) slides. Work through it after class. Try each exercise on your own before you open its solution.

All of these run in the [MakeCode simulator](https://makecode.microbit.org/). A second micro:bit appears automatically when your program uses the radio. Exercise 4 is best with a partner and real devices.

## Exercise 1 (warm-up)

Without a computer, trace this code by hand and write down the final array: start with `counts = [0, 0, 0]`, then run `counts[1] = counts[1] + 1`, then `counts[0] = counts[0] + 5`, then `counts[1] = counts[1] + 1`.

<details><summary>Click to reveal a solution to Exercise 1</summary>

```python
counts = [0, 0, 0]
counts[1] = counts[1] + 1   # [0, 1, 0]
counts[0] = counts[0] + 5   # [5, 1, 0]
counts[1] = counts[1] + 1   # [5, 2, 0]
# final answer: [5, 2, 0]
```

Each line changes exactly one slot and leaves the others alone.  Note that `counts[1]` is the *second* slot, because indices start at 0.

</details>

## Exercise 2

In the simulator, build a mini version: when A is pressed, send the number 1 over the radio; when a number is received, add 1 to that slot of a `seen = [0, 0]` array and show the updated count.  Press A on one simulated micro:bit and watch the other.

<details><summary>Click to reveal a solution to Exercise 2</summary>

```python
radio.set_group(1)
seen = [0, 0]

def on_button_pressed_a():
    radio.send_number(1)
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_received_number(receivedNumber):
    global seen
    seen[receivedNumber] = seen[receivedNumber] + 1
    basic.show_number(seen[receivedNumber])
radio.on_received_number(on_received_number)
```

Every press of A on one device makes the other device's count climb: 1, 2, 3...  The received number (1) is used directly as the array index, so the message itself tells us *whose* counter to increase.

</details>

## Exercise 3

Our array has 5 slots, but the A button uses `% 5` so IDs run from 0 to 4.  Change the program to support 10 people.  What (at least) two lines must change, and what happens if you change only one of them?

<details><summary>Click to reveal a solution to Exercise 3</summary>

```python
seen = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

def on_button_pressed_a():
    global radio_number
    radio_number = (radio_number + 1) % 10
    basic.show_number(radio_number)
input.on_button_pressed(Button.A, on_button_pressed_a)
```

Both the array size and the `% 10` (in the A *and* B handlers) must agree.  If you enlarge only the `%` but not the array, someone can choose ID 7 - and the first message from them tries to update `seen[7]`, a slot that doesn't exist, crashing the program.  Keeping related numbers in sync is a classic source of bugs!

</details>

## Exercise 4 (partner)

With a partner (in the simulator or on hardware), run the full program.  Pick different IDs, let the devices chat for 30 seconds or so, then press B to read your counts.  Do the counts roughly match the number of seconds you were "near" each other?  Discuss: how would you convert "messages heard" into "seconds together" if the broadcast paused 2000 ms instead of 1000 ms?

<details><summary>Click to reveal a solution to Exercise 4</summary>

```python
# With a 2000 ms pause, each heard message represents about 2 seconds:
seconds_together = seen[show_index] * 2
basic.show_number(seconds_together)
```

Since each broadcast is one message every 2 seconds, multiplying the count by 2 estimates the time spent nearby.  This is like guessing how long someone spoke by counting their words and multiplying by the average time per word - the model questions above were hinting at exactly this!

</details>

