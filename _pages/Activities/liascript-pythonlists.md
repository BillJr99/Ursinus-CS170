<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonlists.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Lists with Python

So far every variable has held one thing. A grade book, a playlist or a grocery list holds many. A **list** is an ordered collection stored under one name, and each item in it is an **element**.

**By the end of today you can:**

- Create a list and assign its elements
- Get an element by its index, and know why indices start at 0
- Add, change and remove elements
- Iterate over a list, and build an answer with an accumulator
- Treat a string as a list of characters, and make a list of lists

<details><summary>Speaker notes</summary>

Imagine making a separate variable for every grade in a class: grade1, grade2, all the way to grade30. It would be exhausting, and the program would have to change every time a student joined. A list fixes that. "Ordered" means the items stay where you put them, just like the lines on a paper grocery list.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Creating and indexing | Make a list and read items out by index |
| Changing a list | Replace, add and remove elements, and trace the result |
| Looping | Visit every element two ways |
| Accumulating | Find a total and the biggest value |
| Beyond one list | Compare lists, make a list of lists, split a string |

**Do:** Move to your team and pick a driver. Rotate the driver at each part, and have everyone else predict the output before each run.

<details><summary>Speaker notes</summary>

Say your prediction out loud before you press Run. We trace the list by hand after each line, because tracing is how you convince yourself you understand what the computer does. Anything we do not finish is in the practice deck at the end.

</details>

## Creating a List

Write a list with square brackets, and separate the elements with commas. An empty list is just the brackets.

<!-- run: id=cs170-activity-pythonlists-1 viz=env -->
```python
snacks = ["pretzels", "apples", "popcorn"]
print(snacks)

empty_cart = []
print(empty_cart)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-1) <!-- code-viz link -->

**Discuss:** What do you think happens if you mix types, like `["pretzels", 42, True]`?

**Do:** Try it. Then make a list of your own with four items.

<details><summary>Speaker notes</summary>

Python does not mind mixed types. A list can hold any kind of data, though we usually keep one kind of thing per list so that the list has one clear meaning.

</details>

## Getting Items Out: Indexing

Every element has a position number called its **index**, and indices start at **0**, not 1. Think of the index as "how many steps from the start." The first element is zero steps away.

<!-- run: id=cs170-activity-pythonlists-2 viz=env -->
```python
snacks = ["pretzels", "apples", "popcorn"]
print(snacks[0])
print(snacks[2])
print(len(snacks))
print(snacks[-1])
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-2) <!-- code-viz link -->

`len()` gives the number of elements. A negative index counts back from the end, so `-1` is the last element.

**Discuss:** `len(snacks)` is 3, so what is the last valid index? What do you think `snacks[3]` does?

**Do:** Run it, then try `snacks[3]` and read the error.

<details><summary>Speaker notes</summary>

The last valid index is always one less than the length. Python stops with an IndexError, list index out of range, because there is no fourth element. Negative indices are a shortcut for "give me the last one" without knowing how long the list is.

</details>

## Changing, Adding and Removing

- **Assigning to an index** replaces one element.
- **Appending** adds an element to the end.
- **Removing** takes an element out, and everything after it slides down to fill the gap.

<!-- run: id=cs170-activity-pythonlists-3 viz=env -->
```python
snacks = ["pretzels", "apples", "popcorn"]
snacks[1] = "grapes"        # replace apples with grapes
snacks.append("cookies")    # add cookies to the end
snacks.remove("pretzels")   # take pretzels out
print(snacks)
print(len(snacks))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-3) <!-- code-viz link -->

**Discuss:** After `remove("pretzels")`, which element is at index 0? What happened to every other index?

**Do:** On paper, write the list after each line. Then check it against the output.

<details><summary>Speaker notes</summary>

The list after each line is: the original three; the second one replaced, still length 3; one new element at index 3, length 4; and after remove, everything slides left so grapes is now at index 0 and the length is 3. When an element is removed, the indices of everything after it change. We will meet that again in the common mistakes.

</details>

## Looping over a List

Because a list keeps its order, a loop can visit each element. Python gives us two ways.

<!-- run: id=cs170-activity-pythonlists-4 viz=env -->
```python
scores = [88, 95, 73]
for score in scores:
    print(score)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-4) <!-- code-viz link -->

<!-- run: id=cs170-activity-pythonlists-5 viz=env -->
```python
scores = [88, 95, 73]
for i in range(len(scores)):
    print("Score number {} is {}".format(i, scores[i]))
    scores[i] = scores[i] + 5   # everyone gets 5 bonus points!
print(scores)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-5) <!-- code-viz link -->

**Discuss:** Which style would you use if you only need the values? Which if you need the position, or want to change elements?

**Do:** Predict the final list printed by the second program, then run it.

<details><summary>Speaker notes</summary>

If you only need the values, for score in scores is cleaner. If you need the index too, or you are changing elements, loop over range(len(scores)). The second form is wordier, but it tells you where you are.

</details>

## Looping and Searching

<!-- run: id=cs170-activity-pythonlists-10 viz=env -->
```python
grades = []

