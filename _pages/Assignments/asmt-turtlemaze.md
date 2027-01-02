---
layout: assignment
permalink: /Assignments/TurtleMaze
title: "CS170: Programming for the World Around Us - Turtle Maze"


info:
  coursenum: CS170
  points: 100
  purpose: "This icebreaker shows how a program is a list of exact steps. You write Python that drives a turtle through four mazes, so you practice planning the steps, testing them, and fixing what you find."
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
        three: The draft is pushed to the GitHub Classroom repository with the program and image written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names do not match what the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your own convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a convention you choose and apply consistently; commit messages describe each change'
  rubric:
    - weight: 8
      description: Planning question answered in the README
      preemerging: The planning question is not answered in the README
      beginning: The README mentions a plan but does not list the steps
      progressing: The README lists steps for maze 1, but some lack distances or angles, or it does not say you compared with a partner
      proficient: The README lists the steps (forward, left and right, with distances and angles) from the top arrow to the bottom arrow of maze 1, and says how you compared them with a partner and revised them
    - weight: 10
      description: Maze 1 solution
      preemerging: The maze 1 program does not run, or the turtle makes no real progress
      beginning: The turtle enters maze 1 but leaves the path and does not reach the exit
      progressing: The turtle reaches the exit but clips a wall corner, or the start position needed a small fix
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 1 without crossing a wall, using `forward`, `left` and `right`
    - weight: 9
      description: Maze 2 solution
      preemerging: There is no maze 2 program, or it does not run
      beginning: The program runs, but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 2 without crossing a wall, in its own Python file that loads `maze2.png`
    - weight: 9
      description: Maze 3 solution
      preemerging: There is no maze 3 program, or it does not run
      beginning: The program runs, but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 3 without crossing a wall, in its own Python file that loads `maze3.png`
    - weight: 9
      description: Maze 4 solution
      preemerging: There is no maze 4 program, or it does not run
      beginning: The program runs, but the turtle does not reach the exit
      progressing: 'The turtle reaches the exit with a small flaw: it clips a wall corner, or the file still loads the wrong image'
      proficient: The turtle travels from the entry arrow to the exit arrow of maze 4 without crossing a wall, in its own Python file that loads `maze4.png`
    - weight: 9
      description: Starting position and image loading
      preemerging: No program loads a maze image, so no maze appears
      beginning: Several programs load the wrong image or begin outside the entrance
      progressing: Images load correctly, but one maze's `turtle.goto` start was not adjusted, so the turtle begins outside the entrance
      proficient: Each program loads its matching image with `turtle.bgpic`, and `turtle.goto` is adjusted on every maze where the turtle did not begin at the entrance
    - weight: 8
      description: Code quality, indentation and spacing
      preemerging: Pylint was not run, and the code is hard to read or full of unused and dead code
      beginning: Many pylint warnings remain, or indentation and spacing are inconsistent in several places
      progressing: A few pylint warnings remain (such as an unused variable or a long line), or one place has inconsistent indentation or spacing
      proficient: Pylint reports no significant warnings (any left are explained in a comment); four-space indentation throughout; spaces around operators; no unused variables, unused imports or dead code
    - weight: 5
      description: Submitted on time
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is pushed, the repository is empty, or its address does not open
      beginning: 'The work is on GitHub but not as directed: the repository was not made from the Classroom link, work is split across repositories, or the final version exists only on your computer'
      progressing: The final work is pushed and visible, with one slip, such as a last change committed but not pushed until after the check
      proficient: The repository was made from the GitHub Classroom link, the final work is pushed and visible on github.com, and there is exactly one repository (no duplicates or forks)
    - weight: 5
      description: Documentation
      preemerging: There is no README, and the code has no comments
      beginning: The README or comments are thin, restate the code line by line, or leave out how to run the programs
      progressing: The README and comments are mostly complete, with one gap, such as one missing README item
      proficient: '`README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each of the four maze programs, and names the image each program needs; each file has a comment saying its purpose, and comments explain non-obvious steps instead of repeating the code'
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the repository is empty
      beginning: Several required files are missing
      progressing: One required file is missing or will not open, such as one image or the README
      proficient: 'Every required file is present and opens: Python files for mazes 1 to 4, the four maze images (`maze1.png` to `maze4.png`), and `README.md` (a self-made maze and its solution only if you did the extra credit)'
    - weight: 3
      description: Nothing extraneous
      preemerging: The repository is mostly clutter, or includes a password or key
      beginning: Several stray items, such as editor settings, a virtual environment, or old versions of a program
      progressing: One or two stray items, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` or `.venv` folders, no editor or operating-system files (`.DS_Store`, `.vscode`), no old or duplicate copies, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no order to the files
      beginning: Files are scattered, or formatting changes from file to file
      progressing: The layout is mostly clear, with one file in an odd place
      proficient: Each maze has its own Python file next to its image in the repository root, and the README is easy to find
    - weight: 4
      description: Naming
      preemerging: Names are defaults such as `untitled.py`, or a file is named `turtle.py`
      beginning: Several names break the page's names or have no consistent convention (such as `x`, `a1`, `final2`)
      progressing: One required name is wrong, or one name breaks your own convention
      proficient: The images are `maze1.png` through `maze4.png`, no file is named `turtle.py` (it would shadow the library), program file names follow a convention you choose and apply consistently, and commit messages describe each change
    - weight: 10
      description: Revision from the first draft
      preemerging: The revision does not mention the first-draft feedback, and nothing changed in response to it
      beginning: The feedback is mentioned, but the revision changes little
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why
      proficient: The revision responds to the feedback throughout, and a short reflection in the README says what changed, what did not, and why

tags:
  - python
  
---

## What to Do

Plan on a few hours. Work in order: each part builds on the one before.

### Part 1: Meet the Turtle

We use the Python [turtle](https://docs.python.org/3/library/turtle.html) package to control an object on the screen. This object is a "sprite," a 2D picture you can move around, as in a video game. Our sprite is a turtle, and you will write Python instructions to steer it through a maze.

We need three turtle commands:

- `turtle.forward(100)` moves the turtle 100 pixels (dots on the screen) straight ahead, in the direction it faces.
- `turtle.right(90)` turns the turtle 90 degrees to the right.
- `turtle.left(90)` turns the turtle to the left. It is the opposite of `turtle.right`.

Here is a worked example. It walks the turtle in a square with right-hand turns:

```python
# Let's walk in a square!
turtle.forward(100) # move to the right on the screen
turtle.right(90)    # turn to face downward
turtle.forward(100) # move forward down the screen
turtle.right(90)    # turn right to face left
turtle.forward(100) # move forward on the screen (to the left)
turtle.right(90)    # turn right to face up
turtle.forward(100) # move forward up the screen, to the original spot
```

Everything after a `#` is a **comment**. The computer skips it, so we can use it to tell the reader what is going on.

