<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfileio-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# File I/O in Python: Practice

This deck goes with the in-class [File I/O in Python](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfileio.md) slides. Work through it after class, in order, since each exercise builds on the one before. Try each one before you reveal the solution.

## Exercise 1 (Warm-Up): Print a File with Line Numbers

Create a file called `poem.txt` with a few lines of your favorite poem or song lyrics. Write a program that reads the file and prints each line preceded by its line number and a colon.

Sample `poem.txt`:

```text
Roses are red
Violets are blue
```

Expected output:

```text
1: Roses are red
2: Violets are blue
```

<details>
<summary>Click to reveal a solution to Exercise 1</summary>

```python
# Open the file for reading; "with" closes it for us automatically
with open("poem.txt", "r") as file:
    count = 1
    for line in file:
        # strip() removes the invisible newline at the end of each line
        print(str(count) + ": " + line.strip())
        count = count + 1
```

Strip each line before printing so that `print`'s own newline is the only one. Otherwise the output is double-spaced.

</details>

## Exercise 2: Save a Shopping List

Write a program that asks the user for three items (using `input()`) and writes them to a file called `shopping.txt`, one item per line. Then open the file in your editor to check that all three items are there, each on its own line.

Sample run:

```text
Item 1: milk
Item 2: eggs
Item 3: bread
```

Expected contents of `shopping.txt`:

```text
milk
eggs
bread
```

<details>
<summary>Click to reveal a solution to Exercise 2</summary>

```python
# "w" mode creates the file (or erases it if it already exists)
with open("shopping.txt", "w") as file:
    for i in range(3):
        item = input("Item " + str(i + 1) + ": ")
        # write() does not add a newline, so we add "\n" ourselves
        file.write(item + "\n")
```

Without the `+ "\n"`, all three items would run together on a single line.

</details>

## Exercise 3: Total Up a Numbers File

Create a file called `numbers.txt` containing one number per line. Write a program that reads the file, adds up all the numbers, and prints the total.

Sample `numbers.txt`:

```text
10
25
7
```

Expected output:

```text
Total: 42
```

<details>
<summary>Click to reveal a solution to Exercise 3</summary>

```python
total = 0
with open("numbers.txt", "r") as file:
    for line in file:
        # Everything read from a file is a string, so convert with int()
        total = total + int(line.strip())

print("Total: " + str(total))
```

`int()` turns the string `"10"` into the number `10` so we can add it. `str()` turns the numeric total back into a string so we can glue it onto the message.

</details>

## Exercise 4 (Challenge): Grade Book with Fields

Create a file called `grades.txt` where each line has a student's name and two quiz scores, separated by commas. Write a program that reads the file and writes a *new* file called `averages.txt` containing each student's name and their average score.

Sample `grades.txt`:

```text
Ada,90,100
Grace,85,95
Alan,70,80
```

Expected contents of `averages.txt`:

```text
Ada,95.0
Grace,90.0
Alan,75.0
```

<details>
<summary>Click to reveal a solution to Exercise 4</summary>

```python
# Open both files at once: one to read from, one to write to
with open("grades.txt", "r") as infile:
    with open("averages.txt", "w") as outfile:
        for line in infile:
            # strip first (remove the newline), then split into fields
            fields = line.strip().split(",")
            name = fields[0]
            score1 = int(fields[1])
            score2 = int(fields[2])
            average = (score1 + score2) / 2
            # convert the number back to a string before writing
            outfile.write(name + "," + str(average) + "\n")
```

This exercise combines everything: reading line by line, `strip()` then `split()`, converting with `int()`, computing, and writing back out with `str()` and an explicit `"\n"`.

</details>

## Exercise 5 (Challenge): A Persistent High Score

Write a program for a (pretend) game. It asks the user for their score and reads the current high score from `highscore.txt` (if the file exists). If the new score is higher, it writes the new score back to the file and congratulates the player. Hint: the very first time, the file will not exist, so use `try`/`except FileNotFoundError` (or just create the file with a `0` in it first).

Sample run (when `highscore.txt` contains `100`):

```text
Enter your score: 150
New high score: 150!
```

<details>
<summary>Click to reveal a solution to Exercise 5</summary>

```python
score = int(input("Enter your score: "))

# Read the old high score; if the file doesn't exist yet, treat it as 0
try:
    with open("highscore.txt", "r") as file:
        highscore = int(file.read().strip())
except FileNotFoundError:
    highscore = 0

if score > highscore:
    # "w" erases the old contents, which is exactly what we want here
    with open("highscore.txt", "w") as file:
        file.write(str(score) + "\n")
    print("New high score: " + str(score) + "!")
else:
    print("The high score is still " + str(highscore) + ".")
```

This is one of the rare times we *want* the erasing behavior of `"w"`: the old high score should be replaced, not appended to. It is also why files matter: the high score survives after the program ends.

</details>
