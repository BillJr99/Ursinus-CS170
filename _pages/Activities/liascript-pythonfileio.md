<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfileio.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# File I/O in Python

Every program so far forgets everything the moment it ends. Files let our data stick around: a high score, a list of names, a saved game.

**By the end of today you can:**

- Open a file to read, write or append
- Read a file line by line and remove the newline with `strip()`
- Split a line into fields and convert them to numbers
- Write lines to a file
- Close files, and use `with` so you never forget

<details><summary>Speaker notes</summary>

Variables live in memory, and memory is wiped when the program stops. A file is a named collection of data on storage, so it survives after the program ends, after you close your laptop, even after a restart. Today's files are text files: ordinary readable characters, with an invisible newline character, written "\n" in Python, marking the end of each line. Keep that newline in mind. It surprises everybody once.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Open | Learn the three modes and try a missing file |
| Read | Read a file line by line and fix the double spacing |
| Split | Pull fields out of each line |
| Write | Write a file and close it |
| Wrap-up | Rewrite with `with` |

**Do:** Move to your team. Make a folder for today and keep your Python file and your `.txt` files together in it.

<details><summary>Speaker notes</summary>

Files must sit in the same folder your program runs from, or Python will not find them. That one fact explains most of today's errors. The practice deck has five exercises, each with a solution to reveal.

</details>

## Opening a File

Opening a file is like checking out a library book: you say which one and what you plan to do, and you get back a claim ticket. That ticket is a **file handle**.

```python
file = open("input.txt", "r")
```

The first argument is the filename. The second is the **mode**:

| Mode | Meaning |
|---|---|
| `"r"` | read: the file must already exist |
| `"w"` | write: creates the file, and *erases* it if it exists |
| `"a"` | append: adds to the end of what is there |

**Discuss:** What do you think happens if you open a file in `"r"` mode that does not exist?

**Do:** Create a file called `input.txt` with three lines. Open it with `"r"`, then change the name to one that does not exist and run it again. Read the error.

<details><summary>Speaker notes</summary>

You will see a FileNotFoundError: the librarian could not find your book. Write mode is the dangerous one. It erases the file the instant you open it, before you write a single character. Use append when you want to keep what is there, for example in a log file.

</details>

## Reading a File Line by Line

Loop over a file just as you loop over a list. Each item is one line. Here `groceries.txt` holds three lines: `milk`, `eggs`, `bread`.

<!-- run: id=cs170-activity-pythonfileio-2 viz=env -->
```python
file = open("groceries.txt", "r")

count = 1
for line in file:
    print(str(count) + ": " + line)
    count = count + 1

file.close()
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfileio-2) <!-- code-viz link -->

**Discuss:** The output comes out double-spaced. We never asked for blank lines. Where do they come from?

**Do:** Make `groceries.txt`, run the program, and look for the extra lines.

<details><summary>Speaker notes</summary>

Each line keeps its newline when Python reads it, so we hold "milk\n", not "milk". Then print adds its own newline, and we get two. Next slide has the fix. A file handle also keeps a bookmark: reading moves it forward, and a second loop over the same handle sees nothing because the bookmark is at the end. To read again, close the file and reopen it.

</details>

## Removing the Newline with `strip()`

`strip()` removes spaces, tabs and newlines from both ends of a string. Strip each line right after you read it.

<!-- run: id=cs170-activity-pythonfileio-3 viz=env -->
```python
file = open("groceries.txt", "r")

count = 1
for line in file:
    line = line.strip()
    print(str(count) + ": " + line)
    count = count + 1

file.close()
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfileio-3) <!-- code-viz link -->

| Pass | `line` as read | `line` after `strip()` | Prints |
|---|---|---|---|
| 1 | `"milk\n"` | `"milk"` | `1: milk` |
| 2 | `"eggs\n"` | `"eggs"` | `2: eggs` |
| 3 | `"bread\n"` | `"bread"` | `3: bread` |

**Discuss:** Why does `line == "milk"` fail for the first line if we do not strip?

**Do:** Run the fixed version. Then change it to print each item in capital letters with `line.upper()`.

