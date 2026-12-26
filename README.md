# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.5（build 295） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,405,356 字节 |
| SHA-256 | `bd73100204b314a7d37bfb9188cd6630efad11f057b4262fe71df7135b00f3ed` |

## 功能简介

AZCar 是原生 iOS 客户端，配合 AZMovie 车机端使用：

- 扫码 / 6 位绑定码配对车机，一台 AZMovie 可连接多台 AZCar
- 远程看车：H.265/H.264 压缩 HLS 直播，四路实时画面 + 单路放大（原生 AVPlayer 播放）
- 远程哨兵：哨兵开关、哨兵异常提醒、哨兵事件、事件原图与事件视频回传（原生播放，无需局域网记录仪）
- 局域网记录仪：查看车机 U 盘中的记录仪录像
- 转向补盲 / 仪表投屏设置
- 可选登录零跑官方云账号：远程看车时自动唤醒休眠车辆
- 我的、绑定与设置

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。事件视频需车机端运行 AZMovie 2.9.6+；H.265/H.264 直播看车需车机端运行 AZMovie 2.9.8+。

## 本版更新（2.9.5）

- 远程看车升级为 H.265/H.264 压缩 HLS 直播：车机端实时编码四路画面，经鉴权 HTTPS 中转，iOS 端使用原生 AVPlayer 播放
- 支持四宫格与单路放大，降低带宽占用并改善旧版逐帧轮询的卡顿
- 修复播放器缓冲配置导致直播停在首帧的问题，进入看车页后自动进入「H.265/H.264 实时直播中」
- H.265/H.264 直播看车需车机端运行 AZMovie 2.9.8+

## 目录说明

- `source.json` — SideStore 源清单
- `ipa/` — 当前版本未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加二维码
- `index.html` — 源主页
