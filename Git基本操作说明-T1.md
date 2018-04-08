# 初始化仓库
***
使用 git init 命令。
# 添加文件到仓库
***
1. ''git add "file"''. 提交文件到缓存区。
2. git commit -m "message". 提交文件时必要的说明很有必要，这不是一个人工作。
3. 需要注意的是这里可以一次提交多个文件到缓存区，然后一次提交完成。
# 撤销工作区的修改
## 使用 git checkout --readme.txt. 但是这里存在两种情况。
***
1. 一种是readme.txt自修改后还没有被放到暂存区，现在，撤销修改就回到和版本库一模一样的状态。
2. 一种是readme.txt已经添加到暂存区后，又作了修改，现在，撤销修改就回到添加到暂存区后的状态。
3. 总之，就是让这个文件回到最近一次git commit或git add时的状态。
# 使用Bash时一些vim命令。
***
1. 使用 cd 切换工作目录。
2. 使用 pwd 查看当前目录。
3. 进入 vim 之后，键入 Esc 之后再次按住 shift 并键入 ZZ 来推出编辑模式。当然 WQ 也可以保存后退出。
4. 向远程库提交时一定要注意提交时所在的目录，并确定不为空。
# Git鼓励大量使用分支
***
1. 查看分支：git branch.
2. 创建分支：git branch "name".
3. 切换分支：git checkout "name".
4. 创建+切换到此分支：git checkout -b "name".
5. 合并某分支到当前分支：git merge "name".
6. 删除分支：git branch -d "name".



