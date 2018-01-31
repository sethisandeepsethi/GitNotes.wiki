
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



