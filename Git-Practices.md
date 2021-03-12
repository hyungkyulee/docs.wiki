# Git
Git is a distributed version-control system for tracking changes in source code during software development. It is designed for coordinating work among programmers, but it can be used to track changes in any set of files. 
Git was created by Linus Torvalds in 2005 for development of the Linux kernel, with other kernel developers contributing to its initial development.

***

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