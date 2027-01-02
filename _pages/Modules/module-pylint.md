---
layout: module
permalink: /Modules/Pylint/Module

title: "CS170: Programming for the World Around Us - Code Quality and Linting with Pylint"

info:
  prev: "../GithubClassroom/Module"
  
tags:
  - module-pylint
---

## Code Quality and Linting with Pylint

Imagine a teacher circling the spelling mistakes in your essay draft before you turn in the final. A **linter** does that for code. It reads your program *without running it* and points out misspelled names, variables you never used, confusing names and inconsistent formatting. We use a Python linter called **pylint**, and your Code Quality rubric score on programming assignments is informed by how cleanly your code passes it. You can run it yourself as often as you like before you submit.

### Install and Run Pylint

1. Open a terminal (on Windows, the Command Prompt or your editor's terminal) and install it once:

    ```
    pip install pylint
    ```

    If `pip` isn't found, try `pip3 install pylint` or `python -m pip install pylint`.

2. From the folder with your program (your cloned assignment repository), run:

    ```
    pylint yourprogram.py
    ```

You will see output like this:

```
************* Module respiratory
respiratory.py:12:0: C0103: Constant name "sampleRate" doesn't conform to UPPER_CASE naming style (invalid-name)
respiratory.py:27:4: W0612: Unused variable 'total' (unused-variable)
respiratory.py:1:0: C0114: Missing module docstring (missing-module-docstring)

------------------------------------------------------------------
Your code has been rated at 7.50/10 (previous run: 6.88/10, +0.62)
```

### Read the Output

Each line gives the **file and line number** (`respiratory.py:12`), a **code** (`C0103`), a **description** and a short **name** (`invalid-name`). The first letter of the code tells you how serious it is:

| Letter | Meaning | Should I fix it? |
|--------|---------|------------------|
| `E` (Error) | Probably a real bug: the code may crash here | Yes, right away! |
| `W` (Warning) | Suspicious code, like an unused variable | Yes |
| `C` (Convention) | A style issue, like a poorly formatted name | Yes, these are most of your Code Quality score |
| `R` (Refactor) | The code works but could be structured better | When you can |

At the bottom, pylint gives a score out of 10. Fix an issue, re-run pylint and watch the score climb.

### Fix the Common Findings

- **`invalid-name` (C0103)**: use lowercase `snake_case` for variables and functions (`respiratory_rate`, not `RespiratoryRate` or `x2`) and `UPPER_CASE` for constants that never change (`SAMPLE_RATE`).
- **`unused-variable` (W0612)**: you assigned a variable and never used it. Did you mean to use it (a possible bug), or can you delete it?
- **`missing-module-docstring` / `missing-function-docstring` (C0114/C0116)**: add a short `"""description"""` as the first line of your file and of each function. This doubles as your documentation.
- **`trailing-whitespace` / `line-too-long` (C0303/C0301)**: invisible spaces at the ends of lines, or lines over 100 characters. Most editors can show and trim these.
- **`redefined-outer-name`, `global-statement`**: usually a function should take a parameter and return a value instead of reaching for an outside variable, as we practice in the Functions activity.

You do not need a perfect 10/10 on every assignment, but read every message, fix the ones you understand and ask about the rest. "I didn't understand this warning" is a great office-hours question.

### Automatic Lint Checks on GitHub (GitHub Actions)

Because you submit by pushing to GitHub, GitHub can run pylint for you on every push, using [autograding-pylint-grader](https://github.com/rlalik/autograding-pylint-grader). If your assignment repository includes it, you will see a green check mark (or a red X) next to each commit on github.com. Click "Details" to read the same report you would get locally.

To enable it in an assignment repository, add a file named `.github/workflows/lint.yml` with these contents, then commit and push:

{% raw %}
```yaml
name: Lint

on:
  - push
  - workflow_dispatch

permissions:
  checks: write
  actions: read
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v4
      - name: Run the pylint autograder
        id: pylint
        uses: rlalik/autograding-pylint-grader@v1
        with:
          max-score: 10
          files: FINDALL
      - name: Report the result
        run: 'echo "${{ steps.pylint.outputs.result }}"'
```
{% endraw %}

On every `push`, GitHub starts a fresh Linux machine (`runs-on: ubuntu-latest`), checks out your repository and runs the grader, which runs pylint over every `.py` file it finds (`files: FINDALL`) and turns the rating into a score. Run `pylint .` locally before you push to read the same report yourself; the workflow puts that score next to each commit, which is the same rubric row you see as "Code Quality".

**A note on honesty:** the linter checks style, not correctness. A program can score 10/10 and still compute the wrong answer, so run your *program* on the sample inputs too. The Self-Check on each assignment page walks you through both.
