
# Task 2: Create Your Git Project

## Objective
Learn how to create a Git project, initialize a repository,
check Git status, and explore the hidden .git directory.

## Step 1: Create a New Directory

Commands:
```bash
cd ~
mkdir devops-git-practice
cd devops-git-practice
pwd
```

Explanation:
- cd ~ moves to the home directory.
- mkdir creates a new directory.
- cd enters the directory.
- pwd displays the current location.

## Step 2: Initialize Git Repository

Command:
```bash
git init
```

Explanation:
Initializes a new Git repository and creates a hidden .git directory.

## Step 3: Check Git Status

Command:
```bash
git status
```

Explanation:
Displays the current branch and repository status.

Output:
```text
On branch master
No commits yet
nothing to commit
```

## Step 4: Explore Hidden Files

Command:
```bash
ls -la
```

Explanation:
Displays all files, including hidden files and directories.

## Step 5: Explore .git Directory

Command:
```bash
ls -la .git/
```

Explanation:
Displays the internal Git files and directories.

Important files:
- HEAD: Points to the current branch or commit.
- config: Stores repository configuration.
- objects: Stores Git objects.
- refs: Stores branch and tag references.
- hooks: Contains Git hook scripts.
- info: Stores additional repository information.

## Step 6: Check HEAD

Command:
```bash
cat .git/HEAD
```

Output:
```text
ref: refs/heads/master
```

Explanation:
HEAD points to the currently checked-out branch.

## Step 7: Check Git Configuration

Command:
```bash
cat .git/config
```

Explanation:
Displays local repository configuration.

## Step 8: Check Repository Description

Command:
```bash
cat .git/description
```

Explanation:
Displays the repository description.

## What I Learned

1. How to create a project directory.
2. How to initialize Git using git init.
3. How to check Git status.
4. How to display hidden files.
5. How to explore the .git directory.
6. How HEAD and config work.

## Conclusion

Successfully created a Git practice project,
initialized the repository, and explored its internal structure.

