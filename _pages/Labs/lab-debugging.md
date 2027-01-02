---
layout: assignment
permalink: /Labs/Debugging
title: "CS170: Programming for the World Around Us - Debugging"


info:
  coursenum: CS170
  purpose: "Every programmer writes bugs. In this lab you learn to find them by pausing a program and watching its variables change, instead of guessing."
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
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a convention you choose and apply consistently (including the file names)'
    
tags:
  - debugging
  
---

## What to Do

A bug is a mistake in a program. Debugging is finding it. Today we find two bugs by pausing a program and watching its variables change, instead of guessing.

### Part 1: Use the Debugger

1. Enter this program into a new project:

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

2. Run it. Enter a 4 credit A (`4`, `4`) and a 4 credit B (`4`, `3`), then `-1` for both to finish. The GPA should be 3.5. It is not, so there is a bug.
3. Set a breakpoint: in the code margin, click to the left of line 19.
4. Open the debugger. Click `Run and Debug` on the left (or press Control-Shift-G), then click `Run and Debug` again to begin.
5. Enter the same inputs. The program pauses at your breakpoint.
6. Find the `Watch` tab on the left. Right-click in it, choose `Add Expression`, and type `totalcredits`. Do the same for `gradepoints`. You now see each value as the program runs.
7. Compare. **How would you use `totalcredits` and `gradepoints` to compute a GPA of 3.5? How does that differ from the code on line 19?** Answer both in your README.
8. Fix the program, run it again and check that it prints 3.5. Mark the line you changed with a comment.

### Part 2: Step Through a Program

1. In a new file, enter this program. It has two bugs:

   ```python
   temperature = input("Enter the temperature in degrees Farenheit:")
   temperature = float(temperature)

   if temperature >= 72:
       print("Turn on the heat!")

   if temperature <= 72:
       print("Turn on the air conditioning!")
   ```

2. Set a breakpoint at line 4, start the debugger, and add a watch for `temperature`.
3. Enter a temperature like 75. Before you go on, predict: what should the program print?
4. Find the toolbar of six icon buttons at the top. The second is `step over`, an arrow jumping over a dot. Click it to run the next line.
5. The temperature is above 72, so we enter the body of the first `if`. What happens next is incorrect! Fix this bug so the output is correct at 75. In your README, say what you saw at each step.
6. Run the program again and enter 72. We need neither the heat nor the air conditioner at 72, but step through and watch both print statements run. Fix this bug too, so that neither message prints at exactly 72.

### Bug Hunt

On the class activities discussion board, post at least two bugs you found in your own code. For each, say:

- whether it was a syntax error (a typo that stopped the program from running) or a logic error (it ran but did something unexpected)
- the error message you got
- what the problem was
- how you fixed it

The first student to report a unique bug earns 3 points of extra credit on this lab, up to 15 extra points in total.

### Did You Know?

The first computer "bug" is attributed to Grace Hopper, when an actual bug was found in the circuitry of a system, causing the program being executed to fail. Here is a picture from their engineering journal.

<a title="Courtesy of the Naval Surface Warfare Center, Dahlgren, VA., 1988., Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:First_Computer_Bug,_1945.jpg"><img width="512" alt="First Computer Bug, 1945" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/First_Computer_Bug%2C_1945.jpg"></a>

The most copied StackOverflow code snippet (as of 2018) [contained a bug that was only fixed 9 years later](https://www.zdnet.com/article/the-most-copied-stackoverflow-java-code-snippet-contains-a-bug/).

## What to Turn In

1. Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file. A ZIP of the wrong folder, several ZIPs or loose files costs points.
2. Put these files in the ZIP: the fixed GPA program (for example `gpa.py`), the fixed temperature program (for example `temperature.py`) and the README.
3. Choose clear file names and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
4. Leave out `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
5. Write the README before you export. Answer the bolded question, say in a few paragraphs what you did and what you saw in the debugger, and say how to run each program, including what it asks the user to type.

This is an individual lab. You may talk with your buddy, but your submission must be your own.

## Self-Check

- [ ] The GPA program prints 3.5 for a 4 credit A and a 4 credit B, and a comment marks the line I changed.
- [ ] The temperature program prints the right message at 75, and prints neither message at exactly 72.
- [ ] My README says where I set the breakpoint, what the `Watch` panel showed, and answers the bolded question.
- [ ] I posted at least two bugs on the discussion board, each with its error message and fix.
- [ ] Every file has a comment or docstring, and the code is indented with four spaces.
- [ ] My ZIP opens, holds only the files above, and I submitted it once.
