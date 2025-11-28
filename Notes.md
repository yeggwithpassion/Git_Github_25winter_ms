---
typora-copy-images-to: ./pic
---

# Git & Github

## Git

### 1. What is Git?

- 分布式版本控制系统 DVCS, Distributed Version Control System
  - Distributed: 不需要联网，本地机器就可以使用
  - Version Control: 记录、管理、回溯文件的修改历史
- 官网：http://git-scm.com

-----

### 2. Git Model

![屏幕截图 2025-11-27 112232](./pic/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-11-27%20112232.png)

```scss
(1) Editing     →     工作区（working directory）
        ↓
(2) git add     →     暂存区（stage）
        ↓
(3) git commit  →     本地历史/版本库（.git）
        ↓
(4) git push    →     上传到远端（remote.git, eg.GitHub）
        ↓
(5) git pull    →     从远端拉回最新版本
```

#### （1）.git 中都有什么？

```pgsql
.git
├── HEAD # HEAD 指针，内容是当前最新提交id
├── config
├── description
├── hooks/
├── info/
├── objects/
├── refs/ #存放各种 ref 指针
│   ├── heads/ #本地分支指针
│   └── tags/ #存放标签指针
│   └── remotes/ #远程分支指针
├── index
└── logs/
```

- .git/objects :存储的所有东西都在这里
  - 文件名是对象的 sha1，且头一个字节作为一层目录（加速文件系统）
  - 三种对象类型：commit tree blob
  - ……

-----

### 3. Git 基础配置

**git 账号配置**：便于多人合作区分用户

- 全局配置：之后本地所有git命令都会使用这个配置
  - `git config --global user.name "*name*"`
  - `git config --global user.email "*email*"`
  - `git config --list` 查看所有git配置
- 针对某一版本库专门设置：
  - 同前，不加 `--global`

**创建一个本地 .git 版本库**

- 通过 `git init` 指令

  - `git init`：让当前文件夹变成 git 仓库（创建 .git 文件夹）

  - `git init folder`：创建一个新的文件夹并初始化为 git 仓库


**从github上 clone 一个.git 版本库**  `git clone <url>`

- 复制远程仓库的 **全部版本结构** 到本地，生成一个新的完整仓库。

- 而下载.zip只是单纯下载一个文件

-----

### 4. 文件暂存

- **暂存区 stage**：已经修改，等待commit的文件

#### （1）将文件加入stage

| 指令                    | 功能说明                       |
| ----------------------- | ------------------------------ |
| `git add <file/folder>` | 将指定修改过的文件加入暂存区   |
| `git add .`             | 将当前文件夹所有修改加入暂存区 |

#### （2）删除文件

| 指令                     | 功能说明                                         |
| ------------------------ | ------------------------------------------------ |
| `rm <file>`              | 在工作区删除文件                                 |
| `git rm <file>`          | 同时删除工作区和stage中的文件（相当于先rm再add） |
| `git rm --cached <file>` | 将一个已经add进stage的文件取消暂存               |

#### （3）重命名与状态

| 指令                | 功能说明                                        |
| ------------------- | ----------------------------------------------- |
| `git mv old new`    | 重命名文件                                      |
| `git status`        | 查看working dir与Stage的状态（文件级别）        |
| `git diff`          | 查看wd与stage相比修改的**具体内容**（内容级别） |
| `git diff --staged` | stage vs HEAD(最近一次commit)                   |
| `git diff A B`      | 任意两次 commit 的差异                          |

**三种 status**

1. `Untracked 未追踪文件`：从没有被Git管过的文件，例如新创的文件

   ```shell
   Untracked files:
     (use "git add <file>..." to include in what will be committed)
   ```

2. `tracked 已追踪`

   1. ```shell
      Changes not staged for commit:
        (use "git add <file>..." to update what will be committed)
      ```

   2. ```shell
      Changes to be committed:
        modified: main.cpp
        new file: test.txt
      ```

