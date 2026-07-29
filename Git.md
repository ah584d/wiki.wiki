## Install

FIRST GIT installation:<br>
install git + git extension<br>
generate key from git bash and upload it to gitlab (copy content of file id_rsa.pub)<br>
do the first clone from git bash:git clone git@gitlab:xxxx<br>

* setting up kdiff3 as acomparator to fix conflicts in command line
  - git config merge.tool kdiff3

### Generate key for mac/windows:

* ssh-keygen -t rsa -b 3072 -C "xxx@xxx.com"
  - the value "your@mail.com" MUST fit the value of field "title" in github ssh add key page
  - if you need to change the default key name use option: ssh-keygen -t rsa -C "xxx@xxx.com" -f ~/.ssh/my_key_rsa
  - the key is generated here: C:\Users\xxx\.ssh or un mac in /Users/you/.ssh/id_rsa
  - test that your connection works: ```ssh -T git@bitbucket.org```
### Global config

* git config --global --list
* git config --global user.name "FistName LastName"
* git config --global user.email global-config@example.com

### Global config for araxis
core.excludesfile=/Users/xxxuser/.gitignore_global
difftool.sourcetree.cmd=/Applications/Sourcetree.app/Contents/Resources/araxiscompare-w.sh -2 "$LOCAL" "$REMOTE"
difftool.sourcetree.path=
mergetool.sourcetree.cmd=/Applications/Sourcetree.app/Contents/Resources/araxisgitmerge-w.sh "$REMOTE" "$BASE" "$LOCAL" "$MERGED"
mergetool.sourcetree.trustexitcode=true

### .gitconfig file
```
cat ~/.gitconfig
[user]
	name = my name
	email = my@email.com
[core]
	excludesfile = /Users/xxx/.gitignore_global
[commit]
	template = /Users/xxx/.stCommitMsg
[difftool "sourcetree"]
	cmd = /Applications/Sourcetree.app/Contents/Resources/araxiscompare-w.sh -2 \"$LOCAL\" \"$REMOTE\"
	path =
[mergetool "sourcetree"]
	cmd = /Applications/Sourcetree.app/Contents/Resources/araxisgitmerge-w.sh -3 \"$BASE\" \"$LOCAL\" \"$REMOTE\" -o \"$MERGED\"
	trustExitCode = true
```
### Working with many rsa keys
```
#!/bin/bash

# Navigate to the .ssh directory
cd ~/.ssh

# Check if the script argument is "perso"
if [ "$1" == "perso" ]; then
  # Check if already in "perso" mode
  if [ -f id_rsa.tmp ] && [ -f id_rsa.pub.tmp ]; then
    echo "Already in 'perso' mode."
  else
    # Rename id_rsa and id_rsa.pub to temporary filenames
    mv id_rsa id_rsa.tmp
    mv id_rsa.pub id_rsa.pub.tmp

    # Rename id_rsa.github.perso and id_rsa.pub.github.perso to id_rsa and id_rsa.pub
    mv id_rsa.github.perso id_rsa
    mv id_rsa.pub.github.perso id_rsa.pub
    echo "Switched to 'perso' mode."
  fi
elif [ "$1" == "avoda" ]; then
  # Check if already in "avoda" mode
  if [ -f id_rsa.github.perso ] && [ -f id_rsa.pub.github.perso ]; then
    echo "Already in 'avoda' mode."
  else
    # Rename id_rsa and id_rsa.pub to temporary filenames
    mv id_rsa id_rsa.github.perso
    mv id_rsa.pub id_rsa.pub.github.perso

    # Rename id_rsa.tmp and id_rsa.pub.tmp to id_rsa and id_rsa.pub
    mv id_rsa.tmp id_rsa
    mv id_rsa.pub.tmp id_rsa.pub
    echo "Switched to 'avoda' mode."
  fi
else
  echo "Invalid argument. Please use 'perso' or 'avoda' as the argument."
fi
```

or use alias:
 - create file config in ~/.ssh

with the following content:

```
# Repo 2
Host personal    
   HostName github.com
   User git    IdentityFile ~/.ssh/id_rsa_personal

# WorkHost github.com-work  
   HostName github.com  
   User git  IdentityFile ~/.ssh/id_rsa_work
```
## Commands
### Managing repos
### Managing files

### Managing branches
* git clone git@gitlab:xxxx.git
* git checkout develop
* git pull --rebase

* delete remote branch
  - git push origin --delete feature/login

* list of remotes branches available:
  - git branch -r --sort=-committerdate (ordered by the most recent)
* count number of opened branches
  - git branch -r | wc -l

