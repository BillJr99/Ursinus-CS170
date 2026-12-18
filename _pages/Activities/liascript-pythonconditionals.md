<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonconditionals.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Conditionals in Python

Every program so far runs the same lines in the same order. Today our programs start making decisions: if it's raining, grab an umbrella; otherwise, don't.

**By the end of today you can:**

- Write an `if` statement
- Write an `else` statement
- Design boolean expressions for conditionals
- Combine `if` and `else` into an `elif` chain
- Use `and`, `or` and `not` to write complex conditions

<details><summary>Speaker notes</summary>

A conditional lets a program choose whether to run some code, based on a question with a yes-or-no answer. Each path the program can take is a branch, like a fork in a hiking trail. Everything today runs in Python, so have your editor open.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Boolean expressions | Ask yes-or-no questions with comparison operators |
| `if` and `else` | Predict, run and change short programs |
| `elif` and nesting | Compare two ways to handle more than two cases |
| `and`, `or`, `not` | Combine conditions and watch the boundary values |
| Try it | Write a small interactive program with a partner |
| Wrap-up | Draw flowcharts and a Venn diagram, then write the code for it |

**Do:** Sit with your team. Keep one editor open. Before you run any program, say aloud what you expect it to print.

<details><summary>Speaker notes</summary>

The rule for today is predict first, then run. A wrong prediction is the most useful thing that can happen in class, because it shows us what we misunderstood.

</details>

## Boolean Expressions

A **boolean expression** is an expression whose value is either `True` or `False`. Those two values are called **booleans**, after the mathematician George Boole. We build them with **comparison operators**:

| Operator | Question it asks | Example | Value |
|---|---|---|---|
| `==` | Are these equal? | `5 == 5` | `True` |
| `!=` | Are these different? | `5 != 5` | `False` |
| `<` | Is the left smaller? | `3 < 7` | `True` |
| `>` | Is the left bigger? | `3 > 7` | `False` |
| `<=` | Smaller or equal? | `18 <= 18` | `True` |
| `>=` | Bigger or equal? | `34 >= 35` | `False` |

<!-- run: id=cs170-activity-pythonconditionals-1 viz=env -->
```python
age = 21
print(age >= 18)
print(age >= 35)
print(age == 21)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-1)

**Discuss:** Why does checking equality use two equals signs, `==`, while storing a value uses one, `=`?

**Do:** Predict the three lines the program prints, then run it. Change `age` to 18 and predict again.

<details><summary>Speaker notes</summary>

Mixing up = and == is probably the number one typo in all of programming, so watch for it all day. You can print a boolean expression just like anything else.

</details>

## The if Statement

An `if` statement takes a boolean expression (the **condition**) and a block of code. It runs the block *only* when the condition is `True`.

<!-- run: id=cs170-activity-pythonconditionals-6 viz=env -->
```python
age = 38

if age >= 35:
    print("You are old enough to run for President of the United States!")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-6)

**Discuss:** What is the purpose of the indented text below the `if` line? What would happen if you removed that indentation?

**Do:** Run the program for different ages (say, 18, 34, 35 and 36).

<details><summary>Speaker notes</summary>

Point out the colon at the end of the condition: it tells Python the block is about to begin. Indentation (by convention four spaces) is how Python knows which lines belong to the if.

</details>

## Code After the if

Here is the same program with one extra line, which turns out to be an important experiment.

<!-- run: id=cs170-activity-pythonconditionals-2 viz=env -->
```python
age = 38

if age >= 35:
    print("You are old enough to run for President of the United States!")
print("Thanks for checking!")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-2)

**Discuss:** What do you think prints if we change `age` to 21? Which lines run, and which are skipped?

**Do:** Add a second print statement below the `if` that is *not* indented. Then indent it. Run both versions with `age = 21`.

<details><summary>Speaker notes</summary>

The last print is not indented, so it belongs to the main program rather than the if. Let teams predict and run before I say anything about which line is skipped.

</details>

## else: What to Do Otherwise

Often we want one thing when the condition is `True` and something different when it's `False`. `else` has no condition of its own. It catches everything the `if` didn't.

<!-- run: id=cs170-activity-pythonconditionals-7 viz=env -->
```python
age = 38

if age >= 35:
    print("You are old enough to run for President of the United States!")
