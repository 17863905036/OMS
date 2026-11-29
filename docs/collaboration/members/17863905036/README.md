# 17863905036 的 OMS 个人配置

所有者的 GitHub 登录名为 `17863905036`。目录写入遵循[项目 AI 工作规则](../../../../AGENTS.md#成员身份与个人目录)。

## Git 工作方式

新设备可按[配置 OMS Git](Git跨设备配置.md)中的命令逐步设置与验证。

原仓所有者可按[GitHub 原仓写权限配置说明](GitHub原仓写权限配置.md)为此账号开通协作者写权限并核对 `master` 的推送规则。

| 配置项 | 当前值 |
| --- | --- |
| `origin` 的拉取地址 | `git@github.com:17863905036/OMS.git` |
| `origin` 的推送地址 | `git@github.com:17863905036/OMS.git`、`git@github.com:HaoruiSong622/OMS.git` |
| `upstream` | `git@github.com:HaoruiSong622/OMS.git` |
| 本地默认分支 | `master`，跟踪 `origin/master` |

- 推送已提交的改动时，在 `master` 上执行 `git push`，分别检查 fork 与原仓的结果。
- 同步时，在 `master` 上执行 `git sync-fork`，先同步原仓到 fork，再从 fork 快进更新本地。
- 换设备时，可将当前设备本地 `.git/config` 中 `origin` 的两条 `pushurl`、`upstream` 和 `sync-fork` 别名合并到新克隆的本地配置。SSH 登录凭据在各设备单独配置。
