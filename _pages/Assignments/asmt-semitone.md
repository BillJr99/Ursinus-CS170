---
layout: assignment
permalink: /Assignments/Semitone
title: "CS170: Programming for the World Around Us - Semitone Note Generator"


info:
  coursenum: CS170
  purpose: "Music is math. In this assignment we turn one formula into a program that finds the frequency of any note, then use it to play a song and to dial a phone number by sound."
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: '`sounds.py` keeps that exact name, the result variable is called `frequency`, and any other names follow a convention you choose and apply consistently (including the other program file names); commit messages describe each change'
    - weight: 10
      description: Revision from the first draft
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - music
  - math
  
---

## What to Do

Plan to work in five small parts. Each part ends with something you can run or hear, so you always know whether it works before you move on.

### Part 0: Set Up GitHub

1. Accept the assignment with the GitHub Classroom link and clone your repository. Your instructor gives the link for this term with the assignment.
2. Commit early and often with a message that says what changed, and push before the deadline. Your latest pushed commit is what we grade.
3. New to Git? The [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk through it.
4. We also run pylint on your code. The [Code Quality and Linting module](../Modules/Pylint/Module) shows how to run it and read its output.

### Part 1: Calculate the Frequency

We start with the formula. Concert A (known as A4) is 440 Hz, and you can hear it on the [Online Tone Generator](https://www.szynalski.com/tone-generator/). Given a base frequency and a number of half-steps above or below it, the new frequency is:

<span>\\(pitch = base \times (2^{\frac{1}{12}})^{step}\\)</span>

Here are three worked examples, with a base of 440:

- One half-step above A4 is A#4: <span>\\(440 \times (2^{\frac{1}{12}})^{1} = 466.16\\)</span>
- Two half-steps above A4 is B4: <span>\\(440 \times (2^{\frac{1}{12}})^{2} = 493.88\\)</span>
- One half-step below A4 is G#4: <span>\\(440 \times (2^{\frac{1}{12}})^{-1} = 415.3\\)</span>

You can check any answer against this [table of notes and frequencies](https://auditoryneuroscience.com/index.php/book/export/html/39).

Now let's write the program.

1. Create a new Python file in your repository.
2. Ask the user for the base frequency, and turn what they type into a number. The `input` function always gives you text, so convert it:

   ```python
   # First, print a prompt to the screen to ask the user for a value, and store what they type into a variable called base
   base = input("Please enter the base frequency as a whole number (example: 440):")

   # Since we know this should be a whole number, convert the variable's value to an integer
   base = int(base)
   ```

3. Do the same for the number of half-steps. A step can be negative, so type `-1` when you test it.
4. Compute the new frequency in a variable called `frequency`, and print it. The Python operators you need are `*` to multiply, `/` to divide, `+` to add, `-` to subtract and `**` to raise to a power.
5. Predict first: what should your program print for a base of 440 and a step of `-1`? Then run it and check the table.

### Part 2: Play the Note

1. In your terminal window (not in your code), install the sound libraries:

   ```
   python3 -m pip install scipy pyaudio
   ```

   On a Mac, if that fails, see the note at the end of this page.
2. Download [sounds.py](../files/asmt-semitone/sounds.py) and save it in your project folder. Check that you can see `sounds.py` beside your program.
3. Add this line at the top of your program:

   ```python
   # import code into my program that I can use
   import sounds
   ```

4. Add this line at the bottom:

   ```python
   sounds.sine_tone(frequency, 1, volume=0.25) # play the given frequency for 1 seconds and 25% volume
   ```

5. Run it for a few notes, and compare what you hear with the Online Tone Generator.

**As the frequency increases, what happens to the pitch of the sound?** Answer this in your README.

### Part 3: Play a Song

1. Create a new Python file in your project.
2. Use `sounds.sine_tone` to play a song. You can make up your own, or look up notes in the [frequency table](https://auditoryneuroscience.com/index.php/book/export/html/39). Here is the "alphabet song" (the tune of [Twinkle Twinkle Little Star](https://en.wikipedia.org/wiki/Twinkle,_Twinkle,_Little_Star)):

   ```
   C4 C4 G4 G4 A4 A4 G4(1/2 note)
   F4 F4 E4 E4 D4(1/8th note) D4(1/8th note) D4(1/8th note) D4(1/8th note) C4(1/2 note)
   G4 G4 F4 (rest 1/16th note) E4 E4 D4(1/2 note)
   G4(1/8th note) G4(1/8th note) G4(1/8th note) F4 (rest 1/16th note) E4 E4 D4(1/2 note)
   C4 C4 G4 G4 A4 A4 G4(1/2 note)
   F4 F4 E4 E4 D4 D4 C4(1/2 note)
   ```

3. A 1/2 note is played for half as long as your other notes. All the other notes are 1/4 notes. Make a variable called `duration` and set it to `1/2`, `1/8` or `1/16` as the song needs.
4. A rest is a pause. Add `import time` at the top, and call `time.sleep(1/16)` to pause for a sixteenth of a second.

### Part 4: Mix Sounds

A chord mixes two sounds: the sound waves add together into one wave. Landline telephones use mixed tones (dual-tones) for each button.

1. Create a new Python file and call this function:

   ```python
   sounds.dtmf_tone(350, 440, 2, volume=0.25)
   ```

   We pass two frequencies, so the function mixes them. Does it sound familiar?
2. Use the table below to write a program that plays the tones for your phone number. If you held your computer speaker up to an old telephone, it would dial that number!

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

**If you looked at an audio sound graph like you might find on a stereo system, and saw the following output, what digit would you guess is being dialed on the phone?** Answer this in your README.

<p align="center">
<img src="https://sparse-plex.readthedocs.io/en/latest/_images/dtmf_4507_periodogram.png" style="max-width:100%;" alt="DTMF Spectrogram">
</p>

## What to Turn In

1. Push your work to the repository GitHub Classroom created for you. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link, you may also paste your repository URL there to confirm.
2. Put these files in the repository: the frequency program, the song program, the phone number program, `sounds.py` (keep this exact name) and `README.md`.
3. Use the file and function names this page gives. Where it gives none, choose clear names and use the same convention throughout.
4. Leave out build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old copies of your files, and passwords or keys. A `.gitignore` file keeps these out.
5. Write the `README.md`. Answer both bolded questions, say in a few paragraphs what you did and how, and say how to install and run each program, including what it asks the user to type. Describe each function you wrote: what would you have wished to know if another student had given it to you?
6. Submit a first draft by its due date too, by pushing what you have. You will get feedback to use in your final draft.

This is an individual assignment.

## Self-Check

If you can check every box, you are in great shape.

- [ ] Each program runs from top to bottom without errors on a fresh run, after installing `scipy` and `pyaudio`.
- [ ] My frequency program asks for a base frequency and a number of half-steps, and its answers match the table for positive and negative steps.
- [ ] My program plays the computed note out loud, and `sounds.py` is in my repository.
- [ ] My song plays a recognizable melody, with different durations (like 1/2 and 1/8 notes) where the song calls for them.
- [ ] My phone number program plays the correct pair of frequencies for each digit.
- [ ] I ran pylint and addressed the warnings.
- [ ] Every file and function has a comment or docstring giving its purpose, inputs and output.
- [ ] My `README.md` answers both bolded questions and explains how to run each program.
- [ ] I committed and pushed my work, and I can see my final version on github.com.

## Note for Mac Users

If installing `pyaudio` with `pip` fails, run these commands in a Terminal window. The first may ask for your password. That is fine.

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
/opt/homebrew/bin/brew install portaudio gfortran
CFLAGS="-I/opt/homebrew/include -L/opt/homebrew/lib" python3 -m pip install scipy pyaudio
python3 -m venv .venv
source .venv/bin/activate
```
