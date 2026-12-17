---
layout: assignment
permalink: /Assignments/RetirementSimulator
title: "CS170: Programming for the World Around Us - Retirement Simulator"


info:
  coursenum: CS170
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
        three: The draft is pushed to the GitHub Classroom repository with the Part 1 program, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names ignore the names the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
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
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (including the program and plot file names); commit messages describe each change'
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

## Purpose

How do scientists and financial planners answer questions that are too complicated to solve with a single formula - like "will my retirement savings last 30 years in an unpredictable market?"  One powerful answer is simulation: use a computer to run an experiment with random chance thousands of times, and study the pattern of outcomes.  In this assignment, you will use that technique (called a Monte Carlo simulation) first to estimate the value of pi by "throwing darts," and then to model a retirement portfolio through decades of random market ups and downs - the same kind of analysis real financial planning tools perform.

## Getting Started with GitHub

Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

## Part 1: Simulating Pi with a Monte Carlo Simulation

For this experiment, you will simulate "dart throwing" using a Monte Carlo simulation to approximate the value of <span>\\(\pi\\)</span>. Imagine a unit square with a circle inscribed.  The diameter of the circle is `1`, since the length of a side of the unit square (in which the circle is inscribed) is `1`. When throwing darts randomly at the board, the proportion of darts that land inside the circle compared to the total number of darts thrown can be used to approximate <span>\\(\pi\\)</span>!

**Question: what is the area of the square, and what is the area of the circle?**

See [this article](https://academo.org/demos/estimating-pi-monte-carlo/) for an animation showing the estimation of the value of <span>\\(\pi\\)</span> as the ratio of the number of points that fall inside of the area of the circle to the number of points that fall inside the area of the square.  This will be approximately equal to the area of the circle you identified above!

## Task Instructions

1. **Generate Random Dart Throws**:
   - For each dart (iteration), generate two random numbers `x` and `y` between 0 and 1. These represent the coordinates of the dart.
   - Use the Python `random` module to generate these random values.

2. **Simulate N Dart Throws**:
   - Ask the user to input the number of darts to throw, `N`.
   - Simulate `N` dart throws, and for each dart, calculate whether it lands inside the circle. A dart lands inside the circle if <span>\\(x^{2} + y^{2} \leq 1\\)</span>.

3. **Calculate Approximation of Pi**:
   - Count the number of darts that land inside the circle (a variable called `count_insde`).
   - Compute the ratio of darts inside the circle to the total darts thrown: <span>\\(\text{ratio} = \frac{\text{count\_inside}}{N}\\)</span>
   - This ratio corresponds to <span>\\(\frac{\pi}{4}\\)</span> because the area of the circle is <span>\\(\pi r^2 = \pi \left(\frac{1}{2}\right)^2 = \frac{\pi}{4}\\), and the area of the square is 1.
   - Multiply the result by 4 to approximate <span>\\(\pi\\)</span>.

4. **Calculate Error**:
   - Print the approximate value of <span>\\(\pi\\)</span>, the absolute error (`abs_error`): <span>\\(\text{abs\_error} = \left| \text{approximation} - \pi \right|\\)</span>
   - To get the value of <span>\\(\pi\\)</span>, you can `import math` and use `math.pi`
   - To calculate the absolute value of `abs_error`, you can execute `abs_error = abs(abs_error)`
   - Calculate and print the percentage error (`percent_error`): <span>\\(\text{percent\_error} = \frac{\text{abs\_error}}{\pi} \times 100\\)</span>

5. **Run the Experiment**:
   - Perform the simulation for `N` = 100, 1000, 10000, 100000 and 1000000.
   - Record the percentage error for each `N`.

6. **Plot the Results**:
   - Using Microsoft Excel or another graphing tool, manually create a plot of `percent_error` on the y-axis versus `N` on the x-axis). Use a logarithmic scale for `N` if available.
   - Include your plot as part of your submission.

## Submission Requirements

1. **Output Table**:
   - Record the results for `N` = 100, 1000, 10000, 100000, and 1000000 in a table, including:
     - The value of `N`
     - The approximated value of <span>\\(\pi\\)</span>
     - The absolute error
     - The percentage error

2. **Graph**:
   - Include a plot of percentage error versus `N`.

**Question: How does the accuracy of the approximation improves as `N` increases? Discuss why this happens and how the percentage error changes with larger `N`.**
   
## Part 2: Simulating a Retirement Scenario

In this experiment, you will simulate the effect of daily market fluctuations on an individual’s finances over a number of years. This simulation will incorporate random market gains and losses, annual spending, and the possibility of running out of money. You will then expand this simulation to analyze the probability of financial success over many iterations, express the results as a percentage, and visualize the portfolio balance for all trials.

---

### Step 1: Single Simulation

