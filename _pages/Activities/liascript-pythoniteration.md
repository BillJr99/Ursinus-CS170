<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythoniteration.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Iteration with Python

Computers are very good at doing the same thing over and over. A repeated chunk of code is a **loop**, and each pass through it is an **iteration**. Python has two loops: `while` and `for`.

**By the end of today you can:**

- Explain what a `while` loop does and write its condition as a boolean expression
- Explain what a `for` loop does and count with `range()`
- Use a loop to build up an answer (a total or a count)
- Loop over the characters of a string
- Read a nested loop and say how many times each line runs

<details><summary>Speaker notes</summary>

Think about dealing cards to four players, or checking your phone until a message shows up. You never needed new instructions for each repeat. You just kept going until you were done. That is all a loop is. Today we write the two kinds Python has, and we trace them by hand, because tracing is the best debugging tool you will ever have.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| `while` loops | Run a loop that repeats until something is true |
| `for` loops and `range()` | Count with `range()` and fix off-by-one mistakes |
| Accumulators | Build a running total |
| Strings and nested loops | Loop over text, then trace a loop inside a loop |
| Wrap-up | Fix the nested loop bug |

**Do:** Move to your team and pick a driver. The driver types, and everyone else predicts the output before each run.

<details><summary>Speaker notes</summary>

Rotate the driver at each new part. The rule for the day: say your prediction out loud before you press Run. Anything we do not finish in class is in the practice deck at the end.

</details>

## Two Kinds of Loops

Use a **`while` loop** to repeat until something becomes true, when you do not know how many times that will take. "Keep asking until the user types a valid answer" is a `while` loop.

Use a **`for` loop** when you know how many times to repeat. "Print the numbers 1 through 10" is a `for` loop.

Anything one loop can do, the other can do. They are just more or less convenient.

**Discuss:** Which loop fits each job: (a) roll a die until you get a six, (b) print a times table from 1 to 12?

**Do:** Write one more everyday task that fits each loop.

<details><summary>Speaker notes</summary>

Do not worry about getting the choice perfect. Either loop can solve both jobs, and we will see that soon. The question is which one reads more naturally.

</details>

## The `while` Loop

A `while` loop looks like an `if`. It checks a condition, and if it is `True` it runs the indented code. The difference is what happens next. An `if` moves on. A `while` jumps back up and checks again, until the condition is `False`.

<!-- run: id=cs170-activity-pythoniteration-1 viz=env -->
```python
countdown = 3
while countdown > 0:
    print(countdown)
    countdown = countdown - 1
print("Liftoff!")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-1) <!-- code-viz link -->

**Discuss:** What would happen if we deleted the line `countdown = countdown - 1`? Why?

**Do:** Trace the loop on paper. For each pass, write down `countdown` and whether `countdown > 0` is `True`. Then run it and compare.

<details><summary>Speaker notes</summary>

Three things to point out. The colon at the end of the while line, the indentation that marks the loop body, and the line that changes the variable the condition checks. A loop that never changes its condition runs forever. We call that an infinite loop, and it is one of the most common bugs in programming. If your program ever seems frozen, check this first.

</details>

## A `while` Loop That Waits for the User

<!-- run: id=cs170-activity-pythoniteration-9 viz=env -->
```python
import random

def checkIfRaining():
    return True

raining = False;

while not raining:
    randVal = random.random() # 0 to 1
    minutes = round(randVal * 20) # whole numbers 0 to 20

    print("Play outside for {} minutes!".format(minutes))

    raining = checkIfRaining() # made up function!
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-9) <!-- code-viz link -->

**Discuss:** How many times does this loop run as written? What has to change for it to run more than once?

**Do:** Try these three tasks, in order:

1. Rewrite `checkIfRaining()` so it picks a random number from 1 to 10 and returns `True` if the number is greater than 7 and `False` otherwise.
2. Make sure `minutes` is never 0 (make it at least 1).
3. In a new file, ask the user for their age, and keep asking until they enter a positive number. Hint: start `age` at a value that makes the condition `True` the first time, so the loop body runs at least once.

