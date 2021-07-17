## Cheatsheet

```shell
git checkout main
git pull --ff-only origin main
git remote prune origin
```

## GitHub

- [Adding SSH keys](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## VSCode CLI Commands

create new branch
```shell
git branch <branchname> 
```

Create a new branch and switch to it
```shell
git checkout -b <branchname>
```

Switch from one branch to another
```shell
git checkout <branchname>
```

Create a new branch to specific # code
```shell
git checkout -b <branchname>
git reset —hard <hash cord>
```

Rename branch
```shell
git branch -M new-name
```

Delete branch
```shell
git branch -d <branchname> 
git branch -D <branchname>
``` 

Check all local and remote branches
```shell
git branch -a
```

Commit and Push
```shell
git add something.ts
git commit -m “commit-msg here”
git push origin <branch-name>
```

Remove origin branches that were deleted remotely 
```shell
git remote prune origin
git fetch --prune
```

Check working tree is clean
```shell
git status
```

Unset upstream and get new changes from main
```shell
git checkout main
git branch --unset-upstream
git branch -m old_main
git fetch
git checkout main
```