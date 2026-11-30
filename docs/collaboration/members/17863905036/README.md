# 17863905036 的 OMS 个人配置

所有者的 GitHub 登录名为 `17863905036`。目录写入遵循[项目 AI 工作规则](../../../../AGENTS.md#成员身份与个人目录)。

这个目录的变更和个人配置的进展记录在[个人工作进展](PROGRESS.md)。

[个人待办](TODO.md)用于按顺序逐项确认 OMS 功能设计。

## Git 工作方式

新设备可按[配置 OMS Git](Git跨设备配置.md)中的命令逐步设置与验证。

原仓所有者可按[GitHub 原仓写权限配置说明](GitHub原仓写权限配置.md)为此账号开通协作者写权限并核对 `master` 的推送规则。

| 配置项 | 当前值 |
| --- | --- |
| `origin` 的拉取地址 | `git@github.com:17863905036/OMS.git` |
| `origin` 的推送地址 | `git@github.com:17863905036/OMS.git` |
| `upstream` | `git@github.com:HaoruiSong622/OMS.git` |
| 本地默认分支 | `master`，跟踪 `origin/master` |

- 用户要求 AI 推送时，先把本次提交推到 fork `17863905036/OMS`。成功后报告提交和分支，再询问用户是否将同一批提交推送到原仓 `HaoruiSong622/OMS`。若 fork 推送失败，先处理或报告失败。
- 等用户在 fork 推送成功后明确确认，再单独向 `upstream` 推送。执行前核对待推送提交与已确认的提交一致。`master` 的默认 `git push` 只更新 fork，`git push upstream master` 用于单独更新原仓。
- 同步时，在 `master` 上执行 `git sync-fork`，先同步原仓到 fork，再从 fork 快进更新本地。
- 换设备时，按上面的配置指南设置 `origin` 的唯一推送地址、`upstream` 和 `sync-fork` 别名。SSH 登录凭据在各设备单独配置。
