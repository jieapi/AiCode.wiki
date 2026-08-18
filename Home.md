# AiCode 使用手册

AiCode 是运行于 Android 的 AI 编程工具，内置 Linux 容器与终端模拟器，支持 AI 直接读写文件、执行 Shell 命令、运行构建工具；亦支持远程 SSH 服务器作为执行后端。

## 文档导航

- [快速上手](Getting-Started) — 安装、配置与首次使用
- [自定义容器镜像](Custom-Container-Image) — 导入自定义 rootfs 镜像
- [在容器中编译 Android 应用](Build-Android-in-Proot) — 搭建 JDK + Android SDK 环境
- [常见问题](FAQ) — 常见问题与解决办法

## 下载

- 发布页：<https://github.com/jieapi/aicode/releases>
- 请选择与设备架构匹配的安装包：
  - `armsolo` — arm64 架构（主流手机）
  - `x86solo` — x86_64 架构（模拟器、Chromebook）
  - `universal` — 双架构，体积较大
  - 架构不匹配将导致内置容器无法运行

## 功能概览

- **AI Agent**：支持 Anthropic、OpenAI、Gemini 等提供商，通过工具系统与开发环境交互
- **内置终端**：Termux + PRoot Alpine 容器，完整 Linux 命令行环境，支持后台常驻与多标签
- **远程 SSH**：远程服务器作为执行后端，命令、文件、终端均走 SSH
- **MCP 协议**：连接本地或远程 MCP 服务器，动态扩展 AI 工具
- **Git 集成**：可视化分支、提交、标签管理
- **远程同步**：SFTP / FTP 工作区同步，内置 FTP 服务端

## 反馈

- 问题排查请先查阅[常见问题](FAQ)
- Bug 与建议：[GitHub Issues](https://github.com/jieapi/aicode/issues)