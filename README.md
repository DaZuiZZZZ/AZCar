# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>
- 一键添加：`sidestore://source?url=https%3A%2F%2Ftc.c11.azui.pw%2Fazcar%2Fsource.json`
- 网页入口：<https://tc.c11.azui.pw/azcar/>

## 当前版本

| 项目 | 值 |
| --- | --- |
| App | AZCar（`com.azcar.app`） |
| 版本 | 2.9.3（build 293） |
| 最低系统 | iOS 16.0（iPhone / iPad 通用） |
| 架构 | arm64（真机，未签名 IPA） |
| IPA 大小 | 1,365,556 字节 |
| SHA-256 | `0c5aa6d6c10b080a4c2b0a3be674b304e39a67b29d2162991e07df8ab4865edf` |

## 功能简介

AZCar 是原生 iOS 客户端，配合 AZMovie 车机端使用：

- 扫码 / 6 位绑定码配对车机，一台 AZMovie 可连接多台 AZCar
- 远程看车：四路实时画面 + 单路放大
- 远程哨兵：哨兵开关、哨兵异常提醒、哨兵事件与事件原图
- 局域网记录仪：查看车机 U 盘中的记录仪录像
- 转向补盲 / 仪表投屏设置
- 可选登录零跑官方云账号：远程看车时自动唤醒休眠车辆
- 我的、绑定与设置

> 注：IPA 未签名，由 SideStore 在本机使用 Apple ID 签名安装。车机端需运行 AZMovie 2.8.8+。

## 本版更新（2.9.3）

- 修复零跑官方云登录触发风控：短信/登录协议对齐轻驭 1.22.98 / 3.21.3-2，登录请求不上报伪造的 smDeviceId，pageUrl 改为「精选」，请求头与版本号完全一致
- 新网关登录、车辆列表、操作密码校验与车控指令同步切到轻驭 1.22.98 链路
- 升级后首次启动轮换 2.9.2 遗留设备标识，避免复用已被风控标记的指纹
- 遇到临时风控管控时提示等待 15–30 分钟后再试，避免频繁重试

## 目录说明

- `source.json` — SideStore 源清单
- `ipa/` — 当前版本未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加二维码
- `index.html` — 源主页
