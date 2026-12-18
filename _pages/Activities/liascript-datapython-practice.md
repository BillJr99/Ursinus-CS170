<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-datapython-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Hands-On Data Analysis: Practice

This deck goes with the in-class [Hands-On Data Analysis with Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-datapython.md) slides. Work through it after class, in order, since each exercise builds on the last. **Choose your own dataset if you like.** Anything with one text column, one category column and one numeric column works with exactly the same code.

## Exercise 1 (Warm-Up): Count and Total

Read `snacks.csv` (or your own file) into parallel lists and print how many records it contains and the total of the numeric column. Expected output for the snack data: `5 snacks totaling $9.5`.

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
names = []
prices = []

f = open("snacks.csv")
rownum = 0
for line in f:
    if rownum > 0:
        parts = line.strip().split(",")
        names.append(parts[0])
        prices.append(float(parts[2]))
    rownum = rownum + 1
f.close()

total = 0
for price in prices:
    total = total + price

print(str(len(names)) + " snacks totaling $" + str(total))
```

The reading loop is the pattern from class. The totaling loop is the accumulator pattern.

</details>

## Exercise 2: Minimum and Maximum

Print the name of the cheapest *and* most expensive snack. Expected output: `Cheapest: Apple` and `Most expensive: Trail Mix`.

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
# (read the file into names and prices as in Exercise 1 first)

cheapest = 0
biggest = 0
for i in range(len(prices)):
    if prices[i] < prices[cheapest]:
        cheapest = i
    if prices[i] > prices[biggest]:
        biggest = i

print("Cheapest:", names[cheapest])
print("Most expensive:", names[biggest])
```

Both searches track an *index* so the parallel `names` list can supply the name.

</details>

## Exercise 3: Group Averages

Using a dictionary, compute the *average price per category*. Hint: you need two dictionaries (or a dictionary whose values are lists): one accumulating each category's total, one counting its members. Expected output includes `fruit: 0.875`.

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
# (read the file into categories and prices first)

totals = {}
counts = {}
for i in range(len(prices)):
    category = categories[i]
    if category in totals:
        totals[category] = totals[category] + prices[i]
        counts[category] = counts[category] + 1
    else:
        totals[category] = prices[i]
        counts[category] = 1

for category in totals:
    print(category + ": " + str(totals[category] / counts[category]))
```

Two dictionaries share the same keys, just as parallel lists share the same indices.

</details>

## Exercise 4: Filter and Report

Ask the user for a price limit with `input()`, then print a formatted report of only the snacks at or under that limit, followed by how many matched. Remember that `input()` gives you a string!

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
# (read the file into names and prices first)

limit = float(input("Price limit: $"))

print("Snacks within your budget:")
matches = 0
for i in range(len(prices)):
    if prices[i] <= limit:
        print("  " + names[i] + " ($" + str(prices[i]) + ")")
        matches = matches + 1
print(str(matches) + " snack(s) found.")
```

The `float(...)` around `input()` matters: comparing a string to a float raises a `TypeError`.

</details>

## Exercise 5 (Challenge): Write the Report to a File

Combine everything into a full report (count, average, cheapest, most expensive, and per-category counts) and *write* it to `report.txt` instead of the screen, using `open("report.txt", "w")` and `file.write(...)`. Open the result in your editor. Remember: `write` does not add newlines for you, so end each line with `"\n"`.

<details>
<summary>Click to reveal a solution to Exercise 5</summary>

```python
# (read the file and compute total, average, biggest, counts as above)

report = open("report.txt", "w")
report.write("SNACK BAR SALES REPORT\n")
report.write("======================\n")
report.write("Snacks on the menu: " + str(len(names)) + "\n")
report.write("Average price: $" + str(round(average, 2)) + "\n")
report.write("Most expensive: " + names[biggest] + "\n")
report.write("By category:\n")
for category in counts:
    report.write("  " + category + ": " + str(counts[category]) + "\n")
report.close()

print("Report written to report.txt")
```

Forgetting `report.close()` can leave the file empty. Python may not flush your writes to disk until the file is closed.

</details>

## Sample Runs From the Earlier Activity

Check your programs against these runs. They use the snack bar file from class.

The average-price program prints:

```
Average price: 1.9
```

The finished report program prints:

```
SNACK BAR SALES REPORT
======================
Snacks on the menu: 5
Average price: $1.9
Most expensive: Trail Mix

By category:
  salty: 2
  fruit: 2
  candy: 1
```
