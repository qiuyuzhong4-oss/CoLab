# CoLab

用于公开讨论与协作的项目集合。

## 项目

- [MOVE_AI-sentry](MOVE_AI-sentry/)：从本地 `MOVE_AI` 仓库的 `sentry` 分支导出的文件快照。此目录不包含原仓库的 Git 历史。

后续项目可按“项目名-来源分支”命名目录，并在这里补充说明。目录名只用于辨认内容；Git 分支仍由 Git 管理，本地目录名也不决定 GitHub 仓库名。

## 操作规范

### 1. 先确认来源

在来源仓库运行 `git status --short --branch`、`git branch -a` 和 `git remote -v`，记录要公开的分支与提交。不要仅凭文件夹名称判断它是否是 Git 仓库。本次 `MOVE_AI` 的来源是 `sentry` 分支，原仓库的 `origin` 是另一台 Git 服务器。

### 2. 导出文件快照

从本目录的上级目录运行以下命令，把指定分支的已提交文件导出到 CoLab。首次导出时，目标目录应为空：

```bash
cd "/home/liantian/projects/对照_以及_驱动"
mkdir -p CoLab/MOVE_AI-sentry
git -C MOVE_AI archive sentry | tar -x -C CoLab/MOVE_AI-sentry
```

`git archive` 只导出该分支已提交的文件，不包含未提交的改动，也不包含来源仓库的 `.git`。需要纳入未提交的改动时，先在来源仓库处理并确认提交，再重新导出。更新已有快照时，要核对新增、修改和删除的文件；直接覆盖解压不会删除旧文件。

不要把来源仓库的 `.git` 复制进项目目录，也不要在来源仓库执行 `git remote set-url origin ...`。CoLab 自己的 `.git` 位于 `CoLab/`，它的 `origin` 才指向 `git@github.com:qiuyuzhong4-oss/CoLab.git`。

### 3. 公开前检查并提交

检查导出目录中的配置、密钥、地图、数据、较大文件和第三方代码，确认适合公开且许可允许再提交。`.gitignore` 不会自动排除已经导出的文件；暂存后用 `git status` 核对实际提交内容。

```bash
cd "/home/liantian/projects/对照_以及_驱动/CoLab"
git status --short
git add README.md MOVE_AI-sentry
git status --short
git commit -m "Update MOVE_AI sentry snapshot"
```

首次提交已经完成；后续没有变化时无需重复提交。推送前确认 `git remote -v` 显示预期的 GitHub 地址。若 GitHub 仓库已单独创建首个提交，先查看并整合远端历史，不要用强制推送覆盖它。

```bash
git push -u origin main
```

## 本次判断修正

先前在没有检查 `MOVE_AI/.git` 的情况下，给出了在 `MOVE_AI` 内执行 `git init`、改 `origin` 并推送的命令。这会把已有的多分支来源仓库当成新仓库处理，可能改变原仓库的远端配置，且无法实现“只发布选定分支快照到 CoLab”的目标。正确流程是先检查来源仓库，再在独立的 CoLab 仓库中导出并提交选定内容。原仓库保留自己的分支、历史与远端。
