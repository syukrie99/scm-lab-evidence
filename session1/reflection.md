# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history records what changed, when, and why, so I can trace a problem back to its source instead of guessing. For example, if a bug appeared in my exercise repository, I could run `git log` to compare my commits and find the one where  and the behaviour first broke. Clear commit messages such as "Add Session 1 notes" made that easy to spot. I could then inspect that commit with `git show` and fix or revert only that change without touching the rest of my work.

## Q2. What is the difference between Git and GitHub?
Git is the version control tool that runs on my computer and tracks changes inside a repository. GitHub is an online service that hosts Git repositories so they can be backed up, shared, and collaborated on. In my exercise repository, I used Git locally to stage and commit my changes, and the work only appeared online after I pushed it to GitHub. The same applies to scm-lab-evidence: the repository and its history exist on my machine through Git, while GitHub holds the remote copy that others can view.

## Q3. What risk does using a branch and pull request reduce?
Working on a branch and merging through a pull request reduces the risk of breaking or polluting the `main` branch with unfinished or incorrect changes. Because my edits stayed on a separate branch, `main` remained stable until the work was ready. The pull request also gave a chance to review the changes before merging, so mistakes could be caught early. If something had gone wrong, I could have discarded the branch without affecting `main`.

## Q4. Which commands changed only my computer and which changed GitHub?
Commands that changed only my computer were `git init`, `git add`, `git commit`, `git branch` / `git switch`, `git clone`, and `git pull`, since they only modify my local repository and files. The command that changed GitHub was `git push`, which uploaded my local commits to the remote repository. Merging the pull request on the GitHub website also changed GitHub directly.


Repository - a storage location that holds a project files along with complete history of every change made to them

Working Tree (working directory) - the folder on your computer containing the actual project files

Staging area (index) - an intermediate area where we place selected changes to prepare exactly what will included in your next commit

Commit - A saved snapshot of the staged changes

Branch - an independent line of development that lets you work on features or fixes without affecting the main codebase

Merge - combining the changes from one branch into another

Remote - a version of the repository hosted elsewhere that team members use to share and synchronize their work

Push/Pull/Clone - push upload local commits to remote, pull download the new changes from a remote, clone creates a full local copy of a remote repository 