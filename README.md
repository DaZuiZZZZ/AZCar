# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>（实际静态文件托管在国内阿里云 `47.112.133.234:/opt/azcar-source`，由 `https://tc.c11.azui.pw/azcar/` 反代）
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.1（build 291） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,254,687 字节 |
| SHA-256 | `61d342c680cc2839a12bc7c99fdd32c8951390e4e8ce09d6f14cce50bc953173` |

## 功能范围

AZCar 是原生 iOS 客户端，只连接 AZMovie，不包含云车控：

- 首页四个快捷入口：远程看车、局域网记录仪、哨兵事件、绑定与设置；头像直达我的、铃铛直达事件
- 扫码 / 6 位绑定码配对 AZMovie，支持一台 AZMovie 同时连接多台 AZCar
- 远程看车：四路实时画面 + 单路放大，单次租约 3 分钟，离开页面或超时自动停止推流
- 远程哨兵开关、哨兵异常告警、最近哨兵事件与事件原图查看（事件列表整行可点，直接进入事件原图）
- 局域网查看记录仪：按当前 iPhone 所在 Wi-Fi / 个人热点网段扫描 AZMovie 8789 端口，查看 U 盘录像
- 转向补盲 / 仪表投屏设置（与 AZMovie 车机端联动）

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。告警通知为 App 运行/后台保活期间本地轮询，未接入 APNs。车机端需运行 AZMovie 2.8.8+。

## 本版更新（2.9.1）

- 哨兵事件列表交互优化：除首个大图事件外，其余事件点击整行任意位置（缩略图 / 文字 / 箭头）都能进入事件原图页
- 修复事件行子视图拦截点击导致点击无响应的问题；事件行补上可访问性标识 `event_row_<id>`
- 取消“仅 ready 事件才进原图”的限制：未就绪事件也会进入事件原图页并自动重试补图
- 首个事件大图卡片支持整卡轻点进入事件原图（「查看原图 / 查看录像」按钮保持原功能）

## 发布方式

- `source.json` — SideStore 源清单（仅保留最新版本 2.9.1）
- `ipa/AZCar-2.9.1.ipa` — 当前未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加源二维码
- `index.html` — 源主页

> 注意：`appPermissions.privacy` 只能是 `[String: String?]` 的 `NS*UsageDescription` 字段；`NSBonjourServices` 是数组，必须只放在 App 的 `Info.plist` 中，写进 `source.json` 会导致 SideStore 解码整份源失败（`typeMismatch`）而无法刷新。

后续发版：构建新 IPA 后上传到国内阿里云 `47.112.133.234:/opt/azcar-source/ipa/AZCar-<版本>.ipa`，更新服务器上的 `source.json`、`index.html`、`qr.png`、`README.md`；GitHub 仓库保留旧源地址兼容入口并同步更新。
