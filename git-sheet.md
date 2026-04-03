# Git Basic Commands - Complete Guide

---

## 1. Setup & Configuration <a name="setup"></a>

```bash
# Set your identity
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

# Set default editor
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "nano"         # Nano
git config --global core.editor "vim"          # Vim

# View configurations
git config --list
git config --global --list

# Color output
git config --global color.ui auto

# Aliases (shortcuts)
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status
git config --global alias.lg "log --oneline --graph"
```

---

## 2. Starting a Repository <a name="starting"></a>

```bash
# Initialize new repository
git init

# Clone existing repository
git clone <repository-url>
git clone <repository-url> <folder-name>

# Clone specific branch
git clone -b <branch-name> <repository-url>
```

---

## 3. Basic Workflow <a name="workflow"></a>

```bash
# Check status
git status
git status -s  # Short format

# Add files to staging
git add <file>           # Single file
git add .                # All files in current directory
git add --all            # All files in entire repo
git add *.js             # All JS files
git add -p               # Patch mode (select changes)

# Commit changes
git commit -m "message"              # With message
git commit -am "message"             # Add + commit (tracked files only)
git commit --amend                   # Modify last commit
git commit --amend -m "new message"  # Change last commit message

# Remove files
git rm <file>            # Remove from Git and disk
git rm --cached <file>   # Remove from Git only (keep on disk)

# Move/rename files
git mv <old> <new>
```

---

## 4. Branching & Merging <a name="branching"></a>

```bash
# List branches
git branch               # Local branches
git branch -r            # Remote branches
git branch -a            # All branches (local + remote)

# Create branch
git branch <branch-name>
git checkout -b <branch-name>   # Create and switch

# Switch branches
git checkout <branch-name>
git switch <branch-name>        # Newer method
git switch -c <branch-name>     # Create and switch

# Merge branches
git checkout main
git merge <branch-name>         # Merge branch into main

# Delete branch
git branch -d <branch-name>     # Safe delete (merged)
git branch -D <branch-name>     # Force delete

# Rename branch
git branch -m <old-name> <new-name>
git branch -m <new-name>        # Rename current branch
```

---

## 5. Remote Repositories <a name="remote"></a>

```bash
# View remotes
git remote -v

# Add remote
git remote add origin <url>

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin upstream

# Push to remote
git push origin main
git push -u origin main          # Set upstream
git push --all origin            # Push all branches
git push --tags                  # Push tags

# Pull from remote
git pull                         # Fetch + merge
git pull origin main
git pull --rebase                # Fetch + rebase

# Fetch only (no merge)
git fetch
git fetch origin
git fetch --all

# Clone with specific branch
git clone -b <branch> <url>
```

---

## 6. Undoing Changes <a name="undoing"></a>

```bash
# Unstage files (keep changes)
git reset HEAD <file>            # Old way
git restore --staged <file>      # New way

# Discard changes in working directory
git checkout -- <file>           # Old way
git restore <file>               # New way

# Uncommit last commit (keep changes)
git reset --soft HEAD~1

# Uncommit + unstage (keep changes)
git reset HEAD~1

# Uncommit + discard changes
git reset --hard HEAD~1

# Revert a commit (safe, creates new commit)
git revert <commit-hash>

# Remove untracked files
git clean -n                     # Dry run (show what would be deleted)
git clean -f                     # Delete untracked files
git clean -fd                    # Delete untracked files and directories
```

---

## 7. Inspection & Debugging <a name="inspection"></a>

```bash
# View commit history
git log
git log --oneline
git log --graph --oneline --decorate
git log -p                       # Show diffs
git log -n 5                     # Last 5 commits
git log --author="name"          # Filter by author
git log --since="2 weeks ago"    # Date filter

# View changes
git diff                         # Unstaged changes
git diff --staged                # Staged changes
git diff HEAD                    # All changes since last commit
git diff <commit1> <commit2>     # Between commits
git diff <branch1> <branch2>     # Between branches

# Show commit details
git show <commit-hash>
git show HEAD~1                  # Previous commit

# Who changed what
git blame <file>

# Find commits
git grep "search text"
git log --grep="search in messages"

# Find when line was added
git blame -L 10,20 <file>
```

