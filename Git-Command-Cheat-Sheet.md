# Git Commands Cheat Sheet
This README provides a comprehensive guide to essential Git commands for version control, including basics, repository management, and branching.<br/>

## Basics
git clone [repo-url]: Clones a repository from a remote URL.<br/>
git init: Initializes a new Git repository in the current directory.<br/>
git status: Displays the status of changes in the working directory.<br/>
git add [file]: Stages a file for commit.<br/>
git add .: Stages all changes in the working directory for commit.<br/>
git commit -m "[message]": Commits staged changes with a message.<br/>
git push origin [branch-name]: Pushes commits to a remote repository branch.<br/>
git pull: Fetches and merges changes from the remote repository to the local branch.<br/>
git fetch: Downloads changes from the remote repository without merging.<br/>
git diff: Shows changes between commits, branches, or working directory.<br/>
## Repository Management
### Creation
git init: Initializes a new Git repository in the current directory.<br/>
git remote add origin [repo-url]: Adds a remote repository URL.<br/>
### Access
git remote -v: Lists remote repositories and their URLs.<br/>
git remote remove [remote-name]: Removes a remote repository.<br/>
git remote set-url origin [new-repo-url]: Changes the URL of a remote repository.<br/>
Branch Protection Rules (for GitHub/GitLab)
###  GitHub:
gh repo edit --visibility [public/private]: Edit repository settings, including branch protection (requires GitHub CLI).<br/>
gh repo rules create [branch-name] --required-reviews [number]: Creates a branch protection rule (requires GitHub CLI).<br/>
### GitLab:
gitlab-rails runner "Project.find_by(name: '[project-name]').protect_branch('[branch-name]', 'protected')": Protects a branch via GitLab Rails console.<br/>
## Branching
### Creation
git branch [branch-name]: Creates a new branch.<br/>
git checkout -b [branch-name]: Creates and switches to a new branch.<br/>
### Merging
git checkout [branch-name]: Switches to the specified branch.<br/>
git merge [branch-name]: Merges the specified branch into the current branch.<br/>
Pull Request (PR)
### GitHub:
gh pr create --title "[title]" --body "[body]": Creates a pull request (requires GitHub CLI).<br/>
gh pr list: Lists open pull requests (requires GitHub CLI).<br/>
gh pr merge [pr-id]: Merges a pull request (requires GitHub CLI).<br/>
### GitLab:
git push origin [branch-name]: Pushes the branch to GitLab.<br/>
glab mr create --title "[title]" --description "[description]": Creates a merge request (requires GitLab CLI).<br/>
glab mr list: Lists open merge requests (requires GitLab CLI).<br/>
glab mr merge [mr-id]: Merges a merge request (requires GitLab CLI).<br/>
Peer Review
### GitHub:
gh pr review [pr-id] --approve: Approves a pull request (requires GitHub CLI).<br/>
gh pr review [pr-id] --request-changes: Requests changes on a pull request (requires GitHub CLI).<br/>
### GitLab:
glab mr review [mr-id] --approve: Approves a merge request (requires GitLab CLI).<br/>
glab mr review [mr-id] --request-changes: Requests changes on a merge request (requires GitLab CLI).<br/>