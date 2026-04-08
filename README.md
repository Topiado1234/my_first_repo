# My First Repo

## Terminal Steps for Creating a Repository
## Steps for every project
 1. Open the termnial and make sure it is the correct directory
 2. Initialize repo, tell gitbash to track. Creates repo ONLY on local
    - Terminal command: `git init` git initialize
 3. Create the online repo to connect with. Go to github.com ==> Click `new repo`
 4. Give it a name and `create Repository`
 5. copy `git remote add origin` command and paste in vsc termnial and hit enter
    - this command links your local repo to the remote destination
    - Check this by running the command

  ## Steps to make and commit a new version of your project:
  1. `git add`. add all files in this directory to a new project version. 
    - ** This does not commit, it just stages changes, these changes can still be over written**
  2. `git commit -m 'commit message` = this command makes a commit and gives it a message

  ## steps to push commit to github.com 
  1. `git push origin -u master`
  2. all subsequent pushes `git push`

  ## vocab
   - `commit` -to save a version, you can locally, push commit to the git hub.
   - `push` - to push commets to online repository