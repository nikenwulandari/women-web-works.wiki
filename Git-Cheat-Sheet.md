## How to Install Git

### macOS
One of the easier ways to install git on macOS is by using Homebrew:
1. Install Homebrew if you haven’t already, [refer to this documentation](https://brew.sh/).
2. Install Git using this command:

```
brew install git
```
3. Run this command to see if you have successfully installed Git:

```
git version
```

If you want to avoid using Homebrew, please refer to [this documentation for alternatives](https://git-scm.com/download/mac).

### Windows

1. Download the Git for Windows Installer from https://gitforwindows.org/.
1. Follow the installation steps until it is completed. During installation, choose Git Bash (we will use Git Bash for learning purposes, however, you are free to choose other options).
1. Open Windows Command Prompt or Git Bash, then run this command to see if you have successfully installed Git:
```
git version
```

### Linux
If you are using Ubuntu or other Debian-based distro, use this command to download and install Git:
```
sudo apt install git-all
```
If you are using other distros, please [refer to this documentation](https://git-scm.com/download/linux).


## Cloning a Project from a Repository Using HTTPS
If you want to clone a project from a repository hosted in a platform like Github, GitLab, Bitbucket, etc, follow the following steps to do it using HTTPS.

1. Get the repository URL
<img width="438" alt="Screenshot 2024-02-17 at 00 58 02" src="https://github.com/nikenwulandari/women-web-works/assets/37244276/ac74cc41-2182-4e0b-878c-6d7e3e374467">

2. Open terminal
3. Go to the expected folder where you want to clone the project.

```
cd [FOLDER_PATH]
```
4. Run the git clone command
```
git clone [url]
```
If you prefer SSH over HTTPS, please [refer to this documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh) (for GitHub).


## Initializing Git to an Existing Project
1. Open terminal
1. Go to the project folder
```
cd [FOLDER_PATH]
```
1. Run the git init command
```
git init
```


## Basic Git Commands
| Action    | Command |
| -------- | ------- |
| See remote origin URL  | `git remote -v` |
| See remote origin and branches | `git remote show origin` |
|Change remote origin URL | `git remote set-url origin [your-new-url]`    |
| See your local branch (* means active branch)   | `git branch`   |
| Move to a different branch | `git checkout [branch-name]`     |
| Create a new branch    | `git checkout -b [new-branch-name]` |
| Set the default remote branch for the current local branch.  | `git push -u origin [branch-name]`    |
| Stage all changes | `git add .`   |
| Stage a file    | `git add [file_path]`    |
| Stage several files | `git add [file_path_1] [file_path_n]`    |
| Commit the changes | `git commit -m “add commit message here”`    |
| Push the changes to the origin branch    | `git push`    |
| Pull changes from the origin branch  | `git pull` |
| Show all commits in the current branch’s history | `git log`    |
| Revert a commit    | `git revert [commit_id]`  |
| Get the latest changes from a branch  | `git rebase [branch_name]`   |
| Reset to another branch and keep the changes unstaged | `git reset [branch_name]`    |
| Reset to a commit and keep the changes unstaged    | `git reset [commit_id]`   |
| Stash the changes in a dirty working directory  | `git stash`   |
| See the list stack-order of stashed file changes | `git stash list`    |
| Applying the topmost stash without losing it from the stack    | `git stash apply`   |
| Poping the topmost stash and deleting it from the stack  | `git stash pop`   |

## Glossary
**Branch**

Think of a branch as a separate path you can take while working on a project. Instead of making changes directly to the main project, you can create a branch to work on specific things, like adding a new feature or fixing a bug. Once you're done with your changes, you can merge them back into the main project.

**Clone**

Cloning is like making a photocopy of a project. It creates an exact copy of a project on your computer, including all the files and history. This way, you can work on your own version of the project without affecting the original.

**Init**

When you start a new project in Git, you use the "init" command to set it up as a Git repository. It's like turning on a switch that tells Git to start keeping track of your project's changes.

**Local**

"Local" simply means on your computer. When you're working on a project, your version of it, with all your changes, is stored locally on your computer. This is where you do all your work before sharing it with others.

**Origin**

In Git, "origin" is like a nickname for the original version of a project. When you clone a project from somewhere like GitHub, Git automatically sets up a connection to that original version, calling it "origin." It's where your cloned project came from, and where you'll usually send your changes when you're ready to share them.

**Pull Request / Merge Request**

A Pull Request (or Merge Request, depending on the platform) is a way to **propose** changes from one branch of a repository to another. It's like asking the project manager or team leader to review your work before it becomes a permanent part of the project. When you submit a pull request, you're asking someone to review your changes and decide whether to merge them into the main project. It's a crucial step in collaborating with others and ensuring that only high-quality changes are added to the project.

**Repository**

A repository in Git is like a folder that contains all the files and history of your project. It's like a big box where you store everything related to your project, including its files, folders, and the complete record of changes made over time. Think of it as the home base for your project, where you can keep track of its progress, collaborate with others, and safely store your work.

**Stage**

Selecting changes to save in Git.

**Stash**

Stashing in Git is like temporarily putting aside unfinished work to focus on something else. It helps you switch tasks without losing your changes. Later, you can retrieve your stashed work and continue where you left off.

**Unstage**

On the opposite of “stage”, changes not yet selected for saving in Git.
