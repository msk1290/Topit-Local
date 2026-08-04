# Topit Local

这是一个注重隐私、仅在本地运行的 macOS 窗口置顶工具。

[English](./README.md)

## 本地安全改动

- 移除 Sparkle 及应用内全部网络更新路径。
- 移除 AppleScript 支持和 Apple Events 权限。
- 只在用户主动选择置顶窗口时请求录屏与辅助功能权限。
- 用户拒绝录屏权限后不再自动反复重试。
- 默认限制为 30 FPS，并使用点击激活置顶窗口。
- 默认只显示菜单栏图标。
- 增加“Reset Local Data and Quit…”，用于清除设置并关闭登录时启动。
- 选择窗口时按进程 PID 排除 Topit Local 自己生成的遮罩窗口。

完整源码审计记录见 [LOCAL_AUDIT.md](./LOCAL_AUDIT.md)。

## 环境要求

- 此本地分支要求 macOS 15 或更高版本。
- 使用 Xcode 16 或更高版本编译工程。
- 捕获窗口需要“录屏与系统录音”权限。
- 激活、移动、缩放或关闭源窗口需要“辅助功能”权限。

## 编译方法

1. 克隆本仓库。
2. 使用 Xcode 打开 `Topit.xcodeproj`。
3. 选择 `Topit` Target。
4. 设置你自己的唯一 Bundle Identifier 和签名团队。
5. 编译并运行。

本仓库不发布预编译 App。本机临时签名会绑定具体二进制文件，不适合向其他电脑分发。

## 完整移除

先选择“Reset Local Data and Quit…”，然后前往“系统设置 → 隐私与安全性”，撤销 Topit 的“录屏与系统录音”和“辅助功能”权限，最后将 App 移到废纸篓。

## 许可证

本修改版源码项目采用 [AGPL-3.0](./LICENSE) 许可证。
