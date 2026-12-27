# PeakEye-Release

PeakEye 官方安装包与产品资料下载仓库（Windows 电脑端 + Android 手机端）。

- 源码仓库为私有仓库，不在此公开。
- 本仓库只分发编译产物与校验和；**不含商城目录**（静态商品目录在单独的公开仓库 `PeakEye-Catalog`）。
- 下载请到 [Releases](https://github.com/AFeng-Studio/PeakEye-Release/releases/latest)。

## 最新版本（v3.38.3 发行）

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows | `PeakEye-Setup-3.38.3.exe` | 电脑端安装包 |
| Android | `PeakEye-v3.32.10.apk` | 手机端安装包（覆盖安装请使用相同签名的正式包） |

## 产品资料

- [PeakEye 产品宣传文档（PDF，3 页，约 14.3 MB）](PeakEye-poster.pdf)
  - 第 1 页：产品概览与单设备直播真机实拍
  - 第 2 页：两台真机同时在线、多设备管理
  - 第 3 页：记录模式、原片回传与保存目录

本次更新要点：

- 同一部手机同时开 USB 网络共享与 WiFi 时，电脑端按设备 UID 合并多网卡地址：一部手机只显示一个直播气泡/一个记录气泡，并优先走同网段（USB 共享）地址。
- 修复手机退出「记录模式」后仍可能继续广播 `CAMLINK4 RECORD`、记录气泡不消失的问题；记录模式增加状态自愈兜底。
- 手机端：直播/记录广播与记录握手统一设备身份（UID）；直播↔记录自动切换、掉线重连、名字跟随都按同一设备识别。
- 电脑端：Bridge / Receiver 按职责拆分，被吞异常改为节流日志；记录传输按 UID 合并；清理重复定义与过期自检。
- 版本号：电脑 3.38.3；手机 3.32.10（versionCode 266）。

## 校验

`SHA256SUMS.txt` 列出当前版本安装包的 SHA-256。下载后可自行校验，例如 PowerShell：

```powershell
Get-FileHash .\PeakEye-Setup-3.38.3.exe -Algorithm SHA256
Get-FileHash .\PeakEye-v3.32.10.apk -Algorithm SHA256
Get-FileHash .\PeakEye-poster.pdf -Algorithm SHA256
```

## 注意

- GitHub 对单个 git 文件有 100MB 上限：PC 安装包约 205MB，无法直接放进 git，
  所以安装包通过 **GitHub Releases** 资产发布；本仓库的 git 内容只放 README、校验和与发布说明。
- 只从本仓库 Releases 下载官方安装包；第三方转载/改包请勿轻信。
- 安装包更新后，同步更新 `SHA256SUMS.txt` 与 README 里的版本表。
