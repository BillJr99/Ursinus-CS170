---
layout: assignment
permalink: /Assignments/ComputerArt
title: "CS170: Programming for the World Around Us - Computer Art Generator"


info:
  coursenum: CS170
  points: 100
  goals:
    - To use iteration to generate pixel colors
    - To use a random number generator to draw random pixels
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan yet
        two: 'A plan with gaps: some steps, but not how you will test them'
        three: 'A clear plan in the README: the steps, the data you need, and how you will check it works'
      - description: Working start
        one: No window or pixel loop runs yet
        two: A window opens, or some pixels are drawn, but not the whole window
        three: A window opens and nested loops draw random colored pixels over at least part of it
      - description: Questions for feedback
        one: No questions or notes
        two: A question or blocker is described, but not what you tried
        three: Specific questions about what is hard, with what you already tried
      - description: Submitted on time
        one: The draft is 3 or more days late, or never submitted
        two: The draft is 1 to 2 days late
        three: The draft is submitted by its due date
      - description: Documentation
        one: There is no README or notes, and the code has no comments
        two: Some notes or comments exist, but they leave out how to run the draft or what is still unfinished
        three: A README or notes say what works, what does not work yet and how to run the draft, and each section written so far has comments
      - description: Files and organization
        one: The draft is not on GitHub, or the repository is missing files or cluttered
        two: The draft is pushed, but one expected file is missing or one stray item (such as `__pycache__` or an old copy) is present
        three: The draft is pushed to the GitHub Classroom repository with the files written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names ignore the names the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
  rubric:
    - weight: 6
      description: Window and library setup
      preemerging: The program fails at import or never creates a window
      beginning: The program imports `ezgraphics` but the window does not appear without an edit
      progressing: The window opens, but its size is not stored in variables, or it has no title, or it closes right away
      proficient: '`ezgraphics` is installed and imported, a window of a chosen width and height (for example 640 by 480) is created with a title, and the program ends with `win.wait()` so the window stays open'
    - weight: 10
      description: Nested loops cover every pixel
      preemerging: No loops are used to fill the window
      beginning: Only one loop is used, or the loops fill only part of the window
      progressing: The loops fill most of the window but miss an edge (for example one row or column) or run over a wrong range
      proficient: Nested loops run over every column from 0 to the width and every row from 0 to the height, so the whole window is filled and no band or corner is left blank
    - weight: 8
      description: Random color for each pixel
      preemerging: Pixels are not colored randomly, or are not drawn
      beginning: The colors are fixed or repeat in a pattern instead of coming from the random number generator
      progressing: Colors are random, but all three channels share one random value (so the pixels are gray) or the range is off by one
      proficient: Each pixel's fill is built from three separate `random.randint(0, 255)` values for red, green and blue, drawn with a 1 by 1 rectangle
    - weight: 10
      description: Computer art composition
      preemerging: There is no artwork section
      beginning: The artwork is a few shapes with no apparent design
      progressing: The artwork draws only rectangles, or the colors look unplanned, but it is clearly more than the pixel exercise
      proficient: The artwork section draws an original composition that uses more than one kind of shape (such as lines, ovals or polygons) from the EzGraphics library, with deliberate color choices
    - weight: 8
      description: Loops and functions in the artwork
      preemerging: There is no use of loops or functions in the artwork
      beginning: The artwork is almost entirely copy-pasted drawing calls
      progressing: Loops or functions are used, but a repeated block of drawing code is still copied several times
      proficient: The artwork uses loops and/or your own functions (for example a function that draws a house) rather than one long list of copy-pasted drawing calls, and a function is reused at least twice
    - weight: 6
      description: 'README: color combinations question'
      preemerging: The question is not answered
      beginning: The README attempts the question but the number or reasoning is wrong
      progressing: The README gives the right idea (multiply the channel counts) with an arithmetic slip, or the number without the reasoning
      proficient: The README answers the bolded question with 256 x 256 x 256 = 16,777,216 colors and shows the reasoning (three channels, 256 values each)
    - weight: 6
      description: 'README: Mystify question and artwork description'
      preemerging: Neither is addressed in the README
      beginning: The README mentions Mystify or the artwork only in a sentence with no explanation
      progressing: The README answers the Mystify question or describes the artwork, but not both fully
      proficient: The README answers how the Mystify screen saver works (moving lines whose endpoints bounce, with old lines erased or faded) and describes the artwork and how to run it
    - weight: 8
      description: Code quality, indentation and spacing
      preemerging: Pylint was not run and the code is not consistently indented, is hard to read, or is full of unused and dead code
      beginning: Many pylint warnings remain, or indentation and spacing are inconsistent in several places and hurt readability
      progressing: A few pylint warnings remain (for example an unused variable or a long line), or one place has inconsistent indentation or spacing
      proficient: Pylint reports no significant warnings (or any left are explained in a comment); code is indented with four spaces throughout, with spacing around operators and blank lines between functions; no unused variables, unused imports or dead code
    - weight: 5
      description: Submitted on time
      preemerging: Final work arrives 5 or more days late (the deliverable closes 10 days after its due date), or is never submitted
      beginning: Final work arrives 2 to 4 days late
      progressing: Final work arrives 1 day late (10% late penalty tier)
      proficient: Final work is submitted on or before the due date and time
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is pushed, the repository is empty, or its address does not open
      beginning: 'The work is on GitHub but not as directed: the repository was not created from the Classroom link, work is split across more than one repository, or the final version exists only on the computer'
      progressing: 'The final work is pushed and visible, with one minor slip: for example a last change was committed but not pushed until after the check, or a link in the README is broken'
      proficient: The repository was created from the GitHub Classroom link, the final work is pushed, it is visible on github.com in a browser, and there is exactly one submission (no duplicate repositories or forks)
    - weight: 5
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each program, and explains each function you wrote; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python program(s) and `README.md` (and any images or notes you refer to in the README); `ezgraphics` is installed, not copied in'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or large downloaded data, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: The program is split into a pixel section and an artwork section, each introduced by a comment, with helper functions defined before they are used; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (for example variables like `width` and `red`, and functions like `draw_house`); commit messages describe each change'
    - weight: 10
      description: Use of first-draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - graphics
  
