## 基础概念
+ 远程仓/本地仓/暂存区/工作区
+ 分支
***

## 下载代码
## 更新代码
> 问题：本地已经开发了一段时间代码, 此时更新最新代码失败怎么办？
```shell
# 解决方法1
git stash
# 思路很简单：先将全部的修改放到stage暂存区, 保证工作区是clean的, 然后执行git pull更新即可, 难点主要在冲突的解决.
```

```shell
# 解决方法2
git rebase
```
## 查看代码

## 开发代码
> 问题：想在新的分支开发代码怎么办？

## 提交代码

> 问题：当前目录下存在一些不想提交的修改(eg：编译产生的中间文件)怎么办？
```shell
# 解决方法1

1. 首先将要提交的代码都添加`git add`到index暂存区
2. 执行`git stash -u -k`将无关代码放到stage暂存区
   此时`git status`可以发现untracked的修改全部隐藏掉了，只留下git add的修改记录
   如果此时还有一些untrack的新增文件，可以视情况删除掉，或者再执行一遍`git stash -u -k`
   执行`git stash list`可以看到当前stage暂存区的push记录
3. 执行`git coimmit/git push`提交代码到remote仓
4. 执行`git stash pop`恢复之前忽略的文件，stash push了几次，此时pop几次
   执行`git stash list`可以看到stage暂存区没有任何push记录
   执行`git status`可以查看下恢复的效果如何

# 关于git stash的详细用法介绍及相关原理概念, 见后面章节的介绍.
```

***

## 命令查询
`git stash`

```shell
git stash -u -k     : 备份当前工作区的修改到暂存区Git栈中
git stash list      : 显示git栈中所有备份
git stash clear     : 清空git栈
git stash push file : 备份(隐藏)单个文件
git stash -a        : 备份(隐藏)所有已添加(add)的文件
```
