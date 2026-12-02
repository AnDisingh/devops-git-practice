
# 🚀 Git Commands Reference

## Introduction

This document contains the important Git commands I have
learned during my DevOps and Git practice.

The commands are organized into three categories:

1. Setup & Configuration
2. Basic Workflow
3. Viewing Changes

---

# 1. Setup & Configuration

### 1. Check Git Version

**Command:**
```bash
git --version
```

**What it does:**

Checks whether Git is installed and displays its version.

**Example:**
```bash
git --version
```

**Output:**
```text
git version 2.43.0
```

### 2. Configure Git Username

**Command:**
```bash
git config --global user.name "Dipesh Singh"
```

**What it does:**

Sets the global username used for Git commits.

**Example:**
```bash
git config --global user.name "Dipesh Singh"
```

### 3. Configure Git Email

**Command:**
```bash
git config --global user.email "your-email@example.com"
```

**What it does:**

Sets the global email address used for Git commits.

**Example:**
```bash
git config --global user.email "your-email@example.com"
```

### 4. View Git Configuration

**Command:**
```bash
git config --global --list
```

**What it does:**

Displays all global Git configuration settings.

**Example:**
```bash
git config --global --list
```

### 5. Check Git Username

**Command:**
```bash
git config user.name
```

**What it does:**

Displays the configured Git username.

**Example:**
```bash
git config user.name
```

### 6. Check Git Email

**Command:**
```bash
git config user.email
```

**What it does:**

Displays the configured Git email address.

**Example:**
```bash
git config user.email
```

### 7. View Git Configuration File

**Command:**
```bash
cat ~/.gitconfig
```

**What it does:**

Displays the global Git configuration file.

**Example:**
```bash
cat ~/.gitconfig
```

---

# 2. Basic Workflow

### 1. Create a Directory

**Command:**
```bash
mkdir devops-git-practice
```

**What it does:**

Creates a new directory for Git practice.

**Example:**
```bash
mkdir my-git-project
```

### 2. Change Directory

**Command:**
```bash
cd devops-git-practice
```

**What it does:**

Moves into the specified directory.

**Example:**
```bash
cd ~/devops-git-practice
```

### 3. Initialize Git Repository

**Command:**
```bash
git init
```

**What it does:**

Initializes a new Git repository in the current directory.

**Example:**
```bash
git init
```

### 4. Add a File to Staging Area

**Command:**
```bash
git add filename
```

**What it does:**

Adds a new or modified file to the Git staging area.

**Example:**
```bash
git add create-git-project.md
```

### 5. Commit Changes

**Command:**
```bash
git commit -m "Commit message"
```

**What it does:**

Saves staged changes as a commit in the local repository.

**Example:**
```bash
git commit -m "Add Git project documentation"
```

---

# 3. Viewing Changes

### 1. Check Repository Status

**Command:**
```bash
git status
```

**What it does:**

Displays the current branch and the status of files.

**Example:**
```bash
git status
```

### 2. View Commit History

**Command:**
```bash
git log --oneline
```

**What it does:**

Displays the commit history in a short, one-line format.

**Example:**
```bash
git log --oneline
```

### 3. List Files Including Hidden Files

**Command:**
```bash
ls -la
```

**What it does:**

Displays all files and directories, including hidden files.

**Example:**
```bash
ls -la
```

### 4. Explore Git Internal Directory

**Command:**
```bash
ls -la .git/
```

**What it does:**

Displays the internal files and directories of the Git repository.

**Example:**
```bash
ls -la .git/
```

### 5. Check Current HEAD

**Command:**
```bash
cat .git/HEAD
```

**What it does:**

Displays the current HEAD reference.

**Example:**
```bash
cat .git/HEAD
```

### 6. View Repository Configuration

**Command:**
```bash
cat .git/config
```

**What it does:**

Displays the local repository configuration.

**Example:**
```bash
cat .git/config
```

### 7. View Repository Description

**Command:**
```bash
cat .git/description
```

**What it does:**

Displays the repository description.

**Example:**
```bash
cat .git/description
```

---

# 4. Important Git Concepts

