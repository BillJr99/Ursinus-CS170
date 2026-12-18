<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfunctions-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Functions: Practice and Going Further

This deck goes with the in-class [Functions with Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfunctions.md) slides. Work through it after class. Try each exercise before you open the solution, and when you get stuck, trace the call by hand like the tables in class.

## Exercise 1 (Warm-Up)

Define a function `cheer(name)` that prints `Go <name> go!`, then call it three times with three different names. Sample output:

```text
Go Bears go!
Go Ada go!
Go CS170 go!
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
def cheer(name):
    print("Go", name, "go!")   # name holds whatever argument was passed in

cheer("Bears")   # the argument "Bears" is copied into the parameter name
cheer("Ada")
cheer("CS170")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

The definition runs zero times on its own. Each call runs the body once, with a different value in the parameter `name`.

</details>

## Exercise 2

Write a function `rectangleArea(width, height)` that *returns* (not prints!) the area of a rectangle. Then use it to print the total area of two rooms: one 10 by 12 and one 9 by 11. Expected output:

```text
Total area: 219
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
def rectangleArea(width, height):
    return width * height        # hand the answer back to the caller

total = rectangleArea(10, 12) + rectangleArea(9, 11)   # 120 + 99
print("Total area:", total)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

Because the function *returns* a number, each call acts like a number in the expression, and we can add two calls together. A version that printed instead of returning could not do this. That is the whole reason `return` exists.

</details>

## Exercise 3

Write a function `isEven(n)` that returns `True` if `n` is even and `False` otherwise (hint: `n % 2` gives the remainder when dividing by 2). Then use it in a loop to print which of the numbers 1 through 6 are even. Expected output:

```text
1 False
2 True
3 False
4 True
5 False
6 True
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
def isEven(n):
    return n % 2 == 0     # this comparison IS a True/False value - return it directly

for i in range(1, 7):     # 1 through 6
    print(i, isEven(i))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

Two ideas meet here. Functions can return booleans, which is perfect for naming a *question* your program asks. And a returned value can be used right away inside another call, like `print`. There is no need for `if n % 2 == 0: return True`, because the comparison already produces `True` or `False`.

</details>

## Exercise 4 (Challenge)

Build a tiny temperature toolkit of three functions:

1. `toFahrenheit(celsius)` returns the Fahrenheit equivalent (multiply by 9/5, then add 32).
2. `describe(fahrenheit)` returns the string `"cold"` below 50, `"nice"` from 50 to 80, and `"hot"` above 80.
3. `report(celsius)` uses *both* functions above to return a full sentence.

Calling `print(report(30))` should output:

```text
30 degrees C is 86.0 degrees F - that is hot
```

Try `report(10)` and `report(20)` too. What should they say?

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
def toFahrenheit(celsius):
    return celsius * 9 / 5 + 32

def describe(fahrenheit):
    if fahrenheit < 50:
        return "cold"          # return exits immediately, so no elif is strictly needed
    elif fahrenheit <= 80:
        return "nice"
    else:
        return "hot"

def report(celsius):
    f = toFahrenheit(celsius)              # one function calling another...
    return "{} degrees C is {} degrees F - that is {}".format(celsius, f, describe(f))

print(report(30))    # 30 C -> 86.0 F -> "hot"
print(report(10))    # 10 C -> 50.0 F -> "nice"
print(report(20))    # 20 C -> 68.0 F -> "nice"
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

`report` never does the math or the categorizing itself. It hands the work to the two smaller functions and just assembles the sentence. Each piece can be tested alone (does `toFahrenheit(0)` give 32.0?), which is exactly why we break programs into functions.

</details>
