Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers, but it can be used to track changes in any set of files. 
Git was created by Linus Torvalds in 2005 for development of the Linux kernel, with other kernel developers contributing to its initial development.

***

# Git

## Git
### 1. Basic Git Commands

 - Status check 
 ```
 git status
 ```

 - Create a new branch and move to the branch
```
git checkout -b [a new branch name]
```

Show the branches
```
git branch
git branch -a (show all of branches including remote branch)
```

Work on the new branches
```
git add -A
git commit -am "barcode Saga updated"
git status
git push origin barcode -u
then,
git commit -am "comment1"
git push (* don't need to -u option once it's set to origin)
```

Change to another branch or master
```
git checkout [other branch name] (or master)
```
checkout to the remote branch
```
git checkout --track origin/[branch name]
```

Update master and apply the new master to the working branches.
```
git pull (at master)
git checkout [branches]
git merge master
```

 - Delete Branch
   ```
   git branch -d [branch name]
   ```

 - Reset 
   (* source: https://devconnected.com/how-to-remove-files-from-git-commit/)
   check the history log and try to 1-step back from the commit history
   ```bash
   $ git log
   $ git reset --soft HEAD~1
   ```

   ```
   git reset --hard "커밋 id"
   ```

 - remove .git related files
   ```
   rm -rf .git*
   ```

 - remove committed files
   ```
   git rm --cached <file name>
   git add -A
   git commit -am "xxx"
   git push
   ```