<details><summary>Speaker notes</summary>

Make stripping a habit. Almost every file-reading program you write will want it. When the loop reaches the end, there are no more lines, the bookmark is at the end, and the loop stops on its own.

</details>

## Splitting Lines into Fields

A line often holds several pieces of information. Each piece is a **field**. A file `scores.txt` might look like this:

```text
Ada,95
Grace,98
Alan,91
```

`split(",")` chops a string into a list wherever it finds a comma. Everything read from a file is a *string*, so we convert a number with `int()` or `float()` before doing math.

<!-- run: id=cs170-activity-pythonfileio-4 viz=env -->
```python
file = open("scores.txt", "r")

total = 0
count = 0
for line in file:
    fields = line.strip().split(",")
    name = fields[0]
    score = int(fields[1])
    print(name + " scored " + str(score))
    total = total + score
    count = count + 1

file.close()
print("Average: " + str(total / count))
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfileio-4) <!-- code-viz link -->

**Discuss:** What would `"95" + "5"` give you, and why? Why do we strip *before* we split?

**Do:** Make `scores.txt` and run the program. Then add a fourth person and check that the average changes.

<details><summary>Speaker notes</summary>

String plus string glues text together, so "95" plus "5" is "955", not 100. That is why we convert first. Strip first, then split. If you split first, the newline rides along inside the last field, and printing or comparing it carries a surprise.

</details>

## Writing Files

Open the file in `"w"` mode and use `write()`.

```python
file = open("highscore.txt", "w")
file.write("High Score: 100\n")
file.write("Player: Ada\n")
file.close()
```

Nothing prints, but afterward `highscore.txt` holds two lines.

**Discuss:** What happens to the file if you forget the `"\n"`? What if you pass a number to `write()`?

**Do:** Run it and open `highscore.txt` in your editor. Then remove one `"\n"` and run it again. Last, write a number by using `str(score) + "\n"`.

<details><summary>Speaker notes</summary>

Unlike print, write does not add a newline for you. Forget it and everything lands on one long line. Write accepts only strings, so wrap a number in str first. Closing matters here: Python holds written data in a buffer, and close flushes it to disk. Forget to close and the file may be empty or incomplete.

</details>

## Closing Files and the `with` Habit

Because forgetting `close()` is so common, Python gives us `with`. It closes the file for us when the indented block ends, even if something goes wrong.

<!-- run: id=cs170-activity-pythonfileio-5 viz=env -->
```python
with open("groceries.txt", "r") as file:
    for line in file:
        print(line.strip())
```

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythonfileio-5) <!-- code-viz link -->

**Discuss:** What does the `with` version do for you that the earlier programs did not?

**Do:** Rewrite your scores program from the Splitting slide to use `with`.

<details><summary>Speaker notes</summary>

Read it as: open this file, call it file, run the indented block, then close it. It is the tidy habit that professional Python programmers use, and I encourage you to use it from now on.

</details>

## Common Mistakes

- **`"w"` erases the file.** It happens at the moment you open it. Use `"a"` to keep what is there.
- **The newline stays on each line.** If `line == "milk"` is `False` or the output is double-spaced, add `strip()`.
- **File data is a string.** Use `int()` or `float()` before math, and `str()` before writing a number.
- **The bookmark stays at the end.** Close and reopen to read the file again.
- **Wrong filename or folder.** A `FileNotFoundError` usually means Python is looking in a different folder than you are. Check the spelling, including `.txt`.
- **Forgetting to close, or forgetting `"\n"` when writing.** Use `with`, and add the newline yourself.

**Discuss:** Which of these did you hit today? What did the error or odd output look like?

**Do:** Open the practice deck and start Exercise 1.

<details><summary>Speaker notes</summary>

Many of these show up again in the Respiratory Tracker and the Retirement Simulator. If a program that worked yesterday suddenly cannot find its file, check the folder first.

</details>

## After Class

- [File I/O: Practice](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythonfileio-practice.md) has five exercises with solutions
- [Runestone: Files](https://runestone.academy/ns/books/published/py4e-int/files/toctree.html)