<details><summary>Speaker notes</summary>

Let teams struggle with task 1 for a few minutes. Remind them that a function that returns a boolean can sit right in a condition. For task 3, the age loop needs input, so it will not run in the browser. Have teams run it on their own computers or in their usual editor. The starting value trick has a name, priming the pump: the condition is checked before the first pass, so we need it to be True to get in.

</details>

## Counting with a `while` Loop

<!-- run: id=cs170-activity-pythoniteration-10 viz=env -->
```python
i = 0
while i < 10:
    print(i)
    i += 1
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-10) <!-- code-viz link -->

**Discuss:** This prints 0 through 9. Why does it not print 10?

**Do:** Change the program to print 0 through 10. Then change it again to print 1 through 10.

<details><summary>Speaker notes</summary>

Ask teams to tell you which two spots they changed: the starting value, the condition, or both. This is our first off-by-one error, and it will come back with range. Counting from 0 is normal in computer science, and you saw it already with string indices.

</details>

## The `for` Loop and `range()`

When you know how many times to repeat, a `for` loop is easier. The `range()` function makes a sequence of numbers, and the loop visits each one, storing it in a **loop variable** that you name.

```python
for i in range(5):
    print("Iteration number", i)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

`for` does the bookkeeping that we did by hand with `while`: it creates `i`, updates it and stops at the right moment. It cannot loop forever.

**Discuss:** `range(5)` gives five numbers. Which five? Is 5 one of them?

**Do:** Run it and check. Then print `range(5)` and `list(range(5))` and see what each one shows.

<details><summary>Speaker notes</summary>

Think of range(5) as "give me 5 numbers, starting from 0." Stopping just short of the end value makes the count come out right: range(5) is exactly 5 iterations. This trips up almost everyone at first, so do not rush it.

</details>

## `range()` with Start, Stop and Step

`range()` can take a **start**, a **stop** and a **step**.

<!-- run: id=cs170-activity-pythoniteration-2 viz=env -->
```python
for i in range(1, 11):      # start at 1, stop before 11
    print(i, end=" ")
print()

for i in range(0, 20, 5):   # start at 0, stop before 20, count by 5
    print(i, end=" ")
print()

for i in range(3, 0, -1):   # count DOWN by using a negative step
    print(i, end=" ")
print("Liftoff!")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-2) <!-- code-viz link -->

(`end=" "` puts a space after each value instead of starting a new line.)

**Discuss:** The third loop is our countdown again. What is better about this version, and what is worse?

**Do:** Predict the output of each loop, then run it. Then write a loop that prints the even numbers from 2 through 20.

<details><summary>Speaker notes</summary>

Compare the third loop with the while countdown. Same behavior, less code, and no way to forget the update step. The even numbers task is in the practice deck too, with a solution, in case teams want to check later.

</details>

## The Accumulator Pattern

A variable that collects a result as the loop runs is an **accumulator**. The recipe never changes:

1. Create it **before** the loop, at an empty value (0 for a sum or a count).
2. Update it **inside** the loop.
3. Use it **after** the loop.

<!-- run: id=cs170-activity-pythoniteration-3 viz=env -->
```python
total = 0
for i in range(1, 5):
    total = total + i
    print("Added", i, "- total is now", total)
print("Final total:", total)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-3) <!-- code-viz link -->

**Discuss:** Before you run it, predict the final total. Then explain why it is not 4.

**Do:** Make a table with one row per iteration and the columns `i`, `total` before and `total` after. Fill it in by hand, then check it against the output.

<details><summary>Speaker notes</summary>

It is tempting to see "Added 4" and think the total is whatever we just added. But the accumulator carries everything forward. When a loop surprises you, build a table like this and let it settle the argument. Counting is just accumulating by 1: heads += 1 is shorthand for heads = heads + 1.

</details>

## Flipping a Coin

