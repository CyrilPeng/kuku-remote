# KuKu Remote `v0.1.9.053` (2026-12-29)

**Fix public 5G WAN UDP P2P 52x IDR congestion death spiral, 220ms large-IDR eviction, leg-switch slow-start & high-RTT relay stall, Add behavioral regression suites for PIV crypto/APDU, App SSO PKCE, Safe MCP loopback gates, relay dual-signature rollback & untrusted parsers & Optimize single-subscriber window-drag encode pacing, Windows lockscreen auto-unlock races & port-mapping/screen-wall/Android touch fixes**  
*修复公网 5G UDP P2P 52×IDR 拥塞死循环、大 IDR 220ms 误杀、切路慢启动与高 RTT 中继卡顿、补齐 PIV 密钥/APDU、App SSO PKCE、Safe MCP 环回门禁、中继双签回滚与不可信解析行为回归测试与优化单订阅者拖拽窗口编码排空、Windows 锁屏自动解锁竞态与端口转发/屏幕墙/Android 触控修复*

### 🐛 Bug Fixes
- **`p2p`**: Fix host pure udp:// WAN P2P missing allow_reliable_udp_demote gate in main select loop that caused 52x fake udp_loss_pli demotions in 21s, blinded QoS loss backoff/FEC via tcp_demoted=true, and flooded unthrottled 2K IDRs (now enforced at compile time via function signature); fix client UdpVideoReassembler 220ms OOO grace evicting in-flight 160-frag 2K IDRs when trailing 1-frag P-frames arrive (scaled to 750–1200ms with matching TLP age); exponentially throttle udp:// drought PLIs (1.2s->2s->3s) and restore migrated UDP loss telemetry; reset per-leg demote state and arm WanP2pDirect slow-start on SwitchLeg; require >=800ms sustained full before 2-KF relay __media abort and back off silent_upgrade after short-lived WAN P2P collapse; add 6 unit/integration/static anti-regression tests and update docs/42 ledger
- **`core`**: Add 60+ deterministic zero-sleep behavioral regression tests covering software/hardware PIV key wrapping (KKV1 AAD tamper & 8 MiB zlib-bomb rejection, ISO 7816-4 APDU chaining/PIN anti-lockout/corporate slot fallback), App SSO PKCE S256 handshake & concurrent poll deduplication, mobile anti-clone package policy, live loopback Safe MCP view-mode & human-pause structured error enforcement, KRP SessionKicked immediate disconnect & pinned-pubkey MITM rejection, KRP-HTTP relay reorder/20 MiB backpressure/dual-signature 5-gate updater & 2-strike crash rollback, CLI parser guards, and frontend VT/session-prefs sanitization engines
- **`windows`**: Merge community PR #124 (@taogl88, #111): introduce explicit Rejected/Complete/Waiting desktop unlock status and Curtain/Logon surface detection, defer first-frame unlock until host pair identity resolves, and retry only verified waiting probes within 18s without ever replaying credentials
- **`android`**: Fix Android-to-Android single tap firing 2+ clicks and press-and-hold rapid-clicking: raise TAP_COALESCE_MS to 110ms and HOLD_STATIONARY_SLICE_MS to 100ms, stop firing synthetic rescue taps from onCancelled, and suppress cancelled holds until pointer UP
- **`plugins`**: Fix port-mapping plugin (kuku.port-mapping 1.1.1) missing auto_start error and r.id vs rule_id mismatch (with backend serde default + id alias fallback); fix screen-wall plugin (kuku.screen-wall 1.1.1) jumping back to top on auto-refresh by preserving body/folder/dialog scroll positions and search focus

### ✨ Improvements & Architecture
- **`video`**: Merge community PR #123 (@Azincc): defer new hardware encodes when single-subscriber drag backlog reaches >=2 unconsumed frames within a 150ms window so queued P-frames drain cleanly without 12-frame drag lag; add drag-backpressure and UDP-only feedback unit tests

### 📋 中文更新说明
- **[修复 · `p2p`]** 修复被控端纯 udp:// 公网 P2P 在主接收循环遗漏 allow_reliable_udp_demote 门禁导致的 21 秒 52 次伪降级狂轰大 IDR、qos.tcp_demoted 误置令丢包降码与 FEC 失明的致命循环（将门禁参数固化入函数签名编译期强制）；修复客户端 UdpVideoReassembler 在 30ms RTT 下被 1 片小 P 帧按 220ms 固定宽限误杀在途 160 片 2K IDR 的问题（扩展大 IDR 的 OOO 存活宽限与 TLP 窗口至 750–1200ms）；为 udp:// 断流 PLI 增加 1.2s→2s→3s 指数退避并补齐带内迁移后 UDP 丢包遥测；带内切路 SwitchLeg 清零降级计数并武装 WanP2pDirect 慢启动；将高 RTT 中继 __media 双关键帧中止阈值加固至需持续满载 >=800ms，并为 45s 内崩盘公网 P2P 计入静默升级退避防止反复重连；同步补充 6 项单元/集成/静态防复发回归测试与 docs/42 台账
- **[修复 · `core`]** 补充 60+ 项零 sleep 确定性行为回归测试：覆盖软件/硬件 PIV 密钥包裹（KKV1 AAD 防篡改、8 MiB Zlib 炸弹拦截与 ISO 7816-4 APDU 分片/防锁卡/企业槽位回退）、App SSO PKCE S256 握手与并发轮询去重、移动端官方包体防克隆策略、Safe MCP 真实环回会话 view 模式与人工暂停精确错误码拦截、KRP SessionKicked 即时断连与固定公钥防中间人、KRP-HTTP 中继重排/20 MiB 背压/双签自动更新 5 道安全门禁与 2-strike 崩溃回滚、CLI 参数边界以及前端 VT/会话偏好云同步净化引擎
- **[优化 · `video`]** 合并社区 PR #123（@Azincc）：单订阅者左键拖拽窗口期间在 150ms 活跃窗内当共享编码环未消费积压 >=2 帧时提前暂停新帧编码，让在途 P 帧有序排空并始终采样最新桌面，消除 12 帧积压导致的拖拽滞后；同步补充拖拽背压与纯 UDP 永不触发 TCP 降级单测
- **[修复 · `windows`]** 合并社区 PR #124（@taogl88，#111）：重构 Windows 锁屏自动解锁三态响应（Rejected/Complete/Waiting）与幕布/登录态检测，等待主机配对身份就绪后再消费解锁探针，仅对已验证 waiting 状态在 18s 窗口内重试且永不重放凭据提交
- **[修复 · `android`]** 修复 Android 控 Android 时单击触发两次及以上点击、按住不放反复连点问题：将无障碍触控单击合并窗口提升至 110ms、静止长按续片提升至 100ms，禁止 onCancelled 盲目补发 rescueTap 且取消后的按住槽位抑制至抬指释放，杜绝无限循环派发 ACTION_DOWN
- **[修复 · `plugins`]** 修复端口转发插件（kuku.port-mapping 1.1.1）保存规则缺少 auto_start 字段报错及编辑/启停/删除误读 r.id 问题（后端补齐 serde 默认值与 alias = id 双重兜底）；修复屏幕墙插件（kuku.screen-wall 1.1.1）自动刷新重绘时页面自动置顶问题，完整保留正文/分组栏/弹窗滚动位置与搜索焦点

### 🙏 Community Contributors & Acknowledgements / 社区贡献致谢

- **[@Azincc](https://github.com/Azincc)** ([#123](https://github.com/kukuvm/kuku-remote/pull/123)): Optimize single-subscriber drag encode backlog draining and UDP-only feedback regression test · 优化单订阅者拖拽窗口编码积压排空与纯 UDP 反馈回归测试
- **[@taogl88](https://github.com/taogl88)** ([#124](https://github.com/kukuvm/kuku-remote/pull/124)): Refine Windows lockscreen auto-unlock tri-state status and pairing race handling (#111) · 完善 Windows 锁屏自动解锁三态响应与配对竞态修复（#111）

### 📦 Official Build Artifacts & Verification

- **Windows x64**: `KuKu-Remote-windows-x64-setup.exe`, `KuKu-Remote-windows-x64.msi`, `kuku-windows-x64.exe`
- **macOS Apple Silicon (`arm64`)**: `KuKu-Remote-0.1.9.053-arm64.dmg`, `kuku-darwin-arm64`, `kuku-remote-agent-darwin-arm64`
- **macOS Intel (`x86_64`)**: `KuKu-Remote-0.1.9.053-x64.dmg`, `kuku-darwin-x64`, `kuku-remote-agent-darwin-x64`
- **Linux (`x86_64` & `aarch64`)**: `.deb`, `.AppImage`, static `kuku-remote-agent-*`, `kuku-linux-*`
- **Android (`arm64-v8a`, fixed release keystore SHA-256)**: `full`, `controller`, `agent` APKs
- **iOS / iPadOS 14+ (`arm64`)**: `KuKu-Remote-ios-arm64-unsigned.ipa`
- **Verification**: Every binary and Split OTA archive is accompanied by `.sha256`, `SHA256SUMS.txt`, and GitHub Build Provenance Attestation.
