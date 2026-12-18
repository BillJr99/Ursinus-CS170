<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-hideandseek-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Hide and Seek with the micro:bit: Practice

Exercises 1-3 work in the [MakeCode simulator](https://makecode.microbit.org/). When your program uses the radio, the simulator shows a second micro:bit so you can test both sides. Exercise 4 is best with real hardware and a partner. Try each one before you open the solution.

## Exercise 1 (Warm-Up)

In the simulator, program a micro:bit to send the number 1 over the radio (group 5) when the A button is pressed, and to show a heart icon whenever it *receives* any number. Press A on one simulated micro:bit. Does the heart appear on the other one?

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
radio.set_group(5)

def on_button_pressed_a():
    radio.send_number(1)
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_received_number(receivedNumber):
    basic.show_icon(IconNames.HEART)
radio.on_received_number(on_received_number)
```

Both simulated micro:bits run the same program, so pressing A on either one makes the heart appear on the other. The `radio.set_group(5)` line is essential - without it, devices may not share a channel.

</details>

## Exercise 2

Modify the seeker so that pressing A+B together shows the current signal strength as a number on the display. (Hint: store the most recent RSSI in a variable when a message arrives, and just show that variable.)

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
def on_button_pressed_ab():
    basic.show_number(current_strength)
input.on_button_pressed(Button.AB, on_button_pressed_ab)
```

Since `on_received_number` already saves the RSSI into `current_strength`, the button handler only needs to display it. In the simulator you can drag the two micro:bits closer together and farther apart to watch this number change!

</details>

## Exercise 3

Right now every pair in the room would interfere with each other. Add a `radio_number` variable that increases by 1 (wrapping around at 30, using `% 30`) each time B is pressed, shows itself on the screen, and is used as the radio group. Why does this let many pairs play at once?

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
radio_number = 0

def on_button_pressed_b():
    global radio_number
    radio_number = (radio_number + 1) % 30
    radio.set_group(radio_number)
    basic.show_number(radio_number)
input.on_button_pressed(Button.B, on_button_pressed_b)
```

Each pair agrees on a group number and presses B until both devices show it. Since radios only hear their own group, every pair now has a private channel - like different walkie-talkie channels in the same room.

</details>

## Exercise 4 (Hardware and Partner)

Flash the hider program onto one micro:bit and the seeker onto another (or run the combined program on both). Have your partner hide their device somewhere in the room, then use the arrows to find it. Afterward, discuss: did the arrows ever mislead you? What real-world factors (walls, bodies, metal objects) might make the RSSI jump around?

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
# No new code needed - this exercise is about observation!
# One improvement: average several readings to smooth out noise:
readings_total = 0
readings_count = 0

def on_received_number(receivedNumber):
    global readings_total, readings_count
    readings_total += radio.received_packet(RadioPacketProperty.SIGNAL_STRENGTH)
    readings_count += 1
```

Radio signals bounce off walls and get absorbed by people, so individual RSSI readings are noisy. Averaging a few readings before deciding "warmer" or "colder" makes the game more reliable - the same trick real devices like AirTags use.

</details>
