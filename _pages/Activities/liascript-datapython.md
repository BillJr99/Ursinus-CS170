<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-datapython.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Hands-On Data Analysis with Python

Today we answer questions about data. Biologists tally species, trainers summarize workouts, and businesses total their sales, all with programs shaped like the one we build now. No new language features: we put together what you already know.

**By the end of today you can:**

- Read a small CSV file into lists with plain Python
- Compute a count, total, average, minimum and maximum with loops
- Group and count data by category with a dictionary
- Print a readable text report

<details><summary>Speaker notes</summary>

You have variables, conditionals, loops, functions, lists and dictionaries. Today they all come together to do the most common job people give Python in the real world. The skill is composing the pieces, not learning a new one.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| The shape | Name the three parts of a data program |
| Read | Load `snacks.csv` into parallel lists |
| Compute | Total, average, maximum, and count by category |
| Report | Print the answers |
| Wrap-up | Choose your own dataset |

**Do:** Move to your team. Create `snacks.csv` (next slide) in the same folder as your Python file.

<details><summary>Speaker notes</summary>

If you have not used a file yet, the File I/O slides cover opening and reading. Do the work in the order of the slides: each step feeds the next.

</details>

## The Shape of Every Data Program

1. **Read:** open the file and load the values into lists, converting text to numbers.
2. **Compute:** loop over the lists to count, total, average, find the biggest and smallest, or group.
3. **Report:** print the answers so a person can read them.

**Discuss:** Think of a small program you could write for a team or club you belong to. What would the Read, Compute and Report parts be?

**Do:** Write your three parts as one sentence each.

<details><summary>Speaker notes</summary>

Keep this shape in mind and even a blank editor will not feel intimidating. You always know what the first section will do.

</details>

## Our Dataset

Make a new file called `snacks.csv` with exactly these lines. You can also invent your own snacks.

```text
name,category,price
Pretzels,salty,2.50
Apple,fruit,0.75
Trail Mix,salty,3.25
Banana,fruit,1.00
Chocolate Bar,candy,2.00
```

The first line is the **header**: it names the columns. Every other line is one **record**: a name, a category and a price, separated by commas. This is a **CSV** ("comma separated values") file, and you can open it in a spreadsheet too.

**Discuss:** How many records are there? How many columns?

**Do:** Create the file and open it in your editor to check each line.

<details><summary>Speaker notes</summary>

CSV is the humble format behind a huge amount of the world's data. The header is for humans. Our program will skip it.

</details>

## Step 1: Read the File into Parallel Lists

<!-- run: id=cs170-activity-datapython-1 viz=env -->
```python
# snacks.csv contains lines like:
# name,category,price
# Pretzels,salty,2.50
# Apple,fruit,0.75

names = []
categories = []
prices = []

f = open("snacks.csv")
rownum = 0
for line in f:
    if rownum > 0:  # skip the header line
        parts = line.strip().split(",")
        names.append(parts[0])
        categories.append(parts[1])
        prices.append(float(parts[2]))
    rownum = rownum + 1
f.close()

print(names)
print(prices)
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-datapython-1) <!-- code-viz link -->

**Discuss:**

- Why do we skip the first row? What would happen to `float(parts[2])` if we did not?
- What does `line.strip()` remove, and what could go wrong without it?
- These are **parallel lists**: `names[2]`, `categories[2]` and `prices[2]` all describe the same snack. What is at index 1 of each list?

**Do:** Run it, then fill in the first three passes of the loop.

| Pass | `line` after `strip()` | `rownum` | `prices` afterward |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

<details><summary>Speaker notes</summary>

Two conversions trip up everyone. Each line ends with an invisible newline, so strip it. And everything read from a file is text, so "2.50" plus "0.75" glues into "2.500.75" instead of adding. That is why we convert with float before we append. After the whole file, index i of every list describes the same snack.

</details>

## Step 2a: Total and Average

The **accumulator pattern**: start a running total at 0 and add each value.

<!-- run: id=cs170-activity-datapython-2 viz=env -->
```python
prices = [2.50, 0.75, 3.25, 1.00, 2.00]

total = 0
for price in prices:
    total = total + price

average = total / len(prices)
print("Average price:", average)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-datapython-2) <!-- code-viz link -->

**Discuss:** What is `total` after each of the five passes?