* new branch (name could be 4.0-features/new_name) //can't give name with three level of deep<br>
IF THERE IS ALREADY A BRANCH NAMED 4.0-features, THE NEW BRANCH CREATION 4.0-features/new_name WILL FAIL,<br>
WE CAN'T USE AN EXISTING BRANCH NAME AS PART OF A NEW BRANCH NAME.<br>

  -  create folder where you want to add the new branch
  -  cd into the folder with git bashrc (or clone from git extension)
  -  git clone git@gitlab:xxxx
  -  open the folder with git extensions
  -  right click on the last commit and create new branch
  -  push the new branch
  -  create tag: right click on the last commit and select create tag and check 'push tag to origin'

* Rebase a branch from another branch:

  - go into "commands" menu-->merge branches, current branch is the target<br>
and 'merge with' is the source and make sure 'keep a single branch'<br>
is selected<br>
  - OR from gui make fetch and then right click on the origin branch that we want to merge into the actual branch<br>
  - stash untracked file :git stash save -u<br>
  - git mv for renaming or moving file and saving history

If someone did some commits during the long time of my merge, i won't be able to push,
i will need to to a rebase and git will apply all the commits of the big merge branch,
one by one, which is very  long and very risky.
So if during the branch merge there was only 2 or 3 commits, use pell merge,
and all the last commit will be flattened, and it will be ok.

* apply a disappearing commit from reflog
  - git reflog
  - git cherry-pick hashcode

* check changes on folder
  - git log path_to_folder/*
  - git show commit_hash_numberorigin/

* solve long path file name issue
  - git config  --global core.longpaths true

* git add
  - git add --all

* git commit
  - git commit -m "added my github name"
  - git commit -a -m "set application FQDN in env file"

* git push origin bugfix/fixTests

* search a string among all the repo in an organization
  - org:iot-platform relic

* see list of managed files by git
  - git ls-files

* merge branch into another
  - git checkout target-branch-name
  -  git fetch --all
  -  git merge origin/branch-name-to-be-merged
  -  git push origin feature/oracle-maintenance

or

  - git push origin HEAD:feature/mergeApi
  - git push --set-upstream origin feature/grmAPI

* use merge instead of rebase in command linked
  - git pull merge (default is rebase)

* reset one files
  - git checkout HEAD -- package-lock.json

* start merge conflicts
  - git mergetool

* git create branch
  - git remote add [name_of_your_remote] [name_of_your_new_branch]
  - git push -u origin HEAD:dev
  - git branch -a

* git checkout branch with slash
  - git checkout -b origin/rc/7.0

* abort merge mess with too many conflicts
  - git merge --abort

* fetch all and delete obsolete references
  - git fetch --all --prune

### worktrees
 - ```git worktree list```
 - ```git worktree add -b <new-branch-name> <path/to/new-worktree> <start-point-branch>```
 - tie an existing branch to a worktree ```git worktree add /Users/xxx/dap_1.worktrees/fresh_horse origin/ah584d/ar-00000/grpc_error_skill```

 - remove worktree:
```
# 1. (Optional) confirm the path
git worktree list
arthur/dap_1                         9ebee9d09d [v26.1]
arthur/dap_1.worktrees/bug_download  5a11ca87e5 [ar-00500/download_template_FE]
arthur/dap_1.worktrees/cow_free      5f2f0d87de [tmp/status_ehb_upload]

# 2. Remove the worktree by its path
git worktree remove arthur/dap_1.worktrees/bug_download

# 3. (Optional) manually delete the now-empty directory:
rm -rf arthur/dap_1.worktrees/bug_download

# 4. Delete the branch
git branch -d ar-00500/download_template_FE

```

 - reuse an existing worktree after having merge it branch:
```
 # 1. fetch the 'master' to which you want to start the new branch in the worktree
git fetch origin master

 # 2.create & switch to your feature branch at that commit
git switch -c feature/my-new-task origin/v26.1
```

- rename a worktree:
```
git worktree move /Users/ah/_avoda/artemis/dap_1.worktrees/cow_free /Users/ah/_avoda/artemis/dap_1.worktrees/green_2
```


### Scenarios

 * cancel many commits
   - go the commit one below the one you want to be in the head of the branch
   - right click reset to this commit (mixed)
   - stash the changes
   - click back to the commit at the head of the branch (the higher), and right click reset to this commit (soft)
   - now you will see in stage the files changes that you want to cancel, and commit all of them

 * other way to do it:
   - run : git reflog to detect the hash of the commit to which you want to go back or get it from source tree
   - git checkout <commit-hash>
   - now my branch is in detach mode [you will see "HEAD" tag]
   - create a new branch from this head 
   - merge new branch to original

 * other way to do it:
   - go the commit one below the one you want to be in the head of the branch
   - right click reset to this commit (hard)
   - git push --force origin myBranchName

 * unable to update local ref
   - git gc --prune=now
   - git remote prune origin

 * restore deleted stash
   - git fsck | awk '{print $3}' > tmp.txt
   - cat tmp.txt | xargs git show > tmp2.tx
   - search in tmp2.txt a part of your deleted code and you will find above a commit id
   - git stash apply commit_id
 