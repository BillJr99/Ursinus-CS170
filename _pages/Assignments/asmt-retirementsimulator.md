---
layout: assignment
permalink: /Assignments/RetirementSimulator
title: "CS170: Programming for the World Around Us - Retirement Simulator"


info:
  coursenum: CS170
  purpose: "Some questions are too complicated for one formula, such as whether retirement savings will last 30 years in an unpredictable market. In this assignment you use a Monte Carlo simulation, which runs a random experiment thousands of times, first to estimate pi by throwing darts and then to model a retirement portfolio through decades of random market ups and downs."
  points: 100
  goals:
    - To use randomness to simulate natural phenomena
    - To use iteration to repeat long-running simulations
    - To visualize simulations
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan yet
        two: 'A plan with gaps: some steps, but not how you will test them'
        three: 'A clear plan in the README: the steps, the data you need, and how you will check it works'
      - description: Working start
        one: No simulation runs yet
        two: The pi estimator runs but the estimate is wrong, or the retirement part is not started
        three: The pi estimator runs and prints an estimate for a given N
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
        three: The draft is pushed to the GitHub Classroom repository with the Part 1 program, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names do not match what the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your own convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a convention you choose and apply consistently; commit messages describe each change'
  rubric:
    - weight: 10
      description: Pi estimator (Part 1)
      preemerging: There is no pi estimator
      beginning: The program draws points but the estimate is not computed correctly
      progressing: The estimator works, but the points are generated in the wrong range or the count has an off-by-one
      proficient: The program asks for `N`, draws N random points in the square, counts those inside the circle, and prints the estimate of pi (4 times the fraction inside)
    - weight: 6
      description: Pi results table
      preemerging: There is no results table
      beginning: Only one or two values of N are recorded
      progressing: The table has most values of N, or lacks one error column
      proficient: The output table lists the approximation, absolute error and percentage error for N = 100, 1,000, 10,000, 100,000 and 1,000,000
    - weight: 7
      description: Pi README and error plot
      preemerging: Neither is included
      beginning: A sentence of discussion with no plot, or a plot with no discussion
      progressing: The discussion or plot is present, but not both fully
      proficient: The README gives the areas of the square and circle, discusses why accuracy improves as N grows and how percentage error changes, and includes the percentage-error plot
    - weight: 10
      description: Single retirement simulation (Part 2, Step 1)
      preemerging: There is no single simulation
      beginning: The simulation runs but its balance does not change in a sensible way
      progressing: The simulation runs, but spending or the daily change is applied wrongly, or the day and year are not reported
      proficient: The simulation subtracts spending each year, applies a random daily change, and reports the day and year if the money runs out
    - weight: 9
      description: Multiple simulations (Step 2)
      preemerging: There is no multi-trial version
      beginning: A loop repeats the simulation but results are not counted
      progressing: Trials run, but state carries over between trials or only a count is printed
      proficient: Multiple trials re-initialize the balance variables at the start of each trial, and the program prints the number and percentage of successful trials
    - weight: 6
      description: Portfolio history plot (Part 3)
      preemerging: There is no plot
      beginning: The plot data is collected but the plot does not display
      progressing: A plot displays, but axes are unlabeled or only one trial appears
      proficient: A `portfolio_history` plot displays balances over time for the trials, with labeled axes
    - weight: 6
      description: README plot discussion
      preemerging: No discussion is included
      beginning: One sentence about the plot
      progressing: The paragraph is present but only describes, with no explanation
      proficient: The README includes the plot and a paragraph discussing the patterns (for example the spread of outcomes and the trials that run out)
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
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each program, and explains each function you wrote (including the plots); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python programs for Part 1, Part 2 and Part 3, the saved plots, and `README.md` with the results table'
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
      proficient: One file per part (or one sectioned file), with the plots and README in the root of the repository; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a convention you choose and apply consistently (including the program and plot file names); commit messages describe each change'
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

## What to Do

First, accept the GitHub Classroom link and clone your repository. Your instructor gives the link for this term with the assignment. Commit often with clear messages, and push before the deadline. Your latest pushed commit is graded. If Git is new to you, see [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module). Pylint informs your Code Quality score: see [Code Quality and Linting](../Modules/Pylint/Module).

There are three parts: estimate pi (Part 1), simulate one retirement and then many (Part 2), and plot the results (Part 3).

### Part 1: Estimating Pi With Darts

Imagine a unit square (each side is `1`) with a circle inscribed in it, so the circle's diameter is `1`. Throw darts at the board at random. The share of darts that land inside the circle, compared with all the darts thrown, lets us estimate <span>\\(\pi\\)</span>.

**Question: what is the area of the square, and what is the area of the circle?**