1. **Initialize Starting Conditions**:
   - Create and initialize the following variables:
     - Starting amount of money (`M`).
     - Number of years to simulate (`N`).
     - Annual spending amount (`S`).
     - Maximum daily percentage market gain (`P_up`), i.e. `0.01` for one percent.
     - Maximum daily percentage market loss (`P_down`), i.e. `0.01` for one percent.

2. **Simulate Over Years**:
   - Simulate `N` years, with each year containing 365 days.
   - At the beginning of each year:
     - Subtract `S` (annual spending) from the total amount of money.
     - If the amount becomes negative, print that the individual has run out of money and exit both loops.

3. **Simulate Daily Market Fluctuations**:
   - For each day of the year:
     - Generate a random percentage between `-P_down` and `P_up`.
     - Apply this percentage change to the current amount of money.
     - If the total amount of money becomes negative on any day, print that the individual has run out of money and exit both loops.

4. **Output Results**:
   - At the end of each year, print the total amount of money remaining.
   - If the simulation ends early due to running out of money, print the day and year when it occurred.
   - If the simulation completes all `N` years, print the final total amount of money.

### Step 2: Multiple Simulations

1. **Extend the Program**:
   - Modify your program to simulate this process `k` times, where `k` is another variable provided by the user.  Put a loop around your double loop code, and be sure to re-initialize your variables above in this outer loop, so that you start fresh for each trial.

2. **Track Outcomes**:
   - Track the portfolio balances for each trial using an array of arrays:
     - Create an empty list called `portfolio_history`.
     - During each trial, create an empty list `daily_balances` to store the portfolio balance for each day.
     - Append `daily_balances` to `portfolio_history` after each trial.

3. **Count Outcomes**:
   - Track how many simulations result in a positive amount of money at the end of `N` years.
   - Track how many simulations result in the individual running out of money.
   - Calculate and print the percentage of successful trials: <span>\\(\text{Percentage Positive} = \frac{\text{Positive Outcomes}}{k} \times 100\\)</span>.

4. **Output Statistics**:
   - Print the number of successful trials (positive outcomes).
   - Print the percentage of successful trials.

---

### Part 3: Visualizing Results

1. **Plot Portfolio Balances**:
   - Use the provided function below to plot the portfolio balance for all trials:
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
   - After building your `portfolio_history` list, pass it as an argument to this function to create the plot.

To install `matplotlib`, you can execute:

```
python3 -m venv .venv
source .venv/bin/activate
.venv/bin/python3 -m pip install matplotlib
```

On some computers, the last command will be:

```
.venv/Scripts/python -m pip install matplotlib
```

### Example Steps for Tracking Portfolio History

1. **Inside the Loop for Each Trial**:
   - Initialize `daily_balances = []`.
   - For each day, calculate the new portfolio balance and append it to `daily_balances` using `daily_balances.append(balance)`.
   - If the portfolio goes negative, stop adding to `daily_balances`, or stop looping the daily and yearly trials (i.e., move on to the next trial iteration).

2. **At the End of Each Trial**:
   - Append `daily_balances` to `portfolio_history` using `portfolio_history.append(daily_balances)`.

3. **After All Trials**:
   - Pass `portfolio_history` to the `plot_portfolio_balances` function to visualize the results.

---

## Submission Requirements

### Step 1: Single Simulation
- Record the results of the simulation for `M = 100,000`, `N = 30`, `S = 10,000`, `P_up = 0.5%`, `P_down = 0.5%`.

### Step 2: Multiple Simulations
- Run `k = 100,000` simulations with the same conditions.
- Print the total number of successful trials and express it as a percentage of the total trials.

### Step 3: Visualization
- Submit the portfolio balance plot for all trials.
- Include a brief paragraph discussing the patterns you observe in the plot and how frequently portfolios dip into negative territory.

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: the Python programs for Parts 1, 2 and 3, the saved plots, and `README.md` with your results table.
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (your Python files, your plots, and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] Each program runs from top to bottom without errors when I run it fresh (after installing `matplotlib`).
- [ ] My pi estimator asks the user for `N`, and I recorded results for N = 100, 1,000, 10,000, 100,000, and 1,000,000 in my output table (approximation, absolute error, and percentage error).
- [ ] My single retirement simulation subtracts spending each year, applies a random daily change, and correctly reports the day and year if the money runs out.
- [ ] My multi-trial version re-initializes the balance variables at the start of each trial and prints the number and percentage of successful trials.
- [ ] My `portfolio_history` plot displays, and my README includes it plus the percentage-error plot for Part 1.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] Every function has a comment or docstring explaining its purpose, inputs, and output.
- [ ] My `README.md` answers every bolded question and includes the discussion paragraph about the portfolio plot patterns.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.
