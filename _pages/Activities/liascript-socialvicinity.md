<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-socialvicinity.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Social Vicinity Tracking with the micro:bit

*This is an **optional enrichment activity**. The class session it used to fill now goes to hands-on Python practice. If it looks fun (it is!), try it with a partner during open lab time or office hours.*

> If you take me out of it, I find "six degrees" to be a beautiful concept that we should try to live by.
>
> Kevin Bacon

Contact-tracing apps counted how long people were near each other. Today we build a small version with micro:bits and meet the data structure that makes it work: the array.

**By the end of today you can:**

- Store a collection of counters in one array
- Use a variable as an index to update the right counter
- Explain why indices start at 0 and how `% 5` keeps an index in range

Teachers can set up a MakeCode Classroom environment by activating this [template](https://www.billmongan.com/Ursinus-CS170/files/activity-socialvicinity/socialvicinity-20220705-0406-microbit-classroom-resume-activity.html).

<details><summary>Speaker notes</summary>

One variable can hold a whole list of numbers, and the position in the list says which person a number belongs to. Contact tracing is the real reason we care.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Warm-up | Count the words each person says |
| Arrays | Meet the array and its index |
| The program | Run the tracker in the [MakeCode simulator](https://makecode.microbit.org/) |
| Changes | Pick your own radio number and show seconds |

**Do:** Move to your team and open the simulator in Python mode. A second micro:bit appears when your program uses the radio.

<details><summary>Speaker notes</summary>

The simulator is enough for today. Real devices are nicer if you have two.

</details>

## Warm-Up: Count the Words

**Do:** Say hello to the people around you and tell them where you are from. Count how many words you hear each person say. Use paper if you like.

**Discuss:** How did you keep track?

<details><summary>Speaker notes</summary>

Listen for tally marks or a column of names. Whatever they did, they built one count per person. That is what we ask the computer to do.

</details>

## One Variable, Many Counters

With 30 people, 30 variables is exhausting. An **array** is one variable holding a numbered list:

```python
seen = [0, 0, 0, 0, 0]
```

<img width="256" alt="An array drawn as a row of numbered boxes" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Array1.svg">

Image: [Array1.svg](https://commons.wikimedia.org/wiki/File:Array1.svg), author not machine-readable (Jarkko Piiroinen assumed), public domain, via Wikimedia Commons.

Each slot has an **index**, its position. Indices start at **0**, so `seen[0]` is the first slot and `seen[4]` is the last. There is no `seen[5]`. The index can be a variable: `seen[radio_number]` is the counter for whichever device just messaged me.

**Discuss:** Where do you see tables like this in your own life?

**Do:** Draw `seen` as five boxes. Label each with its index.

<details><summary>Speaker notes</summary>

Say it aloud: the first slot is slot zero. Everyone trips on this at first.

</details>

## The Tracker Program

```python
radio.set_group(1)
seen = [0, 0, 0, 0, 0]
radio_number = 0
show_index = 0

def on_forever():
    radio.send_number(radio_number)
    basic.pause(1000)
basic.forever(on_forever)

def on_received_number(receivedNumber):
    global seen
    if receivedNumber != radio_number:
        seen[receivedNumber] = seen[receivedNumber] + 1
radio.on_received_number(on_received_number)

def on_button_pressed_a():
    global radio_number
    radio_number = (radio_number + 1) % 5
    basic.show_number(radio_number)
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    global show_index
    basic.show_number(seen[show_index])
    show_index = (show_index + 1) % 5
input.on_button_pressed(Button.B, on_button_pressed_b)
```

Each device broadcasts its `radio_number` every second and counts what it hears from others. A picks your ID, and B shows each count in turn. `% 5` keeps the index between 0 and 4.

**Discuss:** What should happen each time a message arrives? What breaks if two people pick the same ID?

**Do:** Enter this program. Press A on one simulated micro:bit to choose its ID, and watch the other.

<details><summary>Speaker notes</summary>

The received number is the index, so only one slot changes per message. The `!=` check stops a device counting its own broadcasts.

</details>

## Trace the Array

You are device 2. Devices 1 and 3 are nearby, each broadcasting once per second.

| Event | `receivedNumber` | `seen` after |
|---|---|---|
| Program starts | - | `[0, 0, 0, 0, 0]` |
| Message from device 1 | 1 | `[0, 1, 0, 0, 0]` |
| Message from device 3 | 3 | `[0, 1, 0, 1, 0]` |
| Message from device 1 | 1 | `[0, 2, 0, 1, 0]` |

**Discuss:** Each device sends once per second. What does a count of 3 in `seen[1]` tell you?

**Do:** Add three more messages, from devices 3, 3, and 1. Write the array after each.

<details><summary>Speaker notes</summary>

Point at the one slot that changes in each row. Messages heard is about the same as seconds spent nearby, which sets up the next slide.

</details>

## Make It Yours

1. Each press of **A** raises your radio number by 1. Show it on screen so no two people share one.
2. Show one value from the array when you press the other button.
3. Show **seconds** near each person instead of message counts.

**Discuss:** Why send `radio_number` in a variable instead of a fixed number? Either works, so what do you gain? For step 3, how could you guess how long someone spoke by counting the words you heard?

**Do:** Make the changes and test with a partner for about 30 seconds. Do your numbers match the time you spent near each other?

<details><summary>Speaker notes</summary>

A variable can change while the program runs. Each device sends on a fixed schedule, so count times that schedule gives the time.

</details>

## Common Mistakes

- **Off by one:** a 5-slot array has no `seen[5]`, and asking for it stops the program.
- **No `radio.set_group(...)`:** devices in different groups never hear each other, so every count stays 0.
- **Two people with one radio number:** their counts merge.
- **No `!=` check:** some setups let you hear yourself and inflate your own slot.

**Discuss:** Which would be hardest to spot if your counts looked wrong?

**Do:** Check your program against each mistake.

<details><summary>Speaker notes</summary>

When counts look wrong, show the index first. Most array bugs are the wrong index.

</details>

## Wrap-Up

An array holds many values in one variable. An index picks one. Indices start at 0, and a variable as an index lets one line update the right counter.

**Discuss:** What else could you count this way?

**Do:** Try the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-socialvicinity-practice.md): four exercises with solutions.

<details><summary>Speaker notes</summary>

We use arrays again on bigger data soon.

</details>

## After Class

- [Practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-socialvicinity-practice.md)
