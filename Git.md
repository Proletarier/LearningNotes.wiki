## Git 基础命令

#### 文件操作与版本退回


* 提交文件
``` 
   git add file      添加文件到暂存区
   git commit -m ''  提交文件到仓库
```

* 撤销修改
```
   git checkout --file    丢弃工作区的修改
   git reset  HEAD  file  把暂存区的修改撤销掉，重新放回工作区
```

* 版本退回
```
  git reset --hard HEAD^    ^代表上个版本 ^^上上个版本   以此类推
  git reset --hard [commit id]
```

* 查看日志
```
  git log 
  git log --pretty=online  简洁版
  git reflog   可以查看历史命令，用来确认退回到哪一个版本
```

* 查看当前状态
```
  git status 
```

* 查看修改内容
```
  git diff
```