else:
    print("You're too young to run for President.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-7)

**Discuss:** Can you think of decisions in your life that work like this? "If the dining hall has pizza, I'll get pizza; otherwise, I'll make a sandwich."

**Do:** Write and run an `if`/`else` statement that determines whether it is warm and not raining outside, and prints whether or not it is appropriate to go outside.

<details><summary>Speaker notes</summary>

Exactly one of the two branches runs, never both and never neither. If a team writes the warm and rainy check, ask them what each variable holds. I will show the solution on the not slide.

</details>

## Same Program, Another Age

<!-- run: id=cs170-activity-pythonconditionals-3 viz=env -->
```python
age = 21

if age >= 35:
    print("You are old enough to run for President of the United States!")
else:
    print("You're too young to run for President.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-3)

**Discuss:** Which branch runs this time, and why?

**Do:** Find an age for which neither branch's message would be right. Is there one?

<details><summary>Speaker notes</summary>

This is the same program with a different input. The idea is that the condition decides, not the code around it.

</details>

## Nesting: Decisions Inside Decisions

An `if` can live *inside* another `if`. That's called **nesting**. The inner question is only asked when the outer answer was "yes."

<!-- run: id=cs170-activity-pythonconditionals-8 viz=env -->
```python
age = 38

if age >= 18:
    print("You are old enough to vote!")
    
    if age >= 35:
        print("... and you are old enough to run for President!")
    else:
        print("... but not old enough to run for President!")
else:
    print("You're too young to run for President, and too young to vote.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-8)

**Discuss:** What does it mean to put an `if` statement inside the body of another `if` statement? Give a scenario in which each line of code will execute, and a scenario in which it will not.

**Do:** Run it with ages 12, 21 and 40. Then change the first line to `age = 12` and trace which lines run.

<details><summary>Speaker notes</summary>

Notice how the indentation shows the structure: the inner if/else is indented twice, because it lives inside the outer if's block. Nesting is perfect when one decision only makes sense after another. A theme park ride might require you to be tall enough first, and only then check whether you want the front row.

</details>

## elif: A Waterfall of Possibilities

What if there are more than two possibilities? Our age example has three: old enough to run for President, old enough only to vote, or too young for both. `elif` (short for "else if") checks each condition from top to bottom and runs the *first* branch whose condition is `True`. Then it skips the rest.

<!-- run: id=cs170-activity-pythonconditionals-9 viz=env -->
```python
age = 21
    
if age >= 35:
    print("You are old enough to run for President of the United States!")
elif age >= 18:
    print("You can’t run for President, but you are old enough to vote!")
else:
    print("You’re too young to run for President, and too young to vote.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-9)

**Discuss:** Which code structure on this slide and the last do you prefer, and why? Can you switch the order of the `if` statements in either example? Why or why not?

**Do:** Trace which branch fires for each input age:

| Input `age` | `age >= 35`? | `age >= 18`? | Which branch runs |
|---|---|---|---|
| 40 | | | |
| 35 | | | |
| 21 | | | |
| 18 | | | |
| 12 | | | |

<details><summary>Speaker notes</summary>

The table is a blank trace for teams to fill in. Once one branch fires the whole chain is done, so for some inputs Python never even looks at the later conditions. That is why the order of the checks matters. Ask: what would go wrong if we checked age >= 18 first?

</details>

## Combining Conditions with and, or and not

Sometimes one comparison isn't enough. Python gives us three **boolean operators**:

- `and` is `True` only when *both* sides are `True`
- `or` is `True` when *at least one* side is `True`
- `not` flips `True` to `False` and vice versa

<!-- run: id=cs170-activity-pythonconditionals-10 viz=env -->
```python
age = 25

if age >= 18 and age < 35: # Why < 35 and not <= 35?
    print("???") # What should we say here?
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-10)

**Discuss:** Why is the condition `age < 35` and not `age <= 35`? Can you switch the order of the checks inside the `if` statement? Why or why not?

**Do:** Replace the `???` with text that says the person can vote (at least age 18) but is too young to run for president (at least age 35).

<details><summary>Speaker notes</summary>

Getting boundary values right is a big part of writing correct conditionals. Ask teams whether the boundary value itself (18, 35, 65) should take this branch or the other one.

</details>

## or: A Movie Discount

Many theaters give a discount to children *or* seniors.

<!-- run: id=cs170-activity-pythonconditionals-4 viz=env -->
```python
age = 25

if age >= 18 and age < 35:
    print("You can vote, but you can't run for President yet.")

if age <= 12 or age >= 65:
    print("You get a discounted movie ticket!")
else:
    print("You pay full price. Sorry!")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-4)

**Discuss:** Python needs a complete comparison on each side of `and`. Why is `if age >= 18 and <= 34:` an error?

**Do:** Run it with ages 8, 25 and 70. For each, write which comparisons are `True`, which operator combines them, and which branch runs.

<details><summary>Speaker notes</summary>

Have teams build the trace table themselves on paper: age, the two comparisons, the or result, the branch. The correct form for a range is age >= 18 and age <= 34.

</details>

## not: Reading Like English

`not` is great for readability. `if not raining:` reads almost like English.

<!-- run: id=cs170-activity-pythonconditionals-5 viz=env -->
```python
temperature = 72
raining = False

if temperature >= 60 and not raining:
    print("It's a great day to go outside!")
else:
    print("Maybe stay in with some hot chocolate.")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonconditionals-5)

