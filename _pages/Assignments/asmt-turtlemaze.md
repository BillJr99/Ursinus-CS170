---
layout: assignment
permalink: /Assignments/TurtleMaze
title: "CS170: Programming for the World Around Us - Turtle Maze"


info:
  coursenum: CS170
  points: 100
  goals:
    - To issue instructions using the Python language to move an object on screen to the goal
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan for maze 1 yet
        two: Some steps for maze 1 are written, but not how you will test them
        three: The README lists the steps for maze 1 (forward, left, right) and how you will check them against the maze
      - description: Working start
        one: No maze program runs yet
        two: A maze 1 program runs but the turtle does not reach the exit
        three: A maze 1 program runs, loads `maze1.png`, and moves the turtle along part or all of the path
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
        three: The draft is pushed to the GitHub Classroom repository with the program and image written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names ignore the names the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
  rubric:
    - weight: 8
      description: Planning question answered in the README
      preemerging: The planning question is not answered in the README
      beginning: The README names the idea of a plan but does not list the steps
      progressing: The README lists the steps for maze 1, but they are incomplete or lack distances and angles, or the partner comparison is not mentioned
      proficient: The README writes down the steps the turtle needs (forward, left, right with distances and angles) to get from the top arrow to the bottom arrow of maze 1, and says how the plan was compared with a partner and revised
    - weight: 10
      description: Maze 1 solution
      preemerging: The maze 1 program does not run, or the turtle makes no meaningful progress
      beginning: The turtle moves into maze 1 but leaves the path (a wrong angle or distance) and does not reach the exit
      progressing: The turtle reaches the exit of maze 1 but clips a wall corner, or the start position needed a small fix
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 1 without crossing any wall, using forward, left and right
    - weight: 9
      description: Maze 2 solution
      preemerging: There is no maze 2 program, or it does not run
      beginning: The maze 2 program runs but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit of maze 2 with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 2 without crossing any wall, in its own Python file that loads `maze2.png`
    - weight: 9
      description: Maze 3 solution
      preemerging: There is no maze 3 program, or it does not run
      beginning: The maze 3 program runs but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit of maze 3 with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 3 without crossing any wall, in its own Python file that loads `maze3.png`
    - weight: 9
      description: Maze 4 solution
      preemerging: There is no maze 4 program, or it does not run
      beginning: The maze 4 program runs but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit of maze 4 with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 4 without crossing any wall, in its own Python file that loads `maze4.png`
    - weight: 9
      description: Starting position and image loading
      preemerging: The programs do not load a maze image, so no maze appears
      beginning: Several programs load the wrong image or begin outside the entrance
      progressing: Images load correctly, but one maze's `turtle.goto` start was not adjusted, so the turtle begins outside the entrance
      proficient: Each program loads its matching maze image with `turtle.bgpic`, and `turtle.goto` is adjusted on every maze where the turtle did not begin at the entrance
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
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each of the four maze programs, and names the image file each program needs; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: Python files for mazes 1 to 4, the four maze images (`maze1.png` to `maze4.png`), and `README.md` (a self-made maze and its solution only if you did the extra credit)'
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
      proficient: Each maze has its own Python file next to its image in the repository root, and the README comes first in the listing of what to run; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The images are `maze1.png` through `maze4.png`, no file is named `turtle.py` (that would shadow the library), and any other names follow a reasonable convention of your choosing, applied consistently (including the program file names); commit messages describe each change'
    - weight: 10
      description: Use of first-draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  
---

