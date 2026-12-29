# KuKu Remote `v0.1.9.056` (2026-12-30)

**Support headless file transfer & plugin silent sync without desktop session (PR #129), and fix iOS 16.4 H.264 Decoder failure & mobile UI regressions (#127)**  
*支持免连桌面直接传文件与插件静默直连同步（PR #129）、修复 iOS 16.4 H.264 解码崩溃与横竖屏 UI 异常（#127）*

### 🐛 Bug Fixes
- **`ios`**: Fix iOS 16.4.1 real-device regressions (#127): (1) preserve native encoder SPS on iOS < 17 and add a 60s sliding-window VideoDecoder error escalation (raw SPS -> Annex-B) to eliminate repeated mid-session H.264 Decoder failure loops; (2) hook viewSafeAreaInsetsDidChange, viewWillTransitionToSize, and orientation notifications in ios_bridge.m plus landscape left-edge safe offset to clear Dynamic Island; (3) restore Light Theme background on .kr-kuku-sheet, strip inline blur on the signal popup, and lock landscape right-rail button SVG size against click shrinking.

### ✨ Improvements & Architecture
- **`transfer`**: Merge PR #129 (thanks @CyrilPeng): decouple file transfer from remote desktop sessions, merging connected/cloud/LAN/recent devices with direct IP/peer-code headless file connect and preserving KRP connections when closing desktop while file browsing or active/queued transfers exist; also fix start_native_file_drag async Future stack size (1912B->16B).
- **`plugins`**: Enable headless plugin file transfer without opening remote desktop: PluginIframeSandbox devices.connect now supports transferOnly silent KRP sessions (zero desktop/video stream), and official kuku.folder-mapping 1.1.1 lists online/LAN/saved devices and auto-connects silently for preview & sync.

### 📋 中文更新说明
- **[优化 · `transfer`]** 合入 PR #129（感谢 @CyrilPeng）：将文件传输与远程桌面会话彻底解耦，文件页合并已连接/云端/局域网/最近连接设备并支持直输 IP 或设备码发起纯文件会话，关闭远程桌面窗口时若仍在浏览文件或存在排队/传输中/重连任务将自动保留连接不中断；同步修复 start_native_file_drag 异步命令 Future 栈大小（1912B→16B）。
- **[优化 · `plugins`]** 打通插件无桌面文件传输能力：沙箱 devices.connect 支持 transferOnly 静默纯传输建连（零桌面窗口、零视频流），官方「文件夹映射与同步」插件升级至 1.1.1 支持直接选择在线/局域网/已保存未连接设备一键静默建连预览与同步。
- **[修复 · `ios`]** 基于实机日志与截图修复 iOS 16.4.1（#127）：① 针对 iOS < 17 默认保留编码器原生 SPS 不改写 VUI，并为 H.264 VideoDecoder 增加 60 秒滑动窗错误升级（反复 Decoder failure 自动切原生 SPS / Annex-B），解决局域网低帧率卡顿与反复解码崩溃；② ios_bridge.m 监听物理旋转与安全区变更钩子并在横屏小高断点补齐左边缘安全边距，彻底解决灵动岛遮挡；③ 修复浅色主题下控制抽屉底色误变黑、移除连接信息弹层内联模糊并锁定横屏右侧按钮图标尺寸防止点击缩小。

### 🙏 Community Contributors & Acknowledgements / 社区贡献致谢

- **[@CyrilPeng](https://github.com/CyrilPeng)** ([#129](https://github.com/kukuvm/kuku-remote/pull/129)): Decouple file transfer from remote desktop sessions, enabling direct file transfer without desktop connection and preserving active transfers on desktop close · 解耦文件传输与远程桌面会话管理，支持直接发起文件传输并在关闭远程桌面时保留传输任务

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`, `kuku-remote-core-win-x64-0.1.9.056.exe.gz`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.056-arm64.dmg`, `KuKu-Remote-macos-arm64-0.1.9.056.app.tar.gz`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.056-x64.dmg`, `KuKu-Remote-macos-x64-0.1.9.056.app.tar.gz`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, `kuku-remote-core-linux-x64-0.1.9.056.gz`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Split UI OTA (`UIBundle`)**: `ui-bundle-0.1.9.056.tar.gz`
- **Web Remote Controller (`web-remote.kukuvm.com`)**: `web-remote-dist-0.1.9.056.tar.gz`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
