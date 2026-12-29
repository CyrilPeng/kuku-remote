# KuKu Remote `v0.1.9.055` (2026-12-29)

**Merge Windows Default-desktop LockApp curtain probe (PR #128) and fix iOS 16 WebKit GPUProcess blur stall & white-screen crash (#127)**  
*合入 Windows 锁屏 Default 桌面 LockApp 退幕探测（PR #128）并深度修复 iOS 16 WebKit GPUProcess 毛玻璃蒙版卡顿与白屏（#127）*

### 🐛 Bug Fixes
- **`windows`**: Merge PR #128 (thanks @taogl88, Fixes #111): handle system LockApp.exe on the Default desktop during locked Windows sessions via a credential-free probe with 18s coalescing (still requiring a fresh Winlogon LogonUI verification before submission); also fix German 'neues ' password-change label exclusion and Windows path normalization in i18n:check.
- **`ios`**: Fix iOS 16.4.x (#127) LAN frame-rate drop, network-info sheet blur bleed, and 'Idle Zero-Data' white-screen Jetsam crash: detect iOS < 17 natively and via UA to switch live-stage overlays and sheets to crisp opaque dark surfaces without real-time backdrop-filter (keeping frosted glass on iOS 17+), cap iOS < 17 2D Canvas backing to 2560x1440, and raise iOS/iPadOS WebCodecs in-flight decode depth from 2 to 4.

### 📋 中文更新说明
- **[修复 · `windows`]** 合入 PR #128（感谢 @taogl88，Fixes #111）：修复部分 Windows 主机锁屏时钟位于 Default 桌面由系统 LockApp.exe 持有时自动解锁探针被提前拒绝的问题，仅在锁屏无密码探针下安全退幕并做 18 秒防抖（仍须由 Winlogon 焦点密码框校验授权）；同步修复德语密码修改排除词（neues ）单测及 Windows 下 i18n 校验路径反斜杠兼容。
- **[修复 · `ios`]** 深度修复 iOS 16.4.x（#127）局域网控制掉帧、网络信息抽屉液态蒙版溢出与「静止免流」后白屏退首页问题：针对 iOS < 17 注入原生+UA 双重降级标记，在实时画面舞台悬浮条与底部抽屉切换高不透明深底禁用实时 backdrop-filter 模糊（iOS 17+ 保持毛玻璃）、将 iOS < 17 2D 画布上限收敛至 2560×1440 防 GPUProcess 显存溢出，并将 iOS/iPadOS WebCodecs 并发解码深度由 2 提升至 4 消除 XPC 往返掉帧。

### 🙏 Community Contributors & Acknowledgements / 社区贡献致谢

- **[@taogl88](https://github.com/taogl88)** ([#128](https://github.com/kukuvm/kuku-remote/pull/128)): Handle LockApp on the Default desktop before probing Winlogon for Windows lockscreen unlock (#111) · 修复 Windows 锁屏时钟位于 Default 桌面时 LockApp 退幕探测（#111）

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`, `kuku-remote-core-win-x64-0.1.9.055.exe.gz`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.055-arm64.dmg`, `KuKu-Remote-macos-arm64-0.1.9.055.app.tar.gz`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.055-x64.dmg`, `KuKu-Remote-macos-x64-0.1.9.055.app.tar.gz`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, `kuku-remote-core-linux-x64-0.1.9.055.gz`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Split UI OTA (`UIBundle`)**: `ui-bundle-0.1.9.055.tar.gz`
- **Web Remote Controller (`web-remote.kukuvm.com`)**: `web-remote-dist-0.1.9.055.tar.gz`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