for i in range(10):
    grades.append(90 + i)

for i in range(len(grades)):
    print(grades[i])
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-10) <!-- code-viz link -->

**Discuss:** Comment each line of this program in your own words. What is the size of `grades`? What are its indices?

**Do:** Run it. Then change it to play "Duck-Duck-Goose": go through the list until you reach a certain value (say, `92`), and print the index where it is found.

<details><summary>Speaker notes</summary>

Have teams write a one-line comment above each line before they run it. For Duck-Duck-Goose, the question to ask is which loop style tells you where you are. A few teams will want to use a while loop, and that works too.

</details>

## Accumulating over a List

Walking through a list while you build up an answer is one of the most common patterns in programming. The recipe is the same as for loops: start the accumulator before the loop, update it inside, use it after.

<!-- run: id=cs170-activity-pythonlists-6 viz=env -->
```python
scores = [88, 95, 73]

total = 0            # the accumulator starts at 0
biggest = scores[0]  # "best so far" starts as the first element

for score in scores:
    total = total + score
    if score > biggest:
        biggest = score

print("The total is {}".format(total))
print("The average is {}".format(total / len(scores)))
print("The highest score is {}".format(biggest))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonlists-6) <!-- code-viz link -->

**Discuss:** Why does `biggest` start at `scores[0]` and not at 0? What would go wrong if all the scores were negative?

**Do:** Make a table with the columns `score`, `total` after and `biggest` after, one row per pass. Fill it in by hand, then check it against the output.

<details><summary>Speaker notes</summary>

This is a classic trap, so give teams time to find it themselves. Starting biggest at the first element works for any list. Starting at 0 only works if some score is above 0.

</details>

## Comparing Lists

```python
list1 = [1, 2, 3, 4, 5, 6]
list2 = [1, 2, 3, 4, 5]
```

**Discuss:** What does it mean for two lists to be "the same"? What must match?

**Do:** Work through these:

1. Write a loop to check if these two lists are the same (the same size, and the same values).
2. Try `del list1[5]`. What do you think it does? Check whether the lists are now the same.
3. Comment out the `del` line and try `list2.insert(4, 6)` instead.
4. Try `list1.extend(list2)`. Print `list1` to see what it does.

<details><summary>Speaker notes</summary>

Let teams discover del, insert and extend by running them. Ask them to say, in their own words, what each one did to the length and the order. Same size and same values at every index is the definition we want.

</details>

## Lists of Lists

A list can hold other lists. This is a **2D list**: a list of rows.

```python
schedule = [
    ["9 AM", "ECON101"],
    ["10 AM", "CS173"]
]
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

**Discuss:** What is `schedule[1]`? What is `schedule[1][0]`?

**Do:** Write a program to print your own daily schedule. Then add a third dimension: a list for each day of the week.

<details><summary>Speaker notes</summary>

Index twice: the first index picks the row, the second picks the item in the row. A third dimension is just one more level, a list of days where each day is a schedule like this one.

</details>

## Strings Are Lists of Characters

A string works like a list of characters. You can index it, loop over it and take its length. The `split()` method breaks a string into a list of words.

```python
str = "The quick brown fox jumped over the lazy dog."
words = str.split(" ")
for word in words:
    print("{} has length {}".format(word, len(word)))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

**Discuss:** What does this program do? What are strings in Python?

**Do:** Run it. Then print just the first letter of each word.

<details><summary>Speaker notes</summary>

Connect this to the loops on strings from last time: a for loop over a string visits each character, and a for loop over the result of split visits each word. The same list ideas apply to both.

</details>

## Common Mistakes

- **Forgetting that indexing starts at 0.** The last element is `mylist[len(mylist) - 1]`, or `mylist[-1]`.
- **Going out of range.** `mylist[len(mylist)]` crashes with an `IndexError`.
- **Confusing `append` with `+`.** `mylist.append(5)` adds 5. `mylist + 5` is an error.
- **Expecting `append` to return the list.** `mylist = mylist.append(5)` sets `mylist` to `None`.
- **Removing while looping.** Removal shifts later indices, so the loop can skip elements. Build a new list of what you keep.
- **Using `=` to copy a list.** `list2 = list1` makes two names for the same list. Use `list2 = list(list1)` for a true copy.

**Discuss:** Which of these did you hit today?

**Do:** Pick one and write a two-line example that shows the mistake.

<details><summary>Speaker notes</summary>

Wrap up by pointing at the practice deck: four exercises with solutions you open only after trying. The additional reading is the Runestone chapters on lists and strings.

</details>

## After Class

- [Lists: Practice and Going Further](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonlists-practice.md): four exercises with solutions
- Reading: [Lists](https://runestone.academy/ns/books/published/py4e-int/lists/toctree.html) and [Strings](https://runestone.academy/ns/books/published/py4e-int/strings/toctree.html)
