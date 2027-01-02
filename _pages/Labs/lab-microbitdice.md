---
layout: assignment
permalink: /Labs/MicrobitDice
title: "CS170: Programming for the World Around Us - Random Dice Throwing with the micro:bit"


info:
  coursenum: CS170
  points: 100
  purpose: "A computer cannot pick a truly random number, so it follows a formula that gives numbers that look random. In this lab you use the class formula to make a die that rolls a number from 1 to 6 each time you press a button."
  goals:
    - To use a random number generator with the micro:bit
  rubric:
    - weight: 12
      description: Button press triggers a roll
      preemerging: No roll happens
      beginning: The program shows a number, but not when a button is pressed
      progressing: A roll happens only once, or from `on start` instead of a button
      proficient: A button press event (for example `on button A pressed`) makes and shows a new number each time
    - weight: 16
      description: Random number from the class formula in the range 1 to 6
      preemerging: No number is generated
      beginning: Numbers are produced but are not random-like (for example a counter)
      progressing: Numbers come from the formula, but the range is 0 to 5 or 1 to 7
      proficient: The number comes from the pseudo-random formula developed in class, reduced to 1 through 6 with a remainder (modulus) and an offset
    - weight: 10
      description: Original random variable preserved
      preemerging: No variable is used
      beginning: The original variable is overwritten each press, so the sequence breaks
      progressing: The sequence continues, but the original variable is overwritten once
      proficient: The original pseudo-random variable is never overwritten by the die value, which is stored in a new variable, so the sequence continues
    - weight: 10
      description: Value displayed
      preemerging: Nothing is displayed
      beginning: A different number appears than the one calculated
      progressing: The number appears but flashes too quickly to read
      proficient: The number appears on the LED screen after each press, long enough to read
    - weight: 6
      description: Large initial values
      preemerging: No initial values are set
      beginning: Values are small, so rolls repeat quickly
      progressing: Values are large but only 2 or 3 digits
      proficient: Initial values have about 4 digits, as this page suggests
    - weight: 10
      description: Varied results across presses
      preemerging: The program does not give results
      beginning: The same number appears again and again
      progressing: Values vary, but some of 1 through 6 never appear in a handful of presses
      proficient: Repeated presses give different values that cover 1 to 6
    - weight: 8
      description: Program tidiness and structure
      preemerging: The program is a tangle of disconnected blocks or default names, and cannot be followed
      beginning: Several stray blocks or poorly named variables make the program hard to read
      progressing: One stray block or one unclear or unused variable remains
      proficient: Blocks are grouped by event (on start, on button), each group does one job, there are no stray or disconnected blocks, variables have clear names, and none is unused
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
      proficient: A `README` describes in a few paragraphs what you did and how, says how to use the program (which button rolls the die, and what it shows), and answers any bolded question on the page (this lab asks none); comments explain the formula steps and the remainder step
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
      proficient: Blocks are grouped by event, with `on start` setup apart from the button handler, and the files are grouped logically
    - weight: 4
      description: Naming
      preemerging: Names are defaults, or single letters
      beginning: Several names have no consistent convention
      progressing: One name breaks your own convention
      proficient: This page names no files or variables, so every name (the project file, and variables such as `seed` and `die`) says what it holds and follows one convention you apply consistently

tags:
  - microbit
  - rng

---

## What to Do

Plan on about an hour. You write one micro:bit program: each time you press a button, it shows a new number from 1 to 6, like rolling a die.

### Part 1: Set Up the Starting Values

1. Open the pseudo-random formula we [developed in class](../Activities/MicrobitPRNG). It makes a new "random-looking" number from the last one.
2. In the `on start` block, set the starting values the formula needs. Choose large values, about four digits each. Large values give an even spread of numbers. If you keep seeing the same pattern, change these values a little.

### Part 2: Roll on a Button Press

1. Add an `on button A pressed` block.
2. Inside it, use the class formula to make the next pseudo-random number.
3. Make a new variable, such as `die`. Set it to the remainder of the random number divided by 6. The remainder is always between 0 and 5.
4. Add 1 to `die`, so it is between 1 and 6.
5. Show `die` on the LED screen.

Here is a worked example of steps 3 and 4. Say the random number is 4217. Then 4217 divided by 6 is 702 with a remainder of 5, and 5 plus 1 is 6, so the die shows 6.

Do not store the die value in the original random variable. If you do, you lose the pseudo-random sequence, and the next roll breaks.

### Part 3: Test It

1. Press the button ten or more times.
2. Do you get different numbers? Do all of 1 through 6 show up?
3. If not, go back to Part 1 and try other starting values.

### Extra Credit (10%): Show the Dice Image

Change the program to show a picture of each die face on the LED screen, instead of the number.

## What to Turn In

- Submit one ZIP file in Canvas, once, made by exporting your project folder.
- Files in the ZIP: your micro:bit program (the project file or a snapshot of your blocks) and the README.
- This page names no files. Name yours clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Leave out earlier ZIP exports, old copies of your files, and passwords or keys.
- This is an individual lab. You may talk with your buddy, but your submission must be your own.

In your README:

1. Write a few paragraphs about what you did and how you did it.
2. Say how to use your program, such as which button rolls the die.
3. Say which starting values you chose and why.

## How It Is Graded

The rubric below lists every item. Proficient is full credit.

## Self-Check

- [ ] Pressing the button shows a new number each time.
- [ ] The number is always from 1 to 6, and all six appear over several presses.
- [ ] The original random variable is never overwritten by the die value.
- [ ] My starting values are large (about four digits).
- [ ] My README explains how to use the program, and my ZIP holds the program and the README.
