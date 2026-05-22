# AckShell

现代化终端应用，支持 SSH、串口、文件浏览器、主题定制与 X11 转发。

## 项目概述

AckShell 是一个功能丰富的跨平台终端模拟器，采用 monorepo 结构管理多个子项目与依赖。

### 技术栈

| 层级 | 技术 |
|------|------|
| **前端框架** | React 19, TypeScript 5.4, Vite 6, Zustand 5 |
| **终端引擎** | xterm.js (fork 分支 canvas-bg) |
| **后端 (nshell)** | Rust 1.94, Tauri 2.x |
| **后端 (ackshell-term)** | Node.js, Electron 29+ |
| **跨平台组件** | portable-pty, serialport, russh (SSH/SFTP) |

### 核心特性

- **多协议支持**: SSH (含 SFTP 文件浏览)、串口连接、本地 Shell
- **文件浏览器**: 本地文件系统 + SSH 远端 SFTP 双向传输
- **主题系统**: 11 个应用主题 + 16+ 终端主题，支持 ANSI 16 色自定义
- **窗口效果**: Windows 亚克力/模糊/Mica 透明效果
- **X11 转发**: vcxsrv 自动发现与懒启动
- **国际化**: 完整中英文支持 (zh-CN, en-US)

## 目录结构

```
ackshell/
 ├── ackshell/ # 主项目 (含 nshell + ackshell-term) 
 │ ├── nshell/ # Tauri 实现 
 │ │ ├── src/ # React 前端源码 
 │ │ └── src-tauri/ # Rust 后端源码 
 │ └── docs/ # 架构文档 
 │   └── architecture/ # 模块架构文档 
 ├── opensource/ # 开源依赖 (asio, xterm.js, zlib 等) 
 ├── native/ # 原生组件 (openssh, vcxsrv) 
 ├── website/ # 项目网站 
 └── release/ # 发布版本管理
```

## 快速开始

### 环境要求

- **Node.js**: 18.x 或更高
- **Rust**: 1.94 或更高
- **pnpm**: 9.x 或更高

### 开发

```bash
# 克隆后同步所有子模块
repo sync

# 进入 nshell 目录
cd ackshell/nshell

# 安装依赖
pnpm install

# 开发模式
pnpm run tauri dev
```

### 构建

```bash
# 构建 Tauri 版本
pnpm run tauri build

# 或使用顶层构建脚本
./build-all.sh  # Unix
./build-all.ps1 # Windows
```

## 子模块说明

### nshell (Tauri 版本)

基于 Tauri 2.x + Rust 的现代化实现，主推版本。

- **前端**: React 19 + xterm.js + Zustand
- **后端**: Rust，提供文件系统、SSH、会话管理、字体服务
- **特色**: 原生窗口效果 (亚克力/模糊)、更小的二进制体积

### ackshell-term (Electron 版本)

基于 Electron 的历史实现，仍在维护。

- **前端**: React 18 + xterm.js
- **后端**: Node.js main process

### opensource/

外部开源库的本地副本:

| 库 | 用途 |
|----|------|
| xterm.js | 终端渲染 (含 canvas-bg 分支修改) |
| asio | 异步 I/O |
| zlib | 压缩 |
| libpng | PNG 图像处理 |
| openssl | TLS/加密 |
| libfido2 | FIDO2/U2F 支持 |
| libserialport | 串口通信 |

### native/

原生组件:

| 组件 | 用途 |
|------|------|
| openssh | SSH 客户端 |
| vcxsrv | Windows X Server |
| superserial | 串口增强 |
| telcli | 终端 CLI 工具 |

## 文档

- [开发者指南](ackshell/docs/developer-guide.md)
- [用户手册](ackshell/docs/user-guide.md)
- [架构文档索引](ackshell/docs/INDEX.md)
- [API 参考](ackshell/docs/api.md)

### 核心架构文档

- [字体加载链路](ackshell/docs/architecture/font-loading-chain.md)
- [终端渲染方案](ackshell/docs/architecture/terminal-render.md)
- [SSH X11 转发](ackshell/docs/architecture/ssh-x11-forwarding.md)
- [本地文件浏览器](ackshell/docs/architecture/file-browser.md)
- [SSH 远端文件浏览器](ackshell/docs/architecture/ssh-file-browser.md)

## 许可证

MIT License
