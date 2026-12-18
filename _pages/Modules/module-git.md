---
layout: module
permalink: /Modules/Github/Module

title: "CS170: Programming for the World Around Us - Using Git and GitHub"

info:
  next: "./Module2"
  video: "https://www.youtube.com/embed/zl7fgkRjG_c"
  
tags:
  - module-git
---

## Why Git and GitHub?

Your programs will grow over many work sessions. **Git** is a *version control system*: it keeps a history of your work. You save a snapshot, called a **commit**, whenever you make progress, and you can rewind if something breaks. **GitHub** keeps a copy of that history online. It is how you submit assignments here, and how software teams share work everywhere.

Watch the video above, then use this table as your cheat sheet:

| Step | Command | What it does |
|------|---------|--------------|
| 1 | `git clone <url>` | Downloads your assignment repository to your computer (once per assignment) |
| 2 | *(edit your files)* | Write some code! |
| 3 | `git add .` | Stages your changed files for your next snapshot |
| 4 | `git commit -m "describe what you did"` | Saves a snapshot, with a message describing it |
| 5 | `git push` | Uploads your commits to GitHub, where the instructor can see them |
| 6 | Repeat steps 2-5 early and often! | Your latest *pushed* commit is what is graded |

Commit every time one piece works, for example "reads the file correctly" or "first loop working". Then you never lose more than a few minutes of work.

Next, continue to the next module to practice with a repository.
