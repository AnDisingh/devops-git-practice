
# Task 5: Make More Changes and Build Git History

## Objective

The objective of this task is to practice making multiple changes in a Git repository, checking those changes, staging files, creating separate commits, and pushing them to GitHub.

## 1. Add More Git Commands

I updated my existing `git-commands.md` file by adding more useful Git commands.

### Section 6: Remote and Branch Management Commands

| Command | Explanation |
|---|---|
| `git remote -v` | Displays remote repository URLs. |
| `git pull` | Downloads and integrates changes from the remote repository. |
| `git push` | Uploads local commits to the remote repository. |
| `git branch` | Lists local branches. |
| `git switch` | Switches to another branch. |
| `git switch -c branch-name` | Creates and switches to a new branch. |
| `git branch -d branch-name` | Deletes a merged branch. |
| `git branch -a` | Displays local and remote branches. |
| `git restore filename` | Discards unstaged changes in a file. |
| `git restore --staged filename` | Removes a file from staging without deleting its changes. |

### Section 7: Git History and Comparison Commands

| Command | Explanation |
|---|---|
| `git show HEAD` | Displays details of the latest commit. |
| `git log -5 --oneline` | Displays the five most recent commits in compact format. |
| `git diff HEAD~1 HEAD` | Compares the previous commit with the latest commit. |
| `git rev-parse HEAD` | Displays the full commit ID of the current commit. |

### Section 8: Git File Management Commands

| Command | Explanation |
|---|---|
| `git mv old-name new-name` | Renames a tracked file and stages the rename. |
| `git rm filename` | Removes a tracked file and stages its deletion. |
| `vim .gitignore` | Opens or creates the `.gitignore` file. |

Example `.gitignore` content:

```text
*.log
temp/
.env
```

**Explanation:** The `.gitignore` file tells Git which matching untracked files and folders to ignore.

---

## 2. Check Changes Since the Last Commit

Command:

```bash
git diff
```

**Explanation:**

Displays changes made to tracked files that have not yet been staged.

I used this command to review my changes in `git-commands.md` before staging them.

---

## 3. Stage Changes

Command:

```bash
git add git-commands.md
```

**Explanation:**

Adds the modified file to the staging area.

The staging area contains the changes that will be included in the next commit.

---

## 4. Review Staged Changes

Command:

```bash
git --no-pager diff --staged
```

**Explanation:**

Displays the changes that have been staged and are ready to be committed.

The `--no-pager` option displays the output directly in the terminal.

---

## 5. Create Three Separate Commits

I created three separate commits to maintain a clear Git history.

### Commit 1: Remote and Branch Management Commands

Command:

```bash
git commit -m "Add remote and branch management commands"
```

**Explanation:**

Creates a commit containing the changes made to Section 6.

Commit ID:

```text
11d363c
```

Push changes to GitHub:

```bash
git push
```

### Commit 2: Git History and Comparison Commands

Command:

```bash
git commit -m "Add Git history and comparison commands"
```

**Explanation:**

Creates a separate commit containing the changes made to Section 7.

Commit ID:

```text
04b21a7
```

Push changes to GitHub:

```bash
git push
```

### Commit 3: Git File Management Commands

Command:

```bash
git commit -m "Add Git file management commands"
```

**Explanation:**

Creates a separate commit containing the changes made to Section 8.

Commit ID:

```text
ac27efd
```

Push changes to GitHub:

```bash
git push
```

---

## 6. View Complete Git Commit History

Command:

```bash
git log --oneline
```

**Explanation:**

Displays the Git commit history in a short and readable format.

My actual output:

```text
ac27efd (HEAD -> main, origin/main) Add Git file management commands
04b21a7 Add Git history and comparison commands
11d363c Add remote and branch management commands
88f1283 Add Git commands reference
66681a2 Add Git project documentation
```

**Understanding the output:**

- `ac27efd` is the latest commit ID.
- `HEAD` points to the current commit.
- `main` is my current local branch.
- `origin/main` represents the remote tracking branch on GitHub.

---

## 7. Verify Repository Status

Command:

```bash
git status
```

**Explanation:**

Displays the current state of the working directory and staging area.

My actual output:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

**Understanding the output:**

- I am working on the `main` branch.
- My local branch is synchronized with GitHub.
- All changes have been committed.
- No uncommitted changes remain.

---

## 8. What I Learned

After completing this task, I learned:

1. How to add more Git commands to a reference file.
2. How to check file changes using `git diff`.
3. How to stage changes using `git add`.
4. How to review staged changes.
5. How to create separate commits with meaningful messages.
6. How to push multiple commits to GitHub.
7. How to view commit history using `git log --oneline`.
8. How to verify repository status using `git status`.

---

## 9. Final Result

**Task 5: Successfully Completed!**

I created three separate commits and pushed all changes to my GitHub repository.

Repository:

https://github.com/AnDisingh/devops-git-practice

My local repository and GitHub repository are synchronized.

**Key Learning:**

Git commits help developers maintain a history of project changes. Creating small, meaningful commits makes it easier to track changes, understand project history, and collaborate with other developers.

---

## Conclusion

In this task, I practiced the Git workflow:

```text
Modify Files
     |
     v
git diff
     |
     v
git add
     |
     v
git diff --staged
     |
     v
git commit
     |
     v
git push
     |
     v
git log --oneline
     |
     v
git status
```

This practical exercise improved my understanding of Git version control and GitHub collaboration.

