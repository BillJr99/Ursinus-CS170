---
layout: assignment
permalink: /Assignments/RespiratoryTracker
title: "CS170: Programming for the World Around Us - Respiratory Tracker"


info:
  coursenum: CS170
  purpose: "Hospital monitors and smart watches estimate breathing rate from noisy sensor signals. In this assignment you write a small piece of that signal processing: you smooth the signal, find each breath and report breaths per minute."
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
        three: The draft is pushed to your assignment repository with the program and `respiratoryexample.csv`, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names do not match what the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your own convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a convention you choose and apply consistently; commit messages describe each change'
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
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is pushed, the repository is empty, or its address does not open
      beginning: 'The work is on GitHub but not as directed: the repository is not the one you created for this assignment, work is split across more than one repository, or the final version exists only on the computer'
      progressing: 'The final work is pushed and visible, with one minor slip: for example a last change was committed but not pushed until after the check, or a link in the README is broken'
      proficient: Your private assignment repository is shared with me, the final work is pushed, it is visible on github.com in a browser, and there is exactly one submission (no duplicate repositories or forks)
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Functions are named `moving_average` and `find_peaks`, the constants are `SAMPLE_RATE`, `WINDOW_SIZE` and `MIN_SPACING`, variables like `times` and `ys` match the page, and any other names follow a convention you choose and apply consistently; commit messages describe each change'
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

In this assignment you write a program that finds a person's breathing rate from a graph of their chest movement. We model that movement as a sine wave:

<p align="center">
<img src="../files/asmt-respiratorytracker/respiratorytracker.png" alt="Respiratory Model as a Sinusoidal Graph" style="max-width:100%;">
</p>

Hospital monitors, smart watches and smart shirts do the same job on wavy, noisy sensor data. They share one problem you will meet here: a program that is fooled by every wiggle counts far too many breaths.

## What to Do

1. Create a private `cs170-respiratorytracker` repository, add me as a collaborator, and clone it (see [Using Git and GitHub](../Modules/Github/Module) and [Creating Your Own Assignment Repository](../Modules/GithubClassroom/Module)). Commit after each working step. Your latest pushed commit is graded.
2. Read the data file into two lists.
3. Smooth the signal with a moving average.
4. Find the peaks.
5. Turn peak gaps into breaths per minute.
6. Print an alert when the rate is low.
7. Write your README, then commit and push.

### Read the File

Download [this file](../files/asmt-respiratorytracker/respiratoryexample.csv) and put it in your project. It is a "comma separated" file: each line holds a time in seconds, a comma, and a value.

```
T,SIN
0,0
0.1,0.207911691
```

The first line is a header that names the columns, so skip it. The data is breathing at 20 breaths per minute (BPM) for 20 seconds, then 12 BPM for 20 seconds, then 15 BPM for 20 seconds. You already know the right answers, which makes them a good test.

A file with a header like `T,Y` (T for time, Y for the value) looks like this:

```
T,Y
0.1,-0.9
0.2,-0.8
0.3,-0.7
```

The header is only there to remind a human reader what order the columns are in. It is not numeric, so skip it when you process the data.

You can read the file in plain Python:

```python
f = open("respiratoryexample.csv")
for line in f: # read each line
    data = line.split(",") # split the data up by the comma into its two parts
    time = data[0] # time is first
    y = data[1] # the sinusoidal value is second
```

Or you can `import csv` and let the library split each line for you. Either is fine.

```python
f = open('respiratoryexample.csv')
csvfile = csv.reader(f)
for row in csvfile:
    time = row[0]
    y = row[1]
```

Then:

1. Count the rows as you read them, and skip the header row.
2. Convert each value with `float`, for example `time = float(time)`.
3. Append each time and each y value to two lists. The lists have the same length, and position `i` in one matches position `i` in the other. These are parallel arrays.

**Commit checkpoint:** once you can print the first few times and y values, commit and push.

### Why the Obvious Peak Finder Fails

A breath is a peak: the chest rises, tops out and falls. The obvious test is "bigger than both neighbors." Real signals are noisy, so let's try it on one breath sampled 10 times a second:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|
| y     | 0.0 | 0.4 | 0.3 | 0.8 | 1.0 | 0.7 | 0.9 | 0.5 | 0.1 | -0.2 |

Index 1 (0.4) beats both neighbors. So does index 4 (1.0), and so does index 6 (0.9). That is three "breaths" in one second, or 180 BPM, for one real breath.

**In your README, explain in your own words why comparing neighbors over-counts breaths on noisy data.**

The fix has three steps: smooth the signal, find local maxima, then keep only the tall, well-spaced ones.

### Step 1: Smooth With a Moving Average

