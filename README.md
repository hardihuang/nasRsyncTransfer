<div align="center">

# 📦 Nas Rsync Transfer

**High-speed local network batch file sync to Synology NAS**

本地大批量文件高速同步到群晖 NAS

[English](#english) · [中文](#中文)

---

</div>

## 中文

### 💡 背景：Wi-Fi 传输太慢了

家里有一台群晖（Synology）NAS，电脑上有几十个 G 甚至上百个 G 的大量文件需要传输到 NAS 上做备份。

直接走 Wi-Fi 传输，速度慢得让人崩溃——小文件多的时候速度跌到几 MB/s，几十 G 的数据要等几个小时甚至隔夜。而且传输中断了还得从头再来。

### 🔍 调研过程：AI 帮找方案

通过 AI 调研了多种方案：

| 方案 | 问题 |
|------|------|
| SMB 复制（Finder 拖拽） | Wi-Fi 慢，中断无续传 |
| SCP | 加密开销大，速度受限 |
| FTP | 配置麻烦，中文文件兼容性差 |
| WebDAV | 慢，不适合大批量 |
| **✅ rsync daemon + 网线直连** | **速度快、有续传、稳定可靠** |

最终锁定方案：**用网线直连笔记本 + rsync daemon 协议传输**。

### 🎯 核心方案

#### 关键决策一：用网线，不用 Wi-Fi

**用一根网线直接把笔记本和 NAS 都插到同一个交换机/路由器上。**

- 千兆有线网络传输速度可达 **70-80 MB/s**
- 远快于 Wi-Fi（通常 10-30 MB/s，受干扰时更低）
- 稳定，不丢包，不受干扰

> 💡 实测 187G 的照片视频，有线传输约 40 分钟完成，Wi-Fi 可能需要 3-4 小时。

#### 关键决策二：rsync daemon，不用 SMB/SCP

用 rsync daemon 协议（`rsync://`）而非 SSH 隧道模式：

| 特性 | SMB (拖拽) | SCP | rsync daemon |
|------|-----------|-----|-------------|
| 断点续传 | ❌ | ❌ | ✅ `--partial` |
| 增量同步 | ❌ | ❌ | ✅ 只传差异部分 |
| 后台运行 | ❌ 需要保持前台 | ❌ | ✅ nohup |
| 加密开销 | 无 | 大（CPU 瓶颈） | 无（局域网信任环境） |
| 速度 | 慢（Wi-Fi） | 中等 | **快（有线直连）** |

### 📋 适用场景

- 电脑上有 **几十 GB ~ TB 级** 数据需要同步到群晖 NAS
- 电脑和 NAS 在 **同一局域网**（通过网线连接）
- 同步完成后 **不删除本地文件**
- 传输中断后自动 **断点续传**

### 🚀 快速使用

#### 1. 前置检查

- DSM → 控制面板 → 文件服务 → rsync：确认已启用
- DSM → 控制面板 → 文件服务 → rsync → rsync 帐户：确认已有账号
- 电脑通过网线连接到同一网络

#### 2. 安装 GNU rsync

macOS 自带的 `openrsync` 对 rsync daemon 协议支持有问题，必须安装 GNU 版：

```bash
brew install rsync
```

验证：`/opt/homebrew/bin/rsync --version` 应显示 `rsync version 3.4.x`

#### 3. 列出 NAS 可用模块

```bash
# 创建密码文件
echo '<password>' > /tmp/.rsync_pass && chmod 600 /tmp/.rsync_pass

# 列出模块
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass rsync://<user>@<nas_ip>/
```

#### 4. 启动后台传输

```bash
nohup /opt/homebrew/bin/rsync -av --progress --partial \
  --password-file=/tmp/.rsync_pass \
  /本地/源目录/ \
  rsync://<user>@<nas_ip>/<module>/<目标路径>/ \
  > /tmp/rsync_transfer.log 2>&1 &

echo "PID: $!"
```

#### 5. 监控进度

```bash
# 查看最新进度
tail -20 /tmp/rsync_transfer.log

# 实时跟踪（终端运行）
tail -f /tmp/rsync_transfer.log
```

#### 6. 验证传输完整性

```bash
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass -av --dry-run --stats \
  /本地/源目录/ \
  rsync://<user>@<nas_ip>/<module>/<目标路径>/
```

如果显示 `Number of regular files transferred: 0`，则传输完整无误。

### 🔧 关键参数说明

| 参数 | 作用 |
|------|------|
| `-a` | 归档模式，保留权限、时间戳、符号链接 |
| `--progress` | 显示传输进度 |
| `--partial` | 保留部分传输文件，断点续传 |
| `--password-file` | 从文件读取密码，避免交互输入 |
| 源路径末尾 `/` | 传输内容（不含目录本身） |
| 不使用 `--delete` | 不删除本地或 NAS 上的文件 |

### 🚫 安全提醒

- 密码文件 `/tmp/.rsync_pass` 权限必须设为 `600`
- 传输完成后清理：`rm /tmp/.rsync_pass`
- rsync daemon 不加密，仅适用于可信局域网

### 🔗 项目结构

```
nas-rsync-transfer/
├── README.md               # 本文档（中英双语）
├── SKILL.md                # Claude Code / OpenClaw 技能定义
└── references/
    └── troubleshooting.md   # 常见问题排查
```

---

## English

### 💡 Background: Wi-Fi Transfer Is Painfully Slow

You have a Synology NAS at home. Your laptop has dozens or even hundreds of GB of files that need to be backed up to the NAS.

Transferring over Wi-Fi is painfully slow — with many small files, it drops to single-digit MB/s. Dozens of GB can take hours or overnight. And if the transfer breaks, you restart from scratch.

### 🔍 Solution Research: AI-Powered

After researching multiple approaches:

| Approach | Problem |
|----------|---------|
| SMB copy (Finder drag) | Wi-Fi slow, no resume on failure |
| SCP | Heavy encryption overhead |
| FTP | Configuration hassle, CJK file issues |
| WebDAV | Slow for large batches |
| **✅ rsync daemon + Ethernet** | **Fast, resumable, reliable** |

### 🎯 The Solution

#### Key Decision 1: Wired, Not Wireless

**Connect both your laptop and NAS to the same switch/router via Ethernet.**

- Gigabit Ethernet: **70–80 MB/s** sustained transfer rate
- Far faster than Wi-Fi (typically 10–30 MB/s, worse with interference)
- Stable, no packet loss

> 💡 Real-world: 187 GB of photos+video transferred in ~40 minutes over Ethernet. Same over Wi-Fi would take 3–4 hours.

#### Key Decision 2: rsync daemon, Not SMB/SCP

Use rsync daemon protocol (`rsync://`) instead of SSH tunnel:

| Feature | SMB (drag) | SCP | rsync daemon |
|---------|-----------|-----|-------------|
| Resume on failure | ❌ | ❌ | ✅ `--partial` |
| Incremental sync | ❌ | ❌ | ✅ delta-only |
| Background | ❌ | ❌ | ✅ nohup |
| Encryption overhead | None | Heavy (CPU) | None (trusted LAN) |
| Speed | Slow (Wi-Fi) | Medium | **Fast (wired)** |

### 🚀 Quick Start

#### 1. Prerequisites
- Synology NAS with rsync service enabled (DSM → Control Panel → File Services → rsync)
- rsync user account configured on NAS
- Laptop connected to same LAN via **Ethernet**

#### 2. Install GNU rsync (macOS)

macOS ships `openrsync` which has compatibility issues with rsync daemon auth:

```bash
brew install rsync
```

Verify: `/opt/homebrew/bin/rsync --version` should show `rsync version 3.4.x`

#### 3. List available modules

```bash
echo '<password>' > /tmp/.rsync_pass && chmod 600 /tmp/.rsync_pass
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass rsync://<user>@<nas_ip>/
```

#### 4. Start background transfer

```bash
nohup /opt/homebrew/bin/rsync -av --progress --partial \
  --password-file=/tmp/.rsync_pass \
  /local/source/dir/ \
  rsync://<user>@<nas_ip>/<module>/<target>/ \
  > /tmp/rsync_transfer.log 2>&1 &

echo "PID: $!"
```

#### 5. Monitor progress

```bash
tail -20 /tmp/rsync_transfer.log   # latest status
tail -f /tmp/rsync_transfer.log    # real-time follow
```

#### 6. Verify completeness

```bash
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass -av --dry-run --stats \
  /local/source/dir/ \
  rsync://<user>@<nas_ip>/<module>/<target>/
```

`Number of regular files transferred: 0` means everything is in sync.

### 🔧 Key Parameters

| Flag | Purpose |
|------|---------|
| `-a` | Archive: preserve permissions, timestamps, symlinks |
| `--progress` | Show transfer progress per file |
| `--partial` | Keep partially transferred files for resume |
| `--password-file` | Read password from file (no interactive prompt) |
| Trailing `/` on source | Transfer contents, not the directory itself |

### 🚫 Security

- Set `chmod 600` on `/tmp/.rsync_pass`
- Clean up after transfer: `rm /tmp/.rsync_pass`
- rsync daemon is **unencrypted** — trusted LAN only

### 📁 Project Structure

```
nas-rsync-transfer/
├── README.md               # This file (bilingual)
├── SKILL.md                # Claude Code / OpenClaw skill definition
└── references/
    └── troubleshooting.md   # Common issues & solutions
```

---

<div align="center">

**Built for Synology NAS · Powered by rsync daemon · Researched with AI**

[GitHub](https://github.com/hardihuang/nasRsyncTransfer)

</div>
