# Git workflow

## Create a git project
Set up all tools Git needs to begin tracking changes:
```
git init
```
## Staging Area
Add a file to the staging area (where changes will be tracked):
```
git add filename
```
Commit multiple files
```
git add filname1 filename2
```

## Changes in working area
If you make changes in the working area (source file) you can then compare it with staging area:
```
git diff filename
```
(press q to exit diff mode)

## Commit
Stores changes from the staging area in the repository
See if there have been changes waiting for a commit:
```
git status
```
Enter a commit message:
```
git commit -m "this and that added"
```
## See earlier versions
Commits are stored chronologically
```
git log
```

# Backtrack
## Undo changes in commit area
The most recently made commit is the HEAD commit:
```
git show HEAD
```
Restore to the point before that commit:
```
git checkout HEAD filename
```
## Undo changes in staging area
Reset it to the HEAD commit:
```
git reset HEAD filename
```
## Reset to a certain commit
```
git reset first7Characters
```
# Branches
Working on different versions of a project
At the end you can merge with master

Check which branch you're on:
```
git branch
```

## Create a new branch
```
git branch new_branch
```

## Switch to another branch
```
git checkout branch_name
```

## Merge branch with master
```
git merge branch_name
```

## Conflicts
When commiting changes in master and branch and try to merge - system doesn't know what changes are correct
It will add comments in the file marking master as HEAD
Edit as required and add again/commit again

## Delete a branch
After merging with master
```
git branch -d branch_name
```

# Teamwork
You can use remotes - a shared Git repository

Get URL where local repository will be pushed
```
git remote add origin name URL
```
Push changes to GitHub
```
git push origin master
```
Clone the remote repository to work on it:
```
git clone remote_location clone_name
```
The location is the web address or file path - in github URL can be found on right side in code section
Your teammates will not know if you commit changes to the copy

Go to your copy
```
cd clone_name
```

## List remotes
```
git remote -v
```

## See if changes have been made
```
git fetch
```

## Integrate the origin into your local master
```
git merge origin/master
```

## Push your branch to the remote
From there it can then be merged into the master branch
```
git push origin branch_name
```

#USEFUL LINKS
##Preview
http://htmlpreview.github.io/

##Host svg or other formats that are not supportet in preview
https://rawgit.com/

