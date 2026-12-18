<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-microbitprng.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The micro:bit and Pseudorandom Number Generators

Computers follow instructions exactly, so how can one pick a number "at random"? Today we find out, and we build a random number generator on the micro:bit.

**By the end of today you can:**

- Explain why a computer cannot generate truly random numbers
- Explain what a pseudorandom number generator (PRNG) and a seed are
- Use a formula to generate a sequence of pseudorandom numbers by hand
- Create and change variables on the micro:bit, and implement the formula in code
- Save your MakeCode project to a GitHub account

<details><summary>Speaker notes</summary>

We start with something familiar, picking a number, and end with a working generator. You do not need any programming experience. The micro:bit blocks and the Python tab show the same program in two forms, and we will compare them near the end.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Warm-up | Pick numbers "at random" and look at what the class chose |
| Computers and randomness | Watch a short video and decide how a computer might choose |
| The formula | Trace a pseudorandom generator by hand |
| The micro:bit | Build the generator with variables and a button |
| Wrap-up | View the Python version and save your project |

**Do:** Sit with your team and pick one person to type. Everyone checks the arithmetic out loud.

<details><summary>Speaker notes</summary>

Today is half whiteboard and half micro:bit. The hand tracing comes first on purpose, because the code is just the same arithmetic written down.

</details>

## What Does "Random" Mean?

> From where we stand the rain seems random. If we could stand somewhere else, we would see the order in it.
>
> Tony Hillerman, Coyote Waits

**Discuss:** What does it mean to be "random"? How did you decide what to pick, and how did you make sure the numbers were truly random?

**Do:** Pick three numbers from 1 to 10 at random and write them on the board. Then look at the whole class. What do you notice about the distribution?

<details><summary>Speaker notes</summary>

Collect everyone's numbers before we talk, and let the class look for patterns on their own. The quote is a hint for the next few slides: whether something looks random depends on where you stand and what you know.

</details>

## Computers and Random Numbers

