# github 给电脑授权

1. 下载[git客户端](https://git-scm.com/)并安装
2. 打开Git Bash
3. 输入`ssh-keygen -t rsa` 回车,后面所有提示都直接回车. 这一步生成ssh公钥文件,github上需要
4. 登录github->Settings->SSH and GPG keys->New SSH key. title 随便填,起一个能让你记得是这一台电脑的名字即可.ssh key 是按电脑进行授权的,如果你想在另一台电脑也操作github,上面的步骤同样要在另一台电脑上做一遍. key 按如下方法获取. 
   * 在git bash 中输入 `cd 回车`
   * 输入`cd .ssh`
   * 输入`cat id_rsa.pub`
   * 把终端的输出复制粘贴到key里面.点击 Add SSH key 即可完成授权

# 签出(clone)我们团队训练仓库

1. 打开Git Bash. cd 到你要存放仓库的路径(比如 d:/workprojects)
2. 输入`git clone git@github.com:ZG-IT-TEACH/Team-Git-Practice.git` 当前路径下面的Team-Git-Practice文件夹中

# git基本操作

1. 打开Git Bash. cd 到Team-Git-Practice
2. 输入`git branch -a` 查看分支列表,此时也可以看到自己当前所在的分支
3. 输入`git checkout -b 分支名` 从当前状态中新建一个分支. 比如:`git checkout -b Admin-Git-Practice` 会新建一个名为Admin-Git-Practice的分支
4. 在Team-Git-Practice 随便新建文件并添加内容
5. 输入 `git add 你新建的文件` 把你想要版本控制的文件添加到仓库中
6. 输入 `git commit -a -m "首次提交"` 把改动提交到本地仓库. 如果不加-m 参数会弹出vi 编辑器让你自己编写提交日志
7. 输入 `git push origin 你新建的分支名:你新建的分支名` 把本地分支提交的服务器(github上). 比如:`git push origin Admin-Git-Practice:Admin-Git-Practice` 这时你在github上应该会看到Admin-Git-Practice这样的一个分支

以上就是基本的使用流程了,像其他的删除文件,删除分支,解决冲突,还是各位从<<版本控制之道--使用git>>这本书上学习一下吧.并且要理解一下版本控制的整个工作流程.

刚开始的时候我建议各位还是使用git bash 进行命令行操作,这样有助于加深你们对git的理解.以后如果你们愿意,可以下载tortoisegit这个带界面的客户端.但是我觉得它的操作更为复杂.只要你们理解了git的基本原理,那种客户端都是能够使用的.