---

## 8. Advanced Commands <a name="advanced"></a>

```bash
# Stashing (temporary save)
git stash                        # Save changes
git stash save "message"         # Save with message
git stash list                   # List stashes
git stash apply                  # Apply last stash (keep stash)
git stash pop                    # Apply and remove stash
git stash drop                   # Remove last stash
git stash clear                  # Remove all stashes

# Rebasing
git rebase <branch>              # Rebase current branch
git rebase -i HEAD~3             # Interactive rebase (squash, reorder)
git rebase --continue
git rebase --abort

# Cherry-pick
git cherry-pick <commit-hash>    # Apply specific commit

# Tags
git tag                          # List tags
git tag <tag-name>               # Create lightweight tag
git tag -a v1.0 -m "message"     # Annotated tag
git push origin <tag-name>       # Push specific tag
git push --tags                  # Push all tags
git tag -d <tag-name>            # Delete local tag
git push origin --delete <tag>   # Delete remote tag

# Submodules
git submodule add <url>          # Add submodule
git submodule update --init      # Initialize submodules
git submodule update --remote    # Update submodules

# Bisect (find bug)
git bisect start
git bisect bad                   # Current commit is bad
git bisect good <commit>         # Good commit
git bisect reset                 # End bisect
```

---

## 9. Quick Cheat Sheet <a name="cheatsheet"></a>

### Most Common Commands:
```bash
git status          # What's happening?
git add .           # Stage all changes
git commit -m "msg" # Save changes
git push            # Upload to remote
git pull            # Download from remote
git log --oneline   # View history
git branch          # List branches
git checkout -b new # Create & switch branch
git merge branch    # Merge branch
git clone <url>     # Copy repository
```

### File States Flow:
```bash
# Untracked → Staged → Committed → Pushed
git add file        # Untracked → Staged
git commit -m "msg" # Staged → Committed
git push            # Committed → Remote

# Modified → Staged → Committed
git add file        # Modified → Staged
git commit -m "msg" # Staged → Committed
```

### Undo Flow:
```bash
# Discard changes in working directory
git restore file

# Unstage but keep changes
git restore --staged file

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Safe undo (creates new commit)
git revert HEAD
```

### Branch Management:
```bash
git branch              # List
git checkout -b feature # Create and switch
git checkout main       # Switch to main
git merge feature       # Merge feature into main
git branch -d feature   # Delete feature
```

---

## Pro Tips 💡

1. **Always check `git status`** before committing
2. **Write meaningful commit messages** (present tense, 50 chars max for subject)
3. **Pull before pushing** to avoid conflicts
4. **Never commit sensitive data** (passwords, keys)
5. **Use `.gitignore`** to exclude unnecessary files
6. **Commit early, commit often** - small commits are easier to manage
7. **Make a `.gitignore` file**:
   ```
   node_modules/
   .env
   *.log
   .DS_Store
   dist/
   build/
   ```

---

## Practice Workflow Example

```bash
# Start a new project
mkdir my-project
cd my-project
git init

# Create and track files
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"

# Make changes
echo "print('Hello')" > app.py
git add app.py
git commit -m "Add hello world script"

# Create branch for feature
git checkout -b feature-1
echo "print('Feature')" >> app.py
git commit -am "Add feature"

# Merge feature
git checkout main
git merge feature-1

# Connect to remote
git remote add origin https://github.com/username/repo.git
git push -u origin main
```

---

## Need Help?

```bash
# Get help for any command
git help <command>
git <command> --help
man git-<command>  # Linux/Mac
```

**Remember:** `git status` is your best friend! Run it often! 🚀
