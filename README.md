# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.7（build 297） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,404,911 字节 |
| SHA-256 | `e19d1d48182d4ddefc3fb01733374234272114838ca5368d7a4ccd9d7169525c` |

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

## 本版更新（2.9.7）

- 首页车况卡片「车载电量」改为「车辆电量」，并移到电量大数字上方显示
- 电量大数字后增加 `%` 号（如 `29.1%`），同步时间精简为 `HH:mm` 显示在右侧
- 移除首页「12V 电瓶」显示：当前车机侧无法读取 12V 电瓶实际电压，不再展示占位
- 保留 2.9.6 的副标题截断修复与占位文案精简
- 其余功能与 2.9.6 一致

## 目录说明

- `source.json` — SideStore 源清单
- `ipa/` — 当前版本未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加二维码
- `index.html` — 源主页
