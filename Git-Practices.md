# Git
Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers, but it can be used to track changes in any set of files. 
Git was created by Linus Torvalds in 2005 for development of the Linux kernel, with other kernel developers contributing to its initial development.

***

## Git

### Initial Command
…or create a new repository on the command line
- echo "# git" >> README.md
- git init
- git add README.md
- git commit -m "first commit"
- git branch -M master
- git remote add origin git@github.com:hyungkyulee/git.git
- git push -u origin master
***
…or push an existing repository from the command line
- git remote add origin git@github.com:hyungkyulee/git.git
- git branch -M master
- git push -u origin master

* since 2020, master branch has been changed to main.



[Issues]
- case1) fatal: refusing to merge unrelated histories
  - solution> git pull origin master --allow-unrelated-histories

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

set to remote branch
```
git checkout --track origin/[branch name]
git pull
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
   git status (we can see the removed files)
   rm -rf <file name>
   git add -A
   git commit -am "xxx"
   git push
   ```

change git commit
```
git commit --amend -m "[new message]"
git push
```

# Setup SSH kye for Git
When you set up SSH, you create a key pair that contains a private key (saved to your local computer) and a public key (uploaded to Bitbucket). Bitbucket uses the key pair to authenticate anything the associated account can access. This two-way mechanism prevents man-in-the-middle attacks.

This first key pair is your default SSH identity. If you need more than a default identity, you can set up additional keys.

 * reference: https://confluence.atlassian.com/bitbucket/set-up-an-ssh-key-728138079.html 

***

## on Windows
### 1. Set up your default identity

Generate the key pair and Enter to accept the default key
```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/c/Users/emmap1/.ssh/id_rsa):
Created directory '/c/Users/emmap1/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /c/Users/emmap1/.ssh/id_rsa.
Your public key has been saved in /c/Users/emmap1/.ssh/id_rsa.pub.
The key fingerprint is: e7:94:d1:a3:02:ee:38:6e:a4:5e:26:a3:a9:f4:95:d4 emmap1@EMMA-PC
```
> Enter and re-enter to set a passphrase (password). This will ask you to check your credential whenever you do git-related activities

check the key files in the .ssh folder
```
$ dir .ssh
id_rsa id_rsa.pub
```
> If you already had the key pair, please copy them to the .ssh folder

### 2. Add the key to the ssh-agent
Not asking passcode again in the git commends (pull/push)

Run the agent
```
$ eval $(ssh-agent)
Agent pid 9700
```

Enter ssh-add command to add the key to the agent
```
$ ssh-add ~/.ssh/id_rsa
Enter passphrase for /c/Users/hyungkyu.lee/.ssh/id_rsa:
Identity added: /c/Users/hyungkyu.lee/.ssh/id_rsa (hyungkyu@deepeyes.co.uk)
```


# Git : Error and Solution

## nothing added to commit but untracked

[Symptom]
```
$ git commit -am "first commit"
On branch master

Initial commit

Untracked files:
        .gitignore
        .gitmodules
        LICENCE
        README.md
        doc/
        src/
        tools/

nothing added to commit but untracked files present
```

[Solution]
The new files and changes are added to git
```
git add -A
```

## Reject to push

[Symptom]
```
$ git push -u origin master
Warning: Permanently added the RSA host key for IP address '140.82.118.3' to the list of known hosts.
Enter passphrase for key '/c/Users/hyungkyu.lee/.ssh/id_rsa': 
To github.com:hyungkyulee/hbbtvReference.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:hyungkyulee/hbbtvReference.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

[Solution]
There are some changes on the server, but no pull
```
git pull
```

## no tracking information when pull

[Symptom]
```
$ git pull
Enter passphrase for key '/c/Users/hyungkyu.lee/.ssh/id_rsa': 
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> master
```

[Solution]
Set upstream or remote origin
```
$ git branch --set-upstream-to=origin/master master
Branch 'master' set up to track remote branch 'master' from 'origin'.
$ git push --set-upstream origin master
```
OR
```
$ git branch --set-upstream-to=origin/master master
$ git pull origin master
```

## refusing to merge unrelated histories

[Symptom]
```
$ git pull
Enter passphrase for key '/c/Users/hyungkyu.lee/.ssh/id_rsa': 
fatal: refusing to merge unrelated histories
```

[Solution]
```
$ git branch --set-upstream-to=origin/master master
$ git pull --allow-unrelated-histories
```

## merge failed

[Symptom]
```
$ git pull
CONFLICT (add/add): Merge conflict in README.md
Auto-merging README.md
Automatic merge failed; fix conflicts and then commit the result.
```

[Solution]
1) merge manually opening the file
2) re-run the git add and commit
3) git push




[Symptom]
```
```

[Solution]
```
```

[Symptom]
```
```

[Solution]
```
```

[Symptom]
```
```

[Solution]
```
```