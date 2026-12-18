<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfunctions.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Functions with Python

A function is a named chunk of code that you write once and use as many times as you like. You have been calling functions all term: `print()`, `input()` and `random.random()`. Today you write your own.

**By the end of today you can:**

- Tell defining a function from calling it
- Pass information in with parameters, and get an answer back with `return`
- Explain the difference between `print` and `return`
- Write a function that calls another function

<details><summary>Speaker notes</summary>

Think about a recipe card for chocolate chip cookies. You write the steps down once, give the recipe a name, and from then on you just say "make the cookie recipe." If the recipe needs details, like 24 cookies or dark chocolate, you supply them when you use it. When you are done, you get something back: cookies. A Python function works the same way.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Define and call | Predict the order of output for a function called twice |
| Parameters | Pass a value in and see it land in a variable |
| Return values | Trace a value into a function and back out |
| Scope and reuse | Chain functions together |
| The area program | Extend a program with new functions |

**Do:** Move to your team and pick a driver. Rotate the driver at each part, and have everyone else predict the output before each run.

<details><summary>Speaker notes</summary>

Say your prediction out loud before you press Run. We trace by hand a lot today, with the same table every time: line, variable values, what happens. Anything we do not finish is in the practice deck at the end.

</details>

## Defining and Calling

There are two moments in a function's life, and keeping them apart is the biggest idea today.

1. **Defining** writes the recipe card. It starts with `def`, and it does **not** run the code inside.
2. **Calling** makes the cookies. You write the function's name and parentheses `()`, and that is when the code runs.

<!-- run: id=cs170-activity-pythonfunctions-1 viz=env -->
```python
def greet():
    print("Hello there!")
    print("Welcome to CS170.")

print("About to greet...")
greet()
greet()
print("Done greeting.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfunctions-1) <!-- code-viz link -->

**Discuss:** Predict the order of the output. The `def` is on top, so does `Hello there!` print first?

**Do:** Run it. Then delete one `greet()` call and run it again. What changed?

<details><summary>Speaker notes</summary>

Nothing prints until the calls on the later lines. Because we called greet twice, its two lines printed twice: we wrote the code once and reused it. Notice the familiar punctuation: a colon after the def line, and indentation to mark the function body, just like if and loops. And parentheses matter. greet() calls the function; greet without parentheses just names it, and nothing happens.

</details>

## Parameters: Giving a Function Information

A **parameter** is a variable named in the `def` line. It is a placeholder for information the caller supplies. An **argument** is the actual value you pass in when you call.

**P**arameter means **p**laceholder. **A**rgument means **a**ctual value.

<!-- run: id=cs170-activity-pythonfunctions-2 viz=env -->
```python
def greet(name):
    print("Hello,", name, "- welcome to CS170!")

greet("Ada")
greet("Grace")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfunctions-2) <!-- code-viz link -->

A function can have several parameters, separated by commas. Then the order of your arguments matters: for `triangleArea(base, height)`, the call `triangleArea(10, 4)` means `base = 10` and `height = 4`.

**Discuss:** When `greet("Ada")` runs, what does Python quietly do with `"Ada"` before the first line of the body?

**Do:** Add your own name to the calls. Then give `greet` a second parameter, `course`, and print it too.

<details><summary>Speaker notes</summary>

Python copies the argument into the parameter, as if an invisible line name = "Ada" ran at the top of the function. On the second call, name is "Grace" instead. Same recipe, different ingredients. Students mix up parameter and argument all the time, and professionals are loose about it too, so do not worry about the words as long as the idea is clear.

</details>

## Return Values: Getting an Answer Back

`return` ends the function and sends a value back to the caller. The call itself then becomes that value, so you can store it, print it or use it in a bigger expression.

<!-- run: id=cs170-activity-pythonfunctions-3 viz=env -->
```python
def circleArea(radius):
    area = 3.14159 * radius ** 2
    return area

a = circleArea(10)
print("The area is", a)
print("Twice the area is", circleArea(10) * 2)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfunctions-3) <!-- code-viz link -->

**Discuss:** Trace `a = circleArea(10)` from start to finish. Where does the `10` go, and where does the answer go?

**Do:** On paper, make a table with the columns Line, Variable values and What happens. Fill it in for each step, then check it against the Visualize link.

<details><summary>Speaker notes</summary>

Walk it end to end. The call begins and 10 is copied into radius. The body computes with the parameter. Return ends the function and the value travels back. The call circleArea(10) became 314.159, and that is what gets stored in a. Watch the value flow in through the parameter and out through the return.

</details>

## `return` Is Not `print`

<!-- run: id=cs170-activity-pythonfunctions-4 viz=env -->
```python
def circleAreaPrinter(radius):
    print(3.14159 * radius ** 2)   # prints, but returns nothing

result = circleAreaPrinter(10)
print("result is:", result)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfunctions-4) <!-- code-viz link -->

**Discuss:** What do you think `result` holds? Why would that be a problem if we wanted to double it?

**Do:** Run it. Then try `result * 2` and read the error message.

<details><summary>Speaker notes</summary>

