---
layout: assignment
permalink: /Labs/FleschKincaidReadingLevel
title: "CS170: Programming for the World Around Us - Flesch-Kincaid Reading Level"


info:
  coursenum: CS170
  points: 100
  purpose: "Programmers often get a formula from a textbook and have to turn it into a program. In this lab you turn the Flesch-Kincaid formula into code, and then test it by hand and on real text."
  goals:
    - To implement a mathematical formula in Python or on the micro:bit
  rubric:
    - weight: 10
      description: Input of `wps` and `spw`
      preemerging: No input is read
      beginning: Only one of the two is read
      progressing: Both are read, but as integers, so 4.5 fails
      proficient: The program reads `wps` and `spw` as decimal numbers with `float(input(...))` and a clear prompt
    - weight: 16
      description: Grade level formula
      preemerging: No formula is computed
      beginning: The formula has several errors
      progressing: The formula is right except for one wrong constant or sign
      proficient: '`gradeLevel` is computed with the formula on the page, with `*`, `+` and `-` in the right places'
    - weight: 8
      description: Output with descriptive text
      preemerging: Nothing is printed
      beginning: The value is printed in a confusing way
      progressing: The value is printed with no text
      proficient: The program prints `gradeLevel` with descriptive text
    - weight: 6
      description: Tested against inputs
      preemerging: It was not run
      beginning: It was run once, with no check against a hand calculation
      progressing: It works for one input only
      proficient: The program gives the grade level you calculated by hand for at least one input
    - weight: 10
      description: 'README: inputs for grades 4 to 5'
      preemerging: There is no answer
      beginning: The inputs given do not fall in range
      progressing: The inputs are given, but the output is not shown
      proficient: The README gives values of `wps` and `spw` that give a level between 4 and 5, and shows the output
    - weight: 14
      description: 'README: newspaper reading level'
      preemerging: There is no answer
      beginning: A guess is given with no article
      progressing: The article and result are given, but the counts are missing
      proficient: The README names the article, shows the sentence and syllable counts used, gives the resulting level, and says what level newspapers target
    - weight: 8
      description: Code quality, indentation and spacing
      preemerging: The code is hard to read, or is mostly unused and leftover code
      beginning: Indentation and spacing are inconsistent in several places, or leftover code hurts readability
      progressing: One place has inconsistent indentation or spacing, or one unused variable or test line remains
      proficient: Four-space indentation throughout; spaces around operators; no unused variables or imports and no dead code; each part has one job
    - weight: 5
      description: Submitted on time
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is submitted, or the file cannot be opened
      beginning: 'Not in the form the page asks for: loose files, several ZIPs, or a ZIP that only partly opens'
      progressing: 'One ZIP that opens, with one slip: for example the project is nested in an extra folder'
      proficient: One ZIP export of the project folder is submitted once, and it opens and unzips without errors
    - weight: 5
      description: Documentation
      preemerging: There is no README, and the code has no comments
      beginning: The README or comments are thin, restate the code line by line, or leave out how to run the program
      progressing: The README and comments are mostly complete, with one gap, such as one missing README item
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to use the program (including the input it asks for), and explains each function you wrote; each file and function has a comment saying its purpose, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing
      progressing: One required file is missing or will not open
      proficient: 'Every required file is present and opens: the Python program and the README (and the micro:bit snapshot only if you did that extra credit)'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a password or key
      beginning: Several stray items, such as editor settings, a virtual environment, or old versions of the program
      progressing: One or two stray items, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no `__pycache__` or `.venv` folders, no editor or operating-system files (`.DS_Store`, `.vscode`), no earlier ZIP exports inside the ZIP, no old copies, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no order to the code or files
      beginning: The code is out of order, or files are scattered
      progressing: The layout is mostly clear, with one part out of place
      proficient: Input, calculation and output follow in that order, with a comment for each, and the files are grouped logically
    - weight: 4
      description: Naming
      preemerging: Names are defaults such as `untitled.py`, or single letters
      beginning: Several names break the page's names or have no consistent convention
      progressing: One required name is wrong, or one name breaks your own convention
      proficient: 'The variables `wps`, `spw` and `gradeLevel` are named as this page names them, and any other names, including the file name, follow a convention you choose and apply consistently'

tags:
  - math

---

