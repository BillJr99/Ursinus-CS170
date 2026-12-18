<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-zeroknowledge.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Trust and Privacy: Zero Knowledge Coin Flip

How can two people flip a coin fairly when they cannot see each other, like over the phone or in a chat? Today we build a protocol where neither player has to trust the other, and we meet the idea behind how the Internet keeps secrets: proof without a spoiler.

**By the end of today you can:**

- Explain a commitment and why it stops cheating
- Explain a one-way function, with the phone book as the example
- Run a hash-based coin flip, and say why it needs a random "salt"

<details><summary>Speaker notes</summary>

Today we learn about zero knowledge protocols that exchange secret information over the Internet. We will not do the math today. We will demonstrate what the math lets us do.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| The problem | Think about how a coin flip can be unfair |
| Zero knowledge | Meet examples of proving you know something without revealing it |
| Phone book | Play the coin flip with the phone book |
| micro:bit | Build the protocol on two micro:bits |
| Hashing | Do the same thing with SHA-256 in Python |

**Do:** Find a partner. You will play both roles during the day.

<details><summary>Speaker notes</summary>

Keep one pair per micro:bit group number. Everything in the micro:bit part happens over the radio, just as it would over a phone or chat.

</details>

## A Motivating Problem: Flipping a Coin

Suppose you flip a coin and the other person guesses. If they guess correctly, they go first in a game or win a prize, so both players have a reason to cheat. And you may be talking over the phone or in a chat, so you cannot watch each other.

**Discuss:** How could the flipper cheat? How could the guesser cheat?

**Do:** Flip a coin yourself (or ask a teammate to) and write down the ways each player could cheat if you could not see each other.

<details><summary>Speaker notes</summary>

The flipper can change the answer after hearing the guess. The guesser can cheat if the answer leaks before they guess. Hold those two failures in mind, because each half of our protocol blocks one of them.

</details>

## Zero Knowledge

