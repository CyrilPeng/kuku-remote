# KuKu Remote `v0.1.9.058` (2026-12-30)

**Fix dual-stack P2P prflx/socket contention, smooth silent upgrade & in-band migration, and widen macOS cold-start guard & Merge PR #130, fix relay disconnects & E2EE TCP RTT, fix iOS 16/Intel QSV/Win11 VDD/Linux tray & add view-only cursor display**  
*修复双栈 P2P 打洞互扰与并发抢包、优化静默升级/带内迁移与 macOS 首帧冷启动、合入 PR #130、根治中继断连与双跳 RTT、修复 iOS 16/老核显 QSV/Win11 虚拟屏/Linux 托盘并新增仅观看光标显示*

### 🐛 Bug Fixes
- **`p2p`**: 1) Split IPv4/IPv6 prflx latches so IPv6 prflx arrival never aborts IPv4 punching or birthday probes; 2) Enforced exclusive RAII socket leasing in VerifiedUdpPathStore to eliminate concurrent recv_from SYN_ACK stealing across sibling probes; 3) Replaced 300ms silent-upgrade PLI bursts with RTT-aware pacing, capped initial WAN cloned FPS <=60, parallelized in-band migration dialing with diagnostics and per-leg stat resets, and synced host slow-start caps before post-switch IDR; 4) Moved background saved-endpoint TCP liveness probes off physical TUN bypass with exponential failure backoff and widened headless macOS cold-start UDP blackhole guard to ~6s.
- **`multi-platform`**: 1) Merged @taogl88 PR #130 (self-hosted presence, Android reconnect auto-unlock & Windows worker DACL verification); 2) Fixed 2-3m relay disconnects (10s/10s keepalive in official & open-source kuku-relay) and added E2EE KeepalivePing/Pong for true end-to-end relay TCP RTT with relaxed 18s/22s cross-border heartbeat timeouts; 3) Fixed iOS 16.4.1 false static-screen UDP drought/ping-pong, faster Annex-B fallback & Dynamic Island left safe-area occlusion; 4) Fixed legacy Intel HD 4600 QSV MEError/blur regression, Win11 MttVDD 26.12.3 XML/ACL + auto-fallback to bundled 24.12.24, and Linux taskbar-minimize keep-alive when tray host is absent; 5) Enabled embedded remote cursor in View-Only mode with multi-session OR aggregation.

### 📋 中文更新说明
- **[修复 · `p2p`]** 1) 拆分 IPv4/IPv6 独立 prflx 锁存槽位，彻底解决双栈环境下 IPv6 到达提前打断 IPv4 打洞与生日探测的问题；2) 为 VerifiedUdpPathStore 引入独占租约，杜绝多候选共享同一 UDP Socket 并发 recv_from 互抢 SYN_ACK；3) 静默升级首帧等待改为 RTT 感知节流且 WAN 升级前限幅 <=60fps，带内迁移改并发竞速、补充诊断日志、清零旧链统计并在被控端切链慢启动后立即同步编码器；4) 后台书签 TCP 探活改走系统默认路由并增加失败指数退避，同时将无头 macOS 虚拟屏冷启动首帧黑洞窗口放宽至约 6s。
- **[修复 · `multi-platform`]** 1) 合入 @taogl88 PR #130（自建节点在线态、Android 切网重连自动解锁与 Windows worker 权限校验）；2) 修复中继 2–3 分钟断连（官方与开源自建中继 pump_one_way 保活改 10s/10s）与中继 TCP 端到端双跳 RTT（E2EE KeepalivePing/Pong，跨国中继超时放宽至 18s/22s）；3) 修复 iOS 16.4.1 静屏误降级与 UDP-TCP 乒乓、提前切 Annex-B 并彻底修复左侧灵动岛安全区遮挡；4) 修复老旧 Intel HD 4600 QSV MEError 与起播模糊卡顿、Win11 MttVDD 26.12.3 零输出自动回退 24.12.24 及 LOCAL SERVICE 权限、Linux 无托盘环境关闭主窗口改最小化保活；5) 仅观看模式自动开启远端鼠标内嵌（多控会话 OR 聚合防误关）。

### 🙏 Community Contributors & Acknowledgements / 社区贡献致谢

- **[@taogl88](https://github.com/taogl88)** (`PR #130`): Restore self-hosted peer presence and Windows auto-unlock on Android reconnect · 自建节点在线态查询与 Android 切网重连 Windows 自动解锁恢复

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`, `kuku-remote-core-win-x64-0.1.9.058.exe.gz`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.058-arm64.dmg`, `KuKu-Remote-macos-arm64-0.1.9.058.app.tar.gz`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.058-x64.dmg`, `KuKu-Remote-macos-x64-0.1.9.058.app.tar.gz`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, `kuku-remote-core-linux-x64-0.1.9.058.gz`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Split UI OTA (`UIBundle`)**: `ui-bundle-0.1.9.058.tar.gz`
- **Web Remote Controller (`web-remote.kukuvm.com`)**: `web-remote-dist-0.1.9.058.tar.gz`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