A friend who tells you a math answer out loud is print. A friend who hands you a slip of paper with the answer that you can keep using is return. A function with no return gives back None, which is Python's way of saying "no value here." When in doubt, return the answer and let the caller decide whether to print it.

</details>

## Scope: A Function's Variables Are Private

`radius` and `area` exist inside `circleArea` only while it runs. When the function returns, they vanish. The region where a variable exists is its **scope**, and a variable made inside a function is **local** to it.

**Discuss:** If you wrote `print(area)` after the call to `circleArea(10)`, what would Python say? Why is this good?

**Do:** Try it and read the error. Then fix it by printing the value that `circleArea` returns.

<details><summary>Speaker notes</summary>

This is a feature, not a bug. Two functions can both use a variable named area without stepping on each other. It is also why the reliable way to get a result out of a function is to return it.

</details>

## Functions Calling Functions

<!-- run: id=cs170-activity-pythonfunctions-5 viz=env -->
```python
def circleArea(radius):
    return 3.14159 * radius ** 2

def cylinderVolume(radius, height):
    # a cylinder is a circle "stretched" upward, so reuse circleArea!
    return circleArea(radius) * height

def main():
    v = cylinderVolume(10, 2)
    print("The cylinder holds", v, "cubic units")

main()
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfunctions-5) <!-- code-viz link -->

**Discuss:** Follow the chain from `main()` down and back up. Which function runs first, and which one finishes first?

**Do:** Write a function `rectangleVolume(width, depth, height)` of your own. Call it from `main()`.

<details><summary>Speaker notes</summary>

main calls cylinderVolume, which calls circleArea, which returns to cylinderVolume, which multiplies and returns to main, which prints. Each function did one small job and trusted the others. Reuse is the payoff: fix circleArea once, and every function that calls it improves for free. This is also why programs wrap their starting point in a main function.

</details>

## Why Bother?

- **Reuse:** write the logic once, call it everywhere. Fix a bug once.
- **Naming:** `circleArea(r)` says what happens without making the reader decode the math.
- **Testing:** try a small function alone. Call `circleArea(1)` and check for about 3.14.
- **Splitting up a problem:** pieces you can think about one at a time.

**Discuss:** Think of the rock-paper-scissors protocol. Where did one chunk of logic handle one message type?

**Do:** Pick a program you have written this term. Name one piece you could turn into a function.

<details><summary>Speaker notes</summary>

Finding a bug in a five-line function is much easier than finding it in a five-hundred-line program. Each message type in our protocol was handled by its own chunk of logic, and that is the same instinct as writing functions.

</details>

## The Area Program

Read this program. Then extend it.

```python
import math

# Return the area of a circle, given its radius
# param radius: the radius of the circle
# Precondition: radius >= 0
# return: the area of the circle in square units of the radius
def circleArea(radius):
    area = math.pi * (radius ** 2)
    return area

def triangleArea(base, height):
    area = (base * height) / 2
    return area

def main():
    r = 10
    area = circleArea(r)
    print("The area of the circle is {0:,.2f}".format(area))

if __name__ == "__main__":
    main()
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

**Discuss:** What does `return` mean in `circleArea`? What kind of value does `circleArea()` give back? What do you think a *precondition* means?

**Do:** Work through these in order:

1. Run the program.
2. Add a function `circleDiameter(radius)` that returns the diameter (twice the radius). Call it from `main()` and print the value.
3. Call `triangleArea()` from `main()` and print the area of a triangle whose dimensions you choose.
4. Write comments for `triangleArea()` like the ones on `circleArea()`.
5. Write an `if` statement that tells whether room temperature is between 70 and 74 degrees, and prints a message either way. Move it into a function that takes the temperature as a parameter, and call it at least twice from `main()`.
6. Add a second parameter for humidity, and print a separate message about whether it is between 30 and 50 percent.
7. Change the function to return a `boolean` that is `True` only when both conditions are met. How might you use that to control a thermostat?

<details><summary>Speaker notes</summary>

Steps 1 to 4 are the warm-up and steps 5 to 7 are the real work. Let teams pick their own pace, and walk around. Step 7 is the first time many of them return a boolean from a function, and it sets up the practice exercises. The precondition comment says what must be true for the function to work, here that the radius cannot be negative.

</details>

## Common Mistakes

- **Mixing up `return` and `print`.** If you need the result later, `return` it.
- **Leaving off the parentheses.** `greet` names the function. `greet()` runs it.
- **Writing code after `return`.** Those lines never run.
- **Expecting a local variable outside its function.** Get values out with `return`.
- **Arguments in the wrong order.** Match arguments to parameters, left to right.
- **Forgetting the `:` after `def`, or misindenting the body.**
- **Defining a function and never calling it.**

**Discuss:** Which of these will you be most likely to make? How will you spot it?

**Do:** Check the program you wrote for the area exercise against this list.

<details><summary>Speaker notes</summary>

Wrap up by pointing at the practice deck: four exercises with solutions you open only after trying. The additional reading is the Runestone chapter on functions.

</details>

## After Class

- [Functions: Practice and Going Further](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfunctions-practice.md): four exercises with solutions
- Reading: [Functions](https://runestone.academy/ns/books/published/py4e-int/functions/toctree.html)
