# DSH Mobile 0.2.2 Beta

继续修复 Word/PowerPoint/PDF 预览在旧版 Android WebView 上的兼容问题。

## 修复

- `Cannot display PDF: this[#methodPromises].getOrInsertComputed is not a function`
  - PDF.js 6.x 使用 `Map/WeakMap.getOrInsertComputed`。
  - 0.2.2 的 `@dsh-mobile/client-ui` 同时为主页面和 PDF worker 补齐
    `Map/WeakMap.getOrInsert`、`getOrInsertComputed`。
- 保留 0.2.1 的 `toHex`、`Promise.try/withResolvers`、`Math.sumPrecise` 等兼容层。
- 保留 90 天设备令牌滑动续期和配对页说明。

## 安装

- 下载 `dsh-mobile-v0.2.2-debug.apk`（debug 签名，仅测试）。
- 桌面端更新 `@dsh-mobile/client-ui` 和 `@dsh-mobile/bridge` 到 0.2.2。
- 更新后在 App 里“重新加载”页面，或强制停止 App 再打开。

## 说明

- Word 预览的 “Missing fonts” 是 Office 转 PDF 的字体缺失提示，不影响内容。
- `dsh-mobile-v0.2.2-unsigned.apk` 不能直接安装，仅用于构建验证。
