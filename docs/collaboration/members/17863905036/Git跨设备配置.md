# 在另一台设备配置 OMS Git

本指南适用于 Windows PowerShell。配置保存在这台设备的 OMS 本地仓库中。`origin` 从个人 fork 拉取，向个人 fork 和原仓推送。`git sync-fork` 用于先更新 fork，再更新本地 `master`。

## 1. 配置 GitHub SSH

先检查新设备能否以 `17863905036` 登录。首次连接时，按照 GitHub 官方说明核对主机指纹。

```powershell
ssh -T git@github.com
```

看到 `Hi 17863905036! You've successfully authenticated` 说明认证成功。GitHub 不提供交互式 Shell，这个测试命令通常返回退出码 1。若新设备还没有可用的密钥，生成密钥并把 `.pub` 公钥添加到该账号的 **Settings → SSH and GPG keys**。私钥保留在设备上。 [生成密钥](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) · [添加公钥](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) · [测试 SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

## 2. 克隆或确认本地仓库

尚未克隆时执行以下命令。已有本地副本时，直接进入 OMS 目录。

```powershell
git clone --branch master git@github.com:17863905036/OMS.git
Set-Location OMS
```

运行 `git remote get-url origin`，确认 `origin` 指向 `17863905036/OMS`。下面的步骤会将该远程改为 SSH 并替换现有推送目标。如果这个目录下的 `origin` 指向其他项目，请先切换到正确的 OMS 副本。

需要设置提交署名时，将示例值换成你希望写入提交记录的姓名和邮箱。它们只用于提交记录，SSH 凭据决定远程访问权限。

```powershell
git config --local user.name '你的提交署名'
git config --local user.email '你的提交邮箱'
```

## 3. 配置双仓推送和同步命令

在 OMS 仓库里执行整段命令，重复执行不会增加重复的推送地址。

```powershell
$forkUrl = 'git@github.com:17863905036/OMS.git'
$upstreamUrl = 'git@github.com:HaoruiSong622/OMS.git'

git remote set-url origin $forkUrl
if ((git remote) -contains 'upstream') {
    git remote set-url upstream $upstreamUrl
} else {
    git remote add upstream $upstreamUrl
}

git config --local --replace-all remote.origin.pushurl $forkUrl
git config --local --add remote.origin.pushurl $upstreamUrl

$syncAlias = '!git symbolic-ref --quiet --short HEAD | grep -qx master || { echo Run git sync-fork from master. >&2; exit 1; }; git fetch upstream && git fetch origin && { git merge-base --is-ancestor refs/remotes/upstream/master refs/remotes/origin/master || git push $(git remote get-url origin) refs/remotes/upstream/master:refs/heads/master; } && git pull --ff-only origin master'
git config --local alias.sync-fork $syncAlias
```

## 4. 验证并使用

```powershell
git remote -v
git remote get-url --push --all origin
git branch -vv
git config --local --get alias.sync-fork
```

- `origin` 的拉取地址应为 `17863905036/OMS`。推送地址应恰好有两条，先是 `17863905036/OMS`，再是 `HaoruiSong622/OMS`。`upstream` 的拉取地址应为 `HaoruiSong622/OMS`。
- 本地 `master` 应跟踪 `origin/master`。已有副本若显示跟踪其他分支，可以先执行 `git fetch origin`，再执行 `git branch --set-upstream-to=origin/master master`。
- **推送**：在 `master` 上执行 `git push`，检查两个远程的结果。原仓写权限或分支保护可能拒绝推送，即使 fork 已成功更新。
- **同步**：在 `master` 上执行 `git sync-fork`。它先抓取原仓和 fork 的分支状态，再将原仓的新提交快进推到 fork，最后从 fork 快进更新本地。如果 fork 已经包含原仓的提交，则直接更新本地。分支分叉时命令会停止，应先核对双方各自的提交。
