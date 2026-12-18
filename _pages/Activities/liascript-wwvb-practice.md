<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-wwvb-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Telling Time with WWVB: Practice

This deck goes with the in-class [Telling Time with WWVB](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-wwvb.md) slides. Work through it after class. Try each exercise on your own before you open its solution.

These exercises need no radio and no hardware, only pencil and paper or any Python environment (such as the class replit or IDLE).

## Exercise 1 (warm-up)

Classify each of these measured quiet-signal widths as a `0`, `1`, or marker, using the thresholds from the decoder (below 0.35 s is a `0`; 0.35-0.65 s is a `1`; above 0.65 s is a marker): 0.18 s, 0.55 s, 0.82 s, 0.31 s, 0.47 s.

<details><summary>Click to reveal a solution to Exercise 1</summary>

```python
# 0.18 s -> 0        (below 0.35)
# 0.55 s -> 1        (between 0.35 and 0.65)
# 0.82 s -> marker   (above 0.65)
# 0.31 s -> 0        (below 0.35, even though it's a "sloppy" 0.2!)
# 0.47 s -> 1
```

The thresholds sit halfway between the ideal widths, so each measurement is assigned to whichever ideal value it's closest to.  This tolerance for noise is what lets a wristwatch with a tiny antenna decode a station 2000 miles away.

</details>

## Exercise 2

Using the minutes weights (bits 1-8 are worth 40, 20, 10, unused, 8, 4, 2, 1), decode these received minute bits: `1, 0, 1, 0, 0, 1, 0, 1`.  Then go the other direction: what bits would WWVB send for 52 minutes past the hour?

<details><summary>Click to reveal a solution to Exercise 2</summary>

```python
# Decode: 1,0,1,0,0,1,0,1 -> 40 + 10 + 4 + 1 = 55 minutes
# Encode 52: take weights largest-first, like making change:
#   52 - 40 = 12 (bit 1 on), 12 < 20 and < 10? no: 12 - 10 = 2 (bit 3 on),
#   2 - 2 = 0 (bit 7 on)
# Bits: 1, 0, 1, 0, 0, 0, 1, 0
```

Decoding is just adding up the weights of the 1 bits.  Encoding works like making change with coins: subtract the largest weight that fits, over and over, until you reach zero.

</details>

## Exercise 3

Write a Python function `decode_minutes(bits)` that takes a list of the eight minute bits and returns the number of minutes, using the weights from Exercise 2.  Test it on both bit patterns above.

<details><summary>Click to reveal a solution to Exercise 3</summary>

```python
def decode_minutes(bits):
    weights = [40, 20, 10, 0, 8, 4, 2, 1]  # 0 for the unused slot
    total = 0
    for i in range(len(bits)):
        total = total + bits[i] * weights[i]
    return total

print(decode_minutes([1, 0, 1, 0, 0, 1, 0, 1]))  # 55
print(decode_minutes([1, 0, 1, 0, 0, 0, 1, 0]))  # 52
```

Multiplying each bit by its weight is a neat trick: a 1 bit contributes its full weight, and a 0 bit contributes nothing, so we don't even need an `if` statement.  Giving the unused slot a weight of 0 keeps the positions lined up.

</details>

## Exercise 4 (challenge)

A late listener tunes in mid-broadcast and hears this stream of symbols (M = marker): `1, 0, M, M, 1, 0, 0, ...`  At which symbol should they start decoding a fresh minute, and why?  Then, write a short Python loop that scans a list of symbols (using 2 to represent a marker) and prints the index where a new frame begins.

<details><summary>Click to reveal a solution to Exercise 4</summary>

```python
symbols = [1, 0, 2, 2, 1, 0, 0]  # 2 means marker

for i in range(1, len(symbols)):
    if symbols[i] == 2 and symbols[i - 1] == 2:
        print("New minute starts at index", i)  # prints 3
        break
```

A single marker just separates fields, but every minute *ends* with a marker (second 59) and *begins* with another (second 0) - so two markers back-to-back can only mean a frame boundary.  The second marker of the pair (index 3 here) is bit 0 of the new minute, and decoding can begin.

</details>
