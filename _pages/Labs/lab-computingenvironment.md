---
layout: assignment
permalink: /Labs/ComputingEnvironment
title: "CS170: Programming for the World Around Us - Setting up Your Computing Environment"


instructorgithub: BillJr99

info:
  coursenum: CS170
  points: 100
  purpose: "We use a few tools all term: a code editor, a way to code together with a partner, and a place to save and share our work. In this lab you install them and try each one once."
  goals:
    - To set up the computing tools needed for CS170
  rubric:
    - weight: 8
      description: GitHub account created
      preemerging: No GitHub account is evident
      beginning: An account exists, but no repository was published
      progressing: The account exists, but the repository is under a different account or name
      proficient: A GitHub account exists, and the repository you published is under it
    - weight: 10
      description: Visual Studio Code and extensions
      preemerging: VS Code is not installed
      beginning: VS Code is installed with only one of the three extensions
      progressing: VS Code is installed with two of the three extensions
      proficient: VS Code is installed with the Python, Live Share and Archiver extensions, as the README or a screenshot shows
    - weight: 10
      description: '`main.py` created and run'
      preemerging: No program was created
      beginning: The file has another name or is in another folder
      progressing: '`main.py` is saved, but its contents differ from the page, or it was not run'
      proficient: A project folder holds `main.py` with the code from this page, and it runs with the run button
    - weight: 10
      description: Live Share session
      preemerging: Live Share is not addressed
      beginning: Live Share is mentioned but not used
      progressing: A Live Share session is described, but the print statement you added is not
      proficient: The README says you joined or hosted a Live Share session with a partner and added your own print statement to their project
    - weight: 12
      description: Project published to GitHub
      preemerging: The project is not on GitHub
      beginning: The repository exists but is empty
      progressing: The repository exists but is missing the latest commit or a file
      proficient: The project was published from Source Control with a commit message, and the repository shows `main.py` on github.com
    - weight: 10
      description: Instructor added as collaborator
      preemerging: The repository is not shared with the instructor
      beginning: Sharing is mentioned but not set up
      progressing: A collaborator is added with a wrong username, so the invitation cannot be accepted
      proficient: The instructor's GitHub account is added under Settings, then Collaborators
    - weight: 6
      description: README created
      preemerging: There is no README
      beginning: The README is blank
      progressing: The README has your name but no description
      proficient: A README with your name and a description of what you did is saved with the project
    - weight: 6
      description: Project exported as ZIP
      preemerging: No ZIP was exported
      beginning: A ZIP exists of the wrong folder
      progressing: A ZIP exists, but a file is missing from it
      proficient: The project was exported with `Archive Folder` to a ZIP file that holds `main.py` and the README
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
      preemerging: There is no README, and `main.py` has no comment
      beginning: The README is thin, or `main.py` has no comment saying what it does
      progressing: The README and the comment are present, with one README item missing
      proficient: The README has your name, describes each step you completed (VS Code, extensions, Live Share, GitHub, sharing), and gives the address of your GitHub repository; `main.py` has a `#` comment saying what it does
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing
      progressing: One required file is missing or will not open
      proficient: 'Every required file is present and opens: `main.py` and the README inside one ZIP made with `Archive Folder`'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a password or key
      beginning: Several stray items, such as editor settings or old versions of `main.py`
      progressing: One stray item, such as one old copy of a file
      proficient: 'No extra files: no `__pycache__` or `.venv` folders, no editor or operating-system files (`.DS_Store`, `.vscode`), no earlier ZIP exports inside the ZIP, no old copies, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no order to the files
      beginning: Files are scattered, or the README is hard to find
      progressing: The layout is mostly clear, with one file in an odd place
      proficient: The project folder contains only `main.py` and the README, and the README is easy to find
    - weight: 4
      description: Naming
      preemerging: Names do not match what the page gives, such as `untitled.py`
      beginning: Several names do not match the page
      progressing: One required name is wrong
      proficient: The program is named `main.py` and the README is named `README`, as this page directs

tags:
  - computing
  
---

## What to Do

Plan on about an hour. You need a partner for the Live Share step, so find one in class.

### Part 1: Create a GitHub Account

1. Go to [GitHub](https://www.github.com) and create an account.
2. Keep your username handy. You need it in Part 6.

GitHub saves your work in the cloud, which gives you a backup and a way to share it with classmates and with me. We will connect it to the micro:bit and Visual Studio Code tools we use all term.

### Part 2: Install Visual Studio Code and Its Extensions

1. Download and install [Visual Studio Code](https://code.visualstudio.com/download) for your operating system.
2. In Visual Studio Code, click the **Extensions** icon or press Control-Shift-X.
3. Install these three extensions: Python, Live Share and Archiver.

### Part 3: Run Your First Program

1. Right-click your desktop and choose `New Folder`. Any name works, but make it a clear one.
2. In Visual Studio Code, choose `File - Open Folder` and pick that folder.
3. Choose `File - New Text File` and paste this code:

   ```python
   print("Hello World!")
   ```

4. Add a comment line above it, starting with `#`, that says what the program does.
5. Press Control-S (or choose `File - Save`) and save the file in your folder as `main.py`.
6. Click the run button at the top right of the screen. It is a triangle pointing right.

Check that the output says `Hello World!`.

### Part 4: Try Live Share

1. At the bottom left of the screen, click `Live Share`. If your computer asks to let it through the firewall, choose `Allow Access`. This puts a link on your clipboard.
2. E-mail the link to your partner. Your partner does the same for you.
3. Paste your partner's link into a web browser, and click `Continue in Visual Studio Code`.
4. Your partner clicks `Accept Read-Write`, so that you can edit the project.
5. In your partner's project, add a print statement of your own and run it.

### Part 5: Publish to GitHub

1. Click the `Source Control` icon on the left toolbar, or press Control-Shift-G.
2. Click `Publish to GitHub` and log in to your GitHub account.
3. If you are asked for a message, type one, such as "My first commit upload", and click `Commit`. If you are asked, click `Push`.

### Part 6: Share the Repository with Me

1. In a web browser, go to [https://www.github.com](https://www.github.com) and open the repository you just created.
2. Click `Settings`, then `Collaborators` on the left.
3. Click `Add People` and add me ({{ page.instructorgithub }}) as a collaborator.

### Part 7: Write a README

1. Choose `File - New Text File`.
2. Type your name, then a few sentences about what you did in each part above. Say that you used Live Share with a partner and added your own print statement to their project. Include the address of your GitHub repository.
3. Save the file in your project folder as `README`.

### Part 8: Export the Project

1. Choose `View - Command Palette`.
2. Type `Archive Folder` in the box at the top and pick it.
3. VS Code saves a ZIP file just outside your project folder, on your desktop. This is the file you submit.

## What to Turn In

- Submit one ZIP file in Canvas, once. It holds `main.py` and `README`.
- Also publish the project to GitHub and add me as a collaborator, as in Parts 5 and 6. We check the repository too.
- Use the file names this page gives. The ZIP takes the name of your project folder, so name the folder clearly.
- Leave out `__pycache__` and `.venv` folders, editor files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
- This is an individual lab. You may talk with your buddy, but your submission must be your own.

## How It Is Graded

The rubric below lists every item. Proficient is full credit, and each level reads as a checklist.

## Self-Check

- [ ] My GitHub repository shows `main.py` on github.com, and I added the instructor as a collaborator.
- [ ] VS Code has the Python, Live Share and Archiver extensions.
- [ ] `main.py` has a comment, and it runs and prints `Hello World!`.
- [ ] My README has my name, what I did in each part, the Live Share print statement, and my repository address.
- [ ] My ZIP holds only `main.py` and `README`, and I submitted it once.
