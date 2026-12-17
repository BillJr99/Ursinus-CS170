---
layout: assignment
permalink: /Assignments/Semitone
title: "CS170: Programming for the World Around Us - Semitone Note Generator"


info:
  coursenum: CS170
  points: 100
  goals:
    - To write a Python program that implements a mathematical expression
    - To obtain user input from the keyboard in a Python program
    - To explore the relationship between audio pitch and frequency
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan yet
        two: 'A plan with gaps: some steps, but not how you will test them'
        three: 'A clear plan in the README: the steps, the data you need, and how you will check it works'
      - description: Working start
        one: The frequency program does not run yet
        two: The program asks for input but the printed frequency is wrong
        three: The program asks for the base and steps and prints a correct frequency for at least a positive step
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
    - weight: 4
      description: User input read correctly
      preemerging: No input is read
      beginning: Only one value is read; the other is hard-coded
      progressing: Both are read, but one is left as text until it errors, or the prompt text does not say what to type
      proficient: The program prompts for the base frequency and the number of half-steps, and converts both to numbers with `int` or `float`
    - weight: 10
      description: Frequency formula
      preemerging: The frequency is not computed
      beginning: The formula has an error (for example `2 * 1/12` or a missing exponent)
      progressing: The formula is right, but the variable is named differently, or the value is not printed clearly
      proficient: The frequency is computed in a variable named `frequency` with `base * (2 ** (1/12)) ** step`, and printed
    - weight: 8
      description: Correct for positive and negative steps
      preemerging: Results do not match the table
      beginning: Only the base note comes out right
      progressing: Positive steps are right but negative steps are wrong, or values are slightly off from rounding
      proficient: Results match the note frequency table, including a negative step (for example 440 with 1 step gives 466.16, with -1 gives 415.3)
    - weight: 6
      description: Note plays with `sounds.py`
      preemerging: No sound code is present
      beginning: The program imports `sounds` but the tone does not play without an edit
      progressing: The note plays, but `sounds.py` is in a different folder than the program or the volume/duration is not as specified
      proficient: '`sounds.py` is saved in the project, imported, and `sounds.sine_tone(frequency, 1, volume=0.25)` plays the computed note'
    - weight: 10
      description: Song program
      preemerging: There is no song program
      beginning: Only a few notes play, or the melody is not recognizable
      progressing: The song plays and is recognizable, but durations are all the same or a rest is missing
      proficient: A separate Python file plays a recognizable song with `sounds.sine_tone`, using different durations (such as 1/2 and 1/8 notes) and a `time.sleep` rest where the song calls for it
    - weight: 10
      description: Phone number tone program
      preemerging: There is no phone number program
      beginning: The program uses `dtmf_tone` but most pairs are wrong or all digits play the same tone
      progressing: Most digits use the right pair, with one or two wrong
      proficient: A separate Python file plays the correct `dtmf_tone` frequency pair for every digit of a phone number, using the table on the page
    - weight: 6
      description: README questions
      preemerging: The questions are not answered
      beginning: Both are attempted but not correct
      progressing: One question is answered correctly and one is incomplete
      proficient: 'The README answers both bolded questions: pitch rises as frequency increases, and the digit read from the spectrogram, with reasoning'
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
      proficient: 'Every required file is present and opens: The frequency program, the song program, the phone number program, `sounds.py`, and `README.md`'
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
      proficient: Each of the three programs is its own file with an obvious name, and `sounds.py` sits beside them; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: '`sounds.py` keeps that exact name, the result variable is called `frequency`, and any other names follow a reasonable convention of your choosing, applied consistently (including the other program file names); commit messages describe each change'
    - weight: 10
      description: Use of first-draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - music
  - math
  
---

In this assignment, you will write a program to execute a mathematical formula to calculate the frequency for a note.  Specifically, we will use this formula to compute a note's frequency some number of half-steps above or below a base frequency.  Often, we use the "Concert A" frequency of 440 Hz (known as the A4 note), which you can hear on the [Online Tone Generator](https://www.szynalski.com/tone-generator/) website.  If you know your base frequency (440), and the number of half-steps you wish to go above or below that frequency, you can calculate the new frequency using this formula:

<span>\\(pitch = base \times (2^{\frac{1}{12}})^{step}\\)</span>

For example, one half step above A4 is A#4 ("A sharp 4"), and its frequency of 466.16 is obtained by calculating <span>\\(pitch = base \times (2^{\frac{1}{12}})^{step} = 440 \times (2^{\frac{1}{12}})^{1} = 466.16\\)</span>.  Two half-steps above A4 is B4, whose frequency of 493.88 can be obtained by computing <span>\\(pitch = base \times (2^{\frac{1}{12}})^{step} = 440 \times (2^{\frac{1}{12}})^{2} = 493.88\\)</span>.  One half-step below A4 is G#4, whose frequency of 392 is computed via <span>\\(pitch = base \times (2^{\frac{1}{12}})^{step} = 440 \times (2^{\frac{1}{12}})^{-1} = 415.3\\)</span>.  You can find a table of notes and frequencies [here](https://web.archive.org/web/20170720171942/https://pages.mtu.edu/~suits/notefreqs.html).

## What to Do

### Getting Started with GitHub

Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

### Calculate the Frequency
Create a Python project and ask the user to input the base frequency and the number of half-steps you want to calculate.  To get user input from the keyboard on-screen, you can use this code:

```python
# First, print a prompt to the screen to ask the user for a value, and store what they type into a variable called base
base = input("Please enter the base frequency as a whole number (example: 440):")

# Since we know this should be a whole number, convert the variable's value to an integer
base = int(base)
```