```python
import random

heads = 0

for i in range(10):
    randomNumber = random.random() # 0 to 1

    if randomNumber > 0.5:
        heads += 1

    print(heads)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

**Discuss:** What does `range(10)` do here? How many heads do you expect in 10 flips? In 100? What would changing `0.5` to `0.3` do?

**Do:** Work through these four changes:

1. Rewrite the program to use a `while` loop instead of a `for` loop.
2. Print `heads` once, after the loop finishes.
3. Flip the coin 100 times, and compare the heads count to your guess.
4. Change `0.5` to `0.3` and run it again.

<details><summary>Speaker notes</summary>

This uses the accumulator pattern with an if inside the loop. Ask teams to say which line is the accumulator and where it is created. Random results change every run, so compare expectations, not exact numbers. The code needs import random, which is easy to forget.

</details>

## Looping over Text

A string is a sequence of characters. `for letter in text:` visits each one, with no `range()` needed.

```python
str = "The quick brown fox"
for letter in str:
    print(letter)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

<!-- run: id=cs170-activity-pythoniteration-4 viz=env -->
```python
text = "micro:bit"
vowels = 0
for letter in text:
    if letter in "aeiou":
        vowels += 1
print("Found", vowels, "vowels")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-4) <!-- code-viz link -->

**Discuss:** What does the first program do? Where is the accumulator in the second one?

**Do:** Change the first program so it counts the vowels in its string and prints the count.

<details><summary>Speaker notes</summary>

Each pass, letter holds the next character: first 'm', then 'i', then 'c'. This idea of looping over a sequence comes back constantly, especially when we meet lists on the next page of the course.

</details>

## Nested Loops

A loop inside a loop is a **nested loop**. For each single iteration of the outer loop, the inner loop runs all of its iterations from the start. Think of a clock: the hour hand moves once for every full trip of the minute hand.

<!-- run: id=cs170-activity-pythoniteration-5 viz=env -->
```python
for row in range(3):
    for col in range(2):
        print("row", row, "col", col)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-5) <!-- code-viz link -->

**Discuss:** How many lines will this print? How did you work it out?

**Do:** Run it and count. Then change the `3` and the `2` and predict the new line count first.

<details><summary>Speaker notes</summary>

The number of lines is the outer count times the inner count. Keep that multiplication in your head, because the next slide is a loop that breaks it.

</details>

## A Nested Loop That Goes Wrong

<!-- run: id=cs170-activity-pythoniteration-11 viz=env -->
```python
i = 0
j = 0

while i < 10:
    print("Team {}".format(i))

    while j < 10:
        print("Team {}, turn #{}".format(i, j))

        j += 1

    i += 1
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythoniteration-11) <!-- code-viz link -->

**Discuss:** Before you run it: how many times does the outer `print` run? How many times does the inner `print` run? Why?

**Do:** Run it and compare. Then fix it so every team gets ten turns. Look at where `j = 0` sits.

<details><summary>Speaker notes</summary>

Do not say the answer yet. Let teams predict, run, and be surprised. Then ask what j is when the inner loop finishes the first time, and what that means for the second team. The fix is about where the counter gets reset.

</details>

## Common Mistakes

- **A `while` loop that never updates its condition.** The loop runs forever.
- **Off-by-one with `range()`.** `range(10)` is 0 through 9. For 1 through 10, use `range(1, 11)`.
- **A missing colon** at the end of the `while` or `for` line.
- **Wrong indentation.** Only indented lines repeat.
- **Setting the accumulator inside the loop.** `total = 0` in the body resets it every pass.
- **Resetting a nested counter in the wrong place.** The inner counter belongs inside the outer loop.

**Discuss:** Which of these have you already made today?

**Do:** Write one sentence on how you will spot that mistake next time.

<details><summary>Speaker notes</summary>

Wrap up with the nested loop fix. Then point to the practice deck: four graded-by-you exercises with solutions that you open only after trying. The additional reading is the Runestone chapter on iteration.

</details>

## After Class

- [Iteration: Practice and Going Further](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythoniteration-practice.md): four exercises with solutions
- Reading: [Iteration](https://runestone.academy/ns/books/published/py4e-int/iterations/toctree.html)