A [zero-knowledge proof](https://en.wikipedia.org/wiki/Zero-knowledge_proof) lets us show that we know whether the coin was heads or tails without revealing which. We share something the other person can **verify** after we reveal the answer. The math is related to the cryptography that protects information on the Internet.

The key is to share information that fits the answer but cannot be reverse-engineered into it. The other person knows we know, and learns nothing else.

- **Where's Waldo** (also called [Where's Wally](https://en.wikipedia.org/wiki/Where%27s_Wally)): cut a circle out of a sheet and hold it over the page so the other person sees Waldo through the hole and nothing else. See [this write-up](https://medium.com/swlh/a-zero-knowledge-proof-for-wheres-wally-930c21e55399).
- **The Zero Knowledge Cave:** two paths through a cave both lead back to the entrance, but the way is blocked in the middle. To prove you can get through the obstacle, you enter on one path and return on the other. The watcher does not follow, so they do not learn how you got through, yet they can be pretty sure you did.

<img style="max-width:100%;" alt="Zero Knowledge Cave" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Zero_knowledge_cave_1.svg">

**Discuss:** What does the watcher learn in each example, and what do they not learn?

**Do:** Invent your own example of proving you know something without telling it.

<details><summary>Speaker notes</summary>

Pay attention to how the examples differ. In Waldo the proof is the hole. In the cave, the proof is that you came out of the other side.

</details>

## The Phone Book Commitment

Suppose the coin lands Heads. We do not want to say so, because the guesser would just guess Heads. The guesser does not want to tell us their guess either.

Instead we look in a phone book ([one](https://www.blackbaud.com/files/customreports/PhoneDirectory_web.pdf), [another](https://fliphtml5.com/gfpa/uygl/basic)) and pick a person whose name begins with **H** for Heads. We share only their **phone number**.

Finding that number in the book is easy if you know the name. Finding the name from the number is very hard, and unlikely to work more than once. This is a **one-way hash function**.

Then the guesser guesses, and we reveal the name. The guesser checks that the name matches the number and begins with H.

**Discuss:** Why can't the flipper change the answer after hearing the guess? Why can't the guesser work out the answer from the number?

**Do:** With a partner, play one round using any phone book listing. Pick the name, share only the number, and let your partner guess.

<details><summary>Speaker notes</summary>

The number is a commitment: it locks in the flip before anyone guesses. The one-way part keeps the answer hidden until we choose to reveal.

</details>

## The Protocol

On the micro:bit, we use the radio to run it between two devices. I wrote it so that the players:

1. Pick heads or tails with the buttons.
2. Send a phone number tied to a name that starts with that letter.
3. Let the other player guess heads or tails.
4. Send the name, and decide the winner.

We use the radio group 1. Other teams should change it to a unique number so they only hear each other. Three variables run the game:

- **player** is 0 for the flipper and 1 for the guesser.
- **heads_tails** is 0 for heads and 1 for tails.
- **guess** is the other person's guess, 0 for heads and 1 for tails.

**Discuss:** Why do we need both a hint (the phone number) and a reveal (the name)?

**Do:** In the [MakeCode simulator](https://makecode.microbit.org/), set the radio group and create the three variables in **on start**. A placeholder radio message there makes the simulator load the second micro:bit.

<details><summary>Speaker notes</summary>

The hint comes first and the reveal comes last. That order is the whole idea. Everything else is bookkeeping with variables.

</details>

## Setting Up Each Round

**on button A+B pressed** picks who is who. Set **player** to player plus 1, then take the remainder divided by 2. If it was 0 it becomes 1, and if it was 1 it becomes 0, because 2 divided by 2 leaves no remainder. Show the player number on the screen.

Then set up the round:

- **hintsent** and **guesssent** are 0, because we have not exchanged anything yet.
- **headsnumber** and **headsname** are a phone number and a name that begins with H.
- **tailsnumber** and **tailsname** are the same, with T.

**Discuss:** Why use the remainder to switch between 0 and 1?

**Do:** Add the **on button A+B pressed** block and the variables.

<details><summary>Speaker notes</summary>

You could set these variables in **on start** too. I set them here so each new round starts fresh.

</details>

## Flip, Guess, and Send

**on button A pressed:** if **player** is 0, flip **heads_tails** between 0 and 1, then set **phonenumber** and **phonename** from the heads pair or the tails pair. If **player** is 1, set **guess** to 0 or 1 the same way. I show a heart for Heads and a musical note for Tails.

**on button B pressed:** Player 0 sends the hint, which is only the phone number. Send it as a string made by joining `num`, `:`, and **phonenumber**. The `:` lets the receiver read the type on the left and the data on the right. Set **hintsent** to 1. Player 1 sends the radio number **guess** and sets **guesssent** to 1. This is safe, because player 1 only guesses after the hint has locked in the flip.

**Discuss:** What could player 1 learn from the phone number alone?

**Do:** Add both button blocks.

<details><summary>Speaker notes</summary>

Sometimes both people have secrets, and we would do the same thing in the other direction. To keep it simple, we send the guess plainly.

</details>

## Receiving and Checking

Both players need to check for a winner, so I wrote a function, **checkForWinner**. It shows a checkmark if **guess** equals **heads_tails** and an X if not, then pauses for 1 second so you can see it.

**on radio received (number):** this is the guess, so if **player** is 0, set **guess** and **guesssent**, send **heads_tails** and a string joining `name`, `:`, and **phonename**, then call **checkForWinner**. Else we are player 1, so set **heads_tails** to the number we received.

**on radio received (String):** only player 1 gets strings. Use `split(receivedString) at :` inside `get value at 0`. If it is **num**, set **phonenumber** to value 1 of the split and show it. Otherwise it is **name**, so set **phonename**, show it, and call **checkForWinner**.

**Discuss:** Why can player 0 send the real flip only after the guess arrives?

**Do:** Add the two receive blocks and the function.

<details><summary>Speaker notes</summary>

Sending **heads_tails** is optional, since the name already tells the result. We send both because we are flipping a coin.

</details>

## To Play

1. Both players press **A+B** to choose a player number.
2. Player 0 presses **A** to pick heads or tails. Player 1 presses **A** to guess.
3. Player 0 presses **B** to send the hint.
4. Player 1 presses **B** to send the guess.
5. Player 0 sends the result back, and both devices show the result and the name.

**Discuss:** At which step is the flipper locked in?

**Do:** Play three rounds, swapping roles each time.

<details><summary>Speaker notes</summary>

Watch for teams who press B in the wrong order. The hint always goes first.

</details>

## Hash Functions

Real zero-knowledge proofs use deeper math, like multiplying two large primes: easy to do and hard to undo. The principle is the same: share information that is hard to reverse. We can swap the phone book for a one-way **hash function**.

Player 0 gives player 1 a message to hash, such as a random string of words. This shows they are flipping now, like holding up today's newspaper. Player 1 picks Heads or Tails and builds a string of that message plus the result, then hashes it:

```python
hashed = hashlib.sha256(unhashed.encode("utf-8")).hexdigest()
```

The flipper shares the hash, the other player guesses, and then the flipper sends the original string. The other player hashes it too. If the two hashes match, the result is valid.

You can run the program twice, once as sender and once as receiver, from [this gist](https://gist.github.com/BillJr99/fa3d29475bf15bc92eb5f6c707685cd9) (script embed address: https://gist.github.com/BillJr99/fa3d29475bf15bc92eb5f6c707685cd9.js).

**Discuss:** What secrets besides a coin flip could you exchange this way?

**Do:** Run the program with a partner. Then change it to a protocol of your own design.

<details><summary>Speaker notes</summary>

The idea is the same as the phone book: commit, guess, reveal, verify.

</details>

## Trace One Round

Priya flips and Quinn guesses. Priya's random phrase is `purple elephant`.

| Step | Who acts | What happens | What Quinn learns |
|---|---|---|---|
| 1 | Priya | Flips **Heads**, builds `purple elephant Heads`, and hashes it, getting (say) `3f8a9c...` | Nothing yet |
| 2 | Priya to Quinn | Sends only the hash `3f8a9c...` | A scrambled code, and Priya is locked in |
| 3 | Quinn to Priya | Guesses **Tails** | Priya hears the guess after committing |
| 4 | Priya to Quinn | Reveals `purple elephant Heads` | The result: Heads. Quinn lost, but should he believe it? |
| 5 | Quinn | Hashes `purple elephant Heads` and gets `3f8a9c...` | It matches step 2, so Priya committed before the guess |

**Discuss:** Why did we add a random phrase, instead of hashing just "Heads" or "Tails"? How might skipping it have been used to cheat?

**Do:** Suppose Priya tries to switch her answer in step 4. What would Quinn see?

<details><summary>Speaker notes</summary>

A random phrase is sometimes called a "salt," a seasoning mixed into the data. Come back to this question after students have tried to answer it. The practice deck works through the attack.

</details>

## Common Mistakes

- **Hashing just "Heads" or "Tails" with no salt.** With only two answers, Quinn hashes both, compares with the commitment, and knows the flip before guessing.
- **Revealing the salt early.** It is part of the secret until the reveal.
- **Changing even one character between commit and reveal.** `purple elephant Heads` and `Purple elephant Heads` hash to totally different codes.
- **Forgetting the radio group,** or two pairs sharing group 1. Other teams' `num:` and `name:` messages barge in.
- **Mixing up the split index.** `num:5551234` has the type on the left (index 0) and the data on the right (index 1).

**Discuss:** Which is easiest to do by accident?

**Do:** Check your program against each one.

<details><summary>Speaker notes</summary>

A one-character change is the most common surprise. Send the string exactly as you hashed it.

</details>

## The Finished Project

- [My finished micro:bit project](https://www.billmongan.com/minizeroknowledgecoinflip/)
- [The hashing version](https://www.billmongan.com/Ursinus-CS170-Fall2024/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS170%2Fgh-pages%2Ffiles%2Freplit%2FZeroKnowledgeCoinFlip.zip&title=Zero%20Knowledge%20Coin%20Flip)

<img style="max-width:100%;" alt="The finished zero knowledge coin flip project in the Microbit Makecode" src="https://github.com/billjr99/minizeroknowledgecoinflip/raw/master/.github/makecode/blocks.png">

**Discuss:** What differs between the micro:bit version and the hash version?

**Do:** Compare your program with the finished project.

<details><summary>Speaker notes</summary>

Compare structure, not code. Where does each version commit? Where does it reveal?

</details>

## Wrap-Up

- A **commitment** locks in an answer before the guess. The flipper cannot change it later.
- A **one-way function** is easy to check and nearly impossible to reverse. SHA-256 is the industrial-strength version of the phone book.
- Together, neither player has to trust the other. That is a **zero-knowledge**-style exchange: proof without a spoiler.

**Discuss:** Where else would you want a commit-then-reveal protocol?

**Do:** Try the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-zeroknowledge-practice.md): four exercises with solutions.

<details><summary>Speaker notes</summary>

If you remember two words from today, remember commitment and one-way function.

</details>

## After Class

- [Practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-zeroknowledge-practice.md)