**Do:** Trace the loop by hand, then run it. Then change the loop to also find the largest price.

<details><summary>Speaker notes</summary>

How many snacks? That is just len of any list. For the average, you total and divide by the count. Watch the empty list: if the file path is wrong, len is 0 and you divide by zero. Print len early to confirm the data loaded.

</details>

## Step 2b: The Most Expensive Snack

Track the best-so-far *index*, so the parallel lists can give you its name.

<!-- run: id=cs170-activity-datapython-4 viz=env setup=cs170-activity-datapython-1,cs170-activity-datapython-2 -->
```python
biggest = 0  # index of the priciest snack seen so far
for i in range(len(prices)):
    if prices[i] > prices[biggest]:
        biggest = i
print("Most expensive:", names[biggest], "at $" + str(prices[biggest]))
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-datapython-4) <!-- code-viz link -->

**Discuss:** `prices[biggest]` and `biggest` are different things. What is each?

**Do:** Trace it against `[2.5, 0.75, 3.25, 1.0, 2.0]`. For each `i`, write `prices[i]`, whether it is bigger, and `biggest` afterward.

<details><summary>Speaker notes</summary>

The loop ends with biggest equal to 2, so it prints Trail Mix at 3.25. A common slip is printing the index when you meant the value. If your maximum price prints as 2, you printed the index.

</details>

## Step 2c: Count by Category

Categories are labels, so we use a dictionary that maps each label to its count.

<!-- run: id=cs170-activity-datapython-3 viz=env -->
```python
categories = ["salty", "fruit", "salty", "candy", "fruit"]

counts = {}
for category in categories:
    if category in counts:
        counts[category] = counts[category] + 1
    else:
        counts[category] = 1

print(counts)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-datapython-3) <!-- code-viz link -->

**Discuss:** What does this print? Why do we need `if category in counts`, and what error do we get without it?

**Do:** Trace `counts` after each of the five passes, then run it to check yourself.

<details><summary>Speaker notes</summary>

Without the check, the first time we see a category the program fails with a KeyError. This is the same counting pattern from the dictionaries slides. Trace it and the result is clear.

</details>

## Step 3: Report

A few `print` calls turn the answers into a report.

```python
print("SNACK BAR SALES REPORT")
print("======================")
print("Snacks on the menu:", len(names))
print("Average price: $" + str(round(average, 2)))
print("Most expensive:", names[biggest])
print()
print("By category:")
for category in counts:
    print("  " + category + ": " + str(counts[category]))
```

Looping over a dictionary visits its *keys*. `counts[category]` looks up each one's value.

**Discuss:** What will each line print for our data?

**Do:** Put your program together in one file, Read then Compute then Report, and run it on `snacks.csv`.

<details><summary>Speaker notes</summary>

For our file the report says 5 snacks, average 1.9, most expensive Trail Mix, and the category counts. Raw numbers dumped on the screen make readers work too hard, so a report is worth the few extra lines. If the program crashes with a ValueError about converting 'price', you forgot to skip the header.

</details>

## Common Mistakes

- **Forgetting to skip the header:** `ValueError: could not convert string to float: 'price'`.
- **Forgetting `float(...)`:** totals come out glued together, or division raises a `TypeError`.
- **A new key without creating it:** `counts[category] = counts[category] + 1` raises a `KeyError`.
- **Index and value mixed up:** if the maximum price prints as `2`, you printed the index.

**Discuss:** Which of these would be hardest to spot? What would you print to find it?

**Do:** Pick your own dataset (music with title, genre and minutes; a team with player, position and points; books with title, genre and pages) and run the same code on it.

<details><summary>Speaker notes</summary>

Anything with one text column, one category column and one number works with exactly the same code. This read, compute, report shape is the skeleton of the Respiratory Tracker assignment and of many final projects.

</details>

## After Class

- [Data Analysis: Practice](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-datapython-practice.md) has five exercises with solutions
- [Respiratory Tracker](https://billjr99.github.io/Ursinus-CS170/Assignments/RespiratoryTracker) uses this same shape
- [Runestone: Files](https://runestone.academy/ns/books/published/py4e-int/files/toctree.html)
- [Runestone: Dictionaries](https://runestone.academy/ns/books/published/py4e-int/dictionaries/toctree.html)
