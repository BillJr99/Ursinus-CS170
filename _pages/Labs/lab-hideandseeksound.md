---
layout: assignment
permalink: /Labs/HideAndSeekSound
title: "CS170: Programming for the World Around Us - Accessible Hide-and-Seek with Sound"


info:
  coursenum: CS170
  points: 100
  goals:
    - To use an alternative modality to enhance program accessibility
  rubric:
    - weight: 12
      description: Sound plays when the radio receives
      preemerging: No sound plays
      beginning: A fixed tone plays
      progressing: A tone plays, but the pitch does not follow the change
      proficient: The program plays a tone when the radio receives a value, higher if the RSSI got stronger and lower if it got weaker
    - weight: 10
      description: RSSI mapped to `frequency`
      preemerging: No mapping is used
      beginning: A mapping is attempted but does not work
      progressing: The mapping is used with different limits
      proficient: A `frequency` variable uses `Math Map` from RSSI -70 to -30 onto 200 to 1000 Hz
    - weight: 5
      description: 'README: other modalities'
      preemerging: No answer
      beginning: A vague answer
      progressing: One modality is named
      proficient: The README names at least two other modalities for visually or hearing impaired users, and why each helps
    - weight: 5
      description: Radio group set
      preemerging: No group is set
      beginning: A group is set but does not match your partner's
      progressing: The group matches your partner's but is a common default
      proficient: The radio group matches your partner's and differs from everyone else's
    - weight: 8
      description: Forever loop sends with a pause
      preemerging: Nothing is sent
      beginning: The loop sends without a pause
      progressing: The loop sends, but the pause is too short to save energy
      proficient: A `Forever` loop sends a radio signal and includes a pause block
    - weight: 5
      description: 'README: delay choice'
      preemerging: No answer
      beginning: A delay is given with no reasoning
      progressing: A delay is given with weak reasoning
      proficient: The README gives the delay and why it is appropriate
    - weight: 8
      description: Change in RSSI computed and shown
      preemerging: The difference is not computed
      beginning: The difference is computed incorrectly
      progressing: The difference is computed but not shown
      proficient: A variable holds the difference between the current and prior RSSI and shows it on the screen
    - weight: 7
      description: Threshold applied
      preemerging: There is no threshold
      beginning: A threshold is defined but not used
      progressing: A threshold exists but is not chosen from observation
      proficient: Output or sound happens only when the difference exceeds a threshold chosen from the values you observed
    - weight: 4
      description: 'README: why RSSI fluctuates'
      preemerging: No answer
      beginning: A guess with no reasoning
      progressing: A vague reason is given
      proficient: The README gives a reason for the fluctuation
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including the threshold and delay you chose and the measurements behind them); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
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
      proficient: Blocks are grouped by event, with the receive, send and threshold logic each in its own group; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (including the file name and variables such as `frequency` and `difference`)'
    
tags:
  - microbit
  - accessibility
  
---

Building upon the [Hide and Seek Activity](../Activities/HideAndSeek), we will add an audible feedback loop to help determine if one is getting "hotter or colder" relative to the item being searched for.  Additionally, you will make a few improvements to the program we developed in class.

## What to Do

### Step 1: Sound Modality
Modify the Hide and Seek program to play a sound when the radio receives a value.  If the current RSSI has become stronger, play a higher pitched sound, and if it has become weaker, play a lower pitched sound.  You can control the pitch using a variable that you increase or decrease (by any amount you like!  You could add or multiply it for warmer, or subtract or divide it for cooler, as you prefer.), and play the sound as a tone in the loop.

I suggest creating a variable called `frequency`, and using the `Math`:`Map` feature to convert the current RSSI to a sound frequency.  You can map the RSSI value from a low of -70 to a high of -30, and map that to a frequency low of 200 and a high of 1000.

**What other modalities could you imagine incorporating into this for visually or hearing impaired users?**

### Step 2: Conserving Energy
Set your radio group to the same value as your partner's (and to something different from everyone else's!), and add a `Forever` loop that sends a radio signal (the value doesn't matter).  Add a pause block to cause a delay in the program so that you don't send signals so quickly that you drain the battery too quickly.  

**What delay time is appropriate and why?**

### Step 3: Building a Threshold for Detecting Changes in RSSI
Create a new variable to represent the change in RSSI between the prior signal strength and the current signal strength.  When you receive a message, set this new variable to the difference between the current RSSI level and the prior RSSI level, and display that difference value on the screen.  Use this to determine how much the RSSI fluctuates while the micro:bit devices are sitting still, and modify your `if` statement to only display an output or play a sound when the difference is greater than some threshold that you can choose (for example, 2 dB).  For example, if the RSSI fluctuates by 7 dB while the micro:bit devices are sitting still, a threshold of 7 or 8 dB might be appropriate.  Use the values you observe to decide on a reasonable threshold, and implement it in your program.

**Why do you think the RSSI fluctuates so much even when the micro:bit is stationary?**

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the micro:bit program (the project file or a snapshot of your blocks) and the README.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?
