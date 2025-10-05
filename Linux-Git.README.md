
# 1. Git Configuration
git config --global user.name "Your Name"        # Set your name
git config --global unset user.name              # discard name 
git config --global user.email "you@example.com" # Set your email
git config --list                                # Show current settings

# 2. Repository Initialization
git init                       # Create a new repository
git clone <url>                # Clone a repository from GitHub

# 3. Check Status and History
git status                     # Show file status
git log                        # Show commit history
git diff                       # Show changes not staged
git show <commit-id>           # Show details of a commit

# 4. Staging and Committing
git add <file>                 # Add a file to staging
git add .                      # Add all files
git commit -m "message"        # Save changes with a message
git commit -a -m "msg"         # Add and commit modified files in one step

# 5. Branching
git branch                     # List all branches
git branch <branch>            # Create a new branch
git checkout <branch>          # Switch to a branch
git checkout -b <branch>       # Create and switch to a new branch
git merge <branch>             # Merge a branch into the current branch
git branch -d or -D <branch>         # Delete a branch
git branch -m <branch>         # rename a branch

# 6. Remote Repositories (GitHub)
git remote -v                  # Show remotes
git remote add origin <url>    # Add a remote repository
git push -u origin main        # Push first time to 'main' branch
git push                       # Push changes
git pull                       # Pull and merge changes from remote
git fetch                      # Fetch changes without merging

# 7. Undoing Changes
git restore <file>             # Discard changes in a file
git restore .                  # Discard all changes
git reset <file>               # Unstage a file
git reset --hard <commit-id>   # Reset to a specific commit (delete changes)
git revert <commit-id>         # Safely undo a commit

# 8. Viewing and Comparing
git log --graph --all          # Show branches in a tree view
git diff <commit1> <commit2>   # Compare two commits

# 9. File Management
git rm <file>                  # Remove a file from Git
git mv <old> <new>             # Rename or move a file
git clean -f                   # Remove untracked files

# 10. Help
git help                       # Show help
git help <command>             # Help for a specific command
git show <uid<                 # show modif 
git tag                        # creat tag for commit 
git tag --delete               # delete tag
git remote show origin         # show remote 
git blame file                 # show info details 
git blame -L 10,20             # show 10 line 
ssh-keygen -t ed25519 -C "your_email@example.com"
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
git remote set-url origin git@github.com:username/repo.git
git remote -v           = to add ssh key to git 
git config --global alias.st status   = to change 
git config --global --edit = to see edits 
touch .gitignore = nano *.log or !.lag = to hidden 
                  