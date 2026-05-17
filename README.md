# Sample branching, merging, and resolving merge conflicts in Git using VS Code.
This repository contains a sample project to demonstrate how to use Git for branching, merging, and resolving merge conflicts using Visual Studio Code.

## Getting Started
To get started, clone the repository and navigate to the project directory:

```bash
git clone https://github.com/your-username/sample-git-branch.git
cd sample-git-branch
```

### Creating Branches
Command Line:

```bash
# Create a new branch
git branch feature-branch

# Create and switch to a new branch
git checkout -b feature-branch
# or using newer syntax
git switch -c feature-branch
```

VS Code:

Click the branch name in the bottom-left status bar
Select "Create new branch..."
Enter your branch name and press Enter

### Switching Branches
Command Line:

```bash
git checkout branch-name
# or
git switch branch-name
```

VS Code:

Click the branch name in the bottom-left corner
Select the branch you want to switch to from the list

### Viewing Branches
Command Line:

```bash
# List local branches
git branch

# List all branches (local and remote)
git branch -a

# List remote branches
git branch -r
```

### Merging Branches in Git
Basic Merge
Command Line:

```bash
# Switch to the branch you want to merge INTO
git checkout main

# Merge the feature branch into main
git merge feature-branch
```

VS Code:

Switch to the target branch (e.g., main)
Open Command Palette (Ctrl+Shift+P or Cmd+Shift+P)
Type "Git: Merge Branch"
Select the branch you want to merge from
Fast-Forward vs. Three-Way Merge
Fast-forward merge: When there are no new commits on the target branch, Git simply moves the pointer forward
Three-way merge: When both branches have new commits, Git creates a merge commit

Resolving Merge Conflicts in VS Code
When Conflicts Occur
Merge conflicts happen when:

The same lines in a file are modified differently in both branches
A file is modified in one branch and deleted in another
The same file is added with different content in both branches
Detecting Conflicts in VS Code
When a merge conflict occurs:

VS Code will highlight conflicting files with a ! icon in the Source Control panel
Files will be marked with a "C" (Conflict) status
You'll see inline conflict markers in the editor

Resolving Conflicts in VS Code
Method 1: Using Inline Actions

When you open a file with conflicts, VS Code shows clickable options above each conflict:
Click one of these options:

Accept Current Change: Keep the HEAD version
Accept Incoming Change: Keep the incoming branch version
Accept Both Changes: Keep both versions (stacked)
Compare Changes: View side-by-side diff
Method 2: Using the Merge Editor

Click "Resolve in Merge Editor" when prompted
You'll see a 3-way merge view:
Left: Incoming changes (from the branch you're merging)
Right: Current changes (from your current branch)
Bottom: Result (edit this to resolve conflicts)
Use checkboxes to accept changes from either side
Manually edit the Result pane as needed
Click "Complete Merge" when done
Method 3: Manual Editing

Open the conflicting file
Manually edit the content, removing conflict markers
Keep the code you want from either or both versions
Delete the <<<<<<<, =======, and >>>>>>> markers
Save the file
Completing the Merge
After resolving all conflicts:

VS Code:

Stage all resolved files (click the + icon or use "Stage All Changes")
Enter a commit message
Click the ✓ checkmark to commit

Command Line:

```bash
# Stage resolved files
git add .

# Complete the merge with a commit
git commit -m "Merge feature-branch into main"
```

Aborting a Merge
If you want to cancel the merge:

Command Line:

```bash
git merge --abort
```

VS Code:

Command Palette → "Git: Abort Merge"
Best Practices
Pull before merging: Always git pull to ensure your branch is up to date
Merge frequently: Regularly merge main into your feature branch to reduce conflicts
Commit before merging: Always commit your changes before attempting a merge
Test after resolving: Run tests after resolving conflicts to ensure nothing broke
Use meaningful commit messages: Describe what conflicts were resolved