---
layout: assignment
permalink: /Projects/FinalProject
title: "CS170: Programming for the World Around Us - Final Project Proposal"


info:
  coursenum: CS170
  points: 100
  goals:
    - To demonstrate the fundamental concepts of programming in a unified project
    - To work effectively as a member of a small group using collaborative tools for software development
  contract:
    a: 
    - "Each item required for a grade of B is included"
    - "The project contains a list or dictionary that is initialized via a text file read by the program as input"
    - "The group consists of at least 2 and no more than 3 members"
    - "The project submitted was substantially consistent with the project proposed to and approved by the Professor"
    b:
    - "Each item required for a grade of C is included"
    - "The project includes appropriate unit tests, including multiple tests for each function as required to demonstrate functionality with boundary case inputs"
    - "An appropriate README writeup is included"
    - "A project proposal was submitted and approved by the Professor"
    - "Code is appropriately documented including javadoc documentation for each function"
    c:
    - "Each item required for a grade of D is included"
    - "Each member of the group has a speaking role during the presentation"
    - "The project includes a loop and a conditional"
    - "The project uses functions to break up complex functionality, such that the main function is relatively small in size and scope"
    - "Code is properly indented and spaced"
    - "Variable and function names are meaningful and consistently written in terms of character case"
    d:
    - "Each member of the group makes meaningful contributions to the implementation of the project, demonstrated through version control commits or comments in the code"
  rubric:
    - weight: 8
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
    - weight: 9
      description: Reads a text file into a list, dictionary or class
      preemerging: No file is read
      beginning: The data is typed into the code, not read
      progressing: The file is read, but only partly used (for example read and then ignored)
      proficient: The program reads a text file at run time and uses it to initialize a list, dictionary or class, and the file is in the repository
    - weight: 6
      description: Loop and conditional
      preemerging: Neither is present
      beginning: Both are present but trivial
      progressing: One of the two is present, or one is trivial
      proficient: The project includes a loop and a conditional that do real work in the program
    - weight: 7
      description: Functions break up the work
      preemerging: No functions
      beginning: Most of the work is in one long block with one function
      progressing: Functions exist, but `main` still does a lot
      proficient: Functions split the work so that the main function is small, and each function does one job
    - weight: 9
      description: Unit tests with boundary cases
      preemerging: No unit tests
      beginning: A few tests exist, or several fail
      progressing: Tests exist for most functions, or boundaries are missing
      proficient: Unit tests exist for each function, with multiple tests per function including boundary inputs, and all tests pass
    - weight: 8
      description: Presentation
      preemerging: No presentation
      beginning: Only some members speak
      progressing: One member has a very small speaking role, or the demo is partly shown
      proficient: Every member has a speaking role in the live presentation, and the presentation shows the project working
    - weight: 8
      description: Each member's contributions in version control
      preemerging: No contributions are visible
      beginning: Most of the work is committed by one member
      progressing: One member's contributions are small or arrive in one commit
      proficient: Every member's meaningful contributions show in commits, or comments with initials, and the commit history is spread over time
    - weight: 6
      description: Runs on a fresh clone
      preemerging: It does not run
      beginning: It runs only after several fixes
      progressing: It runs after one small fix, such as a missing file or install step
      proficient: The program runs from top to bottom on a fresh clone of the repository, following the README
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
      proficient: The repository was created from the GitHub Classroom link, the final work is pushed, it is visible on github.com in a browser, and there is exactly one submission (no duplicate repositories or forks); every team member is listed in the README and has commits
    - weight: 5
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
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and files, functions and variables follow a reasonable convention of your choosing, applied consistently (for example a `test_` prefix for test files if your test tool expects it); each member''s commits say what changed'

tags:
  - project
  
---

In this project, you will propose a topic of your choosing and a group of at least 2 and up to 3 total members.  The project must be approved by the instructor before it may commence, but the topic is entirely up to you.  Multidisciplinary projects with a broader impact are encouraged, and you are welcome to collaborate with a stakeholder outside the department for inspiration on potential projects (this person is not to contribute code, only disciplinary context).

