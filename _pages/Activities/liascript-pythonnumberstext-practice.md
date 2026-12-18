<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonnumberstext-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Representing Numbers and Text: Practice

Try each one yourself before you open the solution. Each exercise builds on the last.


## Exercise 1 (Warm-Up)
Create a variable called `favorite_number` and set it to your favorite number. Print the number, then print its square (use the `**` operator from the operator table).

Sample expected output (if your favorite number is 7):

```text
7
49
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
favorite_number = 7        # store the value in a variable
print(favorite_number)     # print it
print(favorite_number ** 2)  # ** is exponentiation: 7 to the power 2
```

The key idea: a variable stores a value once, and you can use it as many times as you like afterward.

</details>

## Exercise 2 (Getting Input)
Ask the user for their first name and their favorite food, and print a single sentence that uses both, like `Alex loves tacos!`.

Sample run:

```text
What's your first name? Alex
What's your favorite food? tacos
Alex loves tacos!
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
name = input("What's your first name? ")
food = input("What's your favorite food? ")
print(name + " loves " + food + "!")   # concatenation glues strings together
```

No type conversion needed here - names and foods are text, and `input()` already gives us text. Watch the spaces inside the quoted pieces!

</details>

## Exercise 3 (Numbers From Input)
Ask the user how many pizzas they're ordering and how many people are sharing. Each pizza has 8 slices. Print how many slices each person gets (it's fine if it's a decimal) and how many slices are left over if everyone takes only whole slices.

Sample run:

```text
How many pizzas? 3
How many people? 5
Each person gets 4.8 slices
Leftover whole slices: 4
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
pizzas = int(input("How many pizzas? "))   # convert: input() gives a string!
people = int(input("How many people? "))
slices = pizzas * 8
print("Each person gets " + str(slices / people) + " slices")
print("Leftover whole slices: " + str(slices % people))
```

Two ideas at work: `int()` converts the typed text into numbers we can do math with, and `%` (modulus) finds the remainder - the slices that can't be split evenly.

</details>

## Exercise 4 (Challenge)
Write a tip calculator. Ask for the bill amount (which may have cents, so use `float()`) and the tip percentage (like `20`). Print the tip amount and the grand total, each formatted as money with `"{0:,.2f}".format(...)`.

Sample run:

```text
Bill amount? 48.50
Tip percent? 20
Tip: $9.70
Total: $58.20
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
bill = float(input("Bill amount? "))       # float() because bills have cents
percent = float(input("Tip percent? "))
tip = bill * percent / 100                 # 20 percent means multiply by 20/100
total = bill + tip
print("Tip: ${0:,.2f}".format(tip))
print("Total: ${0:,.2f}".format(total))
```

The key idea is converting a percentage into a multiplier by dividing by 100, and using the `.2f` format specifier so money always shows exactly two decimal places.

</details>

## Exercise 5 (Extra Challenge)
Ask the user for a number of minutes (a whole number), and print it as hours and minutes. For example, 135 minutes is 2 hours and 15 minutes. Hint: how could `//` (whole-number division) and `%` (remainder) team up here?

Sample run:

```text
How many minutes? 135
That is 2 hours and 15 minutes.
```

<details>
<summary>Click to reveal a solution to Exercise 5</summary>

```python
minutes = int(input("How many minutes? "))
hours = minutes // 60      # whole-number division: how many full hours fit?
remaining = minutes % 60   # modulus: what's left after taking out the hours?
print("That is " + str(hours) + " hours and " + str(remaining) + " minutes.")
```

This `//` and `%` pairing shows up everywhere in programming: `//` tells you how many whole groups fit, and `%` tells you what's left over.

</details>