---

## Purpose

Every image you see on a screen - every photo, video game, and movie effect - is built from tiny colored dots called pixels.  In this assignment, you will become a digital artist: you'll use loops and a random number generator to paint pixels and shapes on the screen, and discover how a few lines of code can produce artwork (and even animation) that would be impractical to draw by hand.  Along the way, you'll practice the core programming skill of iteration - doing something thousands of times with just a few lines of code.

Computer graphics are drawn by creating pixels of various colors and displaying them on a screen.  A pixel (short for "picture element") is the smallest unit of drawing size on the screen - one of the many "dots" that make up the screen.  You can use one of several libraries in Python to draw on the screen, and here is an example that uses one of them:

<!-- run: id=cs170-asmt-computerart-1 viz=plain -->
```python
import ezgraphics 

width = 640
height = 480

win = ezgraphics.GraphicsWindow(width, height)
win.setTitle("My First Drawing")

canvas = win.canvas()

canvas.setFill(255, 0, 0) # red, green, blue; each from 0-255
canvas.drawRectangle(40, 40, 100, 200) # top, left, width, height

canvas.setFill(255, 255, 255)
canvas.setOutline(0, 255, 0)
canvas.drawRectangle(200, 200, 150, 50) # top, left, width, height

win.wait()
``` 
[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-asmt-computerart-1) <!-- code-viz link -->

### Installing the EZGraphics Library
You can install the EzGraphics library in your shell by typing this command:

```
python3 -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

On Mac, you can run these commands if the above command does not work:

```
brew install python-tk
python3 -m venv .venv
source .venv/bin/activate
./.venv/bin/activate .venv
./.venv/bin/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

On Chromebook or other machines, the last command might look slightly different, like one of the following:

```
activate/Scripts/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
.venv/bin/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

## What to Do

### Getting Started with GitHub

Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

### Drawing Random Pixels

Begin by defining a window width and height.  a 4:3 ratio is common, so a width of 640 and a height of 480, or a width of 800 and a height of 600, are typical window sizes.  You can choose anything you like!

Create a window of that size, and write a loop that iterates from 0 to the width, and from 0 to the height.  This allows us to draw each pixel on the window, one by one.

Each pixel is defined by its color.  In the RGB color standard, colors are defined by a mixture of red, green, and blue (R, G, and B) light, each with a level of 0 through 255. ***How many possibly color combinations are there?***  Use a random number generator to pick three numbers between 0 and 255 (an example on how to do this is given below), and use those to create a colored pixel on the screen.  You can use a rectangle whose width and height are 1 to do this.

```python
import random

x = random.randint(1, 10)
```

### Computer Art

Now, explore the [EzGraphics library](http://www.ezgraphics.org/UserGuide/UserGuide).  It provides other operations besides `drawRectangle` that you can use.  Try drawing lines and other shapes.  You can create functions to create complex images (for example, a house, or a person).  Consider [complementary colors](https://en.wikipedia.org/wiki/Complementary_colors) to help inform your choices, and draw some shapes on the screen.  You can use randomness to do this.  See if you can guess the RGB values for your favorite colors, or use [this tool](https://www.rapidtables.com/web/color/RGB_Color.html) to look some up.

#### Extra Credit (10%): Animations

You can even use the `win.pause(1000)` function to insert a delay in between drawing your shapes, and create an animation effect.  Unlike `time.sleep()`, which uses seconds, `win.pause()` uses milliseconds, so 1000 equals one second here.  That's because when animating, your pauses are very short, in the millisecond scale.

This [Starfield Simulation](https://www.youtube.com/watch?v=hIFu3Lzsvvk) can work by drawing a black rectangle on the whole window, then drawing white pixels on the screen, pausing, replacing those with black rectangles again, and drawing white rectangles a few pixels away, all using a loop.  **How do you think the [Mystify](https://www.youtube.com/watch?v=yE3BTTtPKB4) screen saver worked?**

You get to be totally creative here - use a loop to come up with the most interesting computer generated artwork or animation that you can!  

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: your Python program(s) and `README.md` (and any images or notes your README refers to). `ezgraphics` is installed on your computer, not copied into the repository.
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (your Python files and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] My program runs from top to bottom without errors when I run it fresh (after installing `ezgraphics`).
- [ ] My nested loops fill the entire window - every row and column from 0 to the width and height - with randomly colored pixels.
- [ ] Each pixel's color uses three random values between 0 and 255 for red, green, and blue.
- [ ] My artwork section draws an original composition using loops and/or functions rather than one long copy-pasted list of drawing calls.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] Every function I wrote has a comment or docstring explaining its purpose, inputs, and output.
- [ ] My `README.md` answers both bolded questions (the number of possible color combinations, and how Mystify worked) and describes my artwork.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.
