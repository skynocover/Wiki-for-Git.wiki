# Wiki for Git

## 基本指令

### commit

> git commit //使用這個會開啟一個檔案來輸入  
> git commit -m "版本紀錄的說明文字"  

### log

顯示所有的[物件名稱](object.md)

> git log  
> git log -2 //限制顯示的數量

### rm

> git rm 'Gruntfile.js'

同時刪掉檔案並將刪除這件事列入版本控管

### mv

> git mv test unit-test

更改名稱

### status 

> git status  
> git status -s //簡易顯示

### 還原

> git rest  
> git rest --hard

可以還原到最後一次commit的狀態

> git checkout master Gruntfile.js

更新到最新的master狀態

### diff

> git diff //比對的是**工作目錄**與**索引**之間的差異  
> git diff commit  
> git diff --cached commit  //比對**索引**與**指定commit物件裡的tree物件**  
> git diff commit1 commit2  

### stash

- 用途

> 目前在工作目錄中所做的變更全部回復到 HEAD 狀態  
> 將檔案放置到暫存區

請參考[stash](stash)

## index

使用指令都是在修改index

![status](./status)

> git status 就是為了查出**最新版**與**索引檔**之間的差異

status檢查stagged與modified的差別  
commit之後索引檔與最新檔才同步