# TwinDesk

Windows 上的多助手工作台。连接本机的 Codex 和 Antigravity，按项目或独立对话工作，也能把一件事交给多位成员分工、复核。

**[下载 Windows x64 稳定版](https://github.com/moyang24/TwinDesk/releases/latest)**

## 第一次使用

1. 在 Releases 的 Assets 区下载名称以 `-clean-win-x64.zip` 结尾的分享包。解压到可写文件夹，双击其中的 TwinDesk 程序。需要 Microsoft Edge WebView2，Windows 11 通常已安装。
2. 点左下角月亮或太阳左侧的仪表图标，在「新机配置」里选择 [Codex CLI](https://developers.openai.com/codex/cli/) 或 [Antigravity CLI](https://antigravity.google/docs/getting-started/)。安装后点「打开登录」，在官方窗口完成授权，再点「重新检测」。一个平台即可使用。若未检测到已安装的客户端，可点「选择程序」手动指定可信的官方 EXE。
3. 点新建对话，或选一个项目开始工作。「账户用量」显示官方客户端提供的剩余额度和重置时间。软件不附送账号、模型服务或额度。

## 常用功能

- 在输入栏设置模型和思考强度。未固定档位时沿用客户端偏好。
- 无项目对话也能授权工作目录。自动审批由客户端执行。全电脑完全访问允许在当前系统账号权限内读写文件和执行命令，只适用于可信任务。
- 输入 `/swarm` 和目标启动蜂群。侧栏按任务分组，展开工作与审核成员查看子对话。任务完成后可整组移入回收站。回收站默认跨日清理，重要对话建议归档。
- 启动后和使用期间会定期检查 GitHub 稳定版。有新版时，左下角仪表旁出现下载图标。点开查看版本、大小和说明，选择「下载并更新」。关闭面板后可继续聊天，再点图标查看进度。校验通过后，点「重启并安装」。也可以从「设置 → 检查更新」手动查询。程序不会自行开始下载或重启，安装时会保留旧版本备份。更新不会跨电脑同步聊天、项目或登录信息。
- 打开「设置 → 数据存储」查看、复制或更改数据目录。默认位置是 `%LOCALAPPDATA%\TwinDesk-1`。选好新位置后，下次启动复制并校验数据库，旧数据仍保留。项目和现有 Git 工作树留在原位。

## 发行与源码

程序尚未进行 Windows 代码签名。发布页提供 SHA256SUMS.txt 和独立更新程序。每个版本对应的构建源码、第三方声明和许可证都在分享包的 OpenSource 目录，源码压缩包内含 BUILD.md。也可以从发布页下载以 `-source.zip` 结尾的源码包。GitHub 自动生成的 Source code 仅对应本仓库中的发布说明。

TwinDesk 采用 AGPL-3.0-only 许可。原项目署名、修改说明及第三方授权见各版本随附的 NOTICE.md、ORCA-LICENSE.txt 和 THIRD_PARTY.txt。
