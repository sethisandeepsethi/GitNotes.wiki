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