??[Computers and random numbers](https://www.youtube.com/embed/nl_62s1xqCo)

**Discuss:** How do computers pick numbers "at random"? How do they decide when to spawn certain "random" events? Is this video game player really good at the game?

**Do:** Write down your team's best guess for how a computer could choose a number. We will test it on the next slide.

<details><summary>Speaker notes</summary>

Watch the video once, then let teams argue. I want guesses, not correct answers. We will test them on the next slides.

</details>

## Pseudorandom Numbers

A computer does exactly what its instructions say, so it cannot pick a truly random number. Instead it uses a **pseudorandom number generator (PRNG)**: a formula that produces numbers that *look* random. Each number is fixed by the one before it.

One classic PRNG is the **Linear Congruential Generator** (LCG):

$$
X_{next} = (a \times X_{current} + c) \bmod m
$$

- `a` is the **multiplier**, `c` is the **adder**, and `m` is the **modulus** (we keep the remainder after dividing by `m`).
- The first value of X is the **seed**.

![PRNG formula](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-microbitprng/PRNG.png)

<img width="512" alt="Linear congruential generator visualisation" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Linear_congruential_generator_visualisation.svg">

[Linear Congruential Generator](https://en.wikipedia.org/wiki/Linear_congruential_generator) | [Visualization by Cmglee, CC BY-SA 3.0](https://commons.wikimedia.org/wiki/File:Linear_congruential_generator_visualisation.svg)

**Discuss:** What would happen if two people used the same starting value (the seed)? How might video games generate a seed?

**Do:** Choose a starting value and generate three numbers with the formula. Use `a = 5`, `c = 3` and `m = 16`.

<details><summary>Speaker notes</summary>

"Pseudo" means "sort of" or "fake". The numbers only pretend to be random. The seed is where the sequence starts, and anyone with the same seed and the same a, c and m gets exactly the same sequence. Walk the room and check that teams take the remainder, not the quotient.

</details>

## Tracing the Formula

Tracing means playing computer: we compute each step with concrete numbers. Here is one trace with seed `7`, `a = 5`, `c = 3` and `m = 16`.

| Press | `current` before | $a \times X + c$ | remainder after dividing by 16 | `current` after |
|---|---|---|---|---|
| 1 | 7 | $5 \times 7 + 3 = 38$ | $38 \bmod 16 = 6$ | 6 |
| 2 | 6 | $5 \times 6 + 3 = 33$ | $33 \bmod 16 = 1$ | 1 |
| 3 | 1 | $5 \times 1 + 3 = 8$ | $8 \bmod 16 = 8$ | 8 |

**Discuss:** Why can this generator only ever produce numbers from 0 to 15?

**Do:** Compare your three numbers with the table. Did your seed give a different sequence? Trace three steps with `a = 3`, `c = 1`, `m = 10` and seed `4` as well.

<details><summary>Speaker notes</summary>

Notice that each answer is fed back in as the next X. The sequence 7, 6, 1, 8 looks scattered, but a neighbor with seed 7 gets exactly the same numbers. Point at the remainder column while teams think about the discussion question.

</details>

## Meet the micro:bit

![micro:bit v1 and v2](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Micro-bit_v1_%26_v2.JPG)

A micro:bit is a "programmable unit" that has:

- electrical connections
- an LED output display
- radios
- a compass
- an accelerometer
- speakers
- light sensors
- buttons

You plug it into your computer with the USB cable. If your computer has no compatible cable, you can use Bluetooth instead (next slide).

**Discuss:** Which of these parts could give a game an unpredictable seed?

**Do:** Open [MakeCode](https://makecode.microbit.org/) and start a new project. Find the simulator on the left. Click its A button.

<details><summary>Speaker notes</summary>

Everything we do today works in the simulator, so you do not need hardware to follow along. If you do have a device, plug it in now.

</details>

## Connecting Over Bluetooth

Use this only if you cannot plug the micro:bit in.

1. Hold down the A and B buttons. While holding them, press and release the reset button. "PAIRING MODE" appears on the display.
2. Open a Bluetooth application on your computer (on the Mac, one such program is LightBlue) and select the BBC micro:bit.
3. Press the A button when the micro:bit asks. A 6-digit code appears on its screen.
4. Type that code on your computer. You now have access to the micro:bit's storage.
5. Download your code from MakeCode, then drag the `.hex` file from your Downloads folder to the micro:bit disk. It restarts and launches your app automatically.

??[Pairing the micro:bit over Bluetooth on a Mac](https://www.youtube.com/embed/bIMv63Ue1C0)

**Do:** If you plan to use Bluetooth, try these steps now. Everyone else, skip to the next slide.

<details><summary>Speaker notes</summary>

The video shows a Mac, but the steps are similar on other Bluetooth computers. Tell students to ask for help early if pairing fails.

</details>

## Build It: Variables

We need four variables for a, c, m and X. Name them `multiplier`, `adder`, `modulus` and `current`.

In MakeCode, set their values in an `on start` block. Here is the same thing as Python:

```python
multiplier = 5
adder = 3
modulus = 16
current = 7  # this is our seed!

basic.show_number(current)
```

**Discuss:** Why do we give the variables names instead of writing the numbers into the formula?

**Do:** Create the four variables in `on start` with any values you like. Show the value of `current` on the screen at the end of `on start`.

<details><summary>Speaker notes</summary>

A variable is a named place to keep a value. The seed in this code is just a starting value for current. Teams may choose any values they want, but modulus must not be 0 (we cannot divide by zero).

</details>

## Build It: The A Button

When the user presses the A button, set `current` using the formula, then show it on the screen.

```python
def on_button_pressed_a():
    global current
    current = (multiplier * current + adder) % modulus
    basic.show_number(current)
input.on_button_pressed(Button.A, on_button_pressed_a)
```

**Discuss:** Is it ok that the X variable (`current`) appears on the left and the right side of the equals sign? Why or why not?

**Do:** Add this `on button A pressed` block to your project and press A in the simulator several times. Compare each number with your hand trace.

<details><summary>Speaker notes</summary>

The line "global current" tells Python we mean the current from the main program, not a brand-new one that lives only inside the function. Watch for these mistakes: forgetting global, resetting the seed inside the button handler, and treating mod as division (38 % 16 is the remainder 6, not the quotient 2).

</details>

## Looking at the Python Tab

**Do:** When you are done, click on the Python tab at the top. What do you notice about each block from the original program?

**Do:** Save your project to a GitHub account (you can create one for free). The steps are in [Saving MakeCode Projects on GitHub](https://makecode.microbit.org/github/getting-started).

**Discuss:** What does each block become in Python?

<details><summary>Speaker notes</summary>

Each block maps to one line or one function in Python. This is how many programmers move from blocks to text. Make sure everyone saves before they leave, because the GitHub save is how I will see the project.

</details>

## Wrap-Up

You saw that a computer follows a formula to produce pseudorandom numbers, and that the same seed always gives the same sequence.

**Discuss:** How would you make a game's sequence different every time it runs?

**Do:** Tell your team one thing the seed controls and one thing it does not.

**After class:** Practice with the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-microbitprng-practice.md). It has four exercises with solutions that you can run in the simulator.

<details><summary>Speaker notes</summary>

The practice deck covers a hand trace, changing the seed, a six-sided die and seeding from the clock. Do them before the next class.

</details>
