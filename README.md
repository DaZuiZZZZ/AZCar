# AZCar · SideStore 源

- 源地址：<https://tc.c11.azui.pw/azcar/source.json>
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

## 本版更新（2.9.2）

- 新增可选的零跑官方云账号登录（短信验证码登录）
- 远程看车时，如车辆处于休眠状态会自动唤醒后继续查看
- 新增操作密码保护，支持查看登录状态与退出登录
- 其他体验优化与问题修复

## 目录说明

- `source.json` — SideStore 源清单
- `ipa/` — 当前版本未签名 IPA
- `icon.png`、`qr.png` — 源图标与扫码添加二维码
- `index.html` — 源主页
