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