# Changelog

## 0.2.2 — 2026-12-15

### 修复

- 继续修复 Word/PowerPoint/PDF 预览在旧版 Android WebView 上的兼容问题：
  `Cannot display PDF: this[#methodPromises].getOrInsertComputed is not a function`。
  - 0.2.1 只补了 `toHex` 等 API，PDF.js 6.x 还使用 `Map/WeakMap.getOrInsertComputed`。
  - 0.2.2 补充 `Map/WeakMap.getOrInsert`、`getOrInsertComputed`，主页面和 PDF worker 都注入。
- 0.2.1 的 90 天设备令牌滑动续期、配对说明继续保留。

## 0.2.1 — 2026-12-14

### 修复

- 修复 Word/PowerPoint/PDF 预览在旧版 Android WebView 上报
  `Cannot display PDF: n.toHex is not a function`：为 DSH 0.2.2 的 PDF.js 6.x
  补充 `Uint8Array.toHex/toBase64/fromBase64`、`Promise.try/withResolvers`、
  `Math.sumPrecise`、`Set.intersection`、`Array.toReversed`，并注入 PDF worker。
- 设备令牌默认有效期从 30 天延长到 90 天；仍通过 `/mobile/token/exchange` 滑动续期。
- 配对页增加电脑本机地址和“手机打不开配对页”的说明；401 提示区分“过期/撤销”。

### 说明

- Word/PPT 预览中的 “Missing fonts” 是 Office 转 PDF 时字体缺失的提示，
  不影响预览；可关闭提示，文字排版可能与原文件略有差异。

## 0.2.0 — 2026-11-06

M2/M3 移动体验与设备安全版本。

### 新增

- 通知深链：审批/完成/错误通知直达对应 DSH 会话。
- 文件能力：多选上传、拍照、下载完成通知、文件预览“下载”按钮。
- `blob:` 导出（PDF / 会话包）分块保存到公共 `Download/`。
- 剪贴板图片粘贴进 DSH 输入框。
- 亮/暗主题跟随系统，状态栏/导航栏/WebView 背景同步。
- 设备令牌：配对签发独立 token，Android Keystore 加密保存，支持静默续期。
- 设备代理 `53986`：HTTP/WebSocket 设备门禁，撤销后立即 401。
- 设备管理：App 内列表/撤销，桌面设备页可撤销丢失手机。
- 审计日志：配对、登录/续期、撤销、重命名、拒绝访问，App 与桌面可查看。
- M4 发布基础：版本号 `0.2.0`、release 签名配置、GitHub Actions CI、隐私说明与发布文档。

### 修复

- 移动端中栏 0px 命中区、折叠右栏遮挡、全屏文件/终端面板被隐藏。
- 抽屉展开后只有图标、点击图标自动收起。
- 设备代理重编码插件 bundle 查询导致 `Failed to load plugins`。
- 文件选择 content URI 授权过期导致上传失败。
- `blob:` 下载无法落盘。

### 已知限制

- 设备门禁只保护 Tailscale `53986` 入口；局域网直连 `53985` 不经过门禁。
- 前台服务仍受 Android 后台限制，没有 FCM 推送。
- release 构建暂未启用 R8 压缩。
- 平板适配、语音输入按产品决定不做。

## 0.1.0 — 2026-11-05

M1 MVP：配对、Tailscale、WebView、Cookie、连接诊断、前台事件服务、文件选择/上传/下载。
