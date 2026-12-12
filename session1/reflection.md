\# Session 1 Reflection – Git Fundamentals



\## Q1. Why is a commit history useful when maintaining software?



A commit history is useful because it records the changes made to a software project over time. It helps developers identify when a bug was introduced and understand which changes may have caused the problem. For example, if an error appears after updating a file, I can check previous commits to find the changes. In my repository, commits such as "Add README for SCM evidence repository" and "Add student name to README" show the development history clearly.



\## Q2. Explain the difference between Git and GitHub.



Git is a version control tool that runs on my computer and helps me track changes in files. GitHub is an online platform that hosts Git repositories and supports collaboration between developers. In this activity, I used Git to manage my local `scm-lab-evidence` repository. I also used GitHub to host that repository and complete the `introduction-to-github` exercise.



\## Q3. What risk does using a branch and pull request instead of changing main directly reduce?



Using a branch and pull request reduces the risk of introducing incorrect changes directly into the main branch. Developers can work separately without affecting the stable version of the project. A pull request also allows changes to be reviewed before they are merged. This helps identify mistakes early and improves the quality of the software.



\## Q4. State which commands changed only your computer and which changed GitHub.



Commands such as `git init`, `git add`, `git commit`, `git status`, `git diff`, `git log`, `git switch`, `git merge`, and `git restore` changed or inspected my local repository. The `git remote add origin` command configured the connection to GitHub locally. Commands such as `git push` uploaded my commits to GitHub, while `git pull` downloaded and integrated changes from GitHub. The `git clone` command copied the remote repository to my computer.



\## Concept Table



| Term | Definition |

|---|---|

| Repository | A project folder that contains files and the complete version history managed by Git. |

| Working tree | The files and folders in the project that I can view and edit. |

| Staging area | An area where selected changes are prepared before creating a commit. |

| Commit | A saved snapshot of changes in the repository with a message, author and date. |

| Branch | A separate line of development that allows changes to be made without directly affecting another branch. |

| Merge | The process of combining changes from one branch into another branch. |

| Remote | A version of the repository stored on another server, such as GitHub. |

| Push | Uploading local commits to a remote repository. |

| Pull | Downloading and integrating changes from a remote repository into the local repository. |

| Clone | Creating a local copy of a remote repository for the first time. |



\## Method



I used the Git command line through Git Bash to perform the repository operations in this practical activity.

