---
name: nas-rsync-transfer
version: 1.0.0
description: "本地大文件批量同步到 NAS（群晖 Synology）：通过 rsync daemon 协议在局域网内高速传输大批量文件到群晖 NAS。当用户要把大量文件/文件夹同步/备份/传输到 NAS、群晖、Synology，或提到 rsync、大文件传输、内网同步、数据备份到 NAS 时使用。不负责：云端同步（iCloud/Google Drive）、跨网络远程传输、单个小文件复制（直接 cp 即可）。"
metadata:
  requires:
    bins: []
---

# nas-rsync-transfer (v1)

通过 **rsync daemon 协议（rsync://）** 在局域网内将本地大批量文件高速同步到群晖 NAS。支持断点续传、进度监控、后台运行，且不删除本地文件。

## 适用场景

- 本地有几十 GB 到 TB 级数据需要同步到群晖 NAS
- 电脑和 NAS 在同一局域网（有线或无线）
- 需要高速传输（千兆网络可达 70-80 MB/s）
- 同步完成后不删除本地文件
- 支持中断后断点续传

## 前置条件检查

开始前 MUST 依次检查以下条件，任何一项不满足时向用户报告并引导解决：

1. **NAS rsync 服务已开启**：DSM → 控制面板 → 文件服务 → rsync → 启用 rsync 服务
2. **NAS rsync 账号已配置**：DSM → 控制面板 → 文件服务 → rsync → rsync 帐户，需要知道用户名和密码
3. **网络连通性**：`nc -z -w 3 <NAS_IP> 873` 端口 873 可达
4. **GNU rsync**：macOS 自带 openrsync 兼容性差，必须使用 GNU rsync（见下方安装步骤）

## 核心流程

### 第 1 步：安装 GNU rsync（仅首次）

macOS 自带的 `/usr/bin/rsync` 是 openrsync，对 rsync daemon 协议的密码认证支持有问题。必须安装 GNU rsync：

```bash
brew install rsync
```

安装后路径为 `/opt/homebrew/bin/rsync`，版本应为 3.4.x。

### 第 2 步：收集传输参数

需要向用户确认以下信息：

| 参数 | 说明 | 示例 |
|------|------|------|
| NAS IP | 群晖 NAS 的局域网 IP | 192.168.1.188 |
| rsync 用户名 | NAS 上配置的 rsync 帐户 | hardihuang |
| rsync 密码 | 对应帐户的密码 | ******** |
| 本地源目录 | 要同步的文件夹完整路径 | /Users/hardihuang/Documents/课评 |
| NAS 目标模块 | rsync 模块名（通过列表查看） | home |
| NAS 目标路径 | 模块下的子目录 | 课评 |

### 第 3 步：验证连接并列出可用模块

```bash
echo '<password>' > /tmp/.rsync_pass && chmod 600 /tmp/.rsync_pass
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass rsync://<user>@<nas_ip>/
```

这会列出 NAS 上所有可用的 rsync 模块（如 `home`、`video`、`photo` 等）。选择目标模块后，列出模块内容确认：

```bash
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass rsync://<user>@<nas_ip>/<module>/
```

### 第 4 步：评估数据量

```bash
du -sh <local_dir>
find <local_dir> -type f | wc -l
```

告知用户数据量和预估传输时间（千兆网络约 70-80 MB/s）。

### 第 5 步：启动后台传输

```bash
nohup /opt/homebrew/bin/rsync -av --progress --partial \
  --password-file=/tmp/.rsync_pass \
  <local_dir>/ \
  rsync://<user>@<nas_ip>/<module>/<target_subdir>/ \
  > /tmp/rsync_transfer.log 2>&1 &
echo "PID: $!"
```

**关键参数说明：**

| 参数 | 作用 |
|------|------|
| `-a` | 归档模式，递归传输并保留权限、时间戳、符号链接等 |
| `--progress` | 显示传输进度 |
| `--partial` | 保留部分传输的文件，中断后可断点续传 |
| `--password-file` | 从文件读取 rsync daemon 密码，避免交互 |
| 源路径末尾 `/` | 传输目录内容（不含目录本身）；不加 `/` 则会在目标创建同名目录 |
| 不使用 `--delete` | 确保不删除本地文件，也不删除 NAS 上已有的额外文件 |

### 第 6 步：监控传输进度

```bash
# 查看最新进度
tail -20 /tmp/rsync_transfer.log

# 查看进程是否存活
ps -p <PID> -o pid,stat,etime

# 统计已传输数据量
grep -oE '([0-9,]+) 100%' /tmp/rsync_transfer.log | sed 's/[, ]//g;s/100%//' | awk '{s+=$1} END {printf "%.1f GB\n", s/1024/1024/1024}'

# 统计已传输文件数
grep -c 'xfr#' /tmp/rsync_transfer.log

# 实时跟踪（用户可在终端运行）
tail -f /tmp/rsync_transfer.log
```

### 第 7 步：验证传输完成

传输完成后（进程结束），用 dry-run 验证源和目标是否完全一致：

```bash
/opt/homebrew/bin/rsync --password-file=/tmp/.rsync_pass -av --dry-run --stats \
  <local_dir>/ \
  rsync://<user>@<nas_ip>/<module>/<target_subdir>/ 2>&1 | tail -15
```

如果 `Number of regular files transferred: 0` 且 `Total transferred file size: 0 bytes`，则传输完整无误。

### 第 8 步：中断后恢复

如果传输中断，直接重新运行第 5 步的 rsync 命令即可。`--partial` 参数确保已传输的部分文件会被续传，rsync 的增量算法会跳过已完整传输的文件。

## 常见问题排查

详见 [`references/troubleshooting.md`](references/troubleshooting.md)。

## 安全注意事项

- 密码文件 `/tmp/.rsync_pass` 权限必须为 600（`chmod 600`）
- 传输完成后建议清理密码文件：`rm /tmp/.rsync_pass`
- 不要将密码明文写入任何持久化脚本或配置文件
- rsync daemon 协议不加密传输内容，仅适用于可信局域网

## 速度优化

- 有线连接优先：电脑和 NAS 都用网线连接到同一交换机/路由器
- 大文件传输速度通常为 70-80 MB/s（千兆网络理论上限约 125 MB/s）
- 小文件多时速度会下降（每个文件的元数据开销）
- 如果 NAS 支持 2.5G/10G 网卡，速度可进一步提升
