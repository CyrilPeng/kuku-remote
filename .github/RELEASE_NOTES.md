# KuKu Remote `v0.1.9.065` (2027-01-01)

**Fix iOS < 17 native AVSampleBufferDisplayLayer video underlay & Ubuntu Wayland EI/D-Bus pointer drag/click & Multi-Device Cloud Sync for Device Groups & Mobile Inline Grouped View**  
*修复 iOS 16 原生硬件视频渲染底层与 Ubuntu Wayland 鼠标拖拽/点击异常、设备分组多端实时云同步与移动端全部设备内联分组展示*

### 🐛 Bug Fixes
- **`ios,linux-wayland`**: Route iOS < 17 live H.264/HEVC video through native AVSampleBufferDisplayLayer underlay with 24-byte metadata frames to bypass iOS 16.4 WebKit WebCodecs stalls and WebContentProcess crashes; fix GNOME 46 Mutter Wayland libei split pointer-abs/button device selection, redundant click motion/duplicate-timestamp frames, and D-Bus fallback motion coalescing/button drops affecting apps like motty.

### ✨ Improvements & Architecture
- **`kuku-remote`**: 1. Added real-time multi-device cloud sync for custom device groups and per-device group assignments via account client_prefs_json with LWW + tombstone conflict resolution and automatic backfill of existing local groups. 2. Updated mobile 'All Devices' view to display collapsible custom group folders inline alongside a deduplicated 'Ungrouped' section, matching desktop sidebar behavior without requiring filter switching.

### 📋 中文更新说明
- **[修复 · `ios,linux-wayland`]** iOS < 17 改用复用自画中画的原生 AVSampleBufferDisplayLayer 硬件视频底层与 24 字节元数据帧，绕过 iOS 16.4 WebKit WebCodecs 7–16 秒解码失败与 WebContentProcess 白屏崩溃；修复 Ubuntu 24 GNOME 46 Mutter Wayland 下 libei 指针移动与按键跨虚拟设备分裂、多余同时间戳 frame 及 D-Bus 兜底无合并丢按键导致的 motty 等应用按钮点不动与拖窗卡顿。
- **[优化 · `kuku-remote`]** 1. 新增自定义设备分组多端云同步（通过账号 client_prefs_json 实时同步分组创建/重命名/删除墓碑与设备归属关系，支持多端并发 LWW 合并与本地历史分组自动补传）；2. 移动端「全部设备」视图直接内联展示可折叠分组目录及「未分组」目录，已分组设备不再重复平铺在外层列表中，与桌面端交互逻辑保持一致。

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.065-arm64.dmg`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.065-x64.dmg`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
