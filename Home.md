
These are my notes regarding usage of Git for absolute beginner

---------------------- BASICS ----------------------

**Configuration**

`$ git config --global user.name "Your Name"`

`$ git config --global user.email you@example.com`

**Adding a remote**

`$ git remote add origin https://github.com/user/repo.git`


**Verify new remote**

`$ git remote -v`

**Clone a repo**

`$ git clone username@host:/path/to/repository`

**Get current status of local repo**


`$ git status`

**To put new files and changes in staging area (index)**

`$ git add *`

`$ git add -A .`

(where the dot stands for the current directory and -A ensures even file deletions are included.)

**Unstaging**

You can unstage files by using the git reset command
`$ git reset octofamily/octodog.txt`

Also see [Various ways to remove local Git changes](https://stackoverflow.com/questions/22620393/various-ways-to-remove-local-git-changes)

**Discarding local changes (permanently) to a file**

Files can be changed back to how they were at the last commit (i.e. that is discarding local changes) by using the command: 
`$ git checkout -- <target>`

`$ git checkout -- octocat.txt`  (get rid of all the changes since the last commit for octocat.txt)
Note space before and after -- . The -- simply promising the command line that there are no more options after the '--'

**Discard all local changes to all files permanently**

`git reset --hard`

**Removing all things**

The git rm command which will not only remove the actual files from disk, but will also stage the removal of the files for us.

`$ git rm '*.txt'`

`$ git rm -r folder_to_delete `

(This will recursively remove all folders and files from the given directory.)

**To see the changes about to be committed **

`$ git diff --cached`

Without `--cached`, git diff will show you any changes that you’ve made but not yet added to the index


**Stashing**

Sometimes when you go to pull you may have changes you don't want to commit just yet. One option you have, other than commiting, is to stash the changes. Use the command 

`$ git stash 		`	to stash your changes,

`$ git stash apply 		`to re-apply your changes after your pull.



**To commit**

`$ git commit `

`$ git commit -am "Delete stuff" `

(auto removes deleted files with the commit. No need to use git rm)

`$ git commit -a ` Direct commit without add (only modified files)

This will automatically detect any modified (but not new) files, add them to the index, and commit, all in one step.
Now the file is committed to the HEAD in local, but not in your remote repository yet.




**To view unpushed Git commits**

`git log origin/master..HEAD`   (Also try `git log origin/master..master`)

You can also view the diff using the same syntax

`git diff origin/master..HEAD`




**To see conflicts(if any)**
`$ git diff`

`$ git diff HEAD ` (diff of our most recent commit)

`$ git diff --staged `(see the changes you just staged)




**To resolve conflict in favor of 'theirs' if u are already in conflicted state**

`git checkout --theirs path/to/the/file`

`git add path/to/the/file`

`git commit`


**Above process in case of all files**

`git checkout --theirs . `

`git add . `

`git commit`



**To abort merge process and return the branch to the state before the merge began**

`git merge --abort`



**Logs in one line with graphs**

`$ git log --oneline --graph`

`$ git log --pretty=oneline`

`$ git log --graph --oneline --decorate --all`



**List of Git commits not pushed to origin yet**

`$ git log origin/develop..develop`


**List of Git commits that are in origin's develop but not pulled in local develop yet**

`$ git log develop..origin/develop`




**Commit viewer for Git**

`$ gitk`


***

---------------------- BRANCHES ----------------------

**List of all existing branches**

`$ git branch`

The asterisk marks the branch you are currently on


**Create a new branch**

`$ git branch new_branch`

**To switch to a new branch**

`$ git checkout new_branch`

`$ git checkout -b new_branch `(checkout and create a branch at the same time)


**To merge changes made in new_branch into master**

`$ git merge new_branch`

Ensure that current branch is master

**To show which branches are ahead or behind**
`$ git branch -v`


**To delete a branch**

`$ git branch -d experimental`

This command ensures that the changes in the experimental branch are already in the current branch

**To delete a branch discarding changes made**

`$ git branch -D discard_branch`

**To fetch the latest data from all remotes**

`$ git fetch --all`


**To drop all local commits and fetch latest code**
To drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it like this

`git fetch origin`

`git reset --hard origin/master`

**To Undo a pull request that causes conflict**

`git merge --abort`
can only be run after the merge has resulted in conflicts. git merge --abort will abort the merge process and try to reconstruct the pre-merge state. However, if there were uncommitted changes when the merge started (and especially if those changes were further modified after the merge was started), git merge --abort will in some cases be unable to reconstruct the original (pre-merge) changes. Therefore: Running git merge with uncommitted changes is discouraged: while possible, it leaves you in a state that is hard to back out of in the case of a conflict.

`git reset --hard`
Resets the index and working tree. Any changes to tracked files in the working tree since <commit> are discarded.

***


---------------------- COLLABORATION ----------------------

`master `is the default name for a starting branch when you run `git init`.
`origin` is the default name for a remote when you run `git clone`. If you run `git clone -o booyah` instead, then you will have `booyah/master` as your default remote branch.


**Specify a remote repo**

If you have not cloned an existing repository and want to connect your repository to a remote server, you need to add it with

`$ git remote add origin https://github.com/try-git/try_git.git`

The remote repo is hosted at https://github.com/try-git/try_git.git with shorthand name `origin`


**Pushing Remotely**

To push your local changes (committed to HEAD) to remote repo with shorthand name origin repo (on GitHub).

`$ git push origin master`

The name of our remote is origin and the default local branch name is master. 

Change master to whatever branch you want to push your changes to:
`$ git push origin <branch>`

**Pulling Remotely**

The "pull" command performs two operations: it fetches changes from a remote branch, then merges them into the current branch.

`$ git pull origin master`


