<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonconditionals-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Conditionals in Python: Practice

Try each one yourself before you open the solution. Struggling a little first is where the learning happens.
Try each one yourself before revealing the solution - struggling a little first is where the learning happens!

## Exercise 1 (Warm-Up)
Ask the user for their age and print `You can vote!` if they are 18 or older. (Nothing needs to print otherwise - yet.)

Sample run:

```text
How old are you? 19
You can vote!
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
age = int(input("How old are you? "))  # convert the string from input() to a number
if age >= 18:                          # condition: a boolean expression
    print("You can vote!")             # runs only when the condition is True
```

Remember the conversion with `int()` - comparing the raw string from `input()` against a number is an error.

</details>

## Exercise 2 (if/else)
Extend Exercise 1: if the user is younger than 18, tell them how many years until they can vote.

Sample run:

```text
How old are you? 15
You can vote in 3 years!
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
age = int(input("How old are you? "))
if age >= 18:
    print("You can vote!")
else:
    years = 18 - age                  # arithmetic inside a branch is fine!
    print("You can vote in " + str(years) + " years!")
```

Exactly one branch runs. Note the `str()` when gluing the number into the message.

</details>

## Exercise 3 (elif Chain)
Write a movie ticket pricer: age 12 and under pays $6, age 65 and older pays $8, and everyone else pays $12. Print the price.

Sample runs:

```text
How old are you? 10
Your ticket costs $6
```

```text
How old are you? 30
Your ticket costs $12
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
age = int(input("How old are you? "))
if age <= 12:
    print("Your ticket costs $6")
elif age >= 65:
    print("Your ticket costs $8")
else:
    print("Your ticket costs $12")     # everyone who isn't a child or senior
```

The `else` needs no condition - it catches every age that fell past the first two checks. Try tracing ages 12, 13, 64, and 65 to confirm the boundaries.

</details>

## Exercise 4 (Challenge: Combining Conditions)
A local pool has these rules: you can swim in the deep end only if you are at least 13 years old **and** have passed the swim test. Ask the user for their age and whether they passed the test (have them type `yes` or `no`), and print one of: `Deep end is open to you!`, `Shallow end only - take the swim test!` (right age, no test), or `Shallow end only for now.` (too young).

Sample run:

```text
How old are you? 15
Did you pass the swim test (yes/no)? no
Shallow end only - take the swim test!
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
age = int(input("How old are you? "))
passed = input("Did you pass the swim test (yes/no)? ")

if age >= 13 and passed == "yes":     # both must be True
    print("Deep end is open to you!")
elif age >= 13:                       # old enough, so the test must be the problem
    print("Shallow end only - take the swim test!")
else:
    print("Shallow end only for now.")
```

The `elif age >= 13` branch only runs when the first condition failed - so if we got there and the age was fine, the swim test must be what was missing. We got that fact "for free" from the waterfall!

</details>

## Exercise 5 (Extra Challenge: Grades)
Using the letter grade idea from the earlier flowchart question: ask for a numeric grade from 0 to 100 and print the letter grade - A for 90 and above, B for 80 to 89, C for 70 to 79, D for 60 to 69, and F below 60. Then, make sure a grade like `104` or `-3` prints `That's not a valid grade!` instead. (Hint: check for invalid input *first* - why?)

Sample run:

```text
What is your grade? 87
You earned a B
```

<details>
<summary>Click to reveal a solution to Exercise 5</summary>

```python
grade = int(input("What is your grade? "))

if grade < 0 or grade > 100:          # catch the impossible values first
    print("That's not a valid grade!")
elif grade >= 90:
    print("You earned an A")
elif grade >= 80:                     # we only get here if grade < 90
    print("You earned a B")
elif grade >= 70:
    print("You earned a C")
elif grade >= 60:
    print("You earned a D")
else:
    print("You earned an F")
```

Two key ideas: the invalid check goes first so that `104` doesn't slip into the A branch, and each `elif` doesn't need an upper bound (like `grade < 90`) because the waterfall guarantees earlier conditions already failed.

</details>

## Sample Runs From the Earlier Activity

Use these runs to check your own programs. The first three examples are the age and ride checks from class.

**Voting age check**

```python
age = int(input("How old are you? "))

if age >= 35:
    print("You are old enough to run for President of the United States!")
elif age >= 18:
    print("You can't run for President, but you are old enough to vote!")
else:
    print("You're too young to run for President, and too young to vote.")
```

```
How old are you? 21
You can't run for President, but you are old enough to vote!
```

**Roller coaster height and seat**

```python
height = int(input("How tall are you (in inches)? "))

if height >= 48:
    seat = input("You can ride! Front row or back row? ")
    if seat == "front":
        print("Brave choice! Enjoy the splash zone.")
    else:
        print("Enjoy the ride from the back!")
else:
    print("Sorry, you must be 48 inches tall to ride.")
```

```
How tall are you (in inches)? 60
You can ride! Front row or back row? front
Brave choice! Enjoy the splash zone.
```

**Swim test**

```python
age = int(input("How old are you? "))
passed = input("Did you pass the swim test (yes/no)? ")

if age >= 13 and passed == "yes":     # both must be True
    print("Deep end is open to you!")
elif age >= 13:                       # old enough, so the test must be the problem
    print("Shallow end only - take the swim test!")
else:
    print("Shallow end only for now.")
```

```
How old are you? 15
Did you pass the swim test (yes/no)? no
Shallow end only - take the swim test!
```

The earlier version used a long dash in the swim test message; it is a plain hyphen here.
