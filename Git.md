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

### ✔️git rebase 和 merge 的区别

##### Rebase（变基）

是将一个分支上的提交逐个地应用到另一个分支上。当执行 rebase 时，Git 会将目标分支与源分支的共同祖先以来的所有提交挪到目标分支的最新位置。

比如：

原提交

```plaintext
A --- B --- C   main
       \
        D --- E  feature
```

Git 找到共同祖先 B；把 B 之后属于 feature 的提交 D、E 临时摘走；把 feature 分支的起点挪到 main 的最新位置 C；依次重新生成 D'、E'（在 C 的基础上，再把 D 的改动、E 的改动重新做一遍）

结果

```plaintext
A --- B --- C --- D' --- E'
```

##### Merge（合并）

是将两个分支上的代码提交历史合并为一个新的提交。在执行 merge 时，Git 会创建一个新的合并提交，将两个分支的提交历史连接在一起。这样，两个分支的修改都会包含在一个合并提交中。合并后的历史会保留每个分支的提交记录。

### ✔️如何使用 git 命令合并两个分支，发生冲突如何解决

1.查看冲突，当发生冲突时，Git 会提示文件中的冲突部位，可以使用以下命令查看所有冲突文件的状态

`git status`

2.解决冲突，打开包含冲突的文件，看到类似以下的标记

```
<<<<<<< HEAD
//代码来自目标分支
=======
// 代码来自要合并的分支
>>>>>>> branchName
```

要手动编辑这些文件，决定保留哪些变更或者如何整合这些变更

3.标记为已解决，完成冲突解决后，对已解决的文件使用以下命令标记为已解决。

`git add <已解决文件>`

4.完成合并，继续提交这些已解决的冲突文件

`git commit -m "解决合并冲突"`

### ✔️Git 有哪几个工作区域？它们之间是怎么流转的

工作区：本地磁盘上你能直接看到和修改的项目目录

暂存区：git add 之后文件的快照会被暂存在 .git/index 里

本地仓库：git commit 之后，暂存区的内容被固化成一条 commit，记录到本地的 .git 目录

远程仓库：托管在 GitHub、GitLab 等远程服务器上的仓库，git push 把本地 commit 同步过去。

正向数据流：工作区 --git add--> 暂存区 --git commit--> 本地仓库 --git push--> 远程仓库

反向数据流：远程仓库 --git fetch/pull--> 本地仓库 --git checkout/restore--> 工作区

### ✔️git pull 和 git fetch 有什么区别

git fetch：只把远程仓库的最新 commit 拉到本地的远程跟踪分支（比如 origion/main），不会改动当前工作区和本地分支，相当于只 "下载"。拉下来后可以先 `git log origion/main` 看看远程都改了什么，再决定要不要合并

git pull：等价于 git fetch + git merge FETCH_HEAD，先拉取远程更新，然后立刻合并到当前分支（合并操作在本地仓库，暂存区和工作区会自动同步）。

### git diff 有哪些常见用法

git diff 是万能的 "差异查看" 命令，根据对比对象不同有多种模式：

git diff：工作区 vs 暂存区（还没 add 的修改）

git diff --cached / git diff --staged：暂存区 vs HEAD（已经 add 但还没 commit 的修改）

git diff HEAD：工作区 vs HEAD（工作区所有未 commit 的修改，最常用）

git diff main feat/a：两个分支之间的差异

git diff commit1 commit2：两个 commit 之间的差异

git diff main feat/a -- <file>：指定文件的差异

默认对比工作区，--cached 对比暂存区

### ✔️什么是 HEAD 什么是游离 HEAD（detached HEAD）

HEAD 是一个特殊的指针，正常情况下指向 "当前分支的最新 commit"。更准确地说，它通常指向一个分支引用（如 refs/heads/main），然后这个分支再指向具体的 commit。

游离 HEAD（detached HEAD）：当你执行 git checkout <commit-hash> 或 git checkout <tag> 时，HEAD 会直接指向一个 commit 而不是分支。这时你做的新 commit 不属于任何分支，一旦 git switch 切走，这些 commit 就可能被垃圾回收而丢失

如果你在 detached HEAD 状态下做了重要修改，一定要 git switch -c new-branch 创建一个新分支把它们保存下来。
