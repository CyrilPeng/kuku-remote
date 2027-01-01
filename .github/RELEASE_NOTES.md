# KuKu Remote `v0.1.9.066` (2027-01-01)

**Fix resuming terminal-only or headless connected devices from main menu opening remote desktop**  
*修复终端保活返回主菜单后再次点击误进远程桌面*

### 🐛 Bug Fixes
- **`ui-mobile,terminal`**: Fix tapping a connected terminal-only or headless Linux server card after returning to the main menu mistakenly opening the remote desktop stage; resume the active terminal/transfer channel consistently across mobile and desktop home views, add localized keepalive labels, and guard handleEnterVmControl against headless targets.

### 📋 中文更新说明
- **[修复 · `ui-mobile,terminal`]** 修复连接远程终端（含无头 Linux 服务器）后返回主菜单、再次点击已连接设备卡片时误跳进远程桌面「等待首帧」的问题：统一按活跃会话通道（终端/文件/桌面）恢复对应工作区，更新移动端卡片终端/文件保活提示与按钮文案，并在入口层强制拦截无头服务器永不进入桌面画面。

### 📦 Official Build Artifacts & Verification

- **Split UI OTA (`UIBundle`)**: `ui-bundle-0.1.9.066.tar.gz`
- **Web Remote Controller (`web-remote.kukuvm.com`)**: `web-remote-dist-0.1.9.066.tar.gz`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
