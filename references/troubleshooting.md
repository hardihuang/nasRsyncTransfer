# 常见问题排查

## 1. `@ERROR: account system disabled`

**原因**：rsync daemon 模式下账号被禁用，或环境变量 `RSYNC_PASSWORD` 与 `--password-file` 冲突。

**解决**：
- 不要同时设置 `RSYNC_PASSWORD` 环境变量和 `--password-file` 参数
- 只使用 `--password-file` 方式
- 检查 DSM → 控制面板 → 文件服务 → rsync → rsync 帐户，确认账号已启用

## 2. macOS 自带 rsync 报密码错误

**原因**：macOS 自带的 `/usr/bin/rsync` 是 openrsync（protocol version 29），对 rsync daemon 的密码认证支持不完善。

**解决**：
```bash
brew install rsync
/opt/homebrew/bin/rsync ...  # 使用 GNU rsync
```

验证版本：
```bash
/opt/homebrew/bin/rsync --version
# 应显示 rsync version 3.4.x，protocol version 32
```

## 3. SSH 端口 22 密码认证失败

**原因**：群晖 NAS 的 SSH 密码和 rsync daemon 密码可能不同。群晖 DSM 的 SSH 使用系统用户密码，而 rsync daemon 使用 rsync 帐户密码。

**解决**：确认使用的是 rsync daemon 协议（`rsync://`），而非 SSH 隧道模式（`user@host:`）。本 skill 使用 rsync daemon 模式，不需要 SSH。

## 4. 端口 873 不可达

**原因**：NAS 未启用 rsync 服务，或防火墙阻止。

**解决**：
- DSM → 控制面板 → 文件服务 → rsync → 启用 rsync 服务
- DSM → 控制面板 → 安全性 → 防火墙，允许端口 873
- 确认电脑和 NAS 在同一网段

## 5. 传输速度慢

**可能原因与解决**：

| 原因 | 排查方法 | 解决 |
|------|----------|------|
| 使用 Wi-Fi | 检查网络接口 | 改用有线连接 |
| NAS 磁盘 IO 瓶颈 | DSM → 资源监控 | 换 SSD 或减少并发 |
| 小文件过多 | 查看文件大小分布 | 正常现象，耐心等待 |
| 网络带宽不足 | `iperf3` 测试 | 升级网络设备 |
| rsync 加密开销 | 确认未用 SSH 模式 | 用 rsync:// daemon 模式 |

## 6. 传输中断后如何恢复

直接重新运行原始 rsync 命令：
```bash
/opt/homebrew/bin/rsync -av --progress --partial \
  --password-file=/tmp/.rsync_pass \
  <local_dir>/ \
  rsync://<user>@<nas_ip>/<module>/<target>/
```

`--partial` 保证已传输的部分文件会续传，rsync 增量算法会跳过已完整传输的文件。

如果 `/tmp/.rsync_pass` 被清理（系统重启等），重新创建：
```bash
echo '<password>' > /tmp/.rsync_pass && chmod 600 /tmp/.rsync_pass
```

## 7. 权限错误 `Permission denied`

**原因**：rsync 帐户对目标模块/目录没有写入权限。

**解决**：
- DSM → 控制面板 → 共享文件夹 → 编辑对应文件夹 → 权限 → 给 rsync 用户授予读写权限
- 检查 rsync 模块配置中的 `read only` 是否设为 `no`

## 8. 中文文件名乱码

**原因**：rsync daemon 默认字符集与客户端不一致。

**解决**：添加 `--iconv` 参数：
```bash
/opt/homebrew/bin/rsync -av --progress --partial \
  --iconv=UTF-8,UTF-8 \
  --password-file=/tmp/.rsync_pass \
  <local_dir>/ \
  rsync://<user>@<nas_ip>/<module>/<target>/
```

macOS 默认 UTF-8，群晖 DSM 也默认 UTF-8，通常不需要转码。如仍有问题，检查 NAS 的语言设置。
