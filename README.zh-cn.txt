<img src="assets/images/about/namida_sync_logo.png" alt="Namida Sync Logo" height="160"/>

# Namida Sync

一款使用 Flutter 构建的 [Namida Music & Video Player](https://github.com/namidaco/namida) 无缝备份与还原辅助应用程序。

## 目录

- [功能特性](#features)
- [快速开始](#getting-started)
- [Namida Sync 工作原理](#how-namida-sync-works)
- [同步方式](#sync-methods)
- [安装指南](#installation)
- [文档](#documentation)
- [特别感谢](#special-thanks)
- [贡献](#contributing)
- [许可证](#license)
- [更新日志](#changelog)

## 功能特性

- **一键备份与还原**：轻松备份和还原您的 Namida 播放器数据及音乐库
- **两种强大的同步方式**，满足不同需求：
  - **Google Drive 同步** - 基于云端的备份，支持自动同步
  - **局域网传输** - 无需互联网的点对点共享
- **智能文件处理** - 支持增量同步，自动跳过重复文件，能够处理大型音乐库
- **跨平台兼容性** - 在 Android 和 Windows 之间无缝协作
- **自动检测** - 自动寻找最新的备份文件和音乐文件夹
- **保留文件夹结构** - 在传输过程中维持您的音乐组织结构

## 快速开始

### 1. 开始之前
- 在 Namida 应用中，使用内置的备份功能创建一个备份 zip 文件。在创建备份时，请留意包含的内容。
- 确保 Namida Sync 显示了正确的 Namida 备份路径和音乐文件夹路径。如果不对，请手动选择。

### 2. 选择同步方式
- **云端备份**：使用 Google Drive 同步
- **本地共享**：使用局域网传输

### 3. 备份您的 Namida 环境
- **Google Drive**：点击 **Sign in with Google**，然后点击 **Backup**
- **局域网**：启动服务器并将数据发送至另一台设备

### 4. 还原您的数据
- **Google Drive**：点击 **Restore** 从云端下载
- **局域网**：接受来自其他设备的传输请求
- 还原完成后，打开 Namida 应用并导入您的备份 zip 文件

## Namida Sync 工作原理？

### 1. 文件夹检测与验证
- **自动检测** 默认文件夹：
  - Android：
    - `/storage/emulated/0/Namida/Backups`
    - `/storage/emulated/0/Music`
  - Windows：
    - `C:/Namida/Backups`
- **自定义文件夹**：使用内置的文件夹选择功能，轻松选择您自己的备份和音乐文件夹。
- **验证**：在同步前检查备份 zip 文件和音乐文件是否存在。

### 2. 备份与还原工作流

- **备份流程：**
  1. 在设备上查找最新的备份 zip 文件和音乐文件夹。
  2. 创建包含文件元数据和结构的清单 (Manifest)。
  3. 使用所选的同步方式传输文件。
  4. 保留文件夹层级并处理重复文件。

- **还原流程：**
  1. 下载并读取清单文件。
  2. 检查平台兼容性（Android-Android, Windows-Windows 以及 Android-Windows）。
  3. 还原备份 zip 和音乐文件夹（如有必要，会要求选择位置）。
  4. 下载文件，显示进度，跳过重复文件，处理错误。

## 同步方式

### Google Drive 同步

**适用场景：** 云端备份和跨设备访问

#### 功能
- **云存储**：安全地备份至 Google Drive
- **自动同步**：一键备份与还原
- **跨设备访问**：随时随地访问您的备份
- **版本历史**：保留多个备份版本
- **需要互联网**：需在稳定的网络连接下工作

#### 工作原理
1. **身份验证**：使用您的 Google 账号登录
2. **上传**：备份 zip 和音乐文件被上传至 `NamidaSync/` 文件夹
3. **清单**：JSON 文件记录所有传输的文件和元数据
4. **下载**：还原时下载文件并恢复到您的设备

#### Google Drive 目录结构
```
NamidaSync/
|--- MusicLibrary/     # 带有文件夹结构的音乐文件
|--- Backups/          # Namida 备份 zip 文件
|--- Manifests/        # 传输元数据和文件列表
```

### 局域网传输

**适用场景：** 快速本地共享、离线传输、大型音乐库

#### 功能
- **点对点 (P2P)**：设备之间直接传输
- **无需互联网**：仅在本地网络中工作
- **高速传输**：比云端上传/下载快得多
- **用户确认**：接受或拒绝传入的传输请求
- **实时进度**：实时更新传输状态

#### 工作原理
1. **设备发现**：使用 UDP 组播寻找其他设备
2. **服务器搭建**：每台设备运行一个本地 HTTP 服务器
3. **文件传输**：设备之间通过 HTTP 直接传输
4. **自动还原**：文件被还原至配置的文件夹

#### 技术细节
- **端口**：53317
- **协议**：UDP 用于发现，HTTP 用于传输
- **安全性**：仅限本地网络，且需要用户批准
- **临时存储**：使用平台特定的临时目录

#### 局域网传输快速上手

**设置服务器**
1. 进入 Namida Sync 的 **Local Transfer** 区域
2. 输入设备别名（例如，“我的手机”，“工作电脑”）
3. 点击 **Start Server** 开始监听传入传输
4. 您的设备现在可以被其他 Namida Sync 设备发现了

**发送备份**
1. 确保目标设备已启动服务器
2. 点击 **Refresh Devices** 发现可用设备
3. 从列表中选择目标设备
4. 点击 **Send Backup** 传输您的备份 zip 和音乐文件
5. 目标设备将收到接受传输的提示

**接收备份**
1. 保持服务器运行以接收传输
2. 当有传输请求到达时，您会看到通知
3. 查看传输详情并点击 **Accept** 或 **Decline**
4. 如果接受，文件将被下载并自动还原

#### 常见问题排除
- **找不到设备？** 确保两台设备处于同一网络且服务器均在运行。
- **传输失败？** 检查防火墙设置，确保端口 53317 已开放。
- **Windows 发现问题？** 尝试在设备管理器中禁用虚拟网络适配器，并在防火墙中为端口 53317 添加入站规则（TCP 和 UDP 均需开启）。

如需详细技术信息，请参阅 [局域网传输文档](docs/LOCAL_NETWORK_TRANSFER.md)。

## 专家技巧

### 通用技巧
- **音乐库结构**：将所有音乐文件夹放入一个单一的父文件夹中，以便于备份和还原。
- **在新设备还原前**：确保通过所选的同步方式可以获取到最新的备份。
- **大型音乐库**：对于大型库，局域网传输通常比云端同步快得多。

### Google Drive 技巧
- **稳定连接**：云端备份请使用可靠的互联网连接。
- **存储空间**：在进行大型备份前，请检查您的 Google Drive 剩余空间。
- **验证问题**：如果遇到登录问题，请尝试退出并重新登录。

### 局域网技巧
- **网络稳定性**：确保两台设备都有稳定的网络连接。
- **防火墙设置**：在防火墙中允许 Namida Sync 通过。
- **设备命名**：使用描述性的设备别名以便于识别。

### 故障排除
- **Android 权限问题？** 尝试重新选择文件夹并在应用设置中重新授予权限。
- **备份/还原问题？** 尝试退出 Google 账号，然后重新登录。
- **传输中断？** 别担心，Namida Sync 在下次备份/还原时会自动跳过重复文件。

## 安装指南

请前往 [Releases 页面](https://github.com/010101-sans/namida_sync/releases) 下载所有版本。

- **Android :**  
  - 如果您不确定下载哪个版本，请[下载 Universal APK](https://github.com/010101-sans/namida_sync/releases/download/v1.0.0/app-release.apk)  
  - 如果您知道设备的架构，可以从 [Releases 页面](https://github.com/010101-sans/namida_sync/releases) 下载特定的 APK。

- **Windows :**  
  - [下载 Windows EXE 安装程序](https://github.com/010101-sans/namida_sync/releases/download/v1.2.0/NamidaSync-v1.0.2-Installer.exe)，运行并按照屏幕指示操作。

#### **⭐️ 如果您喜欢 Namida Sync，请为本仓库点星**  

## 文档

- 参阅 [docs/README.md](docs/README.md)，获取 Namida Sync 开发过程中创建的所有技术和设计文档索引。
- 参阅 [docs/FAQ.md](docs/FAQ.md)，获取用户和贡献者的常见问题解答及故障排除技巧。

## 特别感谢

- [@MSOB7YY](https://github.com/MSOB7YY)，[Namida](https://github.com/namidaco/namida) 的创建者，感谢其原始且具有启发性的项目。
- [Flutter Team](https://github.com/flutter/flutter)，感谢提供如此出色的框架。
- 所有使 Namida Sync 成为可能的开源软件包维护者和贡献者。

## Logo 归属

- Namida Sync 的 Logo 由我根据 Namida 的官方 Logo，采用极简矢量艺术风格创作。

## 贡献

- 发现 Bug 或有功能建议？[提交 Issue](../../issues)
- 想帮帮忙？请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)
- 请阅读我们的 [行为准则](CODE_OF_CONDUCT.md)

## 许可证

本项目采用 [MIT License](LICENSE) 许可证。

## 更新日志

请参阅 [CHANGELOG.md](CHANGELOG.md) 获取发布说明和版本历史。
