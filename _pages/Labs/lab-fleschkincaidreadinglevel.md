---
layout: assignment
permalink: /Labs/FleschKincaidReadingLevel
title: "CS170: Programming for the World Around Us - Flesch-Kincaid Reading Level"


info:
  coursenum: CS170
  points: 100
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
      beginning: It was run once with no check against a hand calculation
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
      preemerging: The code is not consistently indented, is hard to read, or is mostly unused and leftover code
      beginning: Indentation and spacing are inconsistent in several places, or unused and leftover code hurts readability
      progressing: One place has inconsistent indentation or spacing, or one unused variable or leftover test line remains
      proficient: Code is indented with four spaces throughout, with spacing around operators and blank lines between functions; no unused variables or imports and no dead code; the logic is organized so each part has one job
    - weight: 5
      description: Submitted on time
      preemerging: Final work arrives 5 or more days late (the deliverable closes 10 days after its due date), or is never submitted
      beginning: Final work arrives 2 to 4 days late
      progressing: Final work arrives 1 day late (10% late penalty tier)
      proficient: Final work is submitted on or before the due date and time
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is submitted, or the file cannot be opened
      beginning: 'The submission is not in the form the page asks for: loose files instead of one ZIP, several ZIPs or copies, or a ZIP that is damaged or only partly opens'
      progressing: 'The ZIP is submitted once and opens, with one minor slip: for example the project is nested in an extra folder, or one link or path in the README is wrong'
      proficient: One ZIP export of the project folder is submitted once, it opens and unzips without errors, and the unzipped folder runs or opens on another computer
    - weight: 5
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python program and the README (and the micro:bit snapshot only if you did that extra credit)'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or earlier ZIP exports nested inside the ZIP, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: Input, calculation and output follow in that order, with a comment for each; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The variables `wps`, `spw` and `gradeLevel` are used as the page names them, and any other names follow a reasonable convention of your choosing, applied consistently (including the file name)'
    
tags:
  - math
  
---

The Flesch-Kincaid Reading Level is a measurement of the writing level of text.  It calculates the recommended grade level for the reader of the text using the following formula:

<span>\\(gradeLevel = 0.39 \times wps + 11.8 \times spw - 15.59\\)</span>

Where `wps` is the number of words per sentence, and `spw` is the number of syllables per word in the text.  In this lab, you will write a program either in Python or using the micro:bit to implement this formula.

## What to Do
Write a program to input the `wps` and `spw` variables and implement the formula using Python.  

### If you are Using Python
In python, you can input a floating point value (a decimal value like `4.5`) like this:

```python
wps = input("Enter the number of words per sentence:") 
wps = float(wps) # convert from text to a floating point number
```

Calculate the Flesch-Kincaid reading level and display it as output.  To do this, you can first calculate a variable `gradeLevel` (just like the `wps` variable above), and set it equal to the formula given above.  The `+` and `-` operators exist in Python, and multiplication is performed using the `*` character.  Otherwise, you can enter this formula just as you see it on this page!

You can print the variable and some descriptive text by typing `print("The answer is: ", gradeLevel)`.  Feel free to revise this to something that makes sense to you! 

#### Questions to Answer in your README

1. **What inputs would give you a grade level between 4 and 5?**

2. **What grade level do you think a typical newspaper targets?  Count a few sentences of a news article and try it out!  Write down which article you used and what results you obtained.**

### Extra Credit (10%): Calling the Program with Real Text
These functions will count the number of words per sentence and syllables per word of a text variable.  Paste these into your python program and modify your program to input a few sentences of text from the keyboard to compute the reading level.  Specifically, you can compute the `wps` and `spw` values by setting them equal to `numWordsPerSentence(text)` and `numSyllablesPerWord(text)`, respectively (instead of setting them to `input` commands which obtain the values from the keyboard!).  You can create and set a new variable `text` equal to an input that allows you to type some text of your own to measure.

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

### Extra Credit (10%): Re-Write this Program Using micro:bit
For extra credit, implement your program using the micro:bit language!  With the micro:bit, you can enter the values as variables in the `on start` block.  Be sure to submit both versions.

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the Python program (for example `fleschkincaid.py`) and the README (the micro:bit snapshot only if you did that extra credit).
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  Using micro:bit, you can right-click in your code space, and choose the **Snapshot** menu to save a screenshot of your code to ZIP and submit.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?
