# VX6学习笔记

## 1. vx6配置及运行

1. 使用git命令克隆vx6项目
2. 下载相关依赖和qemu模拟器
3. 运行vx6项目

## 2. vx6创建函数

### 2.1 创建用户函数

1. 在user/目录下创建一个新的.c文件
2. 编写代码
3. 在Makefile中的用户程序列表添加创建的.c文件
4. 编译并测试


### 2.2 创建内核函数

1. 在kernel/目录下创建一个新的.c文件
2. 编写代码
3. 在Makefile中的内核目标文件列表添加创建的.o文件

## 3. 工具链学习

### 3.1 git命令

`git init` 初始化一个新的git仓库

`git clone <仓库URL>` 克隆一个远程仓库到本地

`git clone --depth 1 <仓库URL>` 克隆一个远程仓库到本地，只下载最新的提交

`git pull` 从远程仓库拉取最新的代码

`git push` 将本地代码推送到远程仓库

`git add <文件名>` 将文件添加到暂存区

`git commit -m "提交信息"` 提交代码

`git branch <分支名>` 创建一个新的分支

`git checkout <分支名>` 切换到指定的分支

`git merge <分支名>` 合并指定分支的代码

`git remote add origin <仓库URL>` 添加远程仓库

`git push -u origin <分支名>` 将本地分支推送到远程仓库并设置为默认分支

`git fetch` 从远程仓库拉取最新的代码

`git pull --rebase` 将远程代码拉取并重新应用本地更改

### 3.2 make命令

### 3.3 gcc命令

### 3.4 gdb命令