3. `Ignored 被忽略`

   这些文件被写在 `.gitignore` 中， Git 会自动忽略它们，不会被跟踪。

   Git不会管理这些文件，所以不会提醒你。

   ```shell
   # 查看ignored文件
   git status --ignored
   #查看每个文件是否被忽略，以及匹配规则
   git check-ignore -v file
   # 输出案例
   Ignored files:
      node_modules/
      debug.log
   ```

   - 常用语言的 .gitignore 模板[gitignore](https://github.com/github/gitignore)
   - [什么是gitignore?](https://git-scm.com/docs/gitignore)

-----

### 5. git commit (& What is commit)

> [!IMPORTANT]
>
> #### **什么是commit？**
>
> 可以把**commit**理解成一个object或者一个结构体，其中包括：
>
> 1. 该时刻的文件快照
>
> 2. parent commit: 指向父 commit 的指针
>
> 3. meta data: 作者、时间、注释等元数据
>
>    ```
>    author: Yegg
>    email: xxx@xxx.com
>    timestamp: 2025-11-27
>    message: "Fix bug"
>    ```
>
> 4. 此版本文件树的**哈希指纹**（tree hash）
>
>    - 每一个commit由唯一的 sha-1 标识符（40 位十六进制数）确定
>
> 每次commit都会生成一个节点
>
> #### 什么是commit history？
>
> 而**commit history**，就是：`commit 节点 + 它们之间的 parent 指针`，形成一棵**有向无环图（DAG）**
>
> 以 [Learngitbranch](https://learngitbranching.js.org/) 当中的图为例
>
> <img src="./pic/image-20251127193519051.png" alt="image-20251127193519051" style="zoom:50%;" />
>
> - 每个箭头都表示指向父节点

| 指令                           | 功能说明                                                     |
| ------------------------------ | ------------------------------------------------------------ |
| `git commit -m "message"`      | commit，并附加message                                        |
| `git commit -am "message"`     | Commit **all unstaged changes:**（跳过 add, -am相当于add+message） |
| `git show <commit>`            | 查看某次提交的详细内容                                       |
| `git checkout id`              | 将HEAD移动到`id`，显示详细提交信息                           |
| `git diff <commit1> <commit2>` | 比较两版本差异                                               |

| 指令                      | 功能说明                                 |
| ------------------------- | ---------------------------------------- |
| `git log`                 | **不断回溯父节点**，查看提交历史         |
| `git log <commit/branch>` | 指定分支/节点并回溯                      |
| `git log --oneline`       | 压缩格式显示提交历史，**每一个提交一行** |
| `git log --graph`         | 显示分支结构                             |
| `git log --stat`          | 显示文件删改信息                         |
| `git log -p`              | 显示详细修改内容                         |

#### （1）关于commit message

- 意义是什么：记录更改的原因 / 内容，方便定位 / 回溯（特别是合作项目）

- [Angular 规范](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)

  ```
  <type>([scope]): <summary>
  
  [body]
  
  [footer]
  ```

  - type：更改类型（fix/feat/docs/refactor/perf/test/ci/...）
    - 重大更改可以写 **BREAKING CHANGE** 或 **DEPRECATED**（All CAP）
  - scope：影响范围（可选，比如具体影响的模块等）
  - summary：更改的简要描述，英文一般现在时，首字母小写句末无句号
  - body：详细描述，可选
  - footer：解决 issue 了可以写 Fixes #*id* 或 Closes #*id*

#### (2) Ways to refer to a commit

| 类型                            | 示例                  | 含义                               |
| ------------------------------- | --------------------- | ---------------------------------- |
| **branch（分支）**              | `main`                | 分支名指向的提交                   |
| **tag（标签）**                 | `v0.1`                | 标签指向的提交（通常用于版本发布） |
| **commit ID（提交哈希）**       | `3e887ab`             | 通过完整或部分哈希引用某次提交     |
| **remote branch（远程分支）**   | `origin/main`         | 远端 main 分支的最新提交           |
| **current commit（当前提交）**  | `HEAD`                | 你当前所在的提交                   |
| **relative commit（相对引用）** | `HEAD^^^` 或 `HEAD~3` | 从当前提交向前数 3 次提交          |

-----

### 6. branch分支控制与指针

| 指令                              | 功能说明                                               |
| --------------------------------- | ------------------------------------------------------ |
| `git branch`                      | 列出本地所有分支                                       |
| `git branch <name>`               | 在当前HEAD指向处创建新的branch（但HEAD还未指向branch） |
| `git checkout -b <name>`          | 创建branch并将HEAD指向branch                           |
| `git branch -d <name>`            | 删除分支（安全删除）                                   |
| `git branch -D <name>`            | 强制删除分支                                           |
| `git branch -f <branch> <commit>` | **强制移动分支指针**(`-f` = `--force`)                 |
| `git checkout <branch>`           | 切换到指定分支                                         |
| `git switch <branch>`             | （推荐）切换分支                                       |
| `git diff <branch1> <branch2>`    | 查看分支区别                                           |

![image-20251128124633945](./pic/image-20251128124633945.png)

#### （1） 什么是HEAD

**HEAD**：当前工作区在提交历史中的指针

正常情况下，`HEAD`应该指向一个分支，如`main`或者其他自己创建的branch

- 但，有时候会出现分离指针

##### Detached HEAD 分离HEAD？

- `HEAD`指向某一个`commit`，而不是branch

  > 正常情况，星号 ***** 在分支`main`（即某个分支）上
  >
  > <img src="./pic/image-20251128123353595.png" alt="image-20251128123353595" style="zoom: 50%;" />
  >
  > 但如果执行 `git checkout c2`，HEAD就分离出来，指向了`c2`，此后的修改不会出现在任何分支
  >
  > <img src="./pic/image-20251128123518649.png" alt="image-20251128123518649" style="zoom:50%;" />
  >
  > 此时，如果再`git commit`
  >
  > <img src="./pic/image-20251128123615433.png" alt="image-20251128123615433" style="zoom:50%;" />
  >
  > 此后的修改不会出现在任何分支，`git checkout main`后会出现一条不属于任何分支的提交，相当于除非你记住`c3`的哈希ID，不然这个分支就丢失了
  >
  > <img src="./pic/image-20251128124055272.png" alt="image-20251128124055272" style="zoom:50%;" />
  >
  > 怎么解决？`
  >
  > ```shell
  > git checkout c3
  > git checkout -b foo
  > ```
  >
  > <img src="./pic/image-20251128124253191.png" alt="image-20251128124253191" style="zoom:50%;" />

#### （2）什么是branch

**branch** = 指向某个 commit 的可移动**标签（指针，实际上叫ref引用）**

- 使用分支其实就相当于在说：“我想基于这个提交以及它所有的 parent 提交进行新的工作。”
- **当HEAD 指向 branch 时**，commit 会推动 branch（分支指针） 一起前进。

-----

### 7. merge与rebase

merge和rebase都是两种合并的方法

- **merge** = “把对方的历史**并到我里面**”（历史并列存在）

- **rebase** = “把我的提交**挪到对方提交**之后，像我一开始就在对方基础上写的一样”

#### （1）merge

- 先switch到一个分支
- 再选定一个branch，**merge进来**

<img src="./pic/image-20251128131055965.png" alt="image-20251128131055965" style="zoom:50%;" />

#### （2）rebase

**Rebase** 实际上就是取出一系列的提交记录，“复制”出一份它们的不同，然后在另外一个地方逐个的放下去。

- 先switch到一个branch1，再选定一个branch2，把branch1 **rebase过去**

- 不难发现，如果说两个分支（如main和banana，main是banana祖先）已经线性了，那再把`main` rebase到banana，效果和`git branch -f main banana`一样，即只是单纯移动了main

<img src="./pic/image-20251128130850658.png" alt="image-20251128130850658" style="zoom:50%;" />

- 如果`rebase`时，HEAD指向的时commit而非branch，那不同的commit仍然会逐个放过去，但branch并没有移过来，可能导致**Detached HEAD**![image-20251128131905775](./pic/image-20251128131905775.png)

![image-20251128135353173](./pic/image-20251128135353173.png)

-----

### 8. reset与revert

#### （1）reset for 本地分支

`git reset` 通过把分支记录**回退**几个提交记录来实现撤销改动。你可以将这想象成“**改写历史**”。`git reset` 向上移动分支，原来指向的提交记录就跟从来没有提交过一样。![image-20251128134210330](./pic/image-20251128134210330.png)

其实感觉跟强制移动分支的效果差不多，都是把commit lost

#### （2）revert for 远程分支

> 虽然在你的本地分支中使用 `git reset` 很方便，但是这种“改写历史”的方法对大家一起使用的远程分支是无效！

为了撤销更改并**分享**给别人，我们需要使用 `git revert`。![image-20251128134411884](./pic/image-20251128134411884.png)

-----

## Github

### （1）远程版本库

- 使用一个远程的**“权威”版本库**（remote repository，也是一个普通的git版本库），来让git这种DVCS进行协作

  -  `git clone src dest`

    可以将远程版本库克隆到本地

    - 会自动建立 remote 关联，可通过 git remote 管理

  - `git push `

    会将本地的commit推送到远程版本库

    - 无法直接 push 到远程版本库检出的分支中，因此远程一般使用裸版本库（--bare）

  - git pull 

    会将远程版本库的提交拉取到本地

    - 包含 git fetch 和 git merge 两个步骤

- <img src="./pic/image-20251128141429284.png" alt="image-20251128141429284"  />

### （2）Github基本操作
[给傻子的Git教程](https://www.bilibili.com/video/BV1Hkr7YYEh8/?share_source=copy_web&vd_source=5d6dffdc4713ba3f97c7918610dbb866)

