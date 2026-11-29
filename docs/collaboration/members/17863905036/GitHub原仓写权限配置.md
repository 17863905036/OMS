# 为 OMS 协作者配置原仓写权限

这份说明可直接转给 `HaoruiSong622/OMS` 的仓库所有者。目标是为 GitHub 账号 `17863905036` 开通这个仓库的协作者写权限，以便该账号从本地向原仓推送。该账号已能推送自己的 fork `17863905036/OMS`，但原仓曾返回 `Permission to HaoruiSong622/OMS.git denied to 17863905036`。

## 给原仓所有者的 AI

仓库所有者可将此文件交给自己的 AI，并发送以下指令：

> 我授权你使用我已登录的 GitHub 账号，为 `HaoruiSong622/OMS` 邀请 `17863905036` 成为仓库协作者，并检查现有规则是否允许该账号直接推送 `master`。请保留现有分支规则。完成后告诉我邀请状态、仓库写权限和 `master` 规则各自的核验结果。

### 1. 核验账号和仓库

使用仓库所有者已登录的 GitHub 会话。如果 GitHub CLI 已登录，可先执行这些只读查询：

```sh
gh api user --jq .login
gh api repos/HaoruiSong622/OMS --jq '{repository: .full_name, owner_type: .owner.type, default_branch: .default_branch, is_admin: .permissions.admin}'
gh api users/17863905036 --jq .login
```

确认管理的是 `HaoruiSong622/OMS`，目标账号是 `17863905036`，并核实当前账号具有管理协作者的权限。若账号、仓库或仓库所有者类型与这份说明不符，请报告实际情况。CLI 凭据权限不足时，可使用仓库所有者已登录的 GitHub 网页完成同一操作。凭据留在登录工具中。

### 2. 添加仓库协作者

先查看仓库 **Settings → Collaborators**。如 `17863905036` 已有写权限，直接进入下一步。若已有待接受邀请，告诉对方接受即可。其余情况选择 **Add people**，按完整登录名找到 `17863905036`，确认后发出邀请。 [GitHub 邀请个人仓库协作者](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/inviting-collaborators-to-a-personal-repository)

使用 CLI 的 AI 可以执行以下命令。个人仓库使用协作者的默认写权限。若使用细粒度凭据，此请求要求该仓库的 **Administration: write** 权限。 [GitHub 协作者 API](https://docs.github.com/en/rest/collaborators/collaborators#add-a-repository-collaborator)

```sh
gh api --include --method PUT repos/HaoruiSong622/OMS/collaborators/17863905036
```

`201` 表示已发出新邀请，仍需 `17863905036` 自己接受。`204` 时查看实际协作者权限。遇到 `403` 或 `404` 时，先核对当前登录账号、仓库可见性与管理权限，然后报告具体障碍。邀请接受后，仓库所有者可查询：

```sh
gh api repos/HaoruiSong622/OMS/collaborators/17863905036/permission --jq '{login: .user.login, permission, role_name}'
```

### 3. 核对 `master` 的推送规则

在原仓 **Settings → Branches** 和 **Settings → Rules → Rulesets** 中检查作用于 `master` 的分支保护及规则集，也可用 `gh api repos/HaoruiSong622/OMS/rules/branches/master` 查询生效的规则集规则。仓库写权限和分支能否直接推送需要分别确认。 [分支保护说明](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [分支规则 API](https://docs.github.com/en/rest/repos/rules#get-rules-for-a-branch)

- 如果现有规则允许协作者直接推送 `master`，告知 `17863905036` 可以用自己的 SSH 凭据验证。
- 如果 `master` 要求 PR、限制推送人或有其他适用限制，列出具体规则。保持规则原样，可以通过 PR 合入。如果所有者希望改变 `master` 的直推策略，由所有者另行决定。

## `17863905036` 接受邀请并验证

1. 登录自己的 GitHub 账号，打开通知并接受来自 `HaoruiSong622/OMS` 的邀请。
2. 在本地 OMS 仓库运行 `ssh -T git@github.com`，确认 GitHub 问候语中的账号是 `17863905036`。
3. 当原仓允许直推且本地提交确实要发布时，执行 `git push upstream master`，可单独观察原仓结果。日常运行已配置的 `git push` 会分别推送 fork 和原仓。若提示 `non-fast-forward`，先抓取原仓并核对分支，保留双方提交。

**交接时分别报告**：邀请是否已发送或接受、仓库权限是否为 `write`、`master` 的现有规则是否允许直接推送。如果尚未以 `17863905036` 完成实际推送，注明直推结果待验证。
