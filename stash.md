# stash

## 指令

- 將stash取出

> git stash pop

- 查看stash物件

> git cat-file -p stash   

- 列出所有stash

> git stash list 

- stash 命名

>  git stash save -u <message> 

- 取出特定stash

>  git stash apply "stash@{1}"

- 刪除stash

> git stash drop "stash@{1}" 

- 清除stash 

>  git stash clear 
