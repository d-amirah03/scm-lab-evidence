\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?

A commit history keeps a clear record of every change made to a project, including who changed it and when. When a bug appears during maintenance, a developer can check `git log` to find which commit caused the problem and fix or undo it safely. For example, in my `scm-lab-evidence` repository, separate commits like `"Add .gitignore"` and `"Add Session 1 notes"` make it easy to trace when each file was added.



\## Q2. Explain the difference between Git and GitHub.

Git is the local version control tool on my computer that tracks file changes, commits, and branches offline. GitHub is an online platform that hosts Git repositories and adds collaboration features like pull requests. I used Git locally to build `scm-lab-evidence` before pushing it to GitHub, whereas my Introduction to GitHub exercise repository was completed directly on GitHub in the browser.



\## Q3. What risk does using a branch and pull request reduce?

Working on a branch and opening a pull request reduces the risk of breaking the working `main` branch with unfinished or faulty changes. It keeps new edits separate until they can be reviewed and checked for mistakes before merging. This keeps `main` clean and stable for everyone on the team.



\## Q4. Which commands changed only my computer and which changed GitHub?

Commands like `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore`, and `git remote add` only changed my local computer. The command that changed GitHub was `git push`, which uploaded my local commits to the remote `scm-lab-evidence` repository. Meanwhile, `git clone` and `git pull` only downloaded commits from GitHub onto my computer.



\## Concept Table (Part 1)



| Term | Definition |

|---|---|

| Repository | The project folder together with its full commit history and Git metadata. |

| Working tree (working directory) | The local folder containing the files you currently view, create, and edit. |

| Staging area (index) | The intermediate snapshot area where you stage specific changes with `git add` before committing them. |

| Commit | A saved snapshot of staged changes in your local repository history, recorded with a message, author, and timestamp. |

| Branch | A lightweight, movable pointer to a line of commits that lets you develop changes in isolation. |

| Merge | Combining commit history or changes from one branch into another branch. |

| Remote | A copy of the repository hosted on another server, such as `origin` on GitHub. |

| Push / Pull / Clone | Push uploads commits to a remote, pull downloads and merges remote commits, and clone copies a remote repository for the first time. |

