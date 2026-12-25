# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>（实际静态文件托管在国内阿里云 `47.112.133.234:/opt/azcar-source`，由 `https://tc.c11.azui.pw/azcar/` 反代）
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.2（build 292） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,372,793 字节 |
| SHA-256 | `ce07cdf3b1229d91c03ee2cdf076f5819d12c6483ca7b485b8d3d95741abcac0` |

## 功能范围

AZCar 是原生 iOS 客户端，以 AZMovie 联动为主，并可选直连零跑中国区官方云（入口在「我的」顶部蓝色用户栏，凭据只存本机、不经 AZCar / C11Hub 转发）：

- 首页四个快捷入口：远程看车、局域网记录仪、哨兵事件、绑定与设置；头像直达我的、铃铛直达事件
- 扫码 / 6 位绑定码配对 AZMovie，支持一台 AZMovie 同时连接多台 AZCar
- 可选零跑云登录：短信验证码直连零跑中国区官方云，登录后设置 4 位操作密码，顶部蓝色用户栏显示登录状态并可退出
- 看车休眠唤醒：开始看车前读取 AZMovie 最后心跳，超过约 8 秒判定休眠并发送 cmdId 160 `{"value":"ptcoff"}`（关闭电池加热），最长等待心跳恢复 60 秒后继续原拉流流程；不会主动开启电池加热；默认唤醒账号下第一辆绑定车
- 远程看车：四路实时画面 + 单路放大，单次租约 3 分钟，离开页面或超时自动停止推流
- 远程哨兵开关、哨兵异常告警、最近哨兵事件与事件原图查看（事件列表整行可点，直接进入事件原图）
- 局域网查看记录仪：按当前 iPhone 所在 Wi-Fi / 个人热点网段扫描 AZMovie 8789 端口，查看 U 盘录像
- 转向补盲 / 仪表投屏设置（与 AZMovie 车机端联动）

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。告警通知为 App 运行/后台保活期间本地轮询，未接入 APNs。车机端需运行 AZMovie 2.8.8+。

## 本版更新（2.9.2）

- 新增可选直连零跑官方云登录：从「我的」点击顶部蓝色用户状态栏进入蓝白风格登录页，短信验证码直连零跑中国区官方云，不经 AZCar / C11Hub 转发
- 登录后设置 4 位操作密码；顶部蓝色用户栏显示脱敏手机号与登录状态，支持退出登录
- 远程看车先读取 AZMovie 最后心跳（blob `at`，兼容 `keep.last_tick_at`）：超过约 8 秒判定休眠，自动下发 cmdId 160 `{"value":"ptcoff"}`（关闭电池加热）
- 唤醒指令下发后每 2 秒检查心跳、最长等待 60 秒；心跳恢复后继续原有 `startLive` / `frameWait` 拉流，失败或超时给可重试提示
- 未登录或未设置操作密码时不发送云控指令；未登录保持原看车流程，缺少操作密码时给出明确设置提示
- 新增 DEBUG mock 登录 → 设置操作密码 → 退出登录 UI 测试，4 个 UI 测试全部通过；Release 设备编译通过
- 说明：开发验证未请求真实零跑云接口；真实账号登录、风控与实车唤醒需在真机验证

## 发布方式

- `source.json` — SideStore 源清单（仅保留最新版本 2.9.2）
- `ipa/AZCar-2.9.2.ipa` — 当前未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加源二维码
- `index.html` — 源主页

> 注意：`appPermissions.privacy` 只能是 `[String: String?]` 的 `NS*UsageDescription` 字段；`NSBonjourServices` 是数组，必须只放在 App 的 `Info.plist` 中，写进 `source.json` 会导致 SideStore 解码整份源失败（`typeMismatch`）而无法刷新。

后续发版：构建新 IPA 后上传到国内阿里云 `47.112.133.234:/opt/azcar-source/ipa/AZCar-<版本>.ipa`，更新服务器上的 `source.json`、`index.html`、`qr.png`、`README.md`；GitHub 仓库保留旧源地址兼容入口并同步更新。