A moving average replaces each value with the average of a small window around it. Small wiggles cancel out, and the slow shape of the breath stays. With a window of 3, the smoothed value at index `i` is the average of `i-1`, `i` and `i+1`. For our series:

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

Predict: how many peaks does the smoothed column have? It rises to one hump at index 5. The fake peaks are gone. The top moved from index 4 to 5, so the times we compute are estimates.

Two choices are yours:

- **The ends.** Index 0 and the last index have no full window. The simplest choice is to smooth only where the whole window fits. Your smoothed list is then shorter and starts at index `window // 2`, so add that offset back when you turn an index into a time. Averaging whatever part of the window fits is also fine. Say which you chose in your README.
- **The window size.** The file has 10 samples per second, so a window of 5 spans half a second. Store it in a named constant such as `WINDOW_SIZE`, and try other sizes.

**In your README: what happens if the window is 100 samples (10 seconds)? Try it and describe what your program reports.**

### Step 2: Find Local Maxima

Loop over the smoothed list. Record index `i` as a candidate peak when:

```python
smooth[i] > smooth[i - 1] and smooth[i] >= smooth[i + 1]
```

The `>=` on one side handles a flat top where two values tie.

### Step 3: Filter the Candidates

Two filters remove what smoothing missed:

- **Height.** Compute `threshold = (max(smooth) + min(smooth)) / 2` and reject any candidate below it. This drops small ripples near the bottom of the wave.
- **Spacing.** Accept a candidate only if it is at least `MIN_SPACING` samples after the last accepted peak (not the last candidate). At 10 samples per second, `MIN_SPACING = 10` means one second, since people rarely breathe faster than that.

**In your README: give one case where the height threshold rejects a false peak that the spacing filter would miss, and one where spacing rejects a false peak that the height threshold would miss.**

### Step 4: Compute the Rate

The gap between neighboring accepted peaks is one full breath. Call the gap `delta`, in samples. The file has `SAMPLE_RATE = 10` samples per second, so:

```
seconds per breath = delta / SAMPLE_RATE
breaths per minute = 60 / (delta / SAMPLE_RATE) = 60 * SAMPLE_RATE / delta
```

Check with a 20 BPM breather: one breath every 3 seconds is 30 samples, and `60 * 10 / 30 = 20`. Print the BPM at each breath, and the time if you like (use your `times` list, and remember the smoothing offset). A loop that remembers the previous peak works, or use numpy's `np.diff()`.

**In your README: at 20 seconds and 40 seconds in, the rate changes, and your estimate is briefly "in between" the two rates. Why?**

### Alert

If the rate drops below 15 (an arbitrary limit for practice, not medical advice), print a warning. On the sample file you should see alerts only in the middle (12 BPM) section.

### Program Structure

You may use this scaffold:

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

Test each function as you write it. Before you touch the real file, try:

```python
print(moving_average([0.0, 0.4, 0.3, 0.8, 1.0, 0.7, 0.9, 0.5, 0.1, -0.2], 3))
```

Compare the output with the table above. Then call `find_peaks` on that smoothed list. Does it find exactly one peak?

Pylint informs your Code Quality score: see the [Code Quality and Linting module](../Modules/Pylint/Module). Named constants, snake_case names and docstrings on both functions get you most of the way.

## What to Turn In

- Push your work to your assignment repository for this assignment. Then paste the repository link in Canvas. There is no ZIP file.
- Files: your program, `respiratoryexample.csv` and `README.md`.
- Names: use the names this page gives (`moving_average`, `find_peaks` and the constants). Where it gives none, name files clearly and keep one convention throughout.
- Leave out build output, `__pycache__`, `.venv`, editor or system files (`.DS_Store`, `.vscode`), old copies, and passwords or keys. A `.gitignore` file keeps them out.
- This is an individual assignment.

Your README answers every bolded question above and states the window size, threshold and minimum spacing you chose, and why. It also says how to run the program and what each function does and needs.

## Self-Check

- [ ] My program runs from top to bottom with `respiratoryexample.csv` in the same folder.
- [ ] `moving_average` matches the worked table on the example list with window 3.
- [ ] `find_peaks` finds exactly one peak in the smoothed example.
- [ ] On the sample file, my program reports about 20, then 12, then 15 BPM, with no hard-coded answers.
- [ ] The low-rate alert prints during the 12 BPM section, and only there.
- [ ] `SAMPLE_RATE`, `WINDOW_SIZE`, `MIN_SPACING` and the alert limit are named constants.
- [ ] I ran pylint and fixed the warnings I understand.
- [ ] Both functions have docstrings with purpose, inputs and return value.
- [ ] My `README.md` answers every bolded question.
- [ ] I committed AND pushed, and my final code, CSV and README are on github.com.
