---
layout: assignment
permalink: /Labs/MicrobitDice
title: "CS170: Programming for the World Around Us - Random Dice Throwing with the micro:bit"


info:
  coursenum: CS170
  points: 100
  goals:
    - To use a random number generator with the micro:bit
  rubric:
    - weight: 12
      description: Button press triggers a roll
      preemerging: No roll happens
      beginning: The program shows a number but not when a button is pressed
      progressing: A roll happens, but only once, or from `on start` instead of a button
      proficient: A button press event (for example `on button A pressed`) generates and shows a new number each time
    - weight: 16
      description: Random number from the class formula in the range 1 to 6
      preemerging: No number is generated
      beginning: Numbers are produced but are not random-like (for example a counter)
      progressing: Numbers are produced but the range is 0 to 5 or 1 to 7
      proficient: The number comes from the pseudo-random formula developed in class, reduced to 1 through 6 with a modulus and an offset
    - weight: 10
      description: Original random variable preserved
      preemerging: No variable is used
      beginning: The original variable is overwritten each press, so the sequence breaks
      progressing: The sequence continues but the original variable is overwritten once
      proficient: The original pseudo-random variable is never overwritten; the die value is a new variable, so the sequence continues
    - weight: 10
      description: Value displayed
      preemerging: Nothing is displayed
      beginning: Another number appears than the one calculated
      progressing: The number appears but flashes too quickly to read
      proficient: The number appears on the LED screen after each press
    - weight: 6
      description: Large initial values
      preemerging: No initial values are set
      beginning: Values are small, so rolls repeat quickly
      progressing: Values are large but only 2 or 3 digits
      proficient: Initial values are large (about 4 digits), as the page suggests
    - weight: 10
      description: Varied results across presses
      preemerging: The program does not give results
      beginning: The same number appears again and again
      progressing: Values vary, but some of 1 through 6 never appear in a handful of presses
      proficient: Repeated presses give different values covering the range 1 to 6
    - weight: 8
      description: Program tidiness and structure
      preemerging: The program is a tangle of disconnected blocks or default names, and cannot be followed
      beginning: Several stray blocks or poorly named variables make the program hard to read
      progressing: One stray block or one unclear or unused variable remains
      proficient: Blocks are grouped by event (on start, on button, forever), each group does one job, there are no stray or disconnected blocks, variables have meaningful names, and no variable is unused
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
      proficient: 'Every required file is present and opens: The micro:bit program (project file or snapshot of the blocks) and the README'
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
      proficient: Blocks are grouped by event, with `on start` setup apart from the button handler; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (including the file name and variables such as `seed` and `die`)'
    
tags:
  - microbit
  - rng
  
---

## What to Do
Write a program to generate a random number between 1 and 6 every time a button is pressed, and display that number on the screen.  You can do this by computing a random number using the formula we [developed in class](../Activities/MicrobitPRNG), but instead of displaying the calculated random number, create a new variable whose value is the remainder of the random number when divided by 6.  This will give you a number between 0 and 5, to which you can add 1 before displaying the value.

Be careful not to modify the original random number variable, so that we don't lose the pseudorandom number sequence!  You can create a new variable and mathematical expression, instead.  I also suggest choosing large values for your initial variable values: 4 digit values should be good.  This will help ensure that you get a relatively uniform sequence of random number values.  If you see the same pattern over and over, try varying these variable values somewhat!

### Extra Credit (10%): Display the dice image
Modify the program to display each dice image on the LED screen!

## What to Turn In
- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the micro:bit program (the project file or a snapshot of your blocks) and the README.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?
