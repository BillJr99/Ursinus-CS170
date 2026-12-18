<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-rockpaperscissors.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Rock-Paper-Scissors and Protocols

Two micro:bits in a crowded room need to find each other and play, without mixing up anyone else's messages. Today we build the rules they follow: a protocol that uses the Bluetooth radio.

**By the end of today you can:**

- Explain what a protocol and a state are
- Describe the three-way handshake
- Use a `protocol_state` variable to decide what each message means
- Build a small radio program that pairs two micro:bits and plays a round of rock-paper-scissors

<details><summary>Speaker notes</summary>

The game is only an excuse. What we are really building is a protocol that works for any program: it lets many devices shouting in one room pair up with exactly one partner each. Pairing took us several steps, and that is the point. Go slowly, and check your state values as you go.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Paper handshake | Find a partner with a paper symbol, then name the three steps |
| Pairing | Build `request`, `response` and `acknowledge` on the micro:bit |
| Playing | Send a guess, receive a guess, find the winner |
| Finishing | End the game, set IDs, recover from missed connections |
| Wrap-up | Trace a handshake, check common mistakes |

**Do:** Open the [MakeCode editor](https://makecode.microbit.org/) in Python mode, with the simulator visible. It shows a second micro:bit whenever your program uses the radio.

<details><summary>Speaker notes</summary>

Build the program in the order of the slides. Each slide adds one handler to the same program, and the `# same as before...` comments mean keep the earlier code in place.

</details>

## Matching Up with a Player

Walk around the room and find a partner to play rock-paper-scissors with. Play with only one person, and do not match up with someone else while you are playing.

**Discuss:** How did you know that someone was playing, as opposed to looking for a partner? What would have made it easier to match up?

**Do:** Try this: write a question mark on a sheet of paper to show you need a partner. When you find one, flip your paper to an exclamation point. Then work out what the other person should do.

<details><summary>Speaker notes</summary>

Saying "I need a partner" every few seconds works but feels awkward. The paper symbol is your **state**: what you are looking to do right now. Everyone can see it and match up with you. But what should the other person do when you flip yours? They flip theirs too, to show they are matched. That is a three-way handshake.

</details>

## The Three-Way Handshake

**Discuss:** What are the three steps? Write them down before you read on.

1. Find a partner that is not yet paired, and let them know you are ready to pair with them.
2. Once they contact you, tell that person you are also ready to pair with them.
3. They receive your response, and now you are fully paired.

In steps 1 and 2, a partner finds you and connects to you. In steps 2 and 3, you meet that partner and connect back. Three steps in all.

**Do:** Act it out with a partner, using only the paper symbols.

<details><summary>Speaker notes</summary>

This is the basic foundation for the way computers connect to one another on the Internet. We will see the same pattern again on the trace slide. The paper is going to turn into a variable in our program.

</details>

## Finding a Partner

The sheet of paper becomes a numeric variable, `protocol_state`. We set it to 0 in `on start` (the question mark: looking for a partner). We also need `my_id`, so a partner can tell who we are.

As long as the state is 0, we keep sending a `request` message: one word, a space, and our ID.

```python
def on_forever():
    if protocol_state == 0:
        radio.send_string("request" + " " + convert_to_text(my_id))
```

**Discuss:** We set every `my_id` to 0 for now. Why will that be a problem, and where will we fix it?

**Do:** Add `protocol_state` and `my_id` in `on start`. Add a `pause` of about a second to the loop, so we do not send constantly and waste battery.

<details><summary>Speaker notes</summary>

We will give each device its own ID with a button later. Until then, we will ignore any message sent from our own ID. The pause saves battery, and it also keeps the radio from drowning in our own repeated messages.

</details>

## Receiving a Request

When we receive a string, we check its first word. If the message is a `request`, its second word is the sender's ID. `split(" ")` breaks the message by spaces, and index 1 is that second word, because index 0 is `request`.

Two rules keep us safe:

- Respond only if our own `protocol_state` is 0, so nobody cuts in on a connection.
- Ignore messages from our own ID.

Then we reply with a `response` message with the sender's ID and our own, and we move to state 1.

```python
def on_received_string(receivedString):
    global sender, protocol_state
    if receivedString.includes("request"):
        if protocol_state == 0:
            sender = parse_float(receivedString.split(" ")[1])
            if sender != my_id:
                protocol_state = 1
                radio.send_string("response" + " " + convert_to_text(sender) + " " \
                                  + convert_to_text(my_id))
```

**Discuss:** Why do we address the response to a specific ID? What would happen if we did not?

**Do:** Add this handler, then explain to your team why the state changes to 1 and not 2.

<details><summary>Speaker notes</summary>

Everyone in the room hears every message, so we address ours. Everybody else should ignore it, since we are only partnering with one person. State 1 means mid-handshake: we have offered to pair with someone, and we are waiting to hear back. Changing state right away is what keeps us from abandoning them to partner with somebody else.

</details>

## Receiving the Response

When a `response` arrives, we make sure of two things:

1. Our state is 0, so we are still looking for a partner.
2. The message is addressed to our ID (split index 1).

If so, this is step 3 of the handshake. We note the sender (split index 2), move to state 2 (paired), and send an `acknowledge`.

```python
def on_received_string(receivedString):
    global sender, protocol_state
    if receivedString.includes("request"):
        # same as before...
    elif receivedString.includes("response"):
        if protocol_state == 0 and parse_float(receivedString.split(" ")[1]) == my_id:
            sender = parse_float(receivedString.split(" ")[2])
            if sender != my_id:
                protocol_state = 2
                radio.send_string("acknowledge" + " " + convert_to_text(sender) + " " \
                                  + convert_to_text(my_id))
```

**Discuss:** What if someone is asked to pair with two people at the same time? Which one do we choose?

**Do:** Add the `elif` branch to your handler.

<details><summary>Speaker notes</summary>

We are not really picking: we just reply to the person whose message we saw first. This is the guard against being asked by two people at once. Note the indices. In "response 5 9", index 0 is the word, index 1 is the recipient, and index 2 is the sender.

</details>

## Receiving the Acknowledge

We just sent a new kind of message, so we need to handle it. When an `acknowledge` arrives, we have a new partner! Check three things first:

1. We are in the middle of a handshake (state 1).
2. The message is addressed to our ID.
3. It comes from the partner we paired with in the earlier step (the `sender` we saved).

```python
def on_received_string(receivedString):
    global sender, protocol_state
    if receivedString.includes("request"):
        # same as before...
    elif receivedString.includes("response"):
        # same as before...
    elif receivedString.includes("acknowledge"):
        if protocol_state == 1 and parse_float(receivedString.split(" ")[1]) == my_id \
           and parse_float(receivedString.split(" ")[2]) == sender:
            protocol_state = 2
```

**Discuss:** Which state number means "I have a partner"?

**Do:** Add the branch. Then trace the handshake for Ava (id 5) and Ben (id 9) on the next slide.

<details><summary>Speaker notes</summary>

We made a protocol: lots of devices shouting for partners in a room can pair up. Once we know our partner's ID and know they have us as a partner, we message them directly, and we ignore everything else. It is like a conversation at a party: lots of background noise, but you listen to one person.

</details>

## Tracing the Handshake

Ava has `my_id = 5` and Ben has `my_id = 9`. Both start in state 0.

| Step | Radio message (heard by everyone) | Ava (id 5) state / `sender` | Ben (id 9) state / `sender` |
|---|---|---|---|
| 1 | Ava broadcasts `request 5` | 0 / - | 0 / - |
| 2 | Ben hears it: his state is 0 and 5 is not 9, so he replies `response 5 9` | 0 / - | **1** / `sender = 5` |
| 3 | Ava hears `response 5 9`: her state is 0 and it is addressed to 5, so she replies `acknowledge 9 5` | **2** / `sender = 9` | 1 / 5 |
| 4 | Ben hears `acknowledge 9 5`: his state is 1, it is addressed to 9, and it is from his `sender` (5) | 2 / 9 | **2** / 5 |

**Discuss:** A third micro:bit, Cai (id 7), hears all of these messages. Which of her checks fails each time?

**Do:** Cover the table, and rebuild the last two columns from the messages alone.

<details><summary>Speaker notes</summary>

Three messages, and both sides end in state 2 knowing exactly who their partner is. The response is not addressed to 7 and she never set sender to 5, so Cai keeps searching. That is the protocol doing its job. This same three-message pattern, called SYN, SYN-ACK, ACK, is how your computer opens every connection on the Internet, using a protocol named TCP.

</details>

## Picking Our Guess

The B button cycles the guess through 0 (rock), 1 (paper) and 2 (scissors). We set `rps` to `(rps + 1) % 3`.

```python
def on_button_pressed_b():
    global rps
    rps = (rps + 1) % 3
    if rps == 0:
        basic.show_icon(IconNames.SMALL_HEART)
    elif rps == 1:
        basic.show_icon(IconNames.CHESSBOARD)
    else:
        basic.show_icon(IconNames.SCISSORS)
input.on_button_pressed(Button.B, on_button_pressed_b)
```

**Discuss:** Why do we use `% 3` instead of just adding 1?

**Do:** Add this handler and press B several times in the simulator.

<details><summary>Speaker notes</summary>

A remainder after dividing by 3 can only be 0, 1 or 2, so the modulus keeps the guess legal however many times you press. The icons are only a way to see which one you chose.

</details>

## Sending Our Guess

Pressing A+B together sends a `play` message: our partner's ID, our ID, and our guess. We should only send when we are paired (state 2). After sending we move to state 3: "I have played".

```python
def on_button_pressed_ab():
    global protocol_state, sender, my_id, rps
    if protocol_state == 2:
        radio.send_string("play" + " " + convert_to_text(sender) + " " \
                          + convert_to_text(my_id) + " " \
                          + convert_to_text(rps))
        protocol_state = 3
input.on_button_pressed(Button.AB, on_button_pressed_ab)
```

**Discuss:** What would go wrong if we sent a `play` message while our state was 0?

**Do:** Add this handler, then keep it open: we change it on the next slide.

<details><summary>Speaker notes</summary>

Without the state check, pressing A+B before pairing would send a message to a partner who does not exist, and might confuse devices that are still searching. Guarding every action with a state check is the heart of a reliable protocol.

</details>

## Receiving a Guess

We handle `play` in the same function as the other messages. As always, the message must be addressed to us and come from our partner. We must be in state 2 (not played yet) or 3 (played). We save the guess as `opponent_rps`.

When should we check for a winner? It depends who goes first. State 3 means we have played. State 4 means they have played. So:

- When their `play` arrives and we are in state 3, check the winner. Otherwise go to state 4.
- When we press A+B and we are in state 4, check the winner. Otherwise go to state 3.

```python
def on_received_string(receivedString):
    global sender, protocol_state, opponent_rps
    if receivedString.includes("request"):
        # same as before...
    elif receivedString.includes("response"):
        # same as before...
    elif receivedString.includes("acknowledge"):
        # same as before...
    elif receivedString.includes("play"):
        if protocol_state >= 2 and parse_float(receivedString.split(" ")[1]) == my_id \
           and parse_float(receivedString.split(" ")[2]) == sender:
            opponent_rps = parse_float(receivedString.split(" ")[3])
            if protocol_state == 3:
                check_play()
            else:
                protocol_state = 4
```

And the A+B handler becomes:

```python
def on_button_pressed_ab():
    global protocol_state, sender, my_id, rps
    if protocol_state >= 2:
        radio.send_string("play" + " " + convert_to_text(sender) + " " \
                          + convert_to_text(my_id) + " " \
                          + convert_to_text(rps))
        if protocol_state == 4:
            check_play()
        else:
            protocol_state = 3
input.on_button_pressed(Button.AB, on_button_pressed_ab)
```

**Discuss:** Draw a flowchart of states 2, 3 and 4. Show both orders: you play first, and they play first.

**Do:** Update both handlers, and add an empty `check_play()` for now.

<details><summary>Speaker notes</summary>

This is the tricky part, so the flowchart matters. The same two states, 3 and 4, let both devices reach the winner check no matter who plays first. The check is in both places because either event can be the second one.

</details>

## Determining the Winner

`check_play()` compares `rps` with `opponent_rps`. The rules:

1. Paper (1) covers Rock (0)
2. Rock (0) crushes Scissors (2)
3. Scissors (2) cuts Paper (1)
4. If they are the same, it is a tie

We set `result` to 1 for a win, 0 for a loss and 2 for a tie.

```python
def check_play():
    global result
    basic.show_icon(IconNames.SURPRISED)
    if rps == opponent_rps:
        result = 2
    elif rps == 0 and opponent_rps == 2:
        result = 1
    elif rps == 1 and opponent_rps == 0:
        result = 1
    elif rps == 2 and opponent_rps == 1:
        result = 1
    else:
        result = 0
    if result == 1:
        basic.show_icon(IconNames.HAPPY)
    elif result == 2:
        basic.show_icon(IconNames.STICK_FIGURE)
    else:
        basic.show_icon(IconNames.SAD)
```

**Discuss:** Why does the tie check come first in the chain?

**Do:** Fill in `check_play()`. In the simulator with two micro:bits, test a win, a tie and a loss.

<details><summary>Speaker notes</summary>

The chain checks the tie first, then the three winning combinations, so anything left over must be a loss. Your opponent's device runs the same function with the values swapped, so the two screens always agree about who won.

</details>

## Finishing Touches

Three small additions make the program usable in a room.

**The end of the game.** Add state 5, "finished". Set it inside `check_play()`, and add a check to every `if` so that you ignore all messages in state 5. Reset the micro:bit to play again.

**Setting your ID.** Everyone starts with ID 0, so let the A button raise it:

```python
def on_button_pressed_a():
    global my_id
    my_id += 1
    basic.show_number(my_id)
input.on_button_pressed(Button.A, on_button_pressed_a)
```

**Missed connections.** If you start to connect and the other person walks away, reset after a few seconds. Count with `age` in the `forever` loop, and reset the state to 0 when it passes 10. Keep `my_id`, and reset everything else:

```python
def reset():
    global protocol_state, sender, rps, opponent_rps, result, age
    protocol_state = 0
    sender = 0
    rps = 0
    opponent_rps = 0
    result = 0
    age = 0
    basic.show_number(my_id)
```

```python
def on_forever():
    global age
    if protocol_state == 0:
        radio.send_string("request" + " " + convert_to_text(my_id))
    basic.pause(1000)
    if protocol_state <= 1:
        age = age + 1
        if age > 10:
            reset()
```

**Discuss:** What would happen if the `age` check did not look at the state, and you were already paired with someone?

**Do:** Give your two micro:bits IDs 1 and 2 with the A button, pair them, and play a round. Then try to break it: press A+B before pairing finishes.

<details><summary>Speaker notes</summary>

We pick ID by button because, without asking everyone to edit their own program, the ID has to start the same for everyone. The age reset only runs in states 0 and 1, so a paired player never gets dropped. When you press A+B early, the state check is what stops anything bad from happening, so find that check.

</details>

## The Finished Project

My finished product is at [https://www.billmongan.com/rock-paper-scissors-protocol/](https://www.billmongan.com/rock-paper-scissors-protocol/). The MakeCode project link is no longer available. The Python code is in [this gist](https://gist.github.com/BillJr99/2e8019816a7b14746a600988fce855f1) (script embed address: https://gist.github.com/BillJr99/2e8019816a7b14746a600988fce855f1.js).

**Discuss:** A **protocol** is an agreed set of rules for a conversation. A **state machine** is how each program remembers where it is. Which messages are in our protocol, and which state values (0 to 5) does each one change?

**Do:** Write down the six states and the event that moves a device from each to the next.

<details><summary>Speaker notes</summary>

As long as both sides follow the rules, they cooperate without ever seeing each other. Every handler first checks the state, then updates it afterward, and the check stops a stray message from derailing your game. States: 0 searching, 1 mid-handshake, 2 paired, 3 I played, 4 they played, 5 game over.

</details>

## Common Mistakes

- **Forgetting `radio.set_group(...)`, or using different groups:** nobody hears anybody, and everyone stays in state 0.
- **Missing `global` in a handler:** assigning to `protocol_state` without `global` makes a local copy, and the state never advances.
- **Skipping the address check:** one player's `play` can be picked up by every device in the room.
- **Off by one in `split`:** in `response 5 9`, index 1 is the recipient and index 2 is the sender.

**Discuss:** Which of these would be hardest to find from the behavior alone?

**Do:** Open the practice deck and try the exercises.

<details><summary>Speaker notes</summary>

If nothing happens at all, check the group first. If pairing is stuck in state 1, check your indices in split.

</details>

## After Class

- [Rock-Paper-Scissors: Practice](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-rockpaperscissors-practice.md) has four exercises with solutions
- [MakeCode simulator](https://makecode.microbit.org/)
