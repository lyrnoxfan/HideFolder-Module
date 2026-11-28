<div align="center">

# HideFolder

**用 bind mount 隐藏文件夹，而不删除任何文件 —— 随时恢复，全局与按应用双模式。**

[![Rust](https://img.shields.io/badge/Rust-2021-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Android-green?logo=android&logoColor=white)](https://www.android.com/)
[![Magisk](https://img.shields.io/badge/Magisk-supported-00AF9C)](https://github.com/topjohnwu/Magisk)
[![KernelSU](https://img.shields.io/badge/KernelSU-supported-3E6BFF)](https://kernelsu.org/)
[![APatch](https://img.shields.io/badge/APatch-supported-9146FF)](https://apatch.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

---

## 简介

HideFolder 是一个面向 **Magisk / KernelSU / APatch** 的通用 Root 模块，用于隐藏 Android 设备上指定的文件夹。它的核心做法是用一个空目录通过 `bind mount` 覆盖目标文件夹，使目标「看起来是空的」，而**磁盘上的文件原封不动**。规则可随时启用、禁用或删除，禁用即 `umount` 恢复；卸载模块时自动恢复全部隐藏。

自 v2.0 起，全部逻辑由单个静态 Rust 二进制实现，直接调用 `mount(2)` / `setns(2)`，取代旧版 shell 脚本；磁盘格式与旧版完全兼容，升级无需迁移。

## ✨ 功能特性

- 📁 **隐藏而非删除**：用空目录 bind mount 覆盖目标文件夹，原始文件不被修改或移动。
- ↩️ **随时恢复**：禁用 / 删除规则立即 `umount` 恢复；卸载模块时自动恢复全部。
- 🌍 **全局隐藏**：开机早期（zygote 启动前）挂载，对所有应用生效。
- 📱 **按应用隐藏**：通过 `setns` 进入目标应用的 mount namespace 单独挂载，不影响其他应用。
- 🖥️ **WebUI 管理**：添加 / 删除 / 启用 / 禁用规则，所见即所得。
- 🔄 **后台补应用**：Rust 守护进程为新启动的目标应用在约 2 分钟内自动补上隐藏。
- 🩺 **本机自检**：WebUI 或 `doctor` 命令逐项检查 root / 命名空间 / 挂载能力，并给出确切原因。
- 🧯 **失败熔断**：挂载全部失败时如实报告 errno、不触碰媒体库，重启后由开机脚本自动重试；所有操作幂等。

## 🧱 技术栈 / 架构

- **语言**：Rust（2021 edition），单一静态二进制 `hidefolder`，目标 `aarch64-unknown-linux-musl`（musl arm64，约几百 KB）。
- **底层依赖**：仅 `libc`，直接封装 `mount(2)` / `umount2(2)` / `setns(2)`，不依赖 `nsenter`；失败时返回确切 errno。
- **运行形态**：Magisk / KernelSU / APatch 模块。shell 仅保留开机钩子 stub（管理器要求钩子为 shell 脚本）与安装脚本。
- **前端**：`webroot/index.html` 提供 WebUI（清爽蓝 iOS 风格），与后端通过文本协议通信（`OK|...` / `ERR|...`）。
- **持久化**：`rules.txt`（规则）、`active.txt`（当前挂载状态）、`hidefolder.log`（日志），位于模块目录，格式与旧版兼容。

## 🚀 快速开始 / 构建

### 安装

1. 下载本仓库打包的 zip（zip 根目录直接包含 `module.prop` 等文件）。
2. 在 Magisk / KernelSU / APatch 的模块页面选择「从本地安装」。
3. 重启手机。
4. 打开模块 WebUI（或 MMRL / WebUI X）管理隐藏规则。

### 使用（WebUI）

- **添加规则**：填写要隐藏的文件夹绝对路径（如 `/sdcard/DCIM/私密相册`），选择「全局隐藏」或「仅对某个应用」并填写包名（如 `com.tencent.mm`）。
- **启用 / 禁用**：点击规则开关，禁用立即恢复，启用立即隐藏。
- **删除**：删除规则的同时恢复该文件夹。
- **一键操作**：应用全部 / 恢复全部 / 运行本机自检。

### 命令行（adb shell / 终端，需 root）

```sh
HF=/data/adb/modules/hidefolder/hidefolder
$HF list                                       # 列出规则（id|启用|范围|路径）
$HF add global /sdcard/私密                     # 添加全局规则
$HF add com.tencent.mm /sdcard/Download/xxx     # 添加按应用规则
$HF toggle <id>                                 # 启用/禁用切换
$HF enable <id> / $HF disable <id>
$HF del <id>                                    # 删除规则并恢复
$HF apply                                       # 应用全部启用中的规则
$HF restore                                     # 恢复全部隐藏
$HF status                                      # 规则数 / 已启用 / 隐藏中
$HF doctor                                      # 本机自检：root/ns/挂载能力诊断
```

规则保存在 `/data/adb/modules/hidefolder/rules.txt`，格式为 `id|enabled|scope|path`，手动编辑后执行 `apply` 即可生效。

### 构建

二进制由 GitHub Actions 自动构建（`aarch64-unknown-linux-musl` 静态），push 到 `main` 后自动编译并提交回仓库，无需本地交叉编译。本地可做逻辑验证：

```sh
cd rust && cargo test                            # 单元测试
cargo check --target aarch64-unknown-linux-musl  # 交叉目标类型检查
```

## 📂 目录结构

```
HideFolder/
├── module.prop          # 模块元信息
├── hidefolder           # arm64 静态二进制（CI 构建后提交）
├── customize.sh         # 安装脚本（含二进制可执行自检）
├── post-fs-data.sh      # 开机早期：应用全局隐藏（stub）
├── service.sh           # 开机后期：补应用 + 启动 Rust 守护进程（stub）
├── uninstall.sh         # 卸载时自动恢复全部（stub + 兜底）
├── rust/                # Rust 工程（Cargo）
│   └── src/             # main.rs（CLI/规则/隐藏恢复）、mnt.rs（mount/setns 封装）
├── webroot/index.html   # WebUI
└── .github/workflows/   # CI：构建 arm64 静态二进制并提交回仓库
```

## 📄 许可 / 致谢

本项目基于 [MIT License](LICENSE) 开源，版权归 © 2026 lyrnox 所有。

> **免责声明**：本模块通过挂载机制隐藏文件夹，属于对系统的底层操作，请在了解风险的前提下于自己的设备上使用。按应用隐藏对走 MediaStore 读图的应用（如相册类）可能无效，需彻底隐藏请使用全局规则。
