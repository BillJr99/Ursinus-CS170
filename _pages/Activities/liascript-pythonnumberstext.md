<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonnumberstext.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Representing Numbers and Text with Python

Programs work with numbers and with text. Today we store them in variables, do math with them, and ask the user to type something in.

**By the end of today you can:**

- Store values in variables and explain what `=` does in Python
- Write numeric expressions with the Python operators
- Join pieces of text together into a message
- Get input from the user and convert it to a number when you need to do math with it

<details><summary>Speaker notes</summary>

This is our first Python class, so we go slowly and run every example. Nobody needs prior programming experience. If a team is stuck, ask them to read the line out loud and say what they think it does before they run it.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Variables | Predict, then run, a short program that stores a number |
| Math | Use the operator table to write expressions, then trace a program line by line |
| Text | Join strings together and see what quotes change |
| Input | Ask the user for text and numbers, and convert types |
| Wrap-up | Build a sales tax calculator and finish with the practice deck |

**Do:** Get into teams of two or three. One person types, and everyone says the next line out loud before it is typed. Swap the typist at each part.

<details><summary>Speaker notes</summary>

Create a project in Python before we start. I use the same environment every class, so students only have to learn it once. Keep swapping the typist, because the person who types learns less than the person who has to explain.

</details>

## What Is a Variable?

Think about your locker at school. It has a label on it and holds something for you until you need it later. A **variable** is a named place in the computer's memory where we store a value, look at it later, and swap it out for something new.

<!-- run: id=cs170-activity-pythonnumberstext-1 viz=env -->
```python
pizzas = 3
print(pizzas)
pizzas = 5
print(pizzas)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonnumberstext-1)

The `=` sign does not mean "equals" like it does in math class. It means **assignment**: take whatever is on the right, and store it in the name on the left.

**Discuss:** What do you think happens if we assign to the same name twice?

**Do:** Run it and compare with your prediction. Then change the second value and run it again.

<details><summary>Speaker notes</summary>

The line "pizzas = 3" tells Python: make a locker named pizzas and put the value 3 inside. After the run, point out that the locker only holds one thing at a time. The second assignment replaces the old value.

</details>

## Numeric Operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `z = x + 5` |
| `-` | Subtraction | `z = a - b` |
| `*` | Multiplication | `slices = pizzas * 8` |
| `/` | Division | `average = people / teams` |
| `**` | Exponentiation | `radius_squared = r ** 2` |
| `%` | Modulus (remainder) | `remainder = 8 % 3` |

An **expression** is anything Python can compute down to a single value, like `2 + 3` or `pizzas * 8`. Python evaluates the right-hand side of an assignment first, and only then stores the result.

**Discuss:** What is an expression for the number of semesters one attends class, assuming a 4-year college degree program?

**Do:** Write an expression to compute the total cost of items purchased at a store with 6 percent state sales tax.

<details><summary>Speaker notes</summary>

Keep this table up the whole class. Let each team write its expressions on paper before we compare. I will return to the sales tax one at the end, so keep your answer.

</details>

## Expressions in Action

Suppose each pizza has 8 slices, and we want to share them among 6 people.

<!-- run: id=cs170-activity-pythonnumberstext-2 viz=env -->
```python
pizzas = 3
slices = pizzas * 8       # multiplication
people = 6
each = slices / people    # division
leftover = slices % people  # modulus: the remainder after dividing
print(slices)
print(each)
print(leftover)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonnumberstext-2)

**Discuss:** Predict what prints. Is `each` going to look like `4`?

**Do:** Run it. What do you think `7 % 2` is? What about `8 % 2`? Try both, then say how `%` could tell you whether a number is even.

<details><summary>Speaker notes</summary>

After the run, talk about types. A type is the kind of value something is: 24 is an integer (int, a whole number), while 4.0 is a floating point number (float, a number that can have a decimal part). In Python, the / operator always produces a float, even when the division comes out evenly. The % operator gives the remainder, which is handy for "how many slices are left over" or "is this number even or odd."

</details>

## Tracing a Program

Reading a trace is a good habit: you "be the computer" and predict what a program will do before you run it.

| Step | Line | Variable values after this line | What happens |
|---|---|---|---|
| 1 | `pizzas = 3` | `pizzas = 3` | 3 is stored in `pizzas` |
| 2 | `slices = pizzas * 8` | `pizzas = 3`, `slices = 24` | Python looks up `pizzas` (3), computes `3 * 8 = 24`, stores it |
| 3 | `people = 6` | adds `people = 6` | 6 is stored in `people` |
| 4 | `each = slices / people` | adds `each = 4.0` | `24 / 6` is `4.0` |
| 5 | `leftover = slices % people` | adds `leftover = 0` | `24 % 6` is `0`: no remainder |
| 6-8 | the `print` lines | (unchanged) | Prints `24`, `4.0`, `0` |

**Do:** Change `people` to 5 and fill in a new trace table on paper before you run it.

<details><summary>Speaker notes</summary>

Walk the table once with the class, then let teams do their own. Check that each team writes the value after each line, not before it.

</details>

## Strings: Storing Text

A piece of text is a **string** (a string of characters). We write it inside quotation marks so Python knows where it starts and ends.

