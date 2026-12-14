# DSH Mobile 0.2.1 Beta

修复 Word/PPT/PDF 预览在部分 Android WebView 上的兼容问题。

## 修复

- `Cannot display PDF: n.toHex is not a function`
  - DSH 0.2.2 的 PDF.js 6.x 使用较新的 JavaScript API。
  - 0.2.1 的 `@dsh-mobile/client-ui` 会在页面和 PDF worker 中补齐
    `Uint8Array.toHex/toBase64/fromBase64`、`Promise.try/withResolvers`、
    `Math.sumPrecise`、`Set.intersection`、`Array.toReversed`。
- 设备令牌默认有效期从 30 天延长到 90 天；App 每次启动会续期。
- 配对页增加电脑本机地址与“手机打不开”的说明；失效提示更明确。

## 安装

- 下载 `dsh-mobile-v0.2.1-debug.apk`（debug 签名，仅测试）。
- 桌面端同时更新 `@dsh-mobile/client-ui` 和 `@dsh-mobile/bridge` 到 0.2.1。
- 更新后在 App 里“重新加载”页面，或强制停止 App 再打开。

## 说明

- Word 预览的 “Missing fonts” 是 Office 转 PDF 的字体缺失提示，不影响内容；
  关闭即可，排版可能与原文件略有差异。
- `dsh-mobile-v0.2.1-unsigned.apk` 不能直接安装，仅用于构建验证。
