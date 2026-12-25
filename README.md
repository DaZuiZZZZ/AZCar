# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.4（build 294） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,408,886 字节 |
| SHA-256 | `1fdd7bba6f9de98f6938e9f11fef52d20cd21ea89255e893b0d880fed5629cba` |

## 功能简介

AZCar 是原生 iOS 客户端，配合 AZMovie 车机端使用：

- 扫码 / 6 位绑定码配对车机，一台 AZMovie 可连接多台 AZCar
- 远程看车：四路实时画面 + 单路放大
- 远程哨兵：哨兵开关、哨兵异常提醒、哨兵事件、事件原图与事件视频回传（原生播放，无需局域网记录仪）
- 局域网记录仪：查看车机 U 盘中的记录仪录像
- 转向补盲 / 仪表投屏设置
- 可选登录零跑官方云账号：远程看车时自动唤醒休眠车辆
- 我的、绑定与设置

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。事件视频需车机端运行 AZMovie 2.9.6+。

## 本版更新（2.9.4）

- 哨兵事件视频回传：事件卡片与事件原图页新增「查看视频 / 加载视频」入口
- 事件视频经服务器鉴权下载到本机缓存，使用原生 AVPlayer 播放，不再必须连接局域网记录仪
- 车机端将事件片段压缩为单个 MP4（优先 H.265 硬件编码，无硬件编码或失败时回退 H.264）
- 服务端每台车机保留最近 12 条事件视频，解除绑定时自动清理
- 页面展示实际编码、分辨率、帧率、大小与时长

## 目录说明

- `source.json` — SideStore 源清单
- `ipa/` — 当前版本未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加二维码
- `index.html` — 源主页
