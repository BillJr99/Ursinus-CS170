<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythoniteration-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Iteration: Practice and Going Further

This deck goes with the in-class [Iteration with Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythoniteration.md) slides. Work through it after class, at your own pace. Write your answer, or at least trace it on paper, before you open the solution.

## Exercise 1 (Warm-Up)

Use a `for` loop with `range()` to print the even numbers from 2 through 20, one per line. The first lines of output should be:

```text
2
4
6
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
# Start at 2, stop before 22 (so 20 is included), step by 2
for number in range(2, 22, 2):
    print(number)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The key idea is the third value to `range()`: the step. We stop at 22, not 20, because `range()` never includes its stop value.

</details>

## Exercise 2

Use a loop to compute the sum of the numbers from 1 through 100, then print the result once after the loop finishes. (Legend says the mathematician Gauss did this in his head as a schoolchild. You get to use a computer!)

Expected output:

```text
5050
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
total = 0                 # accumulator: create it BEFORE the loop
for i in range(1, 101):   # 1 through 100
    total += i            # update it INSIDE the loop
print(total)              # use it AFTER the loop (note the indentation!)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

This is the accumulator pattern in its purest form. If your answer printed 100 lines, check the indentation of the `print`. It belongs outside the loop.

</details>

## Exercise 3

Ask the user to enter a password, and keep asking with a `while` loop until they type `open sesame`. Then print `Welcome!`. A sample run might look like:

```text
Password? abracadabra
Password? please
Password? open sesame
Welcome!
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
guess = ""                       # prime the pump so the condition starts True
while guess != "open sesame":
    guess = input("Password? ")  # updating guess is what lets the loop end
print("Welcome!")
```

We start `guess` as something that cannot match, so the loop body runs at least once. We do not know how many tries the user will need, so a `while` loop is the natural choice. A `for` loop would need a count we do not have.

</details>

## Exercise 4 (Challenge)

Write a program that counts how many times the letter `s` appears in the string `"mississippi state"`. Print a running commentary: for each character, print the character, and if it is an `s`, also print how many you have found so far. Finally, print the total. The last few lines of output should be:

```text
t
e
Total s count: 5
```

Then, as a bonus, use a nested loop to print a small triangle of stars:

```text
*
**
***
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
# Part 1: count the letter s with a running commentary
text = "mississippi state"
count = 0
for letter in text:
    print(letter)
    if letter == "s":
        count += 1
        print("  found an s! count is now", count)
print("Total s count:", count)

# Part 2: a triangle of stars using nested loops
for row in range(1, 4):        # rows 1, 2, 3
    for star in range(row):    # row 1 gets 1 star, row 2 gets 2, ...
        print("*", end="")     # end="" keeps the stars on one line
    print()                    # move to the next line after each row
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

Part 1 combines looping over a string with the accumulator pattern. In Part 2, the inner loop's `range(row)` depends on the outer loop's variable. That is what makes each row longer than the last.

</details>

## Sample Run: Validating Input

A `while` loop is the right tool when you do not know how many tries the user will need. This loop keeps asking until the answer is positive.

```python
answer = -1
while answer <= 0:
    answer = int(input("Enter a positive number: "))
print("Thanks! You entered", answer)
```

```
Enter a positive number: -5
Enter a positive number: 0
Enter a positive number: 42
Thanks! You entered 42
```

The starting value `-1` makes the first test true, so the loop body runs at least once.
