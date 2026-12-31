# KuKu Remote `v0.1.9.063` (2026-12-31)

**Cross-OS Xbox gamepad passthrough, one-click ViGEmBus install & remote host prompt**  
*跨端实体 Xbox 手柄透传、虚拟驱动一键安装与远程激活提醒*

### ✨ Improvements & Architecture
- **`gamepad`**: Implemented native Android gamepad capture, macOS IOHIDManager Xbox capture and desktop fallback mapper, zero-SDK Windows ViGEmBus Xbox 360 injection with one-click SHA-256-verified installer in Settings, remote controller-to-host install prompt RPC (PromptGamepadDriverInstall) with host popup dialog, Linux /dev/uinput support, and a live gamepad tester in Settings.

### 📋 中文更新说明
- **[优化 · `gamepad`]** 落地 Android 原生手柄采集（拦截 BUTTON_B 返回键/D-Pad/双摇杆/双扳机）、macOS 原生 IOHIDManager 蓝牙 Xbox 手柄采集与桌面键鼠映射兜底、Windows 零依赖 ViGEmBus 虚拟 Xbox 360 驱动注入及设置页一键下载校验安装（SHA-256 校验 + UAC 显式授权）、主控端激活被控端弹出驱动安装提醒（KrpRpcRequest::PromptGamepadDriverInstall）与 Linux /dev/uinput 虚拟手柄支持，并在「设置 → 显示与外设」提供实时手柄测试器。

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.063-arm64.dmg`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.063-x64.dmg`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