Calculate the new frequency and print that value to the screen.  Call your variable `frequency`.  Verify that it is correct on the [table of frequencies](https://web.archive.org/web/20170720171942/https://pages.mtu.edu/~suits/notefreqs.html), and play the notes on the [Online Tone Generator](https://www.szynalski.com/tone-generator/) to hear what they would sound like when played on an instrument.

As a hint, the mathematical operators are: `*` to multiply, `/` to divide, `+` to add, `-` to subtract, and `**` to raise a number to an exponent power.

### Installing Required Software
In your terminal window (**not** in your code!), type this command and press enter, which will install some library software that we'll use:

```
python3 -m pip install scipy pyaudio
```

**If you have a Mac computer, please see my note below about a few commands you can run to install some software required by this command.**

### Play the Note

Download [this file](../files/asmt-semitone/sounds.py) which contains code to play a note on your computer given its frequency.  You can save it into your project folder to use it.  **Be sure that you see the `sounds.py` file in your project!**  At the top of your program, add this line:

```python
# import code into my program that I can use
import sounds
```

Now, you can use that code to play sounds!  To play a tone, write this line at the bottom of your program:

```python
sounds.sine_tone(frequency, 1, volume=0.25) # play the given frequency for 1 seconds and 25% volume
```

Re-run your program and try it for a few different notes.  Verify that they're correct using the [Online Tone Generator](https://www.szynalski.com/tone-generator/).

**As the frequency increases, what happens to the pitch of the sound?**

### Play a Song
Create a new Python file within your project.  Using the `sounds.sine_tone` function, play several frequency notes to put together a song.  You can make up your own song, or use the [table of frequencies](https://web.archive.org/web/20170815053408/https://pages.mtu.edu/~suits/notefreqs.html) to play a known song.  For example, here's the "alphabet song" (based on [Twinkle Twinkle Little Star](https://en.wikipedia.org/wiki/Twinkle,_Twinkle,_Little_Star)):

```
C4 C4 G4 G4 A4 A4 G4(1/2 note)
F4 F4 E4 E4 D4(1/8th note) D4(1/8th note) D4(1/8th note) D4(1/8th note) C4(1/2 note)
G4 G4 F4 (rest 1/16th note) E4 E4 D4(1/2 note)
G4(1/8th note) G4(1/8th note) G4(1/8th note) F4 (rest 1/16th note) E4 E4 D4(1/2 note)
C4 C4 G4 G4 A4 A4 G4(1/2 note)
F4 F4 E4 E4 D4 D4 C4(1/2 note)
```

A **1/2 note** just means to play at half the duration of your other notes.  You can create a variable called duration and set it to `1/2`, `1/8`, or `1/16` as approrpiate.  All the other notes are **1/4 notes**.

For fun, you might notice there is a "rest" in the song.  A rest means to pause.  We can actually pause our program by importing another software package into our program called `time` (at the top):

```python
import time
```

and calling `time.sleep(1/16)` to pause for one sixteenth of a second.

### Mixing Sounds
A chord effectively mixes to sounds together - the sound waves are added together to create a mixed wave.  

In a new Python file, call this function:

```python
sounds.dtmf_tone(350, 440, 2, volume=0.25)
```

Note that we put two numbers into the function for the frequency instead of just one.  This will cause them to mix together.  We use brackets in Python to store variables that are collections of things (for example, multiple frequencies instead of a single frequency value).  Run this program; does it sound familiar?  Landline telephones use mixed tones (called dual-tones) to represent each button you could push on the phone.

Using these frequency combinations, try writing a program that plays the tones for your phone number.  Interestingly, if you held your computer speaker up to an old telephone and ran this program, it would actually dial that number!

| **Digit** | **Frequency 1** | **Frequency 2** |
|-----------|-----------------|-----------------|
| **1**     | 697             | 1209            |
| **2**     | 697             | 1336            |
| **3**     | 697             | 1477            |
| **4**     | 770             | 1209            |
| **5**     | 770             | 1336            |
| **6**     | 770             | 1477            |
| **7**     | 852             | 1209            |
| **8**     | 852             | 1336            |
| **9**     | 852             | 1477            |
| **0**     | 941             | 1336            |

**If you looked at an audio sound graph like you might find on a stereo system, and saw the following output, what digit would you guess is being dialed on the phone?**

<p align="center">
<img src="https://sparse-plex.readthedocs.io/en/latest/_images/dtmf_4507_periodogram.png" style="max-width:100%;" alt="DTMF Spectrogram">
</p>

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: the frequency program, the song program, the phone number program, `sounds.py` (keep this exact name), and `README.md`.
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (your Python files, `sounds.py`, and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] Each program runs from top to bottom without errors when I run it fresh (including a fresh run after installing `scipy` and `pyaudio`).
- [ ] My frequency program asks for a base frequency and a number of half-steps, and its answers match the note frequency table for both positive and negative steps.
- [ ] My program plays the computed note out loud with `sounds.sine_tone`, and `sounds.py` is saved in my repository.
- [ ] My song program plays a recognizable melody, using different durations (like 1/2 and 1/8 notes) where the song calls for them.
- [ ] My phone-number program plays the correct `dtmf_tone` frequency pair for each digit.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] Every file and function has a comment or docstring explaining its purpose, inputs, and output.
- [ ] My `README.md` answers every bolded question on this page and explains how to run each program.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.

## Note: For Mac Users

If you get an error while trying to install pyaudio using the `pip` command above, you can execute the following commands in a Terminal window:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
/opt/homebrew/bin/brew install portaudio gfortran
CFLAGS="-I/opt/homebrew/include -L/opt/homebrew/lib" python3 -m pip install scipy pyaudio
python3 -m venv .venv
source .venv/bin/activate
```

You may be prompted to enter your password and press enter once or twice by the first command - this is OK!
