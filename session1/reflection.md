Q1: A commit history gives people an exact timeline when a change was made and the reasons for it. If a bug appeared on recent project versions, you can search and identify the recent commits change and undo it. If a feature has stopped working, I can go back to my recent commits and revert back the changes to pinpoint which commit made the features stopped working. For examples just now, I added a teammate file, and if that file ever broke a feature, I can just revert back to previous commits which is Add Session1 notes to revert it back to it unbroken state.
Q2: Git is simpler version of GitHub where it runs locally on the computer. It can track file changes, create or modified branch and commit history. GitHub is an online service that stores all your repo on clouds. While git offers me a place to store my scm-lab-evidence locally, GitHub will eventually sync them to my GitHub repo that I just created to serve as evidence. It also have collaboration in which I simulate a teammate just now from the exercise given.
Q3: Using a seperate branch minimise the risk of committing a broken feature onto the main branch. Main is usually the latest version of a project with no broken features or issue, so working on a seperate branch help test a feature and fix it before merging it back to the main branch. A pull request also help give another tracebilty where it can be check what was change before merging. If something goes haywire on the seperate branch, it can be deleted without affecting the main branch code.
Q4: Command like git add or git status, git commit, git branch and git switch are  all run locally and only change the states of the local repo from the computer. It stores record of changes locally. Command like git push or git pull or git clone acts as a bridge to the gitHub to update it remotely into the GitHub repo.

Part 1
Repository: The location that holds all of the project details.
Working Tree: The folder where all of your project are viewed, edit, add or delete.
Staging Area: An exclusive area to pick and select file changes before pushing them in the next commit.
Commit: An evidence of any file changes from stages with its own unique ID and description.
Branch: An area where you can test or demo features without changing the main code database.
Merge: Combining every commit from a branch with another branch.
Remote: An online copy of your repo which allow collab and online backup.
Push/Pull/Clone: Commands for controlling your repo
Clone - Copy exactly a repo to your repo
Pull - Pull the latest commit or changes from remote
Push - upload your commit to the online repo
