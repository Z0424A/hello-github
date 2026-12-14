# Git 常用命令速查

> 这个文件是在本地用 Git 提交的，用来跑通「本地改 → commit → push」的完整循环。

## 1. 配置（只做一次）

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
git config --global init.defaultBranch main
```

## 2. 日常三件套（90% 的时间都在用）

```bash
git status                 # 看现在改了什么
git add -A                 # 把所有改动放进暂存区
git commit -m "说明这次改了什么"   # 提交（存一个档）
git push                   # 推到 GitHub
```

## 3. 同步别人的改动

```bash
git pull                   # 拉取远端最新代码
git clone <仓库地址>        # 第一次把仓库复制到本地
```

## 4. 分支与 PR

```bash
git switch -c feature/xxx  # 新建并切换到分支
git switch main            # 切回主分支
git merge feature/xxx      # 把分支合并进当前分支
git push -u origin feature/xxx   # 把分支推到远端，然后在网页上开 Pull Request
```

## 5. 后悔药

```bash
git restore <文件>          # 丢弃工作区的改动
git restore --staged <文件> # 从暂存区拿出来
git reset --soft HEAD~1     # 撤销上一次 commit，改动保留
git log --oneline --graph   # 看提交历史
```

## 6. 常见坑

| 现象 | 原因 / 解决 |
|---|---|
| `Authentication failed` | GitHub 不收账号密码，要用 PAT 或凭据管理器登录 |
| `Connection was reset` | 需要走代理：`git config --global http.proxy http://127.0.0.1:端口` |
| `rejected (fetch first)` | 远端有新提交，先 `git pull` 再 push |
| 中文文件名乱码 | `git config --global core.quotepath false` |

## 7. 推荐学习

- GitHub Skills：https://skills.github.com
- 官方中文文档：https://docs.github.com/zh/get-started
- 交互式学分支：https://learngitbranching.js.org/?locale=zh_CN
