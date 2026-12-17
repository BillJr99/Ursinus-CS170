---
layout: assignment
permalink: /Labs/ComputingEnvironment
title: "CS170: Programming for the World Around Us - Setting up Your Computing Environment"


instructorgithub: BillJr99

info:
  coursenum: CS170
  points: 100
  goals:
    - To set up the computing tools needed for CS170
  rubric:
    - weight: 8
      description: GitHub account created
      preemerging: No GitHub account is evident
      beginning: An account exists but no repository was published
      progressing: The account exists but the repository is under a different account or name
      proficient: A GitHub account exists, and the repository you published is under it
    - weight: 10
      description: Visual Studio Code and extensions
      preemerging: VS Code is not installed
      beginning: VS Code is installed with only one extension
      progressing: Two of the three extensions are installed
      proficient: VS Code is installed, and the Python, Live Share and Archiver extensions are installed, as the README or a screenshot shows
    - weight: 10
      description: '`main.py` created and run'
      preemerging: No program was created
      beginning: A file exists with another name or in another folder
      progressing: '`main.py` is saved but its contents differ from the page, or it was not run'
      proficient: A project folder was created, the provided code is saved as `main.py`, and it runs with the run button
    - weight: 10
      description: Live Share session
      preemerging: Live Share is not addressed
      beginning: Live Share is mentioned but not used
      progressing: A Live Share session is described, but the added print statement is not
      proficient: The README says you joined or hosted a Live Share session with a partner and added your own print statement to their project
    - weight: 12
      description: Project published to GitHub
      preemerging: The project is not on GitHub
      beginning: The repository exists but is empty
      progressing: The repository exists but is missing the latest commit or a file
      proficient: The project was published from Source Control to GitHub with a commit message, and the repository shows `main.py` on github.com
    - weight: 10
      description: Instructor added as collaborator
      preemerging: The repository is not shared with the instructor
      beginning: Collaboration is mentioned but not set up
      progressing: A collaborator is added with a wrong username, so the invitation cannot be accepted
      proficient: The instructor's GitHub account is added as a collaborator under Settings, then Collaborators
    - weight: 6
      description: README created
      preemerging: There is no README
      beginning: The README is blank
      progressing: A README exists with a name but no description
      proficient: A README with your name and a description of what you did is saved with the project
    - weight: 6
      description: Project exported as ZIP
      preemerging: No ZIP was exported
      beginning: A ZIP exists of the wrong folder
      progressing: A ZIP exists, but a file is missing from it
      proficient: The project was exported with `Archive Folder` to a ZIP file that contains `main.py` and the README
    - weight: 5
      description: Submitted on time
      preemerging: Final work arrives 5 or more days late (the deliverable closes 10 days after its due date), or is never submitted
      beginning: Final work arrives 2 to 4 days late
      progressing: Final work arrives 1 day late (10% late penalty tier)
      proficient: Final work is submitted on or before the due date and time
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is submitted, or the file cannot be opened
      beginning: 'The submission is not in the form the page asks for: loose files instead of one ZIP, several ZIPs or copies, or a ZIP that is damaged or only partly opens'
      progressing: 'The ZIP is submitted once and opens, with one minor slip: for example the project is nested in an extra folder, or one link or path in the README is wrong'
      proficient: One ZIP export of the project folder is submitted once, it opens and unzips without errors, and the unzipped folder runs or opens on another computer
    - weight: 5
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README` has your name, answers every bolded question on the page, and describes each step you completed (VS Code, extensions, Live Share, GitHub, sharing) and the address of your GitHub repository; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: `main.py` and the README inside one ZIP made with `Archive Folder`'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or earlier ZIP exports nested inside the ZIP, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: The project folder contains only `main.py` and the README, with the README easy to find; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The program is named `main.py` and the README is named `README`, as the page directs'
    
tags:
  - computing
  
---

## What to Do

### GitHub
Go to [GitHub](https://www.github.com) and create an account.  GitHub provides a platform for saving your work to the cloud, which provides a backup as well as a mechanism to share your work with your peers and instructors.  We will integrate this into the micro:bit and Visual Studio Code environments that we'll use throughout the semester.

### Visual Studio Code
First, download and install [Visual Studio Code](https://code.visualstudio.com/download) for your operating system.  

#### Extensions
Within Visual Studio Code, click the **Extensions** icon or press Control-Shift-X to bring up the set of extensions.  There are a few that you'll want to install:

- Python
- Live Share
- Archiver

#### Trying out Visual Studio Code
Create a folder on your desktop by right clicking on your desktop and choosing `New Folder`.  You can give it any name you like.

Create a new project in Visual Studio Code by going to `File - Open Folder`.  Pick the folder you just created.

Go to `File - New Text File` and paste the following:

```python
print("Hello World!")
```

Go to `File - Save` or hit Control-S to save the file into your folder.  Call it `main.py`. Click the run button at the top right (it looks like a triangle pointing to the right) of your screen to run it.

#### Trying out Live Share
At the bottom left of your screen, click `Live Share`.  Select `Allow Access` if you're asked to let this through your computer's firewall, so that it can be accessed from the Internet.  This puts a link on your clipboard.  E-mail this link to your partner and join each other's project.  Paste this link into a web browser to load it.  Click to `Continue in Visual Studio Code` when you paste the link into the browser, and have your partner click to `Accept Read-Write` so that you can access and edit the project.  Add a print statement of your own to your partner's project and run it.

#### Trying out GitHub
Click the `Source Control` icon on the left toolbar or press Control-Shift-G to open the source control tab.  Click `Publish to GitHub` and log into your GitHub account to save the project there.  If prompted, enter a message (for example "My first commit upload") and click `Commit` and, if prompted, `Push`, to upload your work to the cloud.

##### Sharing your GitHub Repository
Go to [https://www.github.com](https://www.github.com) on your web browser, and click on the repository that was just created when you saved your project.  Click the `Settings` menu item in the browser, followed by `Collaborators` on the left.  Click the `Add People` button in the middle and add me ({{ page.instructorgithub }}) as a collaborator.

#### Creating a README
Go to the `File - New Text File` menu, and type your name and a README describing what you've done.  Save this file as `README`.

#### Exporting a Project
Go to the `View - Command Palette` menu.  Type `Archive Folder` into the menu at the top to export your project.  It will be saved as a zip file just outside of the folder you created (i.e., on your desktop).

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: `main.py` and the README (named `README`), exported with `Archive Folder`.
- Also publish the project to your GitHub account and add the instructor as a collaborator, as described above; the grading checks the repository as well as the ZIP.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.** 
