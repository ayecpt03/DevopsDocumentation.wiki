# Git Command Cheat Sheet
This cheat sheet covers essential and advanced Git commands, with a focus on branch management.<br/>

## Basic Commands
git init: Initializes a new Git repository.<br/>
git clone [url]: Clones a repository from the specified URL.<br/>
git status: Displays the status of working directory and staging area.<br/>
git add [file]: Stages changes to the specified file.<br/>
git add .: Stages all changes in the current directory.<br/>
git commit -m "[message]": Commits staged changes with a descriptive message.<br/>
git commit -a -m "[message]": Commits all changes, including modified files, with a message.<br/>
git log: Shows the commit history.<br/>
git diff: Shows changes between commits, working directory, and index.<br/>
git reset [file]: Unstages the specified file but retains changes.<br/>
git rm [file]: Removes the specified file from the working directory and stages the removal.<br/>
git push [origin] [branch]: Pushes changes to the remote repository.<br/>
git pull [origin] [branch]: Fetches and integrates changes from the remote repository.<br/>

## Branch Management
git branch: Lists all branches in the repository.<br/>
git branch [branch-name]: Creates a new branch.<br/>
git branch -d [branch-name]: Deletes the specified branch.<br/>
git branch -D [branch-name]: Force deletes the specified branch (use with caution).<br/>
git checkout [branch-name]: Switches to the specified branch.<br/>
git checkout -b [branch-name]: Creates and switches to a new branch.<br/>
git merge [branch-name]: Merges the specified branch into the current branch.<br/>
git rebase [branch-name]: Reapplies commits on top of another base branch.<br/>
git cherry-pick [commit]: Applies the changes introduced by the specified commit.<br/>
git switch [branch-name]: Switches to the specified branch (alternative to checkout).<br/>
git switch -c [branch-name]: Creates and switches to a new branch (alternative to checkout -b).<br/>
git merge --no-ff [branch-name]: Merges the specified branch with a merge commit, even if fast-forward is possible.<br/>
git merge --squash [branch-name]: Combines all changes from the specified branch into a single commit.<br/>
git merge --abort: Aborts the current merge process and reverts to the state before the merge.<br/>
git branch --contains [commit]: Lists branches that contain the specified commit.<br/>
git branch --merged: Lists branches that have been merged into the current branch.<br/>
git branch --no-merged: Lists branches that have not been merged into the current branch.<br/>
git stash: Stashes changes in the working directory.<br/>
git stash apply: Applies the most recent stash.<br/>
git stash pop: Applies the most recent stash and removes it from the stash list.<br/>
git stash list: Lists all stashes.<br/>
git stash drop: Removes a stash from the list.<br/>
## Remote Repositories
git remote add [name] [url]: Adds a new remote repository.<br/>
git remote -v: Lists remote repositories.<br/>
git remote remove [name]: Removes the specified remote repository.<br/>
git fetch [remote]: Downloads objects and refs from the remote repository.<br/>
git push --set-upstream [remote] [branch]: Sets the upstream branch for the current branch.<br/>
Reverting and Resetting
git revert [commit]: Reverts the changes of the specified commit.<br/>
git reset [commit]: Resets the index and working directory to the specified commit.<br/>
git reset --hard [commit]: Resets the index, working directory, and HEAD to the specified commit.<br/>
## Configurations
git config --global user.name "[name]": Sets the global user name.<br/>
git config --global user.email "[email]": Sets the global user email.<br/>
git config --list: Lists all Git configuration settings.<br/>
## Viewing and Comparing
git show [commit]: Shows details about a specific commit.<br/>
git blame [file]: Shows who last modified each line of a file.<br/>
git shortlog: Summarizes commit logs by author.<br/>
## Advanced Commands
git rebase [branch]: Reapplies commits on top of another base branch.<br/>
git cherry-pick [commit]: Applies the changes introduced by the specified commit.<br/>
git reflog: Shows the reference log of commits.<br/>
git gc: Runs garbage collection to optimize the repository.<br/>
git fsck: Verifies the connectivity and validity of objects in the repository.<br/>
