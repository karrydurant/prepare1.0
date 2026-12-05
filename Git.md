### ✔️Git 基础使用

git 的工作原理如下：

<img width="1982" height="632" alt="image-20250320161914470" src="https://github.com/user-attachments/assets/ca6fcff1-a388-45f5-8d5b-90a1cbf8b61b" />

Workspace：工作区

Index/Stage：暂存区

Repository：仓库区（本地仓库）

Remote：远程仓库

##### 工作流程

最基础的工作流程，首先执行 git pull 获取远程仓库的最新代码，进行代码编写

完成相应功能的开发后执行 git add . 将工作区代码的修改添加到暂存区，再执行 `git commit -m 完成XX功能` 将暂存区代码提交到本地仓库并添加相应注释，最后执行 git push 命令推送到远程仓库

##### 撤回 git commit 操作

当执行了 `git commit -m 注释内容` 命令想要撤回，可以使用 `git reset --soft HEAD^` 把本地仓库回退到当前版本的上一个版本，也就是刚刚还没提交的时候，代码的改动会保留在暂存区和工作区

也可以使用 `git reset --mixed HEAD^`，这样不止回退了刚刚的 git commit 操作，还回退了 git add 操作，代码的改动只会保留在工作区。--mixed 参数是 git reset 命令的默认选项，也就是可以写为 `git reset HEAD^`

##### 撤回 git push 操作

当执行了 git push 命令想要撤回，可以使用 `git reset HEAD^` 将本地仓库回退到当前版本的上一个版本，代码的修改会保留在工作区，然后使用 `git push origin xxx --force` 将本地仓库当前的版本强制推送到远程仓库。
