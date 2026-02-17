# Git Tutorial

A comprehensive guide to Git version control system.

## Table of Contents

1. [Introduction to Git](#introduction-to-git)
2. [Installing Git](#installing-git)
3. [Getting Started](#getting-started)
4. [Basic Git Commands](#basic-git-commands)
5. [Working with Branches](#working-with-branches)
6. [Working with Remotes](#working-with-remotes)
7. [Common Workflows](#common-workflows)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

---

## Introduction to Git

Git is a distributed version control system (VCS) that helps developers track changes in their code, collaborate with others, and manage different versions of their projects.

### Why Use Git?

- **Version Control**: Keep track of every modification to your code
- **Collaboration**: Work with multiple developers on the same project
- **Backup**: Your code is safely stored and can be recovered
- **Branching**: Experiment with new features without affecting the main codebase
- **History**: See who changed what and when

---

## Installing Git

### Windows
1. Download Git from [git-scm.com](https://git-scm.com/)
2. Run the installer and follow the setup wizard
3. Use Git Bash or integrate with Command Prompt

### macOS
```bash
# Using Homebrew
brew install git

# Or download from git-scm.com
```

### Linux
```bash
# Debian/Ubuntu
sudo apt-get update
sudo apt-get install git

# Fedora
sudo dnf install git

# Arch Linux
sudo pacman -S git
```

### Verify Installation
```bash
git --version
```

---

## Getting Started

### Configure Git

Before using Git, set up your identity:

```bash
# Set your name
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Check your configuration
git config --list
```

### Create a New Repository

```bash
# Create a new directory
mkdir my-project
cd my-project

# Initialize Git repository
git init
```

### Clone an Existing Repository

```bash
# Clone a repository
git clone https://github.com/username/repository.git

# Clone to a specific directory
git clone https://github.com/username/repository.git my-folder
```

---

## Basic Git Commands

### Checking Status

```bash
# See the status of your working directory
git status
```

### Adding Files

```bash
# Add a specific file
git add filename.txt

# Add all files
git add .

# Add all files with a specific extension
git add *.js
```

### Committing Changes

```bash
# Commit with a message
git commit -m "Your commit message"

# Add and commit in one step
git commit -am "Your commit message"
```

### Viewing History

```bash
# View commit history
git log

# View compact history
git log --oneline

# View history with graph
git log --graph --oneline --all
```

### Viewing Changes

```bash
# See unstaged changes
git diff

# See staged changes
git diff --staged

# See changes in a specific file
git diff filename.txt
```

### Undoing Changes

```bash
# Discard changes in working directory
git checkout -- filename.txt

# Unstage a file
git reset HEAD filename.txt

# Amend the last commit
git commit --amend

# Revert a commit (creates new commit)
git revert <commit-hash>
```

---

## Working with Branches

Branches allow you to develop features, fix bugs, or experiment without affecting the main codebase.

### Creating and Switching Branches

```bash
# Create a new branch
git branch feature-branch

# Switch to a branch
git checkout feature-branch

# Create and switch in one command
git checkout -b feature-branch

# Using newer syntax
git switch feature-branch
git switch -c feature-branch
```

### Listing Branches

```bash
# List local branches
git branch

# List all branches (local and remote)
git branch -a

# List remote branches
git branch -r
```

### Merging Branches

```bash
# Switch to the branch you want to merge into
git checkout main

# Merge the feature branch
git merge feature-branch
```

### Deleting Branches

```bash
# Delete a local branch
git branch -d feature-branch

# Force delete a branch
git branch -D feature-branch

# Delete a remote branch
git push origin --delete feature-branch
```

---

## Working with Remotes

Remotes are versions of your repository hosted on the internet or network.

### Adding a Remote

```bash
# Add a remote repository
git remote add origin https://github.com/username/repository.git

# View remotes
git remote -v
```

### Fetching and Pulling

```bash
# Fetch changes from remote (doesn't merge)
git fetch origin

# Pull changes from remote (fetches and merges)
git pull origin main

# Pull with rebase
git pull --rebase origin main
```

### Pushing Changes

```bash
# Push to remote
git push origin main

# Push and set upstream
git push -u origin main

# Push all branches
git push --all origin
```

---

## Common Workflows

### Feature Branch Workflow

1. Create a new branch for your feature:
   ```bash
   git checkout -b feature/new-feature
   ```

2. Make changes and commit:
   ```bash
   git add .
   git commit -m "Add new feature"
   ```

3. Push to remote:
   ```bash
   git push -u origin feature/new-feature
   ```

4. Create a pull request on GitHub/GitLab

5. After review, merge into main branch

6. Delete the feature branch:
   ```bash
   git branch -d feature/new-feature
   git push origin --delete feature/new-feature
   ```

### Keeping Your Branch Up to Date

```bash
# Update main branch
git checkout main
git pull origin main

# Update your feature branch
git checkout feature-branch
git merge main

# Or use rebase
git rebase main
```

### Resolving Merge Conflicts

1. When a merge conflict occurs, Git will mark the conflicted files:
   ```bash
   git status
   ```

2. Open the conflicted files and look for conflict markers:
   ```
   <<<<<<< HEAD
   Your changes
   =======
   Incoming changes
   >>>>>>> branch-name
   ```

3. Resolve the conflicts by editing the file

4. Add the resolved files:
   ```bash
   git add resolved-file.txt
   ```

5. Complete the merge:
   ```bash
   git commit
   ```

---

## Best Practices

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb (Add, Fix, Update, Remove)
- Keep the first line under 50 characters
- Add detailed description if needed

**Good Examples:**
```
Add user authentication feature
Fix bug in login validation
Update README with installation instructions
```

**Bad Examples:**
```
fixed stuff
WIP
asdf
```

### Commit Frequency

- Commit often, commit early
- Each commit should represent a logical unit of work
- Don't commit broken code to main branch
- Use feature branches for work in progress

### Branch Naming

Use descriptive branch names:
- `feature/user-login`
- `bugfix/header-alignment`
- `hotfix/security-patch`
- `docs/update-readme`

### .gitignore

Create a `.gitignore` file to exclude files from version control:

```
# Dependencies
node_modules/
vendor/

# Environment files
.env
.env.local

# Build outputs
dist/
build/
*.log

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db
```

---

## Troubleshooting

### Common Issues and Solutions

#### "Permission denied (publickey)"

Generate and add SSH key to GitHub/GitLab:
```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
cat ~/.ssh/id_ed25519.pub
```

#### Undo last commit (keep changes)

```bash
git reset --soft HEAD~1
```

#### Undo last commit (discard changes)

```bash
git reset --hard HEAD~1
```

#### Discard all local changes

```bash
git reset --hard HEAD
```

#### View file from another branch

```bash
git show branch-name:path/to/file
```

#### Stash changes temporarily

```bash
# Save current changes
git stash

# List stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{0}
```

#### Clean untracked files

```bash
# Dry run (see what will be deleted)
git clean -n

# Delete untracked files
git clean -f

# Delete untracked files and directories
git clean -fd
```

---

## Additional Resources

- [Official Git Documentation](https://git-scm.com/doc)
- [GitHub Learning Lab](https://lab.github.com/)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)
- [Pro Git Book](https://git-scm.com/book/en/v2) (Free)

---

## Practice Exercises

### Exercise 1: Basic Setup
1. Create a new directory and initialize a Git repository
2. Create a README.md file
3. Add and commit the file
4. View the commit history

### Exercise 2: Branching
1. Create a new branch called `development`
2. Switch to the new branch
3. Make changes and commit
4. Switch back to `main`
5. Merge `development` into `main`

### Exercise 3: Remote Collaboration
1. Create a repository on GitHub
2. Add it as a remote to your local repository
3. Push your changes
4. Make a change on GitHub
5. Pull the changes to your local repository

---

## Conclusion

Git is a powerful tool that takes practice to master. Start with the basics and gradually explore more advanced features. Remember:

- Commit often
- Use meaningful commit messages
- Don't be afraid to experiment with branches
- Read error messages carefully
- Use `git status` frequently
- Keep learning and practicing!

Happy coding! 🚀
