---
layout: assignment
permalink: /Assignments/RespiratoryTracker
title: "CS170: Programming for the World Around Us - Respiratory Tracker"


info:
  coursenum: CS170
  points: 100
  goals:
    - To design computing solutions to math and scientific through numeric processing
    - To use lists to store and analyze data
    - To create parallel arrays to represent associated data
    - To iterate over lists of data
    - To smooth and filter noisy signal data prior to analysis
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan yet
        two: 'A plan with gaps: some steps, but not how you will test them'
        three: 'A clear plan in the README: the steps, the data you need, and how you will check it works'
      - description: Working start
        one: The program does not read the file yet
        two: The file is read but the lists or the moving average are wrong
        three: The CSV is read into parallel lists (header skipped) and the first times and y values print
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
        three: The draft is pushed to the GitHub Classroom repository with the program and `respiratoryexample.csv`, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names ignore the names the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
  rubric:
    - weight: 7
      description: Read the CSV into parallel lists
      preemerging: The file is not read
      beginning: The file is opened but the lists are not filled correctly
      progressing: The data is read, but the header is not skipped or one column is left as text
      proficient: The program reads `respiratoryexample.csv`, skips the header row, converts each value with `float()`, and fills parallel `times` and `ys` lists
    - weight: 8
      description: '`moving_average` function'
      preemerging: There is no `moving_average` function
      beginning: The function returns a list, but the averages are incorrect
      progressing: The averages are right in the middle but wrong at the ends of the list
      proficient: '`moving_average(values, window)` returns the values in the page''s worked example table for the example list and window 3, and handles the ends of the list'
    - weight: 8
      description: '`find_peaks` function and threshold'
      preemerging: There is no peak detection
      beginning: Local maxima are found with no threshold, so noise adds false peaks
      progressing: Peaks are found, but the threshold is hard-coded or one extra peak appears in the worked example
      proficient: '`find_peaks` finds local maxima above a height threshold computed from the smoothed data (halfway between max and min), and returns exactly one peak for the worked example'
    - weight: 6
      description: Minimum spacing filter
      preemerging: There is no spacing filter
      beginning: A spacing value is defined but not used
      progressing: A spacing filter exists but allows duplicates in some cases
      proficient: Candidate peaks closer together than `MIN_SPACING` samples are rejected, so only one peak is kept per breath
    - weight: 9
      description: Respiratory rate
      preemerging: No rate is reported
      beginning: BPM is computed but the values are wrong for most segments
      progressing: BPM is computed, but one segment is off or the output is missing the time
      proficient: BPM is computed from the gap between neighboring peaks (`60 * SAMPLE_RATE / delta`) and reports approximately 20, then 12, then 15 BPM on the sample file, with no hard-coded answers
    - weight: 5
      description: Low-rate alert
      preemerging: There is no alert
      beginning: The alert prints for the wrong segment
      progressing: The alert prints, but also at a boundary where it should not
      proficient: An alert prints for the 12 BPM section and only there, using a named limit
    - weight: 3
      description: Named constants
      preemerging: No constants are used
      beginning: Most values are magic numbers
      progressing: Most are named; one value is a magic number
      proficient: '`SAMPLE_RATE`, `WINDOW_SIZE`, `MIN_SPACING` and the alert limit are named constants at the top, not magic numbers'
    - weight: 8
      description: README questions and chosen parameters
      preemerging: No questions are answered
      beginning: One or two questions are answered
      progressing: Three questions or the parameters are answered well; the rest are thin
      proficient: The README answers all four bolded questions (why naive neighbor comparison over-counts, a too-large window, height versus spacing filters, and the rate boundaries) and states the window size, threshold and minimum spacing used and why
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
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each program, and explains each function you wrote (including the window size, threshold and minimum spacing you settled on, and why); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The program, `respiratoryexample.csv`, and `README.md`'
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
      proficient: Constants come first, then functions, then the main flow; the CSV is next to the program so a fresh clone runs; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Functions are named `moving_average` and `find_peaks`, the constants are `SAMPLE_RATE`, `WINDOW_SIZE` and `MIN_SPACING`, variables like `times` and `ys` match the page, and any other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
    - weight: 10
      description: Use of first-draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - numeric
  - scientific
  - functions
  - iteration
  
---

Take a deep breath - inhale, and exhale!  It's nice when a homework assignment starts out that way.  Could you feel your shoulders rise and fall like a wave?  Indeed, our respiratory patterns are sinusoidal.  In, and out; up, and down; over and over again.  Count how many breaths you take in a minute.  How did you do it?  Chances are, you counted once for every inhale, or once for every exhale, over 60 seconds.  Your breathing might have sped up and slowed down during that time, but in general, you have an idea of how many "breaths per minute" you took.

