# WatchTunePro · 手表全能优化模块

适用于 **高通骁龙 Wear 4100 / 4100+、1GB RAM + 8GB 存储、Android 8.0 / 8.1+** 手表的 Magisk 模块。
省电与性能优化融合为一个状态机：**亮屏全速 / 息屏省电 / 过温回原厂**，全程运行时修改、可还原。

## 安装

1. 下载 [`WatchTunePro-v1.1.zip`](WatchTunePro-v1.1.zip)
2. 传到手表 → Magisk → 模块 → 从本地安装 → 重启
3. 确保旧的分体省电/性能模块已移除（已停更下架，不要同时启用）

## 在线更新

模块内置 Magisk 更新通道（`updateJson` 指向本仓库）。Magisk → 模块页出现「更新」按钮时直接点击即可。

- 更新清单：`WatchTunePro.json`（jsDelivr CDN）
- 手动下载：本仓库 `WatchTunePro-v1.1.zip`，或打开 `index.html`

## 说明文档

完整使用说明（功能、阈值、防砖机制、应急恢复）见交付目录中的《全能优化模块-使用说明.md》。

## 注意

- 只写运行时 sysfs / procfs / settings，不碰 boot / system / vendor，重启即恢复；
- 连续 3 次未稳定开机会自动进入安全模式跳过全部修改；
- 电池 ≥47°C 自动回原厂档，≤43°C 恢复；
- 本仓库仅托管模块安装包与更新清单，代码不公开。
