<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-hideandseek.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Hide and Seek with the micro:bit

How might a Tile or an Apple AirTag help you find your keys? Today two micro:bits play hide and seek over the radio, and we write the program that tells the seeker "warmer" or "colder."

**By the end of today you can:**

- Use the radio interface of the micro:bit
- Design an algorithm for Hide and Seek with two micro:bit devices, and draw it as a flowchart
- Implement the algorithm in the micro:bit block language
- Create button events on the micro:bit
- Use `if` statements to make decisions in a program

Teachers can set up a MakeCode Classroom environment by activating this [template](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-hideandseek/hideandseek-20220705-0243-microbit-classroom-resume-activity.html).

<details><summary>Speaker notes</summary>

We build this in small pieces: first the idea, then the flowchart, then the code, then the improvements. You need two micro:bits (or the MakeCode simulator, which shows a second micro:bit when your program uses the radio).

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Warm-up | Think about how Tiles and AirTags might work |
| Algorithm | Draw the flowchart for Marco Polo |
| Radio | Learn groups and signal strength |
| Build | Write the seeker, then trace it |
| Improve | Add timing, private channels and a number display |

**Do:** Pair up with a partner. One of you hides, one of you seeks. Swap at the end.

<details><summary>Speaker notes</summary>

Pairs matter today because each pair needs its own two devices. Keep the same pairs for the improvements at the end.

</details>

## Warm-Up: Finding Lost Things

> But I still haven't found what I'm looking for.
>
> U2

**Discuss:** How do you think Tiles or Apple AirTag devices might work? What equipment do they require?