[This animation](https://academo.org/demos/estimating-pi-monte-carlo/) shows the idea: the ratio of points inside the circle to points in the square approaches the ratio of the two areas.

Write a program that does the following:

1. Ask the user for the number of darts, `N`.
2. For each dart, use the `random` module to make two random numbers `x` and `y` between 0 and 1. A dart is inside the circle if <span>\\(x^{2} + y^{2} \leq 1\\)</span>.
3. Count the darts inside in a variable `count_inside`.
4. Compute <span>\\(\text{ratio} = \frac{\text{count\_inside}}{N}\\)</span>. This ratio is about <span>\\(\frac{\pi}{4}\\)</span>, because the circle's area is <span>\\(\pi r^2 = \pi \left(\frac{1}{2}\right)^2 = \frac{\pi}{4}\\)</span> and the square's area is 1. Multiply the ratio by 4 to estimate <span>\\(\pi\\)</span>.
5. Print the estimate, the absolute error <span>\\(\text{abs\_error} = \left| \text{approximation} - \pi \right|\\)</span> (use `import math` and `math.pi`, and `abs()` for the absolute value), and the percentage error <span>\\(\text{percent\_error} = \frac{\text{abs\_error}}{\pi} \times 100\\)</span>.
6. Run it for `N` = 100, 1000, 10000, 100000 and 1000000, and record the results in a table with four columns: `N`, the estimate, the absolute error and the percentage error.
7. In Excel or another graphing tool, plot `percent_error` (y-axis) against `N` (x-axis). Use a logarithmic scale for `N` if you can. Save the plot.

Before you run step 6, predict: will the error shrink steadily as `N` grows? Compare your prediction to your table.

**Question: how does the accuracy improve as `N` increases? Why does this happen, and how does the percentage error change with larger `N`?**

### Part 2: Simulating a Retirement

A single formula cannot say whether savings will last 30 years in an unpredictable market. A simulation can: run the experiment with random chance many times and study the pattern of outcomes.

#### Step 1: One Simulation

1. Create these variables: the starting money `M`, the number of years `N`, the yearly spending `S`, the maximum daily gain `P_up` and the maximum daily loss `P_down` (for example, `0.01` is one percent).
2. Simulate `N` years of 365 days each.
3. At the start of each year, subtract `S`. If the money is negative, print that the person ran out of money and leave both loops.
4. For each day, pick a random percentage between `-P_down` and `P_up` and apply it to the money. If the money goes negative, print that the person ran out and leave both loops.
5. At the end of each year, print the money left. If the money ran out, print the day and year. If all `N` years finish, print the final amount.

Run it with `M = 100,000`, `N = 30`, `S = 10,000`, `P_up = 0.5%` and `P_down = 0.5%`, and record the result.

#### Step 2: Many Simulations

1. Ask the user for `k`, the number of simulations. Put a loop around your double loop, and set the variables from step 1 again at the start of each trial so every trial starts fresh.
2. Make an empty list `portfolio_history`. In each trial, make an empty list `daily_balances` and append the balance after each day. If the money goes negative, stop adding and go to the next trial. After each trial, append `daily_balances` to `portfolio_history`.
3. Count the trials that end with positive money and the trials that run out.
4. Print the number of successful trials and the percentage: <span>\\(\text{Percentage Positive} = \frac{\text{Positive Outcomes}}{k} \times 100\\)</span>.

Run `k = 100,000` trials with the same conditions as Step 1, and record the number and percentage of successes.

### Part 3: Plot the Results

Use this function to plot every trial, and pass it `portfolio_history` after your trials finish:

```python
import matplotlib.pyplot as plt

def plot_portfolio_balances(portfolio_history):
    """
    Plots portfolio balances for all trials.

    Parameters:
    - portfolio_history: List of lists, where each sublist contains daily balances for a single trial.
    """
    for trial in portfolio_history:
        plt.plot(trial, alpha=0.5, linewidth=0.8)  # Plot each trial's daily balances
    plt.xlabel('Day')
    plt.ylabel('Portfolio Balance')
    plt.title('Portfolio Balances Across All Trials')
    plt.grid(True)
    plt.show()
```

Install `matplotlib` like this:

```
python3 -m venv .venv
source .venv/bin/activate
.venv/bin/python3 -m pip install matplotlib
```

On some computers, the last command is:

```
.venv/Scripts/python -m pip install matplotlib
```

Save the plot. Then write a short paragraph about the patterns you see and how often portfolios go negative.

## What to Turn In

- Push your work to the GitHub Classroom repository for this assignment. There is no ZIP file. If Canvas posts a link, you may also paste your repository URL there.
- Files: the Python programs for Parts 1, 2 and 3, the saved plots (percentage error from Part 1, and portfolio balances from Part 3), and `README.md` with your results table.
- Names: use the names this page gives (such as `portfolio_history`). Where it gives none, name files clearly and keep one convention throughout.
- Leave out build output, `__pycache__`, `.venv`, editor or system files (`.DS_Store`, `.vscode`), old copies, and passwords or keys. A `.gitignore` file keeps them out.
- This is an individual assignment.

Your README holds:

- the Part 1 results table and the percentage-error plot
- your answers to the bolded questions
- the Part 2 results from Steps 1 and 2
- the portfolio plot and your paragraph about it
- how to run each program, and what each function does and needs

## Self-Check

- [ ] Each program runs from top to bottom on a fresh run, after installing `matplotlib`.
- [ ] My pi estimator asks for `N`, and my table covers N = 100, 1,000, 10,000, 100,000 and 1,000,000 with the estimate, absolute error and percentage error.
- [ ] My single simulation subtracts spending each year, applies a random daily change, and reports the day and year if the money runs out.
- [ ] My many-trial version resets the variables each trial, and prints the number and percentage of successes.
- [ ] The portfolio plot displays, and my README includes it and the percentage-error plot.
- [ ] I ran pylint and fixed the warnings.
- [ ] Every function has a comment or docstring with purpose, inputs and output.
- [ ] My `README.md` answers every bolded question and includes the plot paragraph.
- [ ] I committed AND pushed, and I can see my final version on github.com.
