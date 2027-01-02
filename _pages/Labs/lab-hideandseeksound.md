---
layout: assignment
permalink: /Labs/HideAndSeekSound
title: "CS170: Programming for the World Around Us - Accessible Hide-and-Seek with Sound"


info:
  coursenum: CS170
  points: 100
  purpose: "A program that only shows its output on a screen leaves out people who cannot see it. In this lab you add sound to hide-and-seek, so that a player can hear whether they are getting hotter or colder."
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
      proficient: The README gives the delay and why you chose it
    - weight: 8
      description: Change in RSSI computed and shown
      preemerging: The difference is not computed
      beginning: The difference is computed incorrectly
      progressing: The difference is computed but not shown
      proficient: A variable holds the difference between the current and prior RSSI, and the program shows it on the screen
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
      proficient: Blocks are grouped by event (on start, on radio received, forever), each group does one job, there are no stray or disconnected blocks, variables have clear names, and none is unused
    - weight: 5
      description: Submitted on time
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is submitted, or the file cannot be opened
      beginning: 'Not in the form the page asks for: loose files, several ZIPs, or a ZIP that only partly opens'
      progressing: 'One ZIP that opens, with one slip: for example the project is nested in an extra folder'
      proficient: One ZIP export of the project folder is submitted once, and it opens and unzips without errors
    - weight: 5
      description: Documentation
      preemerging: There is no README, and the program has no comments
      beginning: The README or comments are thin, or leave out how to use the program
      progressing: The README and comments are mostly complete, with one gap, such as one missing README item
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to use the program, and gives the threshold and delay you chose with the measurements behind them; comments explain non-obvious steps
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing
      progressing: One required file is missing or will not open
      proficient: 'Every required file is present and opens: the micro:bit program (project file or snapshot of the blocks) and the README'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a password or key
      beginning: Several stray items, such as old versions of the program
      progressing: One stray item, such as one old copy of the program
      proficient: 'No extra files: no editor or operating-system files (`.DS_Store`), no earlier ZIP exports inside the ZIP, no old copies, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no order to the blocks or files
      beginning: Blocks are scattered, or files are hard to find
      progressing: The layout is mostly clear, with one group out of place
      proficient: Blocks are grouped by event, with the receive, send and threshold logic each in its own group, and the files are grouped logically
    - weight: 4
      description: Naming
      preemerging: Names are defaults, or single letters
      beginning: Several names have no consistent convention
      progressing: One name breaks your own convention
      proficient: The variables are named `frequency` and the change in RSSI (for example `difference`) as this page suggests, and every other name, including the project file, says what it holds and follows one convention you apply consistently

tags:
  - microbit
  - accessibility

---

Building on the [Hide and Seek Activity](../Activities/HideAndSeek), we add sound feedback that tells a player whether they are getting "hotter or colder" as they search. We also make a few improvements to the program we built in class.

## What to Do

Plan on about two hours. Work in order, and test after each step. You need a partner with a second micro:bit.

### Step 1: Add Sound

1. When the radio receives a value, compare the current RSSI with the prior one.
2. If the RSSI got stronger, play a higher-pitched tone. If it got weaker, play a lower one.
3. Make a variable called `frequency`. Use `Math` then `Map` to turn the current RSSI into a sound frequency: map RSSI from a low of -70 and a high of -30 onto a frequency from 200 to 1000.
4. Play `frequency` as a tone.

You may also change the pitch by adding to or multiplying a variable (warmer) or subtracting from or dividing it (cooler), as you prefer.

**What other modalities could you imagine adding for visually or hearing impaired users?**

### Step 2: Save Energy

1. Set your radio group to the same value as your partner's, and to something different from everyone else's.
2. Add a `Forever` loop that sends a radio signal. The value you send does not matter.
3. Add a pause block to the loop, so you do not send so fast that the battery drains.

**What delay time is appropriate, and why?**

### Step 3: Ignore Small Changes

The RSSI jumps around even when nothing moves. A threshold keeps the program from reacting to that noise.

1. Make a new variable for the change in RSSI. When you receive a message, set it to the current RSSI minus the prior RSSI, and show that value on the screen.
2. With both micro:bits sitting still, watch how much the value changes. Write down what you see.
3. Change your `if` statement so the program shows output or plays a sound only when the difference is greater than a threshold. Choose the threshold from your measurements. For example, if the value swings by 7 when nothing moves, a threshold of 7 or 8 might fit.

**Why do you think the RSSI fluctuates so much even when the micro:bit is stationary?**

## What to Turn In

- Submit one ZIP file in Canvas, once, made by exporting your project folder.
- Files in the ZIP: your micro:bit program (the project file or a snapshot of your blocks) and the README.
- This page names no files. Name yours clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Leave out earlier ZIP exports, old copies of your files, and passwords or keys.
- This is an individual lab. You may talk with your buddy, but your submission must be your own.

In your README:

1. **Answer the three bolded questions** from Steps 1 to 3.
2. Write a few paragraphs about what you did and how you did it.
3. Say how to use your program, and give the delay and threshold you chose, with the measurements behind them.

## How It Is Graded

The rubric below lists every item. Proficient is full credit.

## Self-Check

- [ ] A tone plays when the radio receives a value, higher when the RSSI got stronger and lower when it got weaker.
- [ ] `frequency` maps RSSI -70 to -30 onto 200 to 1000.
- [ ] My radio group matches my partner's, and the `Forever` loop has a pause.
- [ ] I show the change in RSSI, and my threshold comes from what I measured.
- [ ] My README answers all three bolded questions, and my ZIP holds the program and the README.
