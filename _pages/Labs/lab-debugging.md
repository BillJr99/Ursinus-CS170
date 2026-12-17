---
layout: assignment
permalink: /Labs/Debugging
title: "CS170: Programming for the World Around Us - Debugging"


info:
  coursenum: CS170
  points: 100
  goals:
    - To debug a Python program and to fix errors
  rubric:
    - weight: 6
      description: Part 1 program entered
      preemerging: No program is entered
      beginning: Only part of the program is entered
      progressing: The program is entered with a typo that you corrected
      proficient: The GPA program from the page is entered in a new project and runs
    - weight: 12
      description: Debugger use explained
      preemerging: The debugger is not described
      beginning: The README says only that a breakpoint was used
      progressing: The README mentions the debugger, but is vague about the watch values
      proficient: The README says where you set the breakpoint (line 19), what the `Watch` panel showed for `totalcredits` and `gradepoints`, and answers how these produce a GPA of 3.5
    - weight: 14
      description: Part 1 bug fixed
      preemerging: The bug is not fixed
      beginning: A fix is attempted, but the result is still wrong
      progressing: The program is fixed for that case but still wrong for another
      proficient: The fixed program reports 3.5 for a 4 credit A and a 4 credit B, and the README says which line changed
    - weight: 8
      description: Part 2 stepping through
      preemerging: Stepping is not described
      beginning: Stepping is mentioned in one sentence
      progressing: Stepping is described, but not what the watch showed
      proficient: A breakpoint is set at line 4, a watch for `temperature` is added, and the README says what you saw when stepping over each line at 75
    - weight: 10
      description: Part 2 first bug fixed
      preemerging: The bug is not fixed
      beginning: A change is made but the output is still wrong
      progressing: The bug is partly fixed
      proficient: The wrong output for 75 degrees is fixed and the program prints the correct message
    - weight: 10
      description: Part 2 second bug fixed
      preemerging: The bug is not fixed
      beginning: A change is made that breaks other temperatures
      progressing: At 72 degrees one message still prints
      proficient: At exactly 72 degrees neither the heat nor the air conditioner message prints
    - weight: 4
      description: Bug hunt posts
      preemerging: Nothing is posted
      beginning: One bug is posted
      progressing: Two bugs are posted but one lacks the message or the fix
      proficient: At least two bugs are posted on the discussion board, each saying syntax or logic error, the error message, the problem and the fix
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including what you saw in the debugger); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The fixed GPA program, the fixed temperature program, and the README'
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
      proficient: Part 1 and Part 2 are separate files with the fixes marked by comments; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (including the file names)'
    
tags:
  - debugging
  
---

## What to Do

### Part 1: Using the Debugger
Enter the following program into a new project:

```python
totalcredits = 0
gradepoints = 0

done = False
while not done:
    credits = input("Enter the number of credits (4 or 3, etc., or -1 when done):")
    credits = float(credits)
    grade = input("Enter the grade you received, where an A is worth 4, B+ is worth 3.67, B- is worth 3.33, B is worth 3, and so on, or -1 when done:")
    grade = float(grade)

    if credits > -1 and grade > -1:
        totalcredits += credits
        gradepoints += grade * credits

    # no more grades
    if credits == -1 or grade == -1:
        done = True

gpa = totalcredits / gradepoints

print("Your GPA is {0:.2f}".format(gpa))
```

This program contains an error.  Run it and enter some grades (for example, a 4 credit A and a 4 credit B should result in a GPA of 3.5).  Notice that this is not the answer!

In the code margin, click to the left of line 19 to set a breakpoint there.  On the left side, click `Run and Debug` or press Control-Shift-G to bring up the debugger.  Click `Run and Debug` to begin.  Enter your inputs and notice that the program pauses at your breakpont.  

On the left, you'll see a tab pane called `Watch`.  Right-click in this space and click `Add Expression`.  Type in the name of your variable `totalcredits` that you wish to observe, and you should see its current value.  Do the same for the `gradepoints` variable.  How would you use these two variables to compute your GPA of 3.5?  How does this differ from the code on line 19?  Go ahead and fix the program, and re-run it to verify that it works!

### Part 2: Stepping through a Program
Now, enter this program:

```python
temperature = input("Enter the temperature in degrees Farenheit:")
temperature = float(temperature)

if temperature >= 72:
    print("Turn on the heat!")

if temperature <= 72:
    print("Turn on the air conditioning!")
```

There are two bugs in this program.  Set the breakpoint at Line 4 and start the debugger to break there.  Add a watch for the `temperature` variable.  Enter a temperature like 75.  What should happen?

At the top you'll see a toolbar of 6 icon buttons.  The second one is labeled `step over` and is shaped like an arrow jumping over a dot.  Click on this to execute the next line of the program.  The temperature is above 72, so we enter the body of the `if` statement.  What happens next is incorrect!  Fix this bug in the program so that the output is correct.

Now, re-run the program and enter 72 as the temperature.  We don't need the heat or the air conditioner at this temperature, but use the step buttons to see that both print statements execute.  Fix this bug as well.

### Bug Hunt

On the class activities discussion board, post at least two bugs that you've found in your own code.  Let us know whether it was a syntax error (a typo that prevented your program from running) or a logic error (a program that ran but did something you didn't expect).  Let us know the error message you received, what the problem was, and how you fixed it.  Each student that is the first to discover and report a unique bug will receive 3 points of extra credit on this lab, and up to 15 extra points total!

## Trivia

The first computer "bug" is attributed to Grace Hopper, when an actual bug was found in the circuitry of a system, causing the program being executed to fail!  Here's a picture from their engineering journal.

<a title="Courtesy of the Naval Surface Warfare Center, Dahlgren, VA., 1988., Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:First_Computer_Bug,_1945.jpg"><img width="512" alt="First Computer Bug, 1945" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/First_Computer_Bug%2C_1945.jpg"></a>

Did you know that the most copied StackOverflow code snippet (as of 2018) [contained a bug that was only fixed 9 years later](https://www.zdnet.com/article/the-most-copied-stackoverflow-java-code-snippet-contains-a-bug/)?

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the fixed GPA program (for example `gpa.py`), the fixed temperature program (for example `temperature.py`), and the README.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?