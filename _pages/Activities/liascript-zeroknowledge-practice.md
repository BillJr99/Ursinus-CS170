<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-zeroknowledge-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Zero Knowledge Coin Flip: Practice

This deck goes with the in-class [Zero Knowledge Coin Flip](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-zeroknowledge.md) slides. Work through it after class. Try each exercise on your own before you open its solution.

Exercises 1 and 2 need only pencil and paper (or any Python environment). Exercise 3 uses the MakeCode simulator, which shows two micro:bits so you can play both roles. Exercise 4 is a discussion and partner challenge.

## Exercise 1 (warm-up)

Using the phone book version: the flipper sends you the phone number 555-0182, you guess Tails, and then the flipper reveals the name "Nancy Harrison."  Walk through the verification.  Who won, and what exactly did you check?

<details><summary>Click to reveal a solution to Exercise 1</summary>

```python
# Check 1: look up "Harrison, Nancy" in the phone book -> 555-0182 (matches!)
# Check 2: the last name starts with "H" -> the flip was Heads
# You guessed Tails, so you lost - but fairly.
```

You verify two things: the name really maps to the committed phone number (so the flipper didn't swap people after your guess), and the first letter of the name encodes the result.  You lost, but you have proof nobody cheated.

</details>

## Exercise 2

The salt matters!  Suppose the flipper lazily hashes just the word `Heads` or `Tails`, with no random phrase.  Explain, step by step, how the guesser can win every single time.

<details><summary>Click to reveal a solution to Exercise 2</summary>

```python
import hashlib
h1 = hashlib.sha256("Heads".encode("utf-8")).hexdigest()
h2 = hashlib.sha256("Tails".encode("utf-8")).hexdigest()
# Compare the commitment you received to h1 and h2:
# if it equals h1, the flip was Heads -- guess Heads!
```

With only two possible inputs, the guesser just hashes both candidates and sees which one matches the commitment.  A random salt makes the input space astronomically large, so this "try every possibility" attack becomes hopeless.

</details>

## Exercise 3 (simulator)

Build a mini commitment exchange in MakeCode: player 0 presses A to choose heads (0) or tails (1), then presses B to send the *hint string* (a fake "phone number": send `num:1234` for heads or `num:9876` for tails, agreed secretly in advance with... no one!).  Player 1's device shows the hint when it arrives.  Run it on the two simulated micro:bits.

<details><summary>Click to reveal a solution to Exercise 3</summary>

```python
radio.set_group(1)
heads_tails = 0

def on_button_pressed_a():
    global heads_tails
    heads_tails = (heads_tails + 1) % 2
    basic.show_number(heads_tails)
input.on_button_pressed(Button.A, on_button_pressed_a)

def on_button_pressed_b():
    if heads_tails == 0:
        radio.send_string("num:1234")
    else:
        radio.send_string("num:9876")
input.on_button_pressed(Button.B, on_button_pressed_b)

def on_received_string(receivedString):
    basic.show_string(receivedString.split(":")[1])
radio.on_received_string(on_received_string)
```

The receiving device scrolls `1234` or `9876` across its LEDs.  Notice this toy version has the Exercise 2 flaw: with only two possible hints, a clever opponent learns the mapping after one round.  What would you add to fix it?  (A different number pair each round - a salt!)

</details>

## Exercise 4 (challenge, partner)

Rock-paper-scissors normally requires both players to reveal *simultaneously* - hard to do over radio!  Design (on paper, or in code) a commitment scheme that lets two micro:bits play fairly even though one message must arrive first.  Hint: both players commit first, then both reveal.

<details><summary>Click to reveal a solution to Exercise 4</summary>

```python
# Protocol sketch (each player, with their own secret salt):
# 1. Pick a play: rock/paper/scissors (0/1/2).
# 2. Send commit = hash(salt + str(play))     <- both players do this first
# 3. Only after receiving the other commit, send "salt play" in the clear.
# 4. Verify: hash their salt + play and compare to their earlier commit.
# 5. If it matches, apply the normal rules to decide the winner.
```

Because each player commits before seeing anything from the other, neither can wait for the opponent's choice and then pick the winning move.  The reveal-and-verify step catches anyone who tries to change their play afterward.  This "commit, then reveal" pattern is used for real in online auctions, voting protocols, and blockchain games.

</details>

