# firstgitrepo
This is my fist git reposiory.<br>author -Gauravi Sahu


CLONE : cloning a repository in our local machine
        git clone <some link>

CHANGE DIRECTORY : open a specific project folder
        cd <repository name> 
        cd ..          (to get out of specific folder)

LS -A : lists all file & folders in your current directory
        ls -a
        
CLEAR : clear terminal
        clear

STATUS :displays the state of code
        git status
    types of file states reported by git status:
    1. untracked : new files in folder that git has never tracked or committed yet
    2. modified(unstaged): tracked file that you have edited but haven't added to staging area( git add) yet
    3.staged :modified file placed in staging area is ready to be committed
    4.unmodified : unchanged
   
ADD : it move changes from your working directory into staging area so 
      they are queued up for commit command
        git add <file name>
        git add .    (add all files)

COMMIT : it is record of change
        git commit -m"some message"

PUSH : upload local repo(git or local software) content to remote repo
       (github)
        git push origin main

mkdir: create a new folder
        mkdir <folder>
        mkdir <folder1> <folder2> <folder3>(create multiple folder)

init : create a new it repository in current directory. It create hidden .git folder that track your project history.
        git init

git remote add origin : connects your local Git repository to a remote repository (like GitHub or GitLab).
        git remote add origin <link>

Verify the connection to make sure it was added properly :
        git remote -v


BRANCH COMMANDS:
        1. to check branch
        git branch
        2.to rename branch
        git branch -M main
        3. to navigate 
        git checkout <branch name>
        4. to create new branch 
        git checkout -b <new branch name>
        5. to delete branch
        git branch -d <branch name>