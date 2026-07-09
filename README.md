# Top 10 Git Commands for GitHub

Git is the most widely used version control system, and GitHub is a popular platform for hosting Git repositories. The following commands form the foundation of day-to-day development.

## 1. `git init`
Creates a new Git repository in the current directory by adding a hidden `.git` folder that stores all version history and configuration.

**Example:**
```bash
git init
```

## 2. `git clone`
Downloads an existing repository from GitHub to your local machine, including its complete commit history and branches.

**Example:**
```bash
git clone https://github.com/username/repository.git
```

## 3. `git status`
Shows the current state of the working directory and staging area, indicating which files are modified, staged, or untracked.

**Example:**
```bash
git status
```

## 4. `git add`
Stages changes so they will be included in the next commit. You can stage individual files or all modified files.

**Examples:**
```bash
git add file.txt
git add .
```

## 5. `git commit`
Saves the staged changes to the repository history along with a descriptive message explaining the purpose of the changes.

**Example:**
```bash
git commit -m "Add user authentication feature"
```

## 6. `git pull`
Fetches the latest changes from a remote repository and merges them into the current branch, helping keep your local copy up to date.

**Example:**
```bash
git pull origin main
```

## 7. `git push`
Uploads local commits to a remote repository such as GitHub, making your changes available to collaborators.

**Example:**
```bash
git push origin main
```

## 8. `git branch`
Displays existing branches or creates a new one, enabling parallel development and experimentation.

**Examples:**
```bash
git branch
git branch feature-login
```

## 9. `git checkout`
Switches between branches or restores files. Modern Git also provides `git switch` for branch changes.

**Example:**
```bash
git checkout feature-login
```

## 10. `git merge`
Integrates changes from one branch into another, preserving the history of both branches.

**Example:**
```bash
git merge feature-login
```

## Typical Workflow

1. Clone or initialize a repository.
2. Make changes to files.
3. Stage them with `git add`.
4. Save them with `git commit`.
5. Synchronize with GitHub using `git pull` and `git push`.

Learning these ten commands provides a solid foundation for effective collaboration and version control on GitHub.