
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

**Undo**
Files can be changed back to how they were at the last commit by using the command: 
`$ git checkout -- <target>`

`$ git checkout -- octocat.txt`  (get rid of all the changes since the last commit for octocat.txt)
Note space before and after -- . The -- simply promising the command line that there are no more options after the '--'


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

**Logs in one line with graphs**

`$ git log --oneline --graph`

`$ git log --pretty=oneline`

`$ git log --graph --oneline --decorate --all`


**Commit viewer for Git**

`$ gitk`


