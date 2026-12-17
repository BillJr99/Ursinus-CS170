---
layout: assignment
permalink: /Labs/StoryTelling
title: "CS170: Programming for the World Around Us - Interactive Story Telling"


info:
  coursenum: CS170
  points: 100
  goals:
    - To use a dictionary data structure to tell a choose-your-own adventure style story
  rubric:
    - weight: 8
      description: '`story` dictionary with at least 5 rooms'
      preemerging: There is no `story` dictionary
      beginning: The dictionary has 1 or 2 rooms
      progressing: The dictionary has 3 or 4 rooms, or two rooms share a key
      proficient: A `dict` called `story` has at least 5 rooms, each with a unique key (for example `forest1`, `forest2`)
    - weight: 8
      description: Each room has a narrative and moves
      preemerging: Rooms have no structure
      beginning: Several rooms are missing keys
      progressing: One room is missing a key or uses a different name for it
      proficient: Every room has a narrative string and a list of next moves, using the same key names throughout
    - weight: 6
      description: Branching
      preemerging: No room branches
      beginning: One room branches
      progressing: Two rooms branch
      proficient: At least 3 rooms offer 2 or more next locations
    - weight: 8
      description: Story loop
      preemerging: There is no loop
      beginning: The loop runs a fixed number of times
      progressing: The loop works, but the choices are not shown
      proficient: The story starts at `start`, prints the narrative and the choices, reads the next room and repeats until an ending room is reached
    - weight: 10
      description: Input validation
      preemerging: Input is not validated
      beginning: The program crashes on an invalid room name
      progressing: Invalid entries are rejected, but the program repeats the prior room's text
      proficient: The user is asked again until the entry is one of the current room's valid moves, so a typo cannot crash the program
    - weight: 6
      description: Ending room printed
      preemerging: There is no ending
      beginning: The ending room's text never prints
      progressing: The ending prints but the loop ends early
      proficient: The ending room's narrative prints after the loop ends, and the story can end in a final room (or multiple endings)
    - weight: 6
      description: 'README: invalid room question'
      preemerging: No answer
      beginning: A guess is given
      progressing: The answer is partial
      proficient: The README answers what happens if `story[room]` is called with a missing room and how the loop prevents it
    - weight: 8
      description: 'README: room graph'
      preemerging: No graph
      beginning: A partial graph
      progressing: The graph is present but one connection differs from the program
      proficient: The README includes a drawing or text graph showing how rooms connect, matching the program
    - weight: 4
      description: Unique, readable room names
      preemerging: Names are placeholders
      beginning: Several names are unclear
      progressing: One name is unclear
      proficient: Room names are descriptive and none repeat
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including the room graph); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python program and the README with the room graph'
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
      proficient: The `story` dictionary comes first, followed by the loop and the ending, each with a comment; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The dictionary is `story`, room keys are unique and descriptive (for example `end1`, `end2`, `forest1`), and any other names follow a reasonable convention of your choosing, applied consistently (including the file name)'
    
tags:
  - python
  - dictionary
  
---

## What to Do
In this lab, you will use `HashMap`s to tell a dynamic story.  

### The Story
Create a `dict` called `story` that define the different places you can go in your story. 

Each key in the `story` dictionary should be a place, like a room in your story.  The value should be another dictionary, for example:

```python
story = {}
story['start'] = {} # the starting room is also a dictionary! it will contain the story narrative and your reader's choices.  do this for all the places you can go
```

Within this dictionary, have a key called `story` whose value is a narration of your story upon entering that location:

```python
story['start']['narrative'] = "It was a dark and stormy night..."
``` 

Now, add another key to `story['start']` called `next` that is a list.  In this list, add the names of the rooms you can go to next.

### Telling the Story
Set the starting room to `start`.  Print `story[room]['narrative']` to the screen, as well as `story[room]['next']` so that the user knows where they can go next.  Input the next room until it is equal to one of the choices in `story[room]['next']`, and repeat until the story is done!  You can check if the choice the user entered is in the dictionary using this `if` statement: `if nextroom in story[room]['next']`, where `nextroom` is what the user inputs as part of the loop to ask for the next destination.

Here is an example dictionary value:

|    room   |        narrative           |            moves               |
|:---------:|:--------------------------:|:------------------------------:|
| start     | This is the starting room! | "classroom", "courtyard"       |
| classroom | I am in a classroom!       | "start", "courtyard", "end"    |
| courtyard | Welcome to the courtyard!  | "start", "classroom", "end"    |
| end       | The end!                   |                                |

**You should have at least 5 possible rooms, and at least 3 of those rooms should have a choice of at least 2 possible next locations.**

### Ending the Story

You can decide how to end the story.  One idea is to add another key to the `story` dictionary called `end` which is `True` if this ends the story and `False` otherwise.  Another way is to have `moves` be an empty list for ending rooms, and check if the length of the list is 0 to end the loop.  You get to decide!

**What happens if you call `story[room]` with a room that doesn't exist in your program?  How can you ensure that the user keeps entering a room until they enter a valid one?  Hint: you can check if a string is in a list by asking if `newroom in story[room]['moves'] - and loop while this is false!**

**In your README, include a graph (either a drawing or in text is fine!) that shows the progression of your rooms from one to the next.**

#### Multiple Endings

You'll want each room in your story to have a unique key (i.e., don't have two places called `forest` - call them `forest1` and `forest2` instead).  But, you might have multiple endings by having places called `end1`, `end2`, and `end3`.  You could have your `while` loop terminate when the room begins with the word `end`.  To do this, your while loop might look like this:

```python
while not room.startswith("end"):
```

### Getting Started Template
Here is a template to help you begin:

<!-- run: id=cs170-lab-storytelling-1 viz=env -->
```python
story = {}
story['start'] = {}
story['start']['narrative'] = "It was a dark and stormy night..."
story['start']['next'] = ['forest', 'diner']

room = 'start'

print(story[room]['narrative'])
print("Where to next? {}".format(story[room]['next']))
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-lab-storytelling-1) <!-- code-viz link -->

Once you put this into a loop, you'll notice that your last room doesn't print out.  That's because the loop terminates when your room equals the ending room (without printing the story for that room in the loop!).  Copy your print statement to just below the loop so that it executes one last time on the last room of your story.

### Extra Credit (Up to 15%): Best Story Competition
Creativity is encouraged, but not required for a grade!  Let me know in your documentation if you'd like to demo your story to the class - I hope you do!  You will receive 7.5% extra credit for entering your submission, and the class will vote on their favorite story (the winner will receive an additional 7.5% extra credit).

### Extra Credit (10%): Conditional Rooms
Modify your program to have conditionals, in which your rooms print certain things depending on whether other conditions have been met.  For example, if you reach one room after visiting another, print something different in your story.

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the Python program (for example `story.py`) and the README, which includes your room graph.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?
