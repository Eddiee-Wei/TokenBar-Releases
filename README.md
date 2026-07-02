# TokenBar

TokenBar 是一个 macOS 菜单栏 App，用来查看 Codex 和 Cursor 的额度状态。

## 下载

请到右侧 Releases 下载最新版 DMG：

- [TokenBar v0.1.0](https://github.com/Eddiee-Wei/TokenBar-Releases/releases/tag/v0.1.0)

## 安装

1. 下载 `TokenBar.dmg`。
2. 打开 DMG。
3. 将 `TokenBar.app` 拖到 Applications，或直接运行。
4. 菜单栏会显示当前最紧张的额度百分比。

## Codex 前置条件

TokenBar 不要求输入 Codex token，也不会读取 `~/.codex/auth.json`。

要显示 Codex 额度，本机需要：

- 已安装 `codex` CLI；
- 已登录 Codex；
- `codex app-server --stdio` 可以正常运行；
- TokenBar 能在 PATH 中找到 `codex`。

## Cursor

Cursor 个人账号没有公开实时用量 API。TokenBar 个人模式只提供 Dashboard 跳转和手动百分比；团队/企业用户可以在 App 设置里配置 Cursor Admin API。

## 快捷键

默认按住 `Command + E` 显示 TokenBar，松开关闭。可以在设置页修改。

## 隐私

TokenBar 默认纯本地运行：

- 不上传额度数据；
- 不读取 prompt 或代码内容；
- 不读取 provider 登录缓存；
- API Key 仅保存到 macOS 钥匙串。

## 源码

当前公开仓库只用于发布可下载 DMG。源码仓库暂时私有。
