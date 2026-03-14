# FAQ / 常见问题

## Mac 相关

**Q: 打开提示"已损坏"或"无法验证开发者"？**

v1.9.0+ 已签名+公证，不会有这个问题。如果你用的是旧版本，终端执行：
```bash
xattr -cr /Applications/Lobster\ Baby.app
```

**Q: 支持哪些 Mac？**

所有运行 macOS 10.13+ 的 Mac。提供 Apple Silicon (arm64) 和 Intel (x64) 两个版本。

**Q: 怎么更新？**

龙虾宝宝会自动检测新版本并弹出提示。也可以重新运行安装脚本：
```bash
curl -fsSL https://raw.githubusercontent.com/abczsl520/lobster-baby/main/install.sh | bash
```

## Windows 相关

**Q: SmartScreen 弹出警告？**

点击「更多信息」→「仍要运行」。这是因为 Windows 版暂未签名。

## 功能相关

**Q: Token 数据从哪来？**

扫描本地 OpenClaw session 文件，不联网获取，不上传任何数据。

**Q: 插件安全吗？**

插件运行在沙箱中，需要声明权限并经用户确认。Shell 命令有黑名单，网络请求屏蔽私有 IP，所有操作有超时限制。

**Q: 社区数据收集了什么？**

仅收集昵称和游戏数据（等级、Token、成就、在线天数）。不收集 IP、文件内容、对话记录。

**Q: 支持哪些语言？**

中文和英文。自动检测系统语言，也可以在状态面板手动切换。