<!-- run: id=cs170-activity-pythonnumberstext-3 viz=env -->
```python
name = "Grizz"
greeting = "Hello, " + name + "!"
print(greeting)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonnumberstext-3)

With strings, `+` **concatenates**: it glues the strings together end-to-end. Python glues exactly what you give it, so notice the space inside `"Hello, "`.

**Discuss:** What do you think `"2" + "3"` gives you? Is it `5`?

**Do:** Run the code. Then remove the space in `"Hello, "` and run it again. Then try `"2" + "3"` on its own with `print`.

<details><summary>Speaker notes</summary>

With quotes around them, those are strings being glued together, not numbers being added. The quotes make all the difference. Let teams run it before I say what they should see.

</details>

## A First Interactive Program

The `input()` function pauses the program, shows a prompt, and waits for the user to type something and press Enter. Whatever they type comes back so we can store it in a variable.

```python
print("Hi, I'm Python!")
name = input("What's your name?")
print("Nice to meet you, " + name + "!")
```

**Do:**

1. Create a project in Python, then paste and run this code.
2. Change the program to ask for your major and where you're from, and print both.
3. Write a program that asks the user for their street address, city, state and zip code, and prints their address like one would on a mailing envelope.

<details><summary>Speaker notes</summary>

Give teams a few minutes on each step and walk around. If a team finishes step 2, send them on to step 3. The envelope program needs the string glue from the last slide, so remind them if they are stuck.

</details>

## Input Always Gives You a String

**`input()` always gives you back a string**, even if the user types a number. If the user types `19`, you get the *string* `"19"`, not the *number* 19.

**Discuss:** Why does that matter? What do you think `"19" + 1` does? What about `"19" + "1"`?

**Do:** Try both in Python and read the error message. Reading error messages is a skill, and this one is worth seeing at least once.

<details><summary>Speaker notes</summary>

The first one is an error, because you can't glue a string to a number, and the second one is "191" (glue!), not 20. This trips up nearly everyone at first, so give it time. Do not give away the results until teams have tried them.

</details>

## Type Conversion: int(), float() and str()

To do math with something the user typed, convert it from a string to a number first. `int()` converts to a whole number and `float()` to a decimal number. `str()` goes the other way, so we can glue a number into a message.

```python
year = input("What year will you graduate? ")  # year is a string, like "2029"
year = int(year)                               # now year is the number 2029
years_left = year - 2026
print("Only " + str(years_left) + " more years to go!")
```

This program prints (if the user types `2029`):

```text
What year will you graduate? 2029
Only 3 more years to go!
```

**Discuss:** What do you think would happen if we skipped the `int(year)` line and tried `"2029" - 2026`?

**Do:** Ask for the year you'll graduate, convert it to a number, and subtract the current year from it. Print how many years it will be until you graduate.

<details><summary>Speaker notes</summary>

Trace this one carefully on the board and write the type of each value next to it. This is the most important trace of the day. Step 1: year is a string. Step 2: int() turns it into a number. Step 3: subtraction works. Step 4: str() turns the answer back into text so it can be glued into the message.

</details>

## Putting It Together: A Sales Tax Calculator

We'll ask for a price, convert it to a `float` (prices have cents, so `int()` won't do), compute the total with 6% tax, and print it.

```python
price = float(input("What is the price of your item? "))
totalcost = price + price * 0.06     # or: price * 1.06
print("Your total with tax is ${0:,.2f}".format(totalcost))
```

This program prints (if the user types `1250`):

```text
What is the price of your item? 1250
Your total with tax is $1,325.00
```

**Discuss:** What do you think `{0:,.2f}` means? As a hint, try purchasing over $1000 worth of items in your formula. What would `print(totalcost)` show without the formatting?

**Do:** Compare this with the expression you wrote earlier for the sales tax question.

<details><summary>Speaker notes</summary>

We nested input() inside float(): Python evaluates the inside first (get the text), then the outside (convert it), all in one line. The mysterious {0:,.2f} is a format specifier. After teams have guessed, the 0 means "insert the first value given to format() here," the comma means "put commas in big numbers," and .2f means "show exactly 2 digits after the decimal point." Good for money. Floats sometimes have lots of decimal places without it.

</details>

## Common Mistakes

- Forgetting that `input()` gives a string: `age = input("Age? ")` followed by `age + 1` is an error. Convert first with `int()`.
- Gluing numbers into strings without `str()`: `print("You are " + age + " years old")` fails when `age` is a number.
- Reading `=` as math equals: `x = x + 1` is sensible in Python. It takes the current value of `x`, adds 1, and stores it back.
- Expecting `/` to give a whole number: `10 / 2` is `2.0`. For whole-number division, use `//` (`10 // 3` is `3`).
- Missing quotes around text, or quotes around numbers you want to do math with: `name = Grizz` is an error.
- Spelling and case: `Print("hi")` and `print(nmae)` are both errors, because Python knows names exactly as you wrote them.

**Do:** Find one mistake from this list in a program a teammate wrote today.

<details><summary>Speaker notes</summary>

Do not read the list aloud. Let teams read it and match each item to something they hit today.

</details>

## Wrap-Up

You stored values in variables, did math with expressions, glued strings together and converted what the user typed to a number.

**Discuss:** What does `=` do in Python, and what does `input()` give you?

**Do:** Write one sentence that says which type to use for a price and which for a count of pizzas, and why.

**After class:** Work through the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonnumberstext-practice.md) (five exercises with solutions). For more reading, see [Variables, Expressions, and Statements](https://runestone.academy/ns/books/published/py4e-int/variables/toctree.html).

<details><summary>Speaker notes</summary>

Ask a team to read their sentence out loud. We use these types every week from here on, so make sure each team can say them without looking.

</details>
