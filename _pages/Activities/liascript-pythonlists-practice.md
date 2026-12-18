<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonlists-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Lists: Practice and Going Further

This deck goes with the in-class [Lists with Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonlists.md) slides. Work through the exercises in order after class. Try each one on your own before you open the solution.

## Exercise 1 (Warm-Up)

Create a list called `days` containing `"Mon"`, `"Wed"` and `"Fri"`. Print the first element, the last element (using a negative index), and the length of the list.

Expected output:

```text
Mon
Fri
3
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
days = ["Mon", "Wed", "Fri"]  # create the list with square brackets
print(days[0])    # index 0 is the FIRST element
print(days[-1])   # index -1 counts backwards: the LAST element
print(len(days))  # len() gives the number of elements
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The key idea: indices start at 0, and negative indices count from the end.

</details>

## Exercise 2 (Building and Changing a List)

Start with an empty list called `todo`. Append `"study"`, `"eat"` and `"sleep"` to it. Then replace `"eat"` with `"exercise"` using an index assignment, and print the final list.

Expected output:

```text
['study', 'exercise', 'sleep']
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
todo = []                 # start with an empty list
todo.append("study")      # todo is now ['study']
todo.append("eat")        # todo is now ['study', 'eat']
todo.append("sleep")      # todo is now ['study', 'eat', 'sleep']
todo[1] = "exercise"      # replace the element at index 1
print(todo)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The key idea: `append` grows the list at the end, while assigning to an index replaces one element without changing the length.

</details>

## Exercise 3 (Looping with an Accumulator)

Given the list `temps = [68, 72, 75, 71, 69]` (daily temperatures for a week of classes), write a loop that computes and prints the average temperature.

Expected output:

```text
The average temperature is 71.0
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
temps = [68, 72, 75, 71, 69]

total = 0                 # accumulator: the running sum
for temp in temps:
    total = total + temp  # add each temperature to the total

average = total / len(temps)  # divide the sum by how many there are
print("The average temperature is {}".format(average))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The key idea: initialize the accumulator *before* the loop, update it *inside* the loop, and use it *after* the loop.

</details>

## Exercise 4 (Challenge)

Given `grades = [85, 92, 78, 95, 88]`, write a program that finds and prints both the highest grade *and* the index where it lives, without using Python's built-in `max` function.

Expected output:

```text
The highest grade is 95 at index 3
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
grades = [85, 92, 78, 95, 88]

best = grades[0]       # "best so far" starts as the first element
best_index = 0         # ... which lives at index 0

for i in range(len(grades)):   # loop over INDICES so we know where we are
    if grades[i] > best:
        best = grades[i]       # found a new champion...
        best_index = i         # ...remember where we found it

print("The highest grade is {} at index {}".format(best, best_index))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The key idea: because we need to report the *index* of the winner, we loop with `for i in range(len(grades))` instead of `for grade in grades`. That way, `i` tells us where we are at every step.

</details>