Before you run it, predict where the turtle ends up. To test your prediction, paste these lines under `# write your code below` in the template in Part 4.

### Part 2: Set Up Your Repository

1. Accept the assignment invitation with the GitHub Classroom link, and clone your repository to your computer. Your instructor gives the link for this term with the assignment.
2. Create a new Python file named `turtlemaze.py`. **Do not name it `turtle.py`**, because we are using a library called turtle and your file would hide it.
3. Commit early and often, with meaningful messages. Push before the deadline: your latest pushed commit is what is graded.

New to Git? The [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it. Your Code Quality score comes from pylint, and the [Code Quality and Linting module](../Modules/Pylint/Module) shows how to run it and read its output.

### Part 3: Plan Maze 1

1. Download the **Problem 1** maze from [https://www.pythonclassroom.com/turtle-graphics/turtle-maze](https://www.pythonclassroom.com/turtle-graphics/turtle-maze), or get it [here](../images/asmt-turtlemaze/maze1.png), and save it as `maze1.png` in your project folder.
2. **Write down and describe the steps your turtle needs to move from the arrow at the top of the maze to the arrow at the bottom, without going through any walls.** Use `forward`, `right` and `left`. Write one step per line, like this:
   - Step 1: forward ___ pixels.
   - Step 2: turn ___ by ___ degrees.
3. Don't worry if your first plan is wrong. We will test it and revise it.
4. Compare your steps with a partner, and talk until you agree.

### Part 4: Write the Code

On your own, turn each step into a line of Python. The template below loads the maze and puts the turtle at the start. It comes from the [turtle maze website](https://www.pythonclassroom.com/turtle-graphics/turtle-maze). Paste it into `turtlemaze.py` and add your steps under the line `# write your code below`.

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

### Part 5: Test and Revise

1. Run your program. Did the turtle reach the exit?
2. Compare with your partner, and decide together what to change.
3. Fix one of your programs together until it works. Then make the same fixes in the other partner's program.

### Part 6: Mazes 2, 3 and 4

For each maze, make a new Python file in the same project and repeat Parts 3 to 5. Plan the steps first, then write them in code.

1. Save the images as `maze2.png`, `maze3.png` and `maze4.png`: [maze2](../images/asmt-turtlemaze/maze2.png), [maze3](../images/asmt-turtlemaze/maze3.png), [maze4](../images/asmt-turtlemaze/maze4.png).
2. In each new file, change `turtle.bgpic('maze1.png')` to open that maze's image.
3. **If the turtle does not start at the entrance, change the line `turtle.goto(-70, 210)` to move it to the right place.**

### Extra Credit (10%): Make Your Own Maze

Draw a maze in a paint program. Swap with a partner and solve each other's maze in a separate Python file. Submit your maze and its solution.

## What to Turn In

- Push your work to the repository GitHub Classroom made for this assignment. Your latest pushed commit before the deadline is graded. There is no ZIP. If Canvas posts a link, you may paste your repository address there as a second confirmation.
- Files in the repository: the Python files for mazes 1 to 4, `maze1.png` to `maze4.png`, and `README.md` (plus your own maze and its solution, only if you did the extra credit). Never name a file `turtle.py`.
- Use the names this page gives. For other names, pick a clear convention and use it everywhere.
- Add a `.gitignore` file so build output, `__pycache__` and `.venv` folders, editor and operating-system files (`.DS_Store`, `.vscode`), old copies, and passwords or keys stay out.
- This is an individual assignment: you submit your own repository.

In `README.md`:

1. **Answer the bolded planning question from Part 3**, and say how you compared your plan with a partner and revised it.
2. Write a few paragraphs about what you did and how you did it.
3. Explain how to install what is needed and run each of the four programs, and name the image file each one needs. If a program asks the user to type something, say so.
4. If you wrote functions, say what each one does. Imagine handing your program to another student: what would they need to know?
5. If you did the extra credit, say so.

## How It Is Graded

The rubric below lists every item, and the first-draft rubric covers the draft you turn in early. Proficient is full credit.

## Self-Check

- [ ] Each maze program runs from top to bottom without errors.
- [ ] The turtle travels from the entry arrow to the exit arrow of mazes 1, 2, 3 and 4 without crossing a wall.
- [ ] I adjusted `turtle.goto` on any maze where the turtle did not begin at the entrance.
- [ ] Each image (`maze1.png` to `maze4.png`) is in my repository and loaded by the matching program.
- [ ] I ran pylint and fixed its warnings.
- [ ] My code has comments that say what each group of moves does, such as "turn the corner at the top of the maze".
- [ ] My `README.md` answers the planning question and explains how to run each program.
- [ ] I committed AND pushed, and I can see my final version on github.com.

## References

1. [https://www.pythonclassroom.com/turtle-graphics/turtle-maze](https://www.pythonclassroom.com/turtle-graphics/turtle-maze)