| Concept | Explanation |
|---|---|
| Git | Distributed version control system |
| Repository | Project tracked by Git |
| Working Directory | Location where files are created or modified |
| Staging Area | Area where changes are prepared for commit |
| Commit | Saved snapshot of staged changes |
| HEAD | Reference to the current commit or branch |
| .git | Hidden directory containing Git repository data |

---

# 5. What I Learned

1. How to install and verify Git.
2. How to configure Git username and email.
3. How to initialize a Git repository.
4. How to create and track files.
5. How to stage changes using git add.
6. How to commit changes using git commit.
7. How to check repository status.
8. How to view commit history.
9. How to explore the hidden .git directory.

---

# Conclusion

Successfully created my Git Commands Reference document.

This document will help me remember important Git commands,
understand their purpose, and use them during real-world
DevOps projects.


---

## 6. Additional Git Commands

These commands help manage files, branches, and remote repositories.

### 1. Show Remote Repository

**Command:**
```bash
git remote -v
```

**Explanation:** Displays the remote repository names and their URLs. It helps verify the connection between the local repository and GitHub.

**Example:**
```bash
git remote -v
```

### 2. Download Latest Changes

**Command:**
```bash
git pull
```

**Explanation:** Fetches the latest changes from the remote repository and integrates them into the current local branch.

**Example:**
```bash
git pull origin main
```

### 3. Upload Local Commits

**Command:**
```bash
git push
```

**Explanation:** Uploads local commits to the connected remote repository.

**Example:**
```bash
git push origin main
```

### 4. Create a New Branch

**Command:**
```bash
git branch branch-name
```

**Explanation:** Creates a new branch without switching to it.

**Example:**
```bash
git branch feature-branch
```

### 5. Switch Branch

**Command:**
```bash
git switch branch-name
```

**Explanation:** Switches from the current branch to another existing branch.

**Example:**
```bash
git switch feature-branch
```

### 6. Create and Switch Branch

**Command:**
```bash
git switch -c branch-name
```

**Explanation:** Creates a new branch and switches to it immediately.

**Example:**
```bash
git switch -c testing-branch
```

### 7. Remove a Branch

**Command:**
```bash
git branch -d branch-name
```

**Explanation:** Deletes a local branch that has already been merged.

**Example:**
```bash
git branch -d feature-branch
```

### 8. Show Remote and Local Branches

**Command:**
```bash
git branch -a
```

**Explanation:** Displays all local and remote-tracking branches.

**Example:**
```bash
git branch -a
```

### 9. Restore an Unstaged File

**Command:**
```bash
git restore filename
```

**Explanation:** Discards unstaged changes in a file and restores it to the latest committed version. Use carefully because discarded changes cannot easily be recovered.

**Example:**
```bash
git restore git-commands.md
```

### 10. Unstage a File

**Command:**
```bash
git restore --staged filename
```

**Explanation:** Removes a file from the staging area without deleting its changes from the working directory.

**Example:**
```bash
git restore --staged git-commands.md
```
---

## 7. More Useful Git Commands

### 1. Show a Specific Commit

**Command:**
```bash
git show HEAD
```

**Explanation:** Displays detailed information about the latest commit, including the changes introduced.

**Example:**
```bash
git show HEAD
```

### 2. View Recent Commits

**Command:**
```bash
git log -5 --oneline
```

**Explanation:** Displays the five most recent commits in a compact format.

**Example:**
```bash
git log -5 --oneline
```

### 3. Compare Two Commits

**Command:**
```bash
git diff HEAD~1 HEAD
```

**Explanation:** Shows the differences between the previous commit and the latest commit.

**Example:**
```bash
git diff HEAD~1 HEAD
```

### 4. View the Current Commit ID

**Command:**
```bash
git rev-parse HEAD
```

**Explanation:** Displays the full commit ID of the current commit.

**Example:**
```bash
git rev-parse HEAD
```

---

## 8. Git File Management Commands

### 1. Rename a File

**Command:**
```bash
git mv old-name new-name
```

**Explanation:** Renames a tracked file and stages the rename.

### 2. Remove a Tracked File

**Command:**
```bash
git rm filename
```

**Explanation:** Removes a tracked file and stages its deletion.

### 3. Ignore Files

**Command:**
```bash
vim .gitignore
```

**Explanation:** Opens or creates the `.gitignore` file to specify files and folders Git should ignore.

**Example:**
```text
*.log
temp/
.env
```
