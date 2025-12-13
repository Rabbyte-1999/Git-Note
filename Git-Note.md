### Git 下载

Windows下安装[Git](https://git-scm.com/)，进入官网进行下载。

Ubuntu下安装只需键入以下指令即可：
``` bash
sudo apt install git
sudo apt install gitk # 可选，图形化界面
```

安装完后可以在PowerShell或者Bash中输入`git --version`来检查安装是否成功。

初次安装后需要按照如下指令设置用户名和邮件（保持与Github一致）：
``` bash
git config --global user.name "xxxxx"
git config --global user.email "xxxxx@xxx.com"
```

按照如下指令验证用户名和邮箱设置是否生效：
``` bash
git config user.name
git config user.email
git config --list     # 相比前两条单独的指令输出的内容更全
```

### GitHub 最短案例

当我们在github网站中新建一个仓库后，页面会给出两个命令行案例，分别是新建一个仓库推送至平台或者是推送一个已经存在的仓库：
``` bash
# 新建一个仓库并推送
echo "# git_demo_v1" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin <url>
git push -u origin main

# 推送已经存在的仓库
git remote add origin <url>
git branch -M main
git push -u origin main
```

### Git 指令

###### 创建/克隆仓库
``` bash
# 创建一个新的仓库
git init
# 从托管平台克隆一个已存在的仓库
git clone <url>
git clone <url> new_repo_name
git clone -o xxx <url>         # 指定远程仓库的自定义名称，而不是使用默认的origin
```

执行完`git init`后会在当前目录生成一个默认隐藏的`.git`文件夹，所有 git 相关的内容都在这个文件夹内，删除`.git`文件夹会让 git 失去控制，并且会损失岁所有的仓库版本管理信息。
`git clone`在第一次克隆仓库时使用，之后更新仓库使用`pull`或者`fetch`，克隆的仓库会自动设置好上游，默认将远程仓库所有的对象和历史都复制过来。

###### 提交前的准备
``` bash
# add
git add <file>   # 追踪未被追踪的文件，或，暂存未被暂存的修改
git add .        # 针对当前目录和子目录的所有文件
git add --all    # 针对所有文件
git add -u       # 不追踪，只暂存未被暂存的修改，也就是只作用于已被跟踪的文件
git add -f       # 忽略.gitignore
git add -p       # 交互式暂存

# mv
git mv old_filename.txt new_filename.txt  # 重命名文件
git mv file.txt docs/file.txt             # 移动文件到子目录
git mv src/old.c lib/new.c                # 移动并重命名
git mv old_dir/ new_dir/                  # 移动整个目录
# git mv 等价于如下三个命令的组合
mv old new        # 系统重命名/移动
git rm old        # git删除旧文件
git add new       # git添加新文件
# 推荐使用git mv，而不是系统mv命令，使用git status确认文件状态是否为renamed

# rm
git rm filename.txt                       # 从工作目录和暂存区删除文件
git rm --cached filename.txt              # 只从暂存区（索引）删除，保留工作目录中的文件
git rm -f filename.txt                    # 强制删除（即使文件有未暂存的修改）
git rm -r directory/                      # 删除目录及其所有内容
# git rm 等价于如下两个命令的组合
rm file.txt      # 系统删除
git add -u       # 或 git add file.txt
# 推荐使用git rm，而不是系统rm命令

# reset
git reset filename.txt                    # 取消暂存单个文件
git reset file1.txt file2.txt             # 取消暂存多个文件
git reset                                 # 取消暂存所有文件
git reset dir/                            # 取消暂存目录下的所有文件

# status
git status                                # 查看当前状态
git status -s                             # 简短格式（更简洁）
git status -v                             # 显示更详细的信息
```

###### 提交
``` bash
git commit                      # 提交，因没输入message所以会打开git指定的编辑器
git commit -m 'message'         # 提交
git commit -a -m 'message'      # 只要是已经track的文件都可以一步式提交，不用先 git add
git commit --amend -m 'message' # 重新进行最后一次提交
git commit --amend --no-edit    # 重新进行最后一次提交，但不编辑commit信息
```
引用一个提交Commit的方法有很多，例如：
- 分支名 -- main
- 标签名 -- v0.1
- 提交的哈希值 -- 3e887ab
- 远程分支名 -- origin/main
- 当前的提交 -- HEAD
- 三次前的提交 -- HEAD^^^/HEAD~3

###### 分支管理
``` bash
git branch                      # 查看本地分支
git branch -a                   # 查看所有分支，包括远程
git branch -r                   # 查看远程分支
git branch -f main HEAD         # 强制移动分支到HEAD
git branch -v                   # 详细输出（显示最近提交和上游分支）
git branch -vv                  # 显示上游跟踪信息
git branch --merged main        # 查看已合并到 main 的分支
git branch --no-merged main     # 查看未合并到 main 的分支
git branch --contains abc1234   # 查看包含特定提交的分支
git branch --no-contains abc1234 # 查看不包含特定提交的分支
git branch --sort=-committerdate # 按提交日期降序排序（最新的在前）
git branch --sort=committerdate # 按提交日期升序排序（最旧的在前）
git branch -u origin/develop    # 设置上游分支
git branch -u                   # 取消上游关联
git branch --set-upstream-to=origin/develop # 设置上游分支
git branch --unset-upstream                 # 取消上游关联
git branch branchname hashcode # 给hashcode对应的commit再贴一个新的分支名字（不会切过去）

git branch new-feature          # 创建新分支（但不切换）
git branch -d feature-branch    # 删除分支
git branch -D feature-branch    # 强制删除分支，未合并的分支用-D强制删除
git branch -m new-name          # 重命名当前分支
git branch -M new-name          # 强制重命名当前分支，初始化仓库时推荐
git branch -m old-name new-name # 重命名分支
git branch -M old-name new-name # 强制重命名分支，初始化仓库时推荐

git checkout <name>             # 切换分支（可以是远程分支）/标签/提交，切换分支不影响已经在工作目录中的改动
git switch <name>               # git 2.23+ 推荐方式
git checkout -b <name>          # 创建并切换到新分支
git switch -c <name>            # git 2.23+ 推荐方式
git checkout -b hotfix hashcode # 从特定提交创建新分支
git checkout -b feature develop # 从特定分支创建新分支

git merge <name>                # 将分支name合并到当前分支
git merge <name> --no-ff        # 不使用fast forward合并，额外做出一个commit来合并
# merge带来的冲突用git add + git commit -m "conflict fixed"
git rebase <name>               # 合并分支（变基）
# rebase带来的冲突用git add + git rebase --continue
git merge --abort               # 放弃合并
git reset --merge               # 放弃合并，方式二

# 如果想保留当前分支的，用 git checkout --ours xxxxx.jpg
# 如果想保留合并分支的，用 git checkout --theirs xxxxx.jpg

git cherry-pick <commit>        # 将指定的提交应用到当前分支，而不需要合并整个分支
```

###### 差异查看
``` bash
git show                        # 显示最新提交的详细信息
git show <commit>               # 显示特定提交
git show <commit>:filename      # 显示特定提交的特定文件内容
git show <tag>                  # 显示标签
# show vs diff?
# show显示提交与其父提交的差异，diff显示任意两个点的差异
git diff                        # 比较工作目录与暂存区的差异
git diff --staged               # 比较暂存区与最后一次提交的差异
git diff --cached               # 同 --staged
git diff <commit>               # 比较工作目录与特定提交的差异
git diff <commit1> <commit2>    # 比较两个提交之间的差异
git diff <commit1>:file1 <commit2>:file2 # 比较两个提交中特定文件之间的差异
```

###### 清理和仓储
``` bash
git clean -n                    # 查看将要删除的文件（预览，不实际删除）
git clean -f                    # 删除未跟踪的文件（不包括目录）
git clean -fd                   # 删除未跟踪的文件和目录
git clean -fdx                  # 删除未跟踪的文件和目录和被忽略的文件
git clean -fX                   # 只删除被忽略的文件

# 未跟踪文件一般包括：
# 1.新建但从未git add的文件
# 2.构建产物（node_modules/, build/, *.log 等）
# 3.编辑器临时文件（*.swp, .idea/, .vscode/）
# 4.被.gitignore忽略的文件

# .gitignore模板：https://github.com/github/gitignore

git stash                       # 临时保存当前工作目录已被跟踪文件的修改
git stash -u                    # 包含未跟踪的文件
git stash -a                    # 包含未跟踪和忽略的文件
git stash push -m "xxx" -- file1.txt file2.txt # 只保存部分文件
git stash save "xxxx"           # 临时保存当前工作目录的修改，配上文字
git stash list                  # 查看stash列表       
git stash pop                   # 恢复最近的一次stash，并从列表中删除它
git stash pop n                 # 恢复指定的stash（如stash@{n}），并从列表中删除
git stash pop stash@{n}         # 恢复指定的stash（如stash@{n}），并从列表中删除
git stash apply                 # 恢复但不删除stash
git stash apply n               # 同理
git stash apply stash@{n}       # 同理
git stash drop                  # 删除最近的一次stash
git stash drop n                # 同理
git stash drop stash@{n}        # 同理
git stash branch                # 修改引用到一个新的分支上去
# 可以把pop理解成apply+drop
# stash不理解成打了一个包再覆盖，而是理解成一次merge
# 不想用stash就干脆临时先提交上去，再切到其他分支处理，处理完后返回再用git reset --mixed
# 但这种方法确保不要push
```

###### 文件恢复
``` bash
git checkout <commit> <file>         # 将工作目录和暂存区中单个文件恢复到和源一致
git checkout <commit> .              # 将工作目录和暂存区中所有文件恢复到和源一致
git checkout .                       # 将工作目录中所有文件恢复到暂存区的状态
# 例如
git checkout HEAD~2 .       # 用距离现在两个版本的文件来覆盖当前工作目录中的文件
git restore .                        # 工作区恢复到和暂存区一致
git restore --source <commit> <file> # git 2.23+ 推荐方式，指定要恢复到的提交
git restore --staged <file>          # 暂存区恢复到和HEAD一致（没有指定源默认是HEAD）
git restore --staged --worktree <file> # 同时恢复工作区和暂存区
# -S 是 --staged 的缩写，-W 是 --worktree 的缩写
# 例如
git restore --source <commit> <file> -SW
# 总价上面的指令可以看出，下方两条指令功能上是等价的
git checkout <commit> <file>         # 传统写法
git restore --source <commit> <file> --worktree --staged # git 2.23+ 推荐方式
# 同理，下方两条指令不等价
git restore --source <commit> <file> # 只影响工作区，不影响暂存区
git checkout <commit> <file>         # 默认同时影响两者
# reset相对安全，只影响暂存区
git reset <commit> <file> # 将暂存区中单个文件恢复到和HEAD一致（没有指定源默认是HEAD）
```

###### 修改历史
``` bash
git reset <commit>  # 将当前分支的HEAD移动到指定提交，根据选项决定如何处理工作目录和暂存区
# --mixed 移动HEAD指针，并重置暂存区，但不修改工作区（默认）
# --soft 只移动HEAD指针，不修改暂存区和工作区
# --hard 移动HEAD指针，并重置暂存区和工作区
# @可以替代HEAD
# ORIG_HEAD指向危险操作之前HEAD的位置，例如分支合并或者是reset都算是危险操作
git reset ORIG_HEAD --hard
# 如果想恢复被--hard 删除的提交，可以使用git reflog（默认保留30天）找到提交哈希，然后再次reset回去（前提是垃圾回收还没发生）
git revert <commit>  # 类似于cherry-pick的反向操作，push后想回退commit时一般会用
git rebase -i HEAD~6 # 交互式重新整理最近6个提交
```

###### 代码考古
``` bash
git log                                 # 中等格式（默认）
git log --oneline                       # 一行显示（推荐）
git log --short                         # 短格式
git log --full                          # 完整格式
git log --graph --oneline --all         # 分支拓扑
# %h: 简短哈希, %an: 作者名, %ar: 相对时间, %s: 提交说明
git log --format="%h - %an, %ar : %s"   # 自定义格式
# 常用格式占位符
git log --format="%H"                   # 完整提交哈希
git log --format="%h"                   # 简短提交哈希（7位）
git log --format="%an"                  # 作者名字
git log --format="%ae"                  # 作者邮箱
git log --format="%ad"                  # 作者日期
git log --format="%ar"                  # 相对时间
git log --format="%s"                   # 提交说明
git log --format="%b"                   # 提交正文
git log --format="%d"                   # 引用名称（分支、标签）
# 别名设置的案例
git config --global alias.ls 'log --graph --pretty=format:"%h <%an> %ar %s"'
git config --global alias.ll "log --graph --pretty=format:'%C(yellow)%h%Creset -%C(red)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"

# 按数量
git log -10                             # 最近10个提交
git log -n 20                           # 最近20个提交
# 按时间
git log --since="2025-12-01"
git log --until="2025-12-10"
git log --since="2 weeks ago"
git log --after="yesterday"
git log --before="1 month ago"
# 按作者
git log --author="john"
git log --author="john\|jane"           # 多个作者
# 按提交说明
git log --grep="bugfix"                 # 搜索提交说明
git log --grep="bugfix\|feature"
# 按提交是否合并
git log --merges --oneline
git log --no-merges --oneline
# 按文件
git log filename
git log src/                            # 只看 src/ 目录的提交
# HEAD比HEAD~3多了哪些提交（后面比前面的）
git log HEAD~3..HEAD
# 剔除HEAD和HEAD~3共有的提交后显示剩余的
git log 

git blame file.txt                      # 查看文件每一行的最后修改
git blame <commit> filename.txt         # 指定特定提交
git blame -L 10,20 filename.txt         # 只显示10-20行
git blame -L 50,+20 filename.txt        # 从50行开始显示20行
```

###### 远程仓库
``` bash
git remote add <name> <url>     # 添加一个远程仓库
git remote                      # 显示远程仓库的名称
git remote -v                   # 显示远程仓库的名称和url
git remote show origin          # 显示远程的详细信息
git remote rename origin github # 重命名远程
git remote set-url origin https://new.url/repo.git # 修改远程url
git remote remove upstream      # 删除远程

git push origin main            # 将本地main分支推送到远程origin的main分支
# git push origin main = git push origin main:main
# 推到云端后想改名的话可以这样做：
git push origin main:cat        # 将本地main分支推送到远程origin的cat分支
git push                        # 简写形式（如果设置了上游分支）
git push -u origin main         # 推送并设置上游分支
git push --force-with-lease     # 相比-f/--force更安全的强制推送
git push origin -d feature-branch # 删除远程分支
git push origin :feature-branch   # 删除远程分支，冒号写法

git tag                         # 查看标签列表
git tag v1.0.0-light            # 创建轻量标签
git tag v1.0.0 -a -m "Release version 1.0.0" # 创建附注标签（推荐），两种标签信息量不同
git tag -d v1.0.0               # 删除标签
git push --tags                 # 推送所有本地标签到远程仓库
git push --all --tags           # 推送所有分支和所有标签
git push origin --tags          # 指定推送到某个远程仓库
git push origin v1.0.0          # 指定某个标签推送到某个远程仓库
git push origin tag v1.0.0      # 指定某个标签推送到某个远程仓库
git push origin -d tag-name     # 删除远程标签
git push origin :tag-name       # 删除远程标签，冒号写法

git fetch origin main           # 获取远程main分支的最新提交
git fetch origin                # 获取所有远程分支的最新提交
git fetch --all                 # 获取所有远程仓库的所有分支
git fetch origin --tags         # 获取所有标签
git fetch origin tag v1.0.0     # 获取特定标签

git pull origin main            # 从origin远程的main分支拉取并合并到当前分支
git pull                        # 简写形式（如果设置了上游分支），默认merge的形式合并
git pull --rebase               # 不采用默认merge的形式，而是rebase的形式合并
# pull = fetch + merge // pull = fetch + rebase
# 远程分支的简写：@{u}
```

###### 设置Git
``` bash
git config user.name 'Your Name' # 设置某个特定的选项
git config --global ...          # 全局设置
git config alias.st status       # 添加一个别名
```

###### 重要文件
``` bash
.git/config                      # 本地配置文件
~/.gitconfig                     # 全局配置文件
.gitignore                       # 忽略的文件
```

###### 哈希验证
``` bash
printf "Hello\n" | git hash-object --stdin  #（可选，hash计算）
echo "Hello" | git hash-object --stdin      #（可选，hash计算）
```