---
layout: assignment
permalink: /Labs/RefeedingTimerSensor
title: "CS170: Programming for the World Around Us - Refeeding Timer Sensor"


info:
  coursenum: CS170
  purpose: "Sensors can tell us what we cannot see, such as how empty a feeder is. In this lab you use the micro:bit radio signal strength and a timer to sound an alarm when two micro:bits stay close together."
  points: 100
  goals:
    - To explore ubiquitous sensors and actuators via the Internet-of-Things
    - To design an algorithm for an agruicultural solution
  rubric:
    - weight: 8
      description: Built from the Social Vicinity program
      preemerging: The program is unrelated to it
      beginning: Only some blocks resemble it
      progressing: The program is based on it, but one of those parts is removed or broken
      proficient: The program starts from the Social Vicinity radio program and keeps its radio group and signal strength reading
    - weight: 14
      description: Signal strength threshold
      preemerging: No threshold is used
      beginning: The signal is read but never compared
      progressing: A threshold is used but hard-coded in the comparison
      proficient: The program checks when the signal strength crosses a threshold stored in a named variable
    - weight: 14
      description: Duration condition
      preemerging: No duration is used
      beginning: The duration is mentioned but the alarm fires immediately
      progressing: A duration is used, but it does not reset
      proficient: The alarm waits until the signal has crossed the threshold for a set period of time, and resets when the signal goes back across it
    - weight: 12
      description: Audible alarm
      preemerging: No alarm sounds
      beginning: A sound is coded but never triggered
      progressing: The alarm sounds, but also at wrong times
      proficient: A sound or tone plays when both the threshold and duration are satisfied, and stops afterward
    - weight: 16
      description: 'README: how you chose the threshold and time'
      preemerging: No answer
      beginning: The README gives numbers with no reasoning
      progressing: The README gives a threshold and time but not what was measured
      proficient: 'The README answers the bolded question: how you chose the threshold and time, what you measured at the chosen distance (for example two inches), and the measurement you obtained'
    - weight: 8
      description: Program tidiness and structure
      preemerging: The program is a tangle of disconnected blocks or default names, and cannot be followed
      beginning: Several stray blocks or poorly named variables make the program hard to read
      progressing: One stray block or one unclear or unused variable remains
      proficient: Blocks are grouped by event (on start, on button, forever), each group does one job, there are no stray or disconnected blocks, variables have clear names, and no variable is unused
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including the measurements behind your threshold and time); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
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
      proficient: Blocks are grouped by event, with the radio receive, threshold and alarm logic in separate groups; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a convention you choose and apply consistently (including the file name and variables such as `threshold` and `seconds_near`)'
    
tags:
  - microbit
  - iot
  - agriculture
  - radio

---

Imagine a chicken feeder full of food. You must keep it filled, but you cannot tell how empty it is without opening it. Put one micro:bit at the bottom of the feeder (in plastic, to shield it from the food) and another at the top. As the food level drops, the radios get closer together and the signal gets stronger.

<!-- CC 2.0 License https://creativecommons.org/licenses/by/2.0/ -->
<a data-flickr-embed="true" href="https://www.flickr.com/photos/11921146@N03/4436519654" title="homemade chicken feeder"><img src="https://live.staticflickr.com/4065/4436519654_ebbfa9767a_k.jpg" width="1365" height="2048" alt="homemade chicken feeder"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

## What to Do

Start from your [Social Vicinity Tracker](../Activities/SocialVicinity) program, and change it so it sounds an alarm when two micro:bits stay close for a while.

1. Open your Social Vicinity program and keep its radio group and its signal strength reading.
2. Store a signal strength threshold in a named variable (for example `threshold`), and compare the signal strength to it.
3. Track how long the signal has stayed past the threshold, in a variable such as `seconds_near`. Reset it when the signal goes back across the threshold.
4. When both conditions are true (past the threshold, for long enough), play a sound or tone. Stop it afterward.
5. Test it with the two micro:bits. Is the alarm silent when they are far apart, and does it sound only after the time you set?
6. Write your README, then export your project to a ZIP.

**How do you decide what threshold to use for the signal strength and the time? Suppose you want to sound the alarm when the two radios are two inches apart (or some other distance): what could you measure to get the threshold right? What measurement do you obtain when you do so?**

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP; a ZIP of the wrong folder, several ZIPs or loose files costs points.
- Files in the ZIP: the micro:bit program (the project file or a snapshot of your blocks) and the README.
- Names: use the names this page gives. Where it gives none, name files clearly and keep one convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Leave out `__pycache__`, `.venv`, editor or system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies, and passwords or keys.
- This is an individual lab. You may talk with your buddy, but your submission must be your own.

Your README answers the bolded question, including what you measured and what you got. It also describes what you did, how to use your program, and what each function you wrote does and needs.

## Self-Check

- [ ] My program starts from Social Vicinity and keeps its radio group and signal strength reading.
- [ ] The threshold and the time are in named variables, not typed into the comparison.
- [ ] The alarm waits until the signal has been past the threshold for the set time, and resets when it falls back.
- [ ] The sound plays when both conditions hold, and stops afterward.
- [ ] My blocks are grouped by event, with no stray or unused blocks.
- [ ] My README answers the bolded question with what I measured.
- [ ] My ZIP opens, and I submitted it once.
