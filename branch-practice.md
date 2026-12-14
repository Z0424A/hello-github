# 分支与 Pull Request 实操

> 这个文件是在 `feature/branch-practice` 分支上新建的，用来走一遍「分支 → 提交 → PR → 合并」的完整流程。
> 它体现了分支的意义：**改动先在自己的分支上完成，确认没问题后再合并进 main。**

## 一、分支是什么

分支就是一条独立的开发线。你可以把它理解成「从主线复制出来的草稿纸」：

- 在草稿纸上怎么改都不会影响主线（`main`）
- 改好了，再一次性合回主线
- 改砸了，直接丢掉草稿纸，主线毫发无损

## 二、完整流程（4 步）

```bash
# 1. 拉最新代码，从 main 开一条新分支
git switch main
git pull
git switch -c feature/你的功能名

# 2. 改代码，提交
git add -A
git commit -m "feat: 描述这次做了什么"

# 3. 把分支推到 GitHub
git push -u origin HEAD

# 4. 到网页上开 Pull Request，Review 后合并
```

## 三、Pull Request（PR）是什么

PR 就是**申请把分支合并进 main**。它做三件事：

1. **展示差异**：别人能清楚看到你改了哪几行（diff）
2. **讨论与审查**：同事可以评论、要求修改，在合并前把问题拦下来
3. **留痕**：合并后仍能找到「这个改动为什么来、谁批准的」

真实团队里，**没人直接往 main 提交**，都是走 PR。

## 四、分支命名习惯

| 前缀 | 用途 | 例子 |
|---|---|---|
| `feature/` | 新功能 | `feature/user-login` |
| `fix/` 或 `bugfix/` | 修 bug | `fix/etl-null-value` |
| `docs/` | 文档 | `docs/update-readme` |
| `refactor/` | 重构 | `refactor/clean-etl-script` |
| `hotfix/` | 线上紧急修复 | `hotfix/pipeline-crash` |

## 五、合并后清理

```bash
git switch main          # 回到主线
git pull                 # 拉下刚合并的代码
git branch -d feature/xxx    # 删掉本地分支
git push origin --delete feature/xxx   # 删掉远端分支
```

## 六、大数据项目里分支怎么用

- `main`：稳定可跑的版本，只放已验证的代码
- `feature/xxx`：新写的一个采集任务 / 一张新的维表 / 一段清洗逻辑
- `hotfix/xxx`：线上调度挂了，紧急修

跑批脚本、ETL SQL 也是代码，**一样要走分支和 PR**，否则「谁改了这张表导致昨天数据错了」根本查不出来。