In this assignment we'll write a computer program to track one's respiratory rate by analyzing a graph of their chest wall movement.  We will model this movement as a sine wave, such as the one below:

<p align="center">
<img src="../files/asmt-respiratorytracker/respiratorytracker.png" alt="Respiratory Model as a Sinusoidal Graph" style="max-width:100%;">
</p>

This is a real problem!  Hospital respiratory monitors, smart watches, and even smart fabric shirts estimate breathing rate from exactly this kind of wavy, noisy sensor signal  - and they all face the same challenge you will face here: real signals wiggle, and a program that is fooled by every wiggle will count far too many breaths.  By the end of this assignment you will have written a small but genuine piece of biomedical signal processing.

## Getting Started with GitHub

Accept the assignment invitation link and clone your repository to your computer (see the course modules on [Using Git and GitHub](../Modules/Github/Module) and [GitHub Classroom](../Modules/GithubClassroom/Module) if you'd like a refresher).  As you complete each step below, `git add`, `git commit`, and `git push`  - your latest pushed commit is what is graded, and committing after each working step gives you a safety checkpoint to return to.

## What to Do
Download [this file](../files/asmt-respiratorytracker/respiratoryexample.csv) containing time and a sinusoidal model of chest wall rise.  Add it to your project.  This is a "comma separated file," meaning that each line contains the time and the value, in this format:

```
T,Y
0.1,-0.9
0.2,-0.8
0.3,-0.7
```

Each line contains the time (in seconds), followed by a comma, followed by the value at that time.  The first line is called the "header" line and it contains the titles (T for time and Y for the value).  We'll skip that line when we process, since it's not numeric data (it's just there as a convenience for the human, to remember what order the data is in!).

This particular file represents breathing at a rate of 20 breaths per minute (BPM) for 20 seconds, followed by a respiratory rate of 12 BPM for 20 seconds, followed by a respiratory rate of 15 BPM for 20 seconds.  That means you already know the answers your program should produce  - a luxury that real programmers create for themselves all the time by testing on data with a known answer first!

### Reading the File
You could open this file and process it in pure Python:

```python
f = open("respiratoryexample.csv")
for line in f: # read each line
    data = line.split(",") # split the data up by the comma into its two parts
    time = data[0] # time is first
    y = data[1] # the sinusoidal value is second
```

However, there is a convenience library called `csv` for "comma separated values" that does some of the work for you.  Begin by importing the `csv` library, and you can do this instead:

```python
f = open('respiratoryexample.csv')
csvfile = csv.reader(f)
for row in csvfile:
    time = row[0]
    y = row[1]
```

This doesn't look like much of a savings at first, but sometimes CSV files contain commas in the data, or have other formatting considerations, that the library takes care of automatically.  You may choose either approach.

#### Skipping the Header Row
Next, add a variable to track how many rows you have read.  Increment it each time through the loop.  Only extract the `time` and `y` values if this is not the header row.

#### Converting the Values to Numeric Variables
You can convert your `time` and `y` values to numeric variables using the `float` function, for example:

```python
time = float(time)
```

#### Reading the Data into a List
Create two `list` variables to hold the times and the y values; within your loop as you read the file row-by-row, append the time and the y value to your lists.  They will have the same length, and each item in one list corresponds to the item at the same position in the other.  This is called a set of "parallel arrays."

**Commit checkpoint:** once you can print the first few times and y values, `git commit` and `git push`!

### Detecting Breaths: Why the Obvious Approach Fails

A breath shows up in our data as a *peak*: the chest rises, tops out, and falls.  If we can find the position of every peak, then the time between neighboring peaks is the length of one breath, and we can turn that into breaths per minute.

The obvious way to find a peak is to look for any point that is bigger than both of its neighbors.  Let's see why that isn't good enough.  Real breathing signals are *noisy*  - the sensor jitters, the person shifts in their chair  - so the graph wiggles a little on its way up and down.  Consider this small series of y values, sampled 10 times per second, where a person takes **one** breath:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|
| y     | 0.0 | 0.4 | 0.3 | 0.8 | 1.0 | 0.7 | 0.9 | 0.5 | 0.1 | -0.2 |

Scan along and apply the "bigger than both neighbors" rule:

- Index 1 (0.4) is bigger than 0.0 and 0.3  - counted as a peak!
- Index 4 (1.0) is bigger than 0.8 and 0.7  - counted as a peak!
- Index 6 (0.9) is bigger than 0.7 and 0.5  - counted as a peak!

Three "breaths" in one second of data  - that's 180 BPM, when the true answer is one breath.  The little wiggles at indices 1 and 6 are just noise on the way up and down the *real* peak at index 4.  A hospital monitor that triple-counted breaths would be worse than useless.

**In your README: explain in your own words why the naive neighbor-comparison approach over-counts breaths on noisy data.**

We'll defeat the noise with a three-step algorithm used (in fancier forms) by real signal-processing software:

1. **Smooth** the signal with a moving average, so tiny wiggles average away.
2. **Find local maxima** in the smoothed signal.
3. **Filter** the candidate peaks, keeping only those that are tall enough (a height threshold) and far enough apart (a minimum spacing).

### Step 1: Smooth the Signal with a Moving Average

A *moving average* replaces each value with the average of a small window of values around it.  Averaging cancels out small random wiggles (some are a little high, some a little low) while preserving the big slow shape of the breath.

With a window size of 3, the smoothed value at index `i` is the average of the values at `i-1`, `i`, and `i+1`.  Let's compute it for the noisy series above (rounding to two decimals):

| index | window values | smoothed value |
|-------|----------------------|------|
| 1 | (0.0 + 0.4 + 0.3) / 3 | 0.23 |
| 2 | (0.4 + 0.3 + 0.8) / 3 | 0.50 |
| 3 | (0.3 + 0.8 + 1.0) / 3 | 0.70 |
| 4 | (0.8 + 1.0 + 0.7) / 3 | 0.83 |
| 5 | (1.0 + 0.7 + 0.9) / 3 | 0.87 |
| 6 | (0.7 + 0.9 + 0.5) / 3 | 0.70 |
| 7 | (0.9 + 0.5 + 0.1) / 3 | 0.50 |
| 8 | (0.5 + 0.1 + (-0.2)) / 3 | 0.13 |

Look at the smoothed column: it rises steadily to a *single* hump at index 5 and falls away.  The fake peaks at indices 1 and 6 are gone!  (The exact top shifted from index 4 to index 5  - a small price to pay, and one reason the timestamps we compute are estimates.)

Two details to decide in your implementation:

- **The ends of the list.**  Index 0 has no left neighbor and the last index has no right neighbor, so a full window doesn't fit there.  The simplest correct choice is to only compute smoothed values where the whole window fits (so your smoothed list is a bit shorter, starting at index `window // 2`).  Just remember the offset when you convert a smoothed index back to a time!  Averaging "whatever part of the window fits" is also acceptable  - describe your choice in your README.
- **The window size.**  Our file has 10 samples per second.  A window of 5 samples averages over half a second  - long enough to erase jitter, short enough not to blur two breaths together.  Make it a named constant like `WINDOW_SIZE` and experiment.

**In your README: what happens if the window is too big  - say, 100 samples (10 seconds)?  Try it and describe what your program reports.**

### Step 2: Find Local Maxima in the Smoothed Signal

Now the neighbor rule works: loop over the smoothed list, and record index `i` as a *candidate peak* whenever

```python
smooth[i] > smooth[i - 1] and smooth[i] >= smooth[i + 1]
```

(The `>=` on one side handles small flat tops, where two equal values sit at the summit.)  Collect the candidate indices in a list.

### Step 3: Filter the Candidates by Height and Spacing

Smoothing removes most noise, but two safety filters make the detector robust  - this is what separates a toy from an instrument:

- **Height threshold**: a genuine inhale rises well above the middle of the signal.  Compute the midpoint `threshold = (max(smooth) + min(smooth)) / 2` and reject any candidate whose smoothed value is below it.  This discards leftover ripples near the bottom of the wave.  (This is a simple form of what signal-processing folks call *prominence*  - demanding that a peak stand tall over its surroundings.)
- **Minimum spacing**: even a fast breather rarely exceeds one breath per second, so two true peaks can't be 3 samples apart.  Walk through your candidates in order and accept a candidate only if it is at least `MIN_SPACING` samples after the *last accepted* peak (with 10 samples per second, `MIN_SPACING = 10`  - one second  - is a sensible floor).  In medicine and electronics this waiting time is called a *refractory period*.

**In your README: give one situation where the height threshold rejects a false peak that the spacing filter would miss, and one where the spacing filter rejects a false peak that the height threshold would miss.**

### Step 4: Compute the Respiratory Rate

Now your accepted peaks mark one inhale each, so the gap between neighboring accepted peaks is one full breath  - no doubling needed.  For each pair of neighboring accepted peak indices, the difference `delta` is measured in samples.  Our file samples 10 rows per second (`SAMPLE_RATE = 10`), so:

```
seconds per breath = delta / SAMPLE_RATE
breaths per minute = 60 / (delta / SAMPLE_RATE) = 60 * SAMPLE_RATE / delta
```

For example, a 20 BPM breather breathes every 3 seconds, which is 30 samples: `60 * 10 / 30 = 20` BPM.  Check!  Print the estimated BPM at each breath (you may also print the time at which it occurred, using your parallel `times` list).  You can compute the deltas with a loop that remembers the previous accepted peak, or by handing your list of accepted peak indices to numpy's `np.diff()`, which returns the differences between neighboring values as a new list.

**In your README: at the boundaries where the respiratory rate changes (20 seconds and 40 seconds in), your estimate will be briefly "in between" the two rates.  Why?**

#### Alerting
Respiratory monitors should alert if the respiratory rate goes too low or too high.  If the respiratory rate drops below 15 (an arbitrary non-medical limit, just for experimentation!), print a warning to the screen.  With the sample file, you should see alerts during the middle (12 BPM) section only.

## Program Structure
Your final program might look something like this  - you are welcome to use this scaffold directly:

```python
"""Respiratory rate tracker: estimates breaths per minute from chest wall data."""
import csv

SAMPLE_RATE = 10   # samples per second in the data file
WINDOW_SIZE = 5    # moving average window, in samples
MIN_SPACING = 10   # accepted peaks must be at least this many samples apart
LOW_RATE_ALERT = 15  # alert if BPM falls below this


def moving_average(values, window):
    """Return a new list of the window-sized moving average of values.

    The result is shorter than values, because the smoothed series
    starts where a full window first fits (offset window // 2).
    """
    smoothed = []
    # TODO: loop so that a full window fits at each position:
    #   for each valid center position, sum the window values,
    #   divide by window, and append to smoothed
    return smoothed


def find_peaks(values, threshold, min_spacing):
    """Return a list of indices of peaks in values.

    A peak is a local maximum (bigger than its left neighbor,
    at least as big as its right neighbor) whose value is at
    least threshold, and which is at least min_spacing samples
    after the previously accepted peak.
    """
    peaks = []
    # TODO: loop from 1 to len(values) - 1:
    #   1) check the local maximum condition
    #   2) check values[i] >= threshold
    #   3) check i is at least min_spacing after the last accepted peak
    #      (careful: compare against the last ACCEPTED peak, not the
    #       last candidate!)
    return peaks


# TODO: read the CSV file into parallel lists: times and ys
#   - skip the header row
#   - convert each value with float() before appending

# TODO: smooth the ys with moving_average(ys, WINDOW_SIZE)

# TODO: compute the threshold from the smoothed values:
#   threshold = (max(smoothed) + min(smoothed)) / 2

# TODO: call find_peaks(smoothed, threshold, MIN_SPACING)

# TODO: for each pair of neighboring peak indices, compute
#   delta (in samples) and bpm = 60 * SAMPLE_RATE / delta;
#   print the bpm (and, if you like, the time it occurred,
#   remembering the smoothing offset of WINDOW_SIZE // 2)

# TODO: if bpm < LOW_RATE_ALERT, print an alert
```

Test each function as you write it!  For example, before touching the real file, try:

```python
print(moving_average([0.0, 0.4, 0.3, 0.8, 1.0, 0.7, 0.9, 0.5, 0.1, -0.2], 3))
```

and check the output against the worked table above.  Then try `find_peaks` on that smoothed list and confirm it finds exactly one peak.  This is exactly how the graders will reason about your code, and exactly how professionals build confidence in theirs.

## Code Quality

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to install it, run it (`pylint yourprogram.py`), and read its output.  Named constants like `SAMPLE_RATE`, snake_case variable names, and docstrings on your two functions will get you most of the way there.

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: your program, `respiratoryexample.csv`, and `README.md` (stating the window size, threshold and minimum spacing you chose).
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` for your project in your repository, and commit and push all of your files to GitHub; your latest pushed commit is your submission.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program  - including the window size, threshold, and minimum spacing you settled on, and why.  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

- [ ] My program runs top-to-bottom without errors with `respiratoryexample.csv` in the same folder.
- [ ] `moving_average` returns the values in the worked example table above when given the example list and window 3.
- [ ] `find_peaks` finds exactly one peak in the worked example's smoothed data.
- [ ] On the sample file, my program reports approximately 20, then 12, then 15 BPM  - with no hard-coded answers.
- [ ] The low-rate alert prints during the 12 BPM section, and only there.
- [ ] `SAMPLE_RATE`, `WINDOW_SIZE`, `MIN_SPACING`, and the alert limit are named constants, not magic numbers.
- [ ] I ran `pylint` and fixed the warnings I understand (and asked about the ones I don't).
- [ ] Both functions have docstrings stating purpose, inputs, and return value.
- [ ] My `README.md` answers every bolded question on this page and explains how to run the program.
- [ ] I committed AND pushed, and my final version (code, CSV, and README) is visible on github.com.
