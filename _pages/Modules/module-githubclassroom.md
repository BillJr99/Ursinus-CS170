---
layout: module
permalink: /Modules/GithubClassroom/Module
title: "CS170: Programming for the World Around Us - Creating Your Own Assignment Repository"

instructorgithub: BillJr99

info:
  prev: "../Github/Module2"
  next: "../Pylint/Module"

tags:
  - module-githubclassroom
---

## Making Your Own Repository and Handing It In

Every programming assignment gets its own private repository on GitHub. You create it yourself, add
me as a collaborator, push your work there, and paste the repository link in Canvas. There is no
invitation link to accept and no repository to clone from me.

For every programming assignment:

1. **Create a private repository.** Go to [github.com](https://github.com) and click **New
   repository**. Name it `cs170-<assignment>` (for example, `cs170-computerart`). Choose **Private**,
   and leave the repository empty: do not check "Add a README file", and do not add a `.gitignore`
   or a license yet. Click **Create repository**.
2. **Clone it to your computer.** On the new repository page, click the green **Code** button, copy
   the HTTPS address, and run `git clone <your repository url>`.
3. **Add me as a collaborator.** On github.com, open your repository, click **Settings**, then
   **Collaborators**, then **Add people**, and add me (`{{ page.instructorgithub }}`). I need this
   to see your code and grade it.
4. **Work, commit and push.** Run `git add`, `git commit -m "..."` and `git push` early and often.
   Only your latest pushed commit counts, so an early push never hurts you.
5. **Hand in the link.** Paste your repository URL in the Canvas assignment for that deliverable.
   There is no ZIP and no other upload.

If Git is new to you, the [Using Git and GitHub](../Github/Module) and
[Working with Git Repositories](../Github/Module2) modules walk through account setup, commits and
pushes, and the computing environment lab publishes a first repository by hand.

Next, continue to the next module to check your code quality with `pylint` before you push.