**Do:** List on paper which features of the micro:bit might help us locate our item. As a hint, think of the game [Marco Polo](https://en.wikipedia.org/wiki/Marco_Polo_(game)).

![Apple AirTag](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Apple_AirTag.svg)

Image: [Apple AirTag](https://commons.wikimedia.org/wiki/File:Apple_AirTag.svg) by Berrely, public domain, via Wikimedia Commons.

<details><summary>Speaker notes</summary>

Let teams guess before I say anything. The AirTag picture is only there to start the conversation. The U2 line is a hint for later: our seeker also never learns where the hider is, only whether it is getting closer.

</details>

## The Idea: Marco Polo on the Radio

One micro:bit "hides" and one "seeks," like the pool game Marco Polo. The hider repeatedly shouts "Marco!" over the **radio**, a built-in feature that lets micro:bits send wireless messages. The seeker listens.

The seeker can't hear *where* the message came from. It can measure *how strong* the signal was when it arrived. That measurement is the **RSSI** (Received Signal Strength Indicator). RSSI values are negative numbers, typically between about -42 (very close) and -100 (very far or barely heard). Closer to zero means closer to the hider.

**Discuss:** If you walk toward the hider, does the RSSI go up or down? Which of the numbers -60 and -90 is the stronger signal?

**Do:** Draw a flowchart for the Marco Polo or Hide and Seek game: who says what, and who does what. For this flowchart, decide at each step whether we're getting "warmer" or "colder."

<details><summary>Speaker notes</summary>

The seeker's whole algorithm is a comparison: this message against the last one. Students often mix up "stronger" and "larger" with negative numbers, so say the two numbers out loud and let teams argue it.

</details>

## Designing the Algorithm

![Flowchart for the Hide-and-Seek game](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-hideandseek/flowchart.png)

**Discuss:** What is unique about the diamond shapes on this flowchart?

**Do:** Compare your flowchart with this one. What is the same? What is different?

<details><summary>Speaker notes</summary>

Give teams two minutes to compare before we talk. If their flowchart differs from this one but still works, that is fine. We need a flowchart that handles both warmer and colder.

</details>

## Radio Groups: The Hider

Both micro:bits need to be on the same **radio group**. Think of a group as a channel on a walkie-talkie: devices only hear messages sent on their own group. Here is the hider, which calls out every second:

```python
radio.set_group(7)

def on_forever():
    radio.send_number(0)
    basic.pause(1000)
basic.forever(on_forever)
```

**Discuss:** What happens if the two micro:bits use different group numbers?

**Do:** Build the hider in MakeCode. Use group `7`, or any number you and your partner agree on.

<details><summary>Speaker notes</summary>

The number the hider sends is not important yet. We only need the message to arrive so the seeker can measure how strong it was. Forgetting radio.set_group on both devices, or using different numbers, is the most common reason nothing happens today.

</details>

## The Seeker

Every time a message arrives, compare the *current* signal strength with the *previous* one. Stronger (a larger number, closer to zero) means **warmer**. Weaker means **colder**. Then save the current strength as the new "previous" value.

```python
radio.set_group(7)
previous_strength = -100
current_strength = -100

def on_received_number(receivedNumber):
    global previous_strength, current_strength
    current_strength = radio.received_packet(RadioPacketProperty.SIGNAL_STRENGTH)
    if current_strength > previous_strength:
        basic.show_arrow(ArrowNames.NORTH)   # warmer!
    elif current_strength < previous_strength:
        basic.show_arrow(ArrowNames.SOUTH)   # colder!
    previous_strength = current_strength
radio.on_received_number(on_received_number)
```

An up arrow appears each time you move closer to the hider between messages, and a down arrow appears when you move farther away. If the strength doesn't change at all, the display keeps showing whatever was there before.

**Discuss:** When should we update the "previous signal strength" variable, and to what should we set it? What should we do if the signal is stronger or weaker?

**Do:** In MakeCode, represent the signal strength as a variable. Each time you receive a radio message ("on radio received"), compare it to the previous value, then update it.

<details><summary>Speaker notes</summary>

Walk through the code one line at a time after teams try it. The `global` line is there because we change the variables inside a function. If we update previous_strength before comparing, we compare a number to itself and no arrow ever shows.

</details>

## Tracing the Seeker

Let's trace what happens as a seeker walks around the room while the hider calls out once per second.

| Message | `previous_strength` before | `current_strength` (RSSI) | Is current > previous? | Display | `previous_strength` after |
|---|---|---|---|---|---|
| 1 | -100 | -85 | Yes | Up arrow (warmer) | -85 |
| 2 | -85 | -70 | Yes | Up arrow (warmer) | -70 |
| 3 | -70 | -92 | No (smaller) | Down arrow (colder) | -92 |
| 4 | -92 | -60 | Yes | Up arrow (warmer) | -60 |

**Discuss:** Between which two messages did the seeker walk the wrong way? Why did we set the RSSI variables to -100 on start? What would happen if we set them to 0 instead, or to something else?

**Do:** Add a fifth message with `current_strength` of -75 and fill in the row.

<details><summary>Speaker notes</summary>

If we had started previous_strength at 0, every real message (which is always negative) would look colder, and the seeker would see down arrows even when walking straight toward the hider. Let teams get to that on their own first, then confirm it.

</details>

## Enhancing: When Do We Send?

**Discuss:** When should we send a radio signal (that is, "Marco!")? Should we do this over and over again, or pause in between? Why or why not?

**Do:** In your hider, change the pause between messages to a different number of milliseconds. What does the seeker's display do?

<details><summary>Speaker notes</summary>

There is no single right pause. A shorter pause updates the arrow more often, which changes how the game feels. Let teams report what they saw.

</details>

## Enhancing: Many Pairs at Once

**Discuss:** Which two devices are playing the Hide-and-Seek game here? How can we modify the program to allow each pair to communicate with one another without interfering with the others?

**Do:** Modify the program to set `radioNumber` to `radioNumber + 1 mod 30` and display the `radioNumber` variable value each time the B button is pressed. Send `radioNumber` as the message.

**Discuss:** Why was it important to check if `receivedNumber = radioNumber` when a message was received? Why was it helpful to send the `radioNumber` as the message?

<details><summary>Speaker notes</summary>

This is the walkie-talkie idea again. The goal is that each pair agrees on a number and uses only that one. Ask teams to say the plan in one sentence before they build it.

</details>

## Enhancing: Showing the Signal Strength

**Do:** Modify the program to display the current signal strength value when the A+B buttons are pressed together (at the same time).

**Discuss:** How might you display the hot-and-cold result as a numeric value in feet or meters, rather than a generic "warmer" or "colder"? How might we figure out the best way to convert the RSSI signal value to a distance?

<details><summary>Speaker notes</summary>

Hint for the build: store the most recent RSSI in a variable when a message arrives, and just show that variable. The distance question is open. Take a few ideas and write them on the board.

</details>

## Wrap-Up

You saw that two devices can find each other using only the strength of a radio signal, and that a single comparison between the current and previous message makes the game work.

**Discuss:** Hide your device and have your partner use the arrows to find it. Did the arrows ever mislead you? What real-world factors (walls, bodies, metal objects) might make the RSSI jump around?

**After class:** Try the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-hideandseek-practice.md). It has four exercises with solutions.

<details><summary>Speaker notes</summary>

Exercises 1 to 3 work in the simulator, and exercise 4 is best with real hardware and a partner. The common mistakes to look for: different group numbers, a missing global, updating previous before comparing, and flipping "stronger" and "larger."

</details>
