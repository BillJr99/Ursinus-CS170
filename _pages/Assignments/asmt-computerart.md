---
layout: assignment
permalink: /Assignments/ComputerArt
title: "CS170: Programming for the World Around Us - Computer Art Generator"


info:
  coursenum: CS170
  purpose: "Every photo, game and movie effect is built from tiny colored dots called pixels. In this assignment you use loops and a random number generator to paint pixels and shapes, and see how a few lines of code can make art that would be impractical to draw by hand. Along the way you practice iteration: doing something thousands of times with a few lines of code."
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
        one: Submitted two or more days late, or not at all.
        two: Submitted up to one day late.
        three: Submitted on or before the due date and time.
      - description: Documentation
        one: There is no README or notes, and the code has no comments
        two: Some notes or comments exist, but they leave out how to run the draft or what is still unfinished
        three: A README or notes say what works, what does not work yet and how to run the draft, and each section written so far has comments
      - description: Files and organization
        one: The draft is not on GitHub, or the repository is missing files or cluttered
        two: The draft is pushed, but one expected file is missing or one stray item (such as `__pycache__` or an old copy) is present
        three: The draft is pushed to the GitHub Classroom repository with the files written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names do not match what the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your own convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a convention you choose and apply consistently; commit messages describe each change'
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
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a convention you choose and apply consistently (for example variables like `width` and `red`, and functions like `draw_house`); commit messages describe each change'
    - weight: 10
      description: Use of first draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - graphics

---

Every image on a screen is made of pixels. A pixel (short for "picture element") is the smallest dot you can draw. Let's use the EzGraphics library to draw a few of them. Read this example, then predict what window it opens before you run it.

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

## What to Do

1. Accept the GitHub Classroom link and clone your repository. Your instructor gives the link for this term with the assignment. Commit often with clear messages, and push before the deadline. Your latest pushed commit is graded. If Git is new to you, see [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module). Pylint informs your Code Quality score: see [Code Quality and Linting](../Modules/Pylint/Module).
2. Install EzGraphics (below), paste in the example above, and run it.
3. Draw random pixels (next section).
4. Make your own artwork (section after that).
5. Write your README, then commit and push.

### Installing EzGraphics

Type this in your shell:

```
python3 -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

On a Mac, if that fails, run these commands:

```
brew install python-tk
python3 -m venv .venv
source .venv/bin/activate
./.venv/bin/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

On a Chromebook or other machine, the last command may look like one of these:

```
activate/Scripts/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
.venv/bin/python -m pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

### Drawing Random Pixels

Start with a comment that says this is the pixel section. Then:

1. Choose a width and height and store them in variables. A 4:3 shape such as 640 by 480 or 800 by 600 is common, but the size is yours.
2. Create the window.
3. Write a loop from 0 to the width, with a loop inside it from 0 to the height. Together they visit every pixel, one at a time.
4. Pick a random color for each pixel. A color is a mix of red, green and blue light, each from 0 to 255. **How many possible color combinations are there?** Draw three separate random numbers, one per channel. If you reuse one number for all three, every pixel comes out gray.
5. Draw the pixel as a rectangle that is 1 wide and 1 tall.

Here is how to get a random whole number:

```python
import random

x = random.randint(1, 10)
```

Before you run it, predict: what will the window look like when every pixel has a random color? Then run it and compare.

### Making Computer Art

Start with a comment that says this is the artwork section. Then explore the [EzGraphics library](http://www.ezgraphics.org/UserGuide/UserGuide). It can draw more than rectangles, so try lines and other shapes.

- Use at least two kinds of shape, and choose your colors on purpose. [Complementary colors](https://en.wikipedia.org/wiki/Complementary_colors) are a good place to start, and [this tool](https://www.rapidtables.com/web/color/RGB_Color.html) looks up RGB values.
- Use loops or your own functions, not a long list of copied drawing calls. For example, write a function that draws a house, then call it more than once.
- Define each function before you use it.
- You may use randomness.

### Extra Credit (10%): Animation

Call `win.pause(1000)` to wait between drawings. It counts milliseconds, so 1000 is one second. (`time.sleep()` counts seconds.) A [starfield simulation](https://www.youtube.com/watch?v=hIFu3Lzsvvk) draws a black rectangle over the window, draws white pixels, pauses, covers them with black, and draws white pixels a few pixels away, all in a loop. **How do you think the [Mystify](https://www.youtube.com/watch?v=yE3BTTtPKB4) screen saver worked?** Then make the most interesting art or animation you can.

## What to Turn In

- Push your work to the GitHub Classroom repository for this assignment. There is no ZIP file. If Canvas posts a link, you may also paste your repository URL there.
- Files: your Python program(s) and `README.md`, plus any images or notes the README mentions. Install `ezgraphics` on your computer; do not copy it into the repository.
- Names: use the names this page gives. Where it gives none, name files clearly and keep one convention throughout.
- Leave out build output, `__pycache__`, `.venv`, editor or system files (`.DS_Store`, `.vscode`), old copies, and passwords or keys. A `.gitignore` file keeps them out.
- This is an individual assignment.

Your README answers the bolded questions on this page, describes your artwork, and tells another student how to run your program. It also says what each function you wrote does and what a caller needs to know to use it.

The extra credit is optional.

## Self-Check

- [ ] My program runs from top to bottom on a fresh run, after installing `ezgraphics`.
- [ ] Nested loops fill the whole window with random pixels, using three separate random values from 0 to 255.
- [ ] My artwork uses loops and/or functions, and at least two kinds of shape.
- [ ] I ran pylint and fixed the warnings.
- [ ] Every function has a comment or docstring with its purpose, inputs and output.
- [ ] My `README.md` answers both bolded questions and describes my artwork.
- [ ] I committed AND pushed, and I can see my final version on github.com.
