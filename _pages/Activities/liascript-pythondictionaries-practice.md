<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythondictionaries-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Dictionaries in Python: Practice

This deck goes with the in-class [Dictionaries in Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythondictionaries.md) slides. Work through it after class, at your own pace. Try each exercise before you reveal the solution. Tracing on paper counts as trying.

## Exercise 1 (Warm-Up)

Create a dictionary called `ages` that maps `"Alex"` to 19 and `"Lee"` to 20. Then print Lee's age by looking it up.

Expected output:

```text
20
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
ages = {}          # start with an empty dictionary (curly braces!)
ages["Alex"] = 19  # add a pair: key "Alex", value 19
ages["Lee"] = 20   # add another pair
print(ages["Lee"]) # look up the value by its key
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

You could also create it all at once with `ages = {"Alex": 19, "Lee": 20}`. Both are correct.

</details>

## Exercise 2 (Updating and Adding)

Start with `stock = {"apples": 5, "bananas": 2}`. Someone buys a banana (subtract 1 from its count), and a shipment of 10 oranges arrives (a new key). Print the final dictionary.

Expected output:

```text
{'apples': 5, 'bananas': 1, 'oranges': 10}
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
stock = {"apples": 5, "bananas": 2}
stock["bananas"] = stock["bananas"] - 1  # look up the old value, subtract, store it back
stock["oranges"] = 10                    # new key, so this ADDS a pair
print(stock)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The same square-bracket assignment either updates an existing key or adds a new one, depending on whether the key is already there.

</details>

## Exercise 3 (Membership and Looping)

Given `birthdays = {"Alex": "May 4", "Lee": "Oct 31", "Sam": "Feb 29"}`, first check whether `"Jordan"` is in the dictionary and print `"No birthday on file for Jordan"` if not. Then loop over the dictionary and print each person's birthday, one per line, in the form `Alex: May 4`.

Expected output:

```text
No birthday on file for Jordan
Alex: May 4
Lee: Oct 31
Sam: Feb 29
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
birthdays = {"Alex": "May 4", "Lee": "Oct 31", "Sam": "Feb 29"}

if "Jordan" not in birthdays:            # 'in' checks the KEYS
    print("No birthday on file for Jordan")

for name, day in birthdays.items():      # keys and values together
    print("{}: {}".format(name, day))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

Checking with `in` before looking up avoids a `KeyError`, and `.items()` hands you each key and value as a pair.

</details>

## Exercise 4 (Challenge)

Write a program that counts how many times each letter grade appears in the list `grades = ["A", "B", "A", "C", "B", "A"]`, using a dictionary. Then print each grade and its count.

Expected output:

```text
A: 3
B: 2
C: 1
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
grades = ["A", "B", "A", "C", "B", "A"]
counts = {}                            # keys will be grades, values will be counts

for grade in grades:
    if grade in counts:
        counts[grade] = counts[grade] + 1  # seen before: add one
    else:
        counts[grade] = 1                  # first time: start the count at 1

for grade, count in counts.items():
    print("{}: {}".format(grade, count))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

This is the counting pattern from class: check membership with `in`, then either update or add. Try tracing `counts` after each loop pass, like the duck-duck-goose table.

</details>