The Flesch-Kincaid Reading Level measures how hard a text is to read. It gives the grade level a reader needs, using this formula:

<span>\\(gradeLevel = 0.39 \times wps + 11.8 \times spw - 15.59\\)</span>

`wps` is the number of words per sentence, and `spw` is the number of syllables per word. In this lab you write a program, in Python or on the micro:bit, that computes this formula.

## What to Do

Plan on about an hour. The steps below are for Python. The micro:bit version is an extra credit option at the end.

### Part 1: Read the Two Inputs

1. Create a new Python file and give it a clear name, such as `fleschkincaid.py`.
2. Ask for `wps` with `input`, and turn the text into a decimal number with `float`, so that a value like `4.5` works:

   ```python
   wps = input("Enter the number of words per sentence:")
   wps = float(wps) # convert from text to a floating point number
   ```

3. Do the same for `spw`, with its own prompt.

### Part 2: Compute the Grade Level

1. Make a variable `gradeLevel` and set it equal to the formula, the same way you set `wps`.
2. Python writes `+` and `-` as you see them, and multiplication as `*`. Otherwise, type the formula as it appears on this page.
3. Print the result with some text, for example `print("The answer is: ", gradeLevel)`. Change the wording to whatever makes sense to you.

### Part 3: Test It by Hand

1. Pick a pair of values for `wps` and `spw`, and calculate `gradeLevel` on paper.
2. Run your program with the same values. Do the two answers match?
3. Try one more pair. For example, `wps` = 10 and `spw` = 1.5 should give about 6.01.

### Part 4: Answer Two Questions in Your README

1. **What inputs would give you a grade level between 4 and 5?** Show the output.
2. **What grade level do you think a typical newspaper targets? Count a few sentences of a news article and try it out! Write down which article you used and what results you obtained.** Show your sentence and syllable counts.

### Extra Credit (10%): Use Real Text

These functions count the words per sentence and syllables per word of a text variable. Paste them into your program. Then change your program to read a few sentences of text from the keyboard and compute the reading level from it.

1. Make a new variable `text` that is set with `input`, so you can type text to measure.
2. Set `wps` equal to `numWordsPerSentence(text)` and `spw` equal to `numSyllablesPerWord(text)`, instead of reading them with `input`.

```python
def numSyllables(s):
  return sum(list(map(lambda x: 1 if x in ["a","i","e","o","u","y","A","E","I","O","U","y"] else 0,s)))

def numWords(s):
  return len(s.split(" "))

def numSentences(s):
  return sum(list(map(lambda x: 1 if x in [".", "!", "?"] else 0,s)))

def numWordsPerSentence(s):
  if numSentences(s) == 0:
    return 0
  else:
    return numWords(s) / numSentences(s)

def numSyllablesPerWord(s):
  if numWords(s) == 0:
    return 0
    
  syllables = 0
  for word in s.split(" "):
    syllables += numSyllables(word)

  return syllables / numWords(s)
```

### Extra Credit (10%): Rewrite It on the micro:bit

Implement the same program in the micro:bit language in [MakeCode](https://makecode.microbit.org/). Enter the values as variables in the `on start` block. Submit both versions.

## What to Turn In

- Submit one ZIP file in Canvas, once, made by exporting your project folder.
- Files in the ZIP: your Python program and the README. Add the micro:bit snapshot only if you did that extra credit. In the micro:bit editor, right-click in your code space and choose **Snapshot** to save a picture of your code.
- This page names no files. Name yours clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Leave out `__pycache__` and `.venv` folders, editor files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
- This is an individual lab. You may talk with your buddy, but your submission must be your own.

In your README:

1. Answer the two bolded questions from Part 4.
2. Write a few paragraphs about what you did and how you did it.
3. Say how to use your program, including what it asks the user to type.
4. If you wrote functions, say what each one does. Imagine handing your program to another student: what would they need to know?

## How It Is Graded

The rubric below lists every item. Proficient is full credit.

## Self-Check

- [ ] My program reads `wps` and `spw` as decimal numbers and prints `gradeLevel` with text.
- [ ] My hand calculation matches my program's output for at least one input.
- [ ] My README answers both bolded questions and shows my counts.
- [ ] My code has comments and uses four-space indentation.
- [ ] My ZIP holds the program and the README, and I submitted it once.