In this icebreaker assignment, you will use the Python [turtle](https://docs.python.org/3/library/turtle.html) software package to control an object on the screen.  This object is called a "sprite," which is a 2D graphic that you can move around on a screen as in a video game.  In this case, the sprite is a picture of a turtle, and you will write instructions in Python to navigate that turtle through a maze.

The turtle has a number of operations that it can perform, and we will use a few of them in this assignment:

- `turtle.forward(100)` - move the turtle forward by a certain number of dots (called "pixels") on the screen.  In this case, it will move 100 pixels straight ahead in the direction the turtle is facing.
- `turtle.right(90)` - turn the turtle to the right by a certain number of degrees.  In this case, the turtle will rotate 90 degrees and face right from where it was facing before.
- `turtle.left(90)` - the opposite of `turtle.right`

For example, to turn my turtle in a square with right-hand turns, I would write the following code:

```python
# Let's walk in a square!
turtle.forward(100) # move to the right on the screen
turtle.right(90)    # turn to face downard
turtle.forward(100) # move forward down the screen
turtle.right(90)    # turn right to face left
turtle.forward(100) # move forward on the screen (to the left)
turtle.right(90)    # turn right to face up
turtle.forward(100) # move forward up the screen, to the original spot
```

Notice the `#` character on each line: this is called a **comment**, and we can annotate our code to tell the reader what's going on.  This won't be seen as code by the computer, so we can write anything we want on a line following the `#` character.

## What to Do

### Getting Started with GitHub

We will use GitHub to manage and submit our work in this course.  Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

### Create a New Project
First, create a new project.  Create a new Python text file, and name it `turtlemaze.py`.  **Do NOT name it `turtle.py` since we are using a library called turtle!**

### Download the Maze Image
On the [https://www.pythonclassroom.com/turtle-graphics/turtle-maze](https://www.pythonclassroom.com/turtle-graphics/turtle-maze) website, download the **Problem 1** maze and save it into your new project folder.  The maze can be downloaded from [here](../images/asmt-turtlemaze/maze1.png).  

### Planning Your Solution
**Write down and describe the steps you think your turtle would need to make to move from the arrow at the top of the maze to the arrow at the bottom of the maze, without going through any walls.** You can use the `forward`, `right`, and `left` steps to do this.  Don't worry if you don't get it right - we'll write a program to try out our steps and revise them later!  Compare your steps with a partner, and discuss until you agree.

### Implement the Solution in Code!
Individually, write the code representing each step as a Python program.  The template code to load the maze is given on the [https://www.pythonclassroom.com/turtle-graphics/turtle-maze](https://www.pythonclassroom.com/turtle-graphics/turtle-maze) website.  This code loads the maze image onto the screen and puts the turtle in the right place for you to start moving around.  You will paste this code into your program, and add your steps in under the line that says `# write your code below`.  For reference, here is a copy of that code:

```python
# From https://www.pythonclassroom.com/turtle-graphics/turtle-maze
import turtle
turtle.showturtle()
turtle.shape("turtle")
# load the appropriate image
turtle.bgpic('maze1.png')
turtle.penup()
# bring the turtle to the starting point
turtle.goto(-70, 210)
turtle.pendown()
turtle.pencolor("red")
# write your code below



# press enter in the Terminal to exit the program
input()
```  

### Testing Your Program
Run your program.  Did it work?  Compare your result with your partner, and decide on any changes you need to make as a pair.  Then, implement those changes together on one of your projects until you get it right.  Once you do, go ahead and make the revisions on the other partner's program.

### Complete the Remaining Mazes
Create a new Python file in the same project, and repeat the process with the mazes in problems 2, 3, and 4.  Save the maze image as `maze2.png`, `maze3.png`, and `maze4.png`, and update your code to open this file instead of `maze1.png`.  Here are links to [maze2](../images/asmt-turtlemaze/maze2.png), [maze3](../images/asmt-turtlemaze/maze3.png), and [maze4](../images/asmt-turtlemaze/maze4.png).  **If your turtle is not at the beginning of the maze when you first run the program, you can update the line that says `turtle.goto(-70, 210)` to move it to the proper place!**

### Extra Credit (10%): Generating Your Own Maze

In a paint program on your computer, generate your own maze.  Exchange it with a partner, and try to solve it in a separate Python file.  Submit your maze and the solution!

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: the Python files for mazes 1 to 4, the four maze images (`maze1.png` to `maze4.png`), and `README.md` (add your own maze and its solution only if you did the extra credit). Never name a file `turtle.py`.
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (your Python files, your maze images, and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] Each maze program runs from top to bottom without errors when I run it fresh.
- [ ] The turtle travels from the entry arrow to the exit arrow of maze 1, 2, 3, and 4 without crossing any walls.
- [ ] I adjusted the `turtle.goto` starting position on any maze where the turtle did not begin at the entrance.
- [ ] Each maze's image file (`maze1.png` through `maze4.png`) is saved in my repository and loaded by the matching program.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] My code has comments explaining what each group of moves does (for example, "turn the corner at the top of the maze").
- [ ] My `README.md` answers the bolded planning question and explains how to run each program.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.

## References

1. [https://www.pythonclassroom.com/turtle-graphics/turtle-maze](https://www.pythonclassroom.com/turtle-graphics/turtle-maze)
