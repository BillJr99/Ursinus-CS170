<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-rockpaperscissors-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Rock-Paper-Scissors and Protocols: Practice

This deck goes with the in-class [Rock-Paper-Scissors and Protocols](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-rockpaperscissors.md) slides. Exercises 1 to 3 work in the [MakeCode simulator](https://makecode.microbit.org/), which shows a second micro:bit whenever your program uses the radio. Exercise 4 is most fun in a room full of classmates with real devices. Try each one before you reveal the solution.

## Exercise 1 (Warm-Up)

The B button cycles the guess with `rps = (rps + 1) % 3`. Without running any code, trace `rps` through six presses of B, starting from 0. What pattern do you see, and why does `% 3` guarantee `rps` is always a legal guess?

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
# press 1: (0 + 1) % 3 = 1
# press 2: (1 + 1) % 3 = 2
# press 3: (2 + 1) % 3 = 0   <- wraps around!
# press 4: 1,  press 5: 2,  press 6: 0
```

The sequence is 1, 2, 0, 1, 2, 0, and it cycles forever. Because a remainder after dividing by 3 can only be 0, 1, or 2, `rps` can never escape the set of legal guesses, no matter how many times you press B.

</details>

## Exercise 2

Trace `check_play()` by hand for these three rounds and say what icon each player sees: (a) you play rock (0), opponent plays scissors (2); (b) you play paper (1), opponent plays paper (1); (c) you play scissors (2), opponent plays rock (0).

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
# (a) rps=0, opponent_rps=2: matches "rps == 0 and opponent_rps == 2"
#     -> result = 1 (win): happy face
# (b) rps=1, opponent_rps=1: matches "rps == opponent_rps"
#     -> result = 2 (tie): stick figure
# (c) rps=2, opponent_rps=0: no win rule matches
#     -> falls to else, result = 0 (loss): sad face
```

The `if`/`elif` chain checks the tie first, then the three winning combinations. Anything left over must be a loss. Your opponent's device runs the same function with the values swapped, so in round (a) they see the sad face, and the two screens always agree on who won.

</details>

## Exercise 3

In the simulator, run the finished program on both micro:bits. Give them IDs 1 and 2 with the A button, let them pair up, and play a round. Then try to *break* it: press A+B to play before pairing finishes. Which `if` check stops anything bad from happening, and what would go wrong without it?

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
def on_button_pressed_ab():
    global protocol_state, sender, my_id, rps
    if protocol_state >= 2:   # <- this is the guard!
        radio.send_string("play ...")
```

The `protocol_state >= 2` check means "only send a play if we actually have a partner." Without it, pressing A+B in state 0 would broadcast a `play` message addressed to `sender = 0`, a partner who does not exist, and could confuse any device still searching. Guarding every action with a state check is the heart of writing a reliable protocol.

</details>

## Exercise 4 (Challenge, Partner or Classroom)

Add a scoreboard: keep `wins` and `losses` variables, update them inside `check_play()`, and show the score (for example, `2:1`) when the game reaches the finished state. If you have a room of devices, play a mini-tournament, and notice how everyone shares the same airwaves without interfering.

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
wins = 0
losses = 0

def check_play():
    global result, wins, losses
    # ... existing comparison code sets result ...
    if result == 1:
        wins += 1
        basic.show_icon(IconNames.HAPPY)
    elif result == 0:
        losses += 1
        basic.show_icon(IconNames.SAD)
    basic.pause(1000)
    basic.show_string(str(wins) + ":" + str(losses))
```

Since `check_play()` is the one place that decides the outcome, it is also the one right place to update the score. The pause keeps the win or loss icon visible before the score scrolls by.

</details>