**Discuss:** Compare this with the going-outside program you wrote earlier. What is the same and what is different?

**Do:** Change `raining` and `temperature` to find all four combinations. Which print each message?

<details><summary>Speaker notes</summary>

This is one way to write the earlier going-outside question. Yours may differ and still be right.

</details>

## Try It Out

```python
print("You are in a forest. You see two paths.")
choice = input("Do you go left or right? ")

if choice == "left":
    print("You encounter a friendly squirrel.")
elif choice == "right":
    print("You find a treasure chest!")
else:
    print("You stand still, unsure of what to do.")
```

**Discuss:** What does the `==` operator do? Why do you think it is different from a single `=` sign?

**Do:** With a partner, write a short program that does one of these: tells an interactive story or treasure hunt, asks a user to guess a secret number (and tells them if they are correct), plays rock-paper-scissors, plays a question and answer quiz game, or tells you whether you should turn on the heater or air conditioner. Be prepared to share it with the class.

<details><summary>Speaker notes</summary>

Run this one with input, so it is shown without a run button. Remember that "Left" and "left" are different strings, and that input() gives a string, so convert with int() before comparing to a number. Give the pairs about ten minutes, then pick two or three to share.

</details>

## Flowcharts for Conditionals

![If-Then-Else diagram, P. Kemp, CC0](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/If-Then-Else-diagram.svg)

[If-Then-Else diagram, via Wikimedia Commons](https://commons.wikimedia.org/wiki/File:If-Then-Else-diagram.svg)

**Discuss:** How does the flowchart match the branches of an `if`/`elif`/`else` statement you wrote today?

**Do:** Draw a flowchart of a conditional that checks if your grade is within range for each letter grade in the class. Use the letter grade breakdown on the [course syllabus](https://billjr99.github.io/Ursinus-CS170/#grading). Then write a series of compound `if` statements that determines if your grade is an A+, an A or an A-.

<details><summary>Speaker notes</summary>

Drawing the flowchart first makes the code much easier to write. If a team's flowchart has a diamond with more than two exits, ask them how Python would write it.

</details>

## Putting It All Together: A Venn Diagram

![Empty 3-way Venn diagram](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/images/venn3.png)

**Discuss:** In each of the 7 regions within the Venn diagram, which elements are true and which are false?

**Do:**

1. Make up a 3-way [Venn Diagram](https://en.wikipedia.org/wiki/Venn_diagram) of your choosing. You can look one up on the Internet if you wish.
2. Label the three large circles "A", "B" and "C".
3. Write a series of `if` statements that may use `else` and `elif` blocks that print out the different states of your Venn diagram.
4. Draw a flowchart that illustrates the control flow of your Venn diagram program.

<details><summary>Speaker notes</summary>

There are a few ways to go about this, so we will discuss and compare approaches as a class. Do not tell teams which is best before they have written one.

</details>

## Common Mistakes

- Using `=` when you mean `==`: `if age = 18:` is a syntax error.
- Forgetting the colon at the end of `if`, `elif` and `else` lines.
- Indentation slips: everything in a branch must be indented the same amount, and a line you forgot to indent runs every time.
- Comparing a string to a number: `input()` gives a string, so convert first with `age = int(input("Age? "))`.
- Conditions in the wrong order in an `elif` chain: put the most specific (largest or strictest) checks first.
- Boundary mix-ups between `<` and `<=`.
- Case-sensitive string comparisons: `"Left" == "left"` is `False`. One fix is `choice = input("Left or right? ").lower()`.

**Do:** Pick one mistake and write a two-line program that makes it. Run it and read the error.

<details><summary>Speaker notes</summary>

The best way to learn error messages is to cause them on purpose. Have teams swap programs and find each other's mistake.

</details>

## Wrap-Up

You wrote programs that choose a branch with `if`, `else` and `elif`, and you combined conditions with `and`, `or` and `not`.

**Discuss:** What is the difference between nesting `if` statements and using `and`? When would you pick each?

**Do:** Write down one decision from your day as an `if`/`elif`/`else` chain.

**After class:** Work through the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonconditionals-practice.md) (five exercises with solutions). More reading: [Conditional Execution](https://runestone.academy/ns/books/published/py4e-int/conditional/toctree.html).

<details><summary>Speaker notes</summary>

Remember that the conditions are checked from top to bottom and only the first match runs. Keep your decision chain, because we will use it again when we learn loops.

</details>
