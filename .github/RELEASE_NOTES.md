# KuKu Remote `v0.1.9.059` (2026-12-30)

**Fix Linux GNOME Wayland smart clipboard wl-paste focus/blur loop and Dock ghost icons (#133) & Fix iOS 16.4 WebCodecs freeze, Windows H.264 bitstream stability & UDP demotion sync**  
*根治 Linux GNOME Wayland 智能剪贴板 wl-paste 抢焦点死循环与 Dock 刷屏（#133）、根治 iOS 16.4 点击卡死与 Windows H.264 码流/UDP 降级同步问题*

### 🐛 Bug Fixes
- **`linux-wayland`**: 1) Switched Linux Tauri clipboard read/write to in-process non-blocking GTK3 async APIs (request_contents/request_text/set_text), eliminating wl-paste/wl-copy temporary xdg_toplevel windows, focus theft, and GNOME Dock ghost icons on Wayland; 2) Guarded frontend Smart Clipboard against Linux blur reads for non-Linux targets and added in-flight I/O tracking with 1200ms/1500ms focus/blur oscillation cooldowns; 3) Serialized Lite/headless wl-paste/wl-copy behind a global mutex with a 600ms TTL read cache.
- **`ios-decoder-win-h264-udp`**: 1) Restore optimizeForLatency=true on iOS < 17 WebCodecs, block/auto-heal prefer-software and descriptionless Annex-B fallback, normalize HRD bitrates in structural SPS comparison, reset wedged decoders before feeding keyframes when decodeQueueSize >= 6, enforce strict NAL 5 IDR keyframe gating, and persist WKWebView WebContent process terminations into kuku-diag.log; 2) Pin Windows NVENC H.264 level monotonically to prevent 0x33/0x2a/0x28 churn, force IDR + SPS/PPS on FPS reconfigure, and require genuine NAL 5 IDR for is_keyframe on both NVENC and Media Foundation; 3) Align Host/Client Strike-1 UDP demotion cooldown to 30s with mandatory reset_rx_confirmed_on_demote() across all host demotion paths and add client transport-level OP_VIDEO_ACK fallback during transient >=1200ms decoder stalls.

### 📋 中文更新说明
- **[修复 · `linux-wayland`]** 1) Linux Tauri 桌面端改用进程内原生 GTK3 非阻塞异步剪贴板 API（request_contents/request_text/set_text），Wayland 会话下不再拉起 wl-paste/wl-copy 临时窗口抢占焦点或刷出 Dock 幽灵图标；2) 前端智能剪贴板在 Linux 桌面连接非 Linux 主机时不再于 blur 阶段读本地剪贴板，并为剪贴板 I/O 增加在途互斥与 1200ms/1500ms 焦点冷却防自激；3) Lite/无头后端为 wl-paste/wl-copy 增加全局串行锁与 600ms TTL 读缓存。
- **[修复 · `ios-decoder-win-h264-udp`]** 1) iOS < 17 WebCodecs 解码器恢复 optimizeForLatency=true，自动纠偏并禁用 1080p 软解与无 avcC 的 Annex-B 回退，修复动态 HRD 码率误重建与关键帧绕过队深上限问题，严格仅凭 NAL 5 (IDR) 标记关键帧，并将 WKWebView WebContent 崩溃重载接入诊断日志；2) Windows NVENC 单调锁定 H.264 level 消除 0x33/0x2a/0x28 跳变、FPS 重配强插 FORCE_IDR + SPS/PPS，NVENC 与 Media Foundation 统一仅以真实 NAL 5 标记关键帧；3) 主客 UDP 自降级冷却统一为 30s 且主机 7 处降级路径必调 reset_rx_confirmed_on_demote()，客户端新增前端解码暂歇 >=1200ms 时的传输层 OP_VIDEO_ACK 兜底避免误杀局域网 UDP。

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.059-arm64.dmg`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.059-x64.dmg`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
