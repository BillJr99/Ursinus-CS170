---
layout: assignment
permalink: /Labs/StoryTelling
title: "CS170: Programming for the World Around Us - Interactive Story Telling"


info:
  coursenum: CS170
  points: 100
  purpose: "To use a dictionary to tell a choose-your-own-adventure story that branches and ends."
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'The dictionary is `story`, room keys are unique and descriptive (for example `end1`, `end2`, `forest1`), and any other names follow a convention you choose and apply consistently (including the file name)'
    
tags:
  - python
  - dictionary
  
---

## What to Do

You will build a choose-your-own-adventure story. Each place in the story is a room, and a dictionary holds all the rooms. Plan on one or two sittings.

1. Make a dictionary called `story`. Each key is a room name, and each value is another dictionary for that room:

    ```python
    story = {}
    story['start'] = {} # the starting room is also a dictionary! it will contain the story narrative and your reader's choices.  do this for all the places you can go
    ```

2. Give each room a `narrative` (what the reader sees on entering) and a `next` list (the rooms the reader can go to):

    ```python
    story['start']['narrative'] = "It was a dark and stormy night..."
    story['start']['next'] = ['forest1', 'diner']
    ```

3. Build at least 5 rooms. At least 3 of them need 2 or more rooms in `next`. Here is a small example of how rooms connect:

    | room | narrative | next |
    |:---:|:---:|:---:|
    | start | This is the starting room! | "classroom", "courtyard" |
    | classroom | I am in a classroom! | "start", "courtyard", "end" |
    | courtyard | Welcome to the courtyard! | "start", "classroom", "end" |
    | end | The end! | (none) |

4. Give every room a unique key, so use `forest1` and `forest2`, not two rooms called `forest`.
5. Tell the story. Set `room = 'start'`, then repeat these steps in a loop: print the room's narrative, print where the reader can go, and ask which room to visit next. This template covers the first pass:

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

{:start="6"}
6. Keep asking until the reader types a room that is in `story[room]['next']`. You can test that with `if nextroom in story[room]['next']`, where `nextroom` is what the reader typed. What happens if you call `story[room]` with a room that does not exist? How does your loop keep that from happening?
7. End the story. You choose how:
    - Give ending rooms an empty `next` list and stop when its length is 0.
    - Add an `end` key that is `True` in ending rooms.
    - Name endings `end1`, `end2` and so on, and loop with `while not room.startswith("end"):`.
8. Check your last room. If the loop stops before it prints, copy your print statement to just below the loop. Why does the loop skip the last room?
9. Write your README (see below).

### Optional Extras

- Best Story Competition (up to 15% extra credit): tell me in your README that you want to share your story with the class. You earn 7.5% for entering, and the class votes on a winner who earns another 7.5%.
- Conditional Rooms (10% extra credit): make a room print something different depending on which rooms the reader visited before it.

## What to Turn In

Submit one ZIP file on Canvas, exactly once. It holds your project folder with:

- your Python program (for example `story.py`)
- your `README`, with your room graph

Use the file names this page gives. Where it gives none, name files clearly and use one convention throughout, including the folder the ZIP is named after. Leave out `__pycache__` and `.venv` folders, editor or system files (`.DS_Store`, `.vscode`), old ZIPs, duplicate copies, and any passwords or keys. This is an individual lab: you may talk with your buddy, but your submission must be your own.

In your README:

- **Answer the question in step 6: what happens if `story[room]` is called with a room that does not exist, and how does your loop prevent it?**
- **Include a graph of how your rooms connect, as a drawing or in text.**
- Describe in a few paragraphs what you did, how you did it and how to use the program, including what the reader types.
- Explain each function you wrote. What would you want to know if another student gave you those functions?

## How It Is Graded

The rubric below lists every item. Match the Proficient column in every row to earn full credit.

## Self-Check

Before you submit, check that:

- `story` has at least 5 rooms with unique keys, and at least 3 rooms offer 2 or more next rooms.
- Every room has `narrative` and `next`, with the same key names throughout.
- A typo in the room name asks again instead of crashing.
- The ending room's narrative prints.
- Your README answers the bolded question and shows the room graph, and the graph matches your program.
- Your ZIP has only your program and README, and opens on another computer.
