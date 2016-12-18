Welcome to the Discover_Targets wiki!

Jeremy-b-singer, the investigator, is in charge of the master branch;  All other collaborators will use the edits branch, or their own fork from edits or main.  The main branch is locked for now.

Periodically, Jeremy will do a pull request and merge the edits branch to main.

Other collaborators should pull the edits branch before starting work; after working, commit, push, and pull.
You can commit as many times as you want before pushing, but you have a better chance of succeeding if you push frequently.
Pulling is a good idea, too.

In git/bash, if you use the command: git branch
the result should show: 
* edits

When you clone initially, use this syntax:
git clone -b edits https://github.com/jeremy-b-singer/Discover_Targets.git

Most likely place for conflicts is in binary word documents, as they are all or nothing - no nice merging.

Jeremy will merge frequently.  If you lost something in the document, there is a good chance you can get it from the version that is in the main branch, or from some committed version. Hopefully, we will not have too much trouble with this.

Reminder of syntax, from git/bash:

git status: - tells what is modified, what is staged for commit, and what is tracked.  Also tells you how far ahead of the remote branch you are in commits.

git add <filename>
stages a modified file for commit or stages an untracked file for commit.

git commit
Commits all local changes that were staged to the local repository.

git push
sends all your local commits to the remote branch.  Failure can happen if the remote branch has had a commit of a file for which you are pushing a commit;  If this happens, stash your local file somewhere and checkout the conflicting file; 
git pull, make your edits, commit, and push.

git checkout <filename>
This discards local changes for a file.

git pull
Updates your local repository from the remote repository.




