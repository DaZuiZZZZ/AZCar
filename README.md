# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>（实际静态文件托管在国内阿里云 `47.112.133.234:/opt/azcar-source`，由 `https://tc.c11.azui.pw/azcar/` 反代）
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.0（build 290） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,253,846 字节 |
| SHA-256 | `3a7e30603e3fc568ddb25444f161ad8453ca80cba5e9ef951798ee5e256e67f7` |

## 功能范围

AZCar 是原生 iOS 客户端，只连接 AZMovie，不包含云车控：

- 首页四个快捷入口：远程看车、局域网记录仪、哨兵事件、绑定与设置；头像直达我的、铃铛直达事件
- 扫码 / 6 位绑定码配对 AZMovie，支持一台 AZMovie 同时连接多台 AZCar
- 远程看车：四路实时画面 + 单路放大，单次租约 3 分钟，离开页面或超时自动停止推流
- 远程哨兵开关、哨兵异常告警、最近哨兵事件与事件原图查看
- 局域网查看记录仪：按当前 iPhone 所在 Wi-Fi / 个人热点网段扫描 AZMovie 8789 端口，查看 U 盘录像
- 转向补盲 / 仪表投屏设置（与 AZMovie 车机端联动）

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。告警通知为 App 运行/后台保活期间本地轮询，未接入 APNs。车机端需运行 AZMovie 2.8.8+。

## 本版更新（2.9.0）

- 补全首页快捷入口跳转：远程看车 → 看车 Tab、局域网记录仪 → 局域网记录仪页、哨兵事件 → 事件 Tab、绑定与设置 → 我的 Tab
- 修复快捷卡片子视图拦截点击导致入口无响应的问题；头像与铃铛按钮补齐跳转
- 远程看车租约从 1 分钟延长为 3 分钟：请求 `ttl=180`，页面倒计时与文案同步为 03:00
- 更新应用图标，清理旧品牌文案

## 发布方式

- `source.json` — SideStore 源清单（仅保留最新版本 2.9.0）
- `ipa/AZCar-2.9.0.ipa` — 当前未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加源二维码
- `index.html` — 源主页

后续发版：构建新 IPA 后上传到国内阿里云 `47.112.133.234:/opt/azcar-source/ipa/AZCar-<版本>.ipa`，更新服务器上的 `source.json`、`index.html`、`qr.png`、`README.md`；GitHub 仓库保留旧源地址兼容入口并同步更新。
