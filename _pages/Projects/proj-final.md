---
layout: assignment
permalink: /Projects/FinalProject
title: "CS170: Programming for the World Around Us - Final Project Proposal"


info:
  coursenum: CS170
  points: 100
  purpose: "To build a program with a small team that reads data from a file, is tested, and is shared and presented, applying what we learned all semester."
  goals:
    - To demonstrate the fundamental concepts of programming in a unified project
    - To work effectively as a member of a small group using collaborative tools for software development
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan and team roles
        one: No plan or team yet
        two: 'A plan with gaps: names or roles missing, or no timeline'
        three: The approved proposal names every member and their responsibilities, and the plan says what you will build and when
      - description: Working start
        one: Nothing runs yet
        two: Part of the program runs, or it runs only on the simplest case
        three: The core of the program runs on a simple case, and you can show it
      - description: Input file
        one: No input file
        two: A file is present but not read, or the data is typed into the code
        three: The program reads a text file at run time and uses it to fill a list, dictionary or class
      - description: Tests started
        one: No tests
        two: A few tests exist, or several fail
        three: Tests exist for the functions written so far, with boundary inputs, and they pass
      - description: Questions for feedback
        one: No questions or notes
        two: A question or blocker is described, but not what you tried
        three: Specific questions about what is hard, with what you already tried
      - description: Submitted on time
        one: Submitted two or more days late, or not at all.
        two: Submitted up to one day late.
        three: Submitted on or before the due date and time.
      - description: Documentation, files and naming
        one: The README is missing, files are cluttered, or names are unclear
        two: A README and clear names exist, with one gap or one stray item
        three: The README says what works so far and how to run it, files are organized, and names follow one convention
  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "You present your part of the project in person."
    - "The project contains a list or dictionary that is initialized via a text file read by the program as input"
    - "The group consists of at least 2 and no more than 3 members"
    - "The project submitted was substantially consistent with the project proposed to and approved by the Professor"
    b:
    - "Each item required for a grade of C is included"
    - "The project includes appropriate unit tests, including multiple tests for each function as required to demonstrate functionality with boundary case inputs"
    - "An appropriate README writeup is included"
    - "A project proposal was submitted and approved by the Professor"
    - "Code is appropriately documented including javadoc documentation for each function"
    - "Each member of the group has a speaking role during the presentation"
    c:
    - "Each item required for a grade of D is included"
    - "The project includes a loop and a conditional"
    - "The project uses functions to break up complex functionality, such that the main function is relatively small in size and scope"
    - "Code is properly indented and spaced"
    - "Variable and function names are meaningful and consistently written in terms of character case"
    d:
    - "Each member of the group makes meaningful contributions to the implementation of the project, demonstrated through version control commits or comments in the code"
  rubric:
    - weight: 7
      description: Proposal and approval
      preemerging: No proposal was submitted, or the project has no connection to it
      beginning: The proposal was sent but not approved before work began, or the project differs from it in a large way
      progressing: The proposal was sent and approved late, or the final project differs from it in a small way
      proficient: 'Proposal: each member emailed the same document (names, project summary, responsibilities) and the professor approved it. Final: the project matches the approved proposal'
    - weight: 3
      description: Group size
      preemerging: Group is not stated
      beginning: A group of one
      progressing: The group differs from the approved group without notice
      proficient: The group has at least 2 and no more than 3 members, as approved
    - weight: 8
      description: Reads a text file into a list, dictionary or class
      preemerging: No file is read
      beginning: The data is typed into the code, not read
      progressing: The file is read, but only partly used (for example read and then ignored)
      proficient: The program reads a text file at run time and uses it to initialize a list, dictionary or class, and the file is in the repository
    - weight: 5
      description: Loop and conditional
      preemerging: Neither is present
      beginning: Both are present but trivial
      progressing: One of the two is present, or one is trivial
      proficient: The project includes a loop and a conditional that do real work in the program
    - weight: 6
      description: Functions break up the work
      preemerging: No functions
      beginning: Most of the work is in one long block with one function
      progressing: Functions exist, but `main` still does a lot
      proficient: Functions split the work so that the main function is small, and each function does one job
    - weight: 8
      description: Unit tests with boundary cases
      preemerging: No unit tests
      beginning: A few tests exist, or several fail
      progressing: Tests exist for most functions, or boundaries are missing
      proficient: Unit tests exist for each function, with multiple tests per function including boundary inputs, and all tests pass
    - weight: 7
      description: "Presentation. If you present virtually, your overall project grade cannot exceed a B. If you do not present, it cannot exceed a C."
      preemerging: No presentation
      beginning: Only some members speak
      progressing: One member has a very small speaking role, or the demo is partly shown
      proficient: Every member has a speaking role in the live presentation, and the presentation shows the project working
    - weight: 7
      description: Each member's contributions in version control
      preemerging: No contributions are visible
      beginning: Most of the work is committed by one member
      progressing: One member's contributions are small or arrive in one commit
      proficient: Every member's meaningful contributions show in commits, or comments with initials, and the commit history is spread over time
    - weight: 5
      description: Runs on a fresh clone
      preemerging: It does not run
      beginning: It runs only after several fixes
      progressing: It runs after one small fix, such as a missing file or install step
      proficient: The program runs from top to bottom on a fresh clone of the repository, following the README
    - weight: 7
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
      proficient: The repository was created from the GitHub Classroom link, the final work is pushed, it is visible on github.com in a browser, and there is exactly one submission (no duplicate repositories or forks); every team member is listed in the README and has commits
    - weight: 4
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README.md` describes the project, who did what, how to install what is needed and how to run it and the tests, and every function has a comment or docstring stating its purpose, inputs and output; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: Python source, the input text file, unit tests, `README.md`, and the presentation materials if posted (for the proposal: the single emailed proposal document)'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files, or large downloaded data, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: The source, tests, data and README are laid out in clear folders, with `main` easy to find; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and files, functions and variables follow a convention you choose and apply consistently (for example a `test_` prefix for test files if your test tool expects it); each member''s commits say what changed'
    - weight: 10
      description: Use of first draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it
      beginning: The feedback is mentioned, but the revision changes little
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why

tags:
  - project
  
---

## What to Do

You and a team of 2 or 3 students will propose and build a program on a topic you choose. Your instructor must approve the project before you start. Projects that cross disciplines and reach beyond the classroom are encouraged. You may talk with someone outside the department for ideas about their field, but they may not contribute code.

1. Form your team and write the proposal (see below). Send it by the proposal deadline and wait for approval.
2. Accept the project invitation from the GitHub Classroom link (or create a shared repository for your team). Your instructor gives the link for this term with the assignment. Each member clones it. If git is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk through it.
3. Build the program. It must:
    - read a text file to fill a list, dictionary or class
    - use a loop and a conditional
    - use functions, so that your main function stays small
4. Write unit tests with several cases per function, including boundary inputs.
5. Run pylint and fix its warnings. The [Code Quality and Linting module](../Modules/Pylint/Module) shows how to run it and read its output.
6. Commit early and often with messages that say what changed, and push so your teammates see your work. **Each student must contribute by committing meaningful work.** If you do not use version control, comment each code section with the initials or recognized pseudonym of its author.
7. Write the `README.md` and prepare a live presentation. **Each student must have a speaking role.**

### Group Formation and Proposal (20 Points)

1. Write one text document with the names of everyone in the group, a summary of the project and a breakdown of each student's responsibilities.
2. **Each student** emails this identical document to me for approval.
3. I reply by email to the **entire** group to say the project is approved and who is on the team. If I add or remove members, I will tell the entire group. This reply is the whole group's agreement to the responsibilities.

If you do not submit the proposal by the deadline, even if another group's proposal names you, I will assign you to a group and tell you by email, and you will not receive credit for the proposal.

If a teammate does not do their part of the proposal, one or more members should email that student the specific tasks they agreed to, with a deadline to reply to the group (copy me). If the student does not respond within 2 days, the group emails me. I will investigate, and I may move members to other groups or remove the student from the group, and I will notify them by email.

### First Draft (21 Points)

Push what you have by the first draft due date: the plan and team roles, a working start that runs, the input file your program reads, and tests for the functions you have written so far. Write a short README that says what works and what is left. I return feedback on the first-draft rubric above; use it in the final version.

### Version Control (15% Extra Credit)

See [this video](../Modules/Github/Module) on using Git to share your project with your partners, and [this video](https://www.youtube.com/watch?v=5rgp8HkRTzc) on using Git with NetBeans.

## What to Turn In

- Proposal: the one text document above, emailed by every member by the proposal deadline.
- Final project: push to the one repository your team created from the GitHub Classroom link. Your latest pushed commit before the deadline is graded. Use only one repository per team: no duplicates or forks.
- In the repository: your Python source, the input text file your program reads, your unit tests (files named with a `test_` prefix), `README.md` (list every team member and explain how to run the program) and your presentation materials if you post them.
- Naming: use meaningful names in consistent case. Where this page gives no name, use short descriptive lowercase names.
- Add a `.gitignore` file so build output, `__pycache__` and `.venv` folders, editor or system files (`.DS_Store`, `.vscode`), old copies, and passwords or keys stay out.
- Every member must have commits in the repository, and every member presents live to the class.

## How It Is Graded

The rubric below lists every item. Match the Proficient column in every row to earn full credit.

## Self-Check

Before your team submits, walk through this checklist together:

- [ ] Each member emailed the proposal, the professor approved it, and our project substantially matches it.
- [ ] The program runs from top to bottom without errors on a fresh clone, and reads a text file to fill a list, dictionary or class.
- [ ] It has a loop and a conditional, and functions keep the main function small.
- [ ] Every function has unit tests, including boundary inputs, and they all pass.
- [ ] We ran pylint and addressed its warnings. Names are meaningful and consistently cased, and indentation is consistent.
- [ ] Every function has a comment or docstring giving its purpose, inputs and output.
- [ ] `README.md` describes the project and how to run it.
- [ ] Every member's work shows as commits on github.com.
- [ ] Our presentation is ready, and every member has a speaking role.
