# 命名与内部标识

产品名 **Overtone** 与内部标识已统一：Swift target、源码目录、可执行文件与本地数据目录都使用小写 `overtone`；仅 Bundle ID / 钥匙串 `service` 保留历史值 `com.jellyfin.mac-client`，避免丢失登录态。

| 层面 | 值 | 说明 |
|---|---|---|
| 产品名 / `.app` 名 | `Overtone` / `Overtone.app` | 由 `scripts/build-app.sh` 的 `APP_NAME` 决定，访达和启动台显示的就是它 |
| 界面文案 | `Overtone` | 窗口标题、登录页、侧栏标题 |
| Swift target / 源码目录 | `overtone` / `Sources/overtone/` | 与 `Package.swift` 的 `name`、`targets.name`、`targets.path` 一致 |
| 可执行文件名 | `overtone` | `scripts/build-app.sh` 拷进 `Overtone.app/Contents/MacOS/overtone` 并写入 `CFBundleExecutable`；`scripts/watch-build.sh` 用 `pgrep/pkill -x overtone` 判断/重启 |
| Bundle ID | `com.jellyfin.mac-client` | **保留历史值**：钥匙串存密码用的 `service`、UserDefaults 域都复用它，改了要重新登录并丢偏好 |
| 本地数据目录 | `~/Library/Application Support/overtone/` | 播放列表、队列快照、本地兜底与播放历史：`playlists.json`、`queue-state.json`、`local-state/`、`playback-history/` |

> `scripts/watch-build.sh` 判断「应用是否在运行」用的是**可执行文件名**（`pgrep -x overtone`），不是产品名。

## 彻底改名记录

2026-12-18 完成彻底改名（旧内部标识字样已全部移除）：

1. `Package.swift` 的 `name` 与 `targets.name` / `targets.path` 改为 `overtone`
2. 源码目录改为 `Sources/overtone/`
3. `scripts/build-app.sh` 的 `cp .build/release/overtone`、`CFBundleExecutable` 与 `scripts/watch-build.sh` 的 `pgrep/pkill -x overtone` 同步
4. 本地数据目录改为 `Application Support/overtone/`；**不自动迁移**旧目录数据。若需要保留改名前的播放列表 / 队列 / 本地记录 / 播放历史，请手动把旧目录内容移到新目录（旧目录即改名前的 `Application Support/<旧标识>/`）

Bundle ID 与钥匙串 `service` 仍为 `com.jellyfin.mac-client`（不包含旧内部标识字样，且绑定登录态），不随本次改名变动。