Your project will take input from a text file to initialize at least some of your variables into a list or dictionary structure (or a class).

### Getting Started with GitHub

We will use GitHub to coordinate and submit this project.  Accept the project invitation using the GitHub Classroom link (or create a shared repository for your team), and each member should clone the repository to their own computer.  Commit early and often with meaningful messages, and push your changes so your teammates can see them: your team's latest pushed commit before the deadline is what is graded, and your commit history is how each member demonstrates their contributions.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

**Each student shall contribute by committing meaningful contributions to the project repository.  If a version control system is not used, code sections should be commented with the initials or recognized pseudonym of the student.**

Your code quality contract items are informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

Finally, prepare as a team a project presentation that you will present live to the class for final presentations.  **Each student must have a speaking role** at the presentation.

## Group Formation and Proposal (20 Points)

To form a group, students should draft a text document including the names of all students in the group, a summary of the proposed project, and a breakdown of each student's responsibilities on the team.  **Each student** should send this identical document to me for approval via e-mail.  I will respond via e-mail to the **entire** group notifying them that the project has been approved, and which members are on the team.  If I add or remove members from the team, I will notify the entire group via e-mail.  This shall constitute agreement of the project responsibilities by all members of the team.

Students who do not submit the proposal document described above (even if they are named in another group's proposal) by the proposal deadline will be assigned to a group and notified via e-mail.  Students will not receive credit for the proposal in this situation.

Should a member of the team fail to participate to the standards set in the proposal document described above, one or more members of the group shall notify that student via e-mail of specific tasks from the proposal document that have been agreed to, along with a deadline to communicate with the group (copy me on the e-mail message).  If the student does not respond within 2 days of that message, the group should notify me via e-mail, and I will investigate and, if appropriate, I may re-organize the team by moving one or more members to other groups (whom I will notify via e-mail), or by removing the student from the group (whom I will notify via e-mail).  

## Version Control (15% Extra Credit)

See [this video](../Modules/Github/Module) for more information on using Git as a version control system to synchronize your project with your partners, and [this video](https://www.youtube.com/watch?v=5rgp8HkRTzc) for a tutorial on using Git with NetBeans.

## What to Turn In

- Proposal stage: one text document with the names of all team members (2 or 3), a summary of the project, and each member's responsibilities. Every member emails this identical document to the instructor for approval, by the proposal deadline.
- Final stage: submit by pushing to the one repository your team created from the GitHub Classroom link. Your team's latest pushed commit before the deadline is graded. Only one repository per team: no duplicates or forks.
- Files in the repository: your Python source, the input text file your program reads, your unit tests (files named with a `test_` prefix), `README.md` (list every team member and explain how to run the program), and your presentation materials if you post them (put them in the repository).
- Naming: meaningful names in consistent case; each member's commits describe what changed. If the page gives no name, use short descriptive lowercase names.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- Teams: every member must have commits in the repository. Each member also presents live to the class.

## Before You Submit: Self-Check

Before your team submits, walk through this checklist together - if you can check every box, you're in great shape!

- [ ] Our project proposal was emailed by each member and approved by the professor, and our submitted project substantially matches it.
- [ ] The program runs from top to bottom without errors on a fresh clone of our repository, and it reads a text file to initialize a list, dictionary, or class.
- [ ] The project includes a loop and a conditional, and functions break up the work so that the main function is small.
- [ ] Unit tests exist for each function, including tests with boundary case inputs, and they all pass.
- [ ] We ran the code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)); names are meaningful and consistently cased, and indentation is consistent.
- [ ] Every function is documented with a comment or docstring stating its purpose, inputs, and output.
- [ ] A `README.md` describing the project and how to run it is committed to the repository.
- [ ] Every member's contributions are visible as commits pushed to GitHub, and the final version is visible on github.com.
- [ ] Our presentation is prepared, and every member has a speaking role.

