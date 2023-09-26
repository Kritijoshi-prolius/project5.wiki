*List of commands that we use for github*

git checkout develop-asset :locate to the folder where the new branch is to be added
git branch FLEE-7685 :creates new branch from base branch, here develop-asset 
// 1 command does 2 functions here//
git checkout -b(branch name) origin/base branch: to make branch from a remote branch

git add file name :adds file to the branch. ad file in the folder
ls :to see list of files
git checkout -b(branch name) origin/base branch: to make branch from a remote branch
git push origin<branch name> : to push code


git init : Initialize a new Git repository.


git clone <repository URL>: Clone a remote repository to your local machine.

git add <file>: Stage changes for the next commit.

git commit -m "Message": Commit staged changes with a descriptive message.

git status: Check the status of your working directory and staged files.

git log: View commit history.

git branch: List all branches in the repository.

git branch <branch_name>: Create a new branch.

git checkout <branch_name>: Switch to a different branch.

git merge <branch_name>: Merge changes from one branch into the current branch.

git checkout -b (local-branch-name) (remote-name)/(remote-branch-name) 

git pull: Fetch changes from the remote repository and merge them into the current branch.

git push: Push your local changes to the remote repository.

git remote -v: List all remote repositories linked to your local repository.

git fetch: Download changes from a remote repository without merging.

git diff: Show the differences between the working directory and the last commit.

git reset <file>: Unstage changes for a specific file.

git reset --hard <commit>: Reset your working directory to a specific commit, discarding changes.

git stash: Temporarily save changes that are not ready to be committed.

git tag <tag_name>: Create a new tag for a specific commit.

git checkout <commit>: Switch to a specific commit for inspection or creating a new branch.