## Reset back to old commit  
```
 git reset --hard <commit-hash>
 git push -f origin master
```

## Create new branch
```
git checkout -b <new branch>
git push -f origin <new branch>
```

## Delete branch
```
$ git push origin --delete <branch_name>
$ git branch -d <branch_name>
```

## Configure tracking branch
```
git branch --set-upstream-to=origin/master ngocson2vn/ansible-datadog-agent
git branch -vv
```

## Change commit author
```
git commit --amend --author="John Doe <john@doe.org>"
```

## Only merge a commit from other branch
```
git cherry-pick <commit-id>
# <commit-id> belongs to other branch
``` 