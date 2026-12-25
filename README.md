# PeakEye-Release

PeakEye 官方安装包与产品资料下载仓库（Windows 电脑端 + Android 手机端）。

- 源码仓库为私有仓库，不在此公开。
- 本仓库只分发编译产物与校验和；**不含商城目录**（静态商品目录在单独的公开仓库 `PeakEye-Catalog`）。
- 下载请到 [Releases](https://github.com/AFeng-Studio/PeakEye-Release/releases/latest)。

## 最新版本（v3.38.2 发行）

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows | `PeakEye-Setup-3.38.2.exe` | 电脑端安装包 |
| Android | `PeakEye-v3.32.9.apk` | 手机端安装包（覆盖安装请使用相同签名的正式包） |

## 产品资料

- [PeakEye 产品宣传文档（PDF，3 页，约 14.3 MB）](PeakEye-poster.pdf)
  - 第 1 页：产品概览与单设备直播真机实拍
  - 第 2 页：两台真机同时在线、多设备管理
  - 第 3 页：记录模式、原片回传与保存目录

本次更新要点：

- 电脑端、手机端：设置入口在发现新版本时显示小红点；设置里的版本号位置仍显示「新版本 X · 点击更新」，
  点击后在软件内下载并覆盖更新（PC 静默安装后自动重启；Android 下载校验后调起系统安装确认页）。
- 电脑端 3.38.1 起自动检测更新改读公开静态 `version.json`（启动约 2.5 秒后后台检查，打开设置时也按 5 分钟节流重试）。
- 手机端 3.32.6 修复前置/后置摄像头切换瞬间预览「镜像闪一下」；3.32.9 新增设置齿轮更新红点。
- 手机端商城启动后后台拉取公开静态 `catalog.json`；当前目录已上「手机支架」推荐（文案已精简）。
- 软件全免费、无需登录；电脑端无画面水印；手机端商城、记录模式、隐私政策 v1.2 等既有功能保持不变。

## 校验

`SHA256SUMS.txt` 列出当前版本安装包的 SHA-256。下载后可自行校验，例如 PowerShell：

```powershell
Get-FileHash .\PeakEye-Setup-3.38.2.exe -Algorithm SHA256
Get-FileHash .\PeakEye-v3.32.9.apk -Algorithm SHA256
Get-FileHash .\PeakEye-poster.pdf -Algorithm SHA256
```

## 注意

- GitHub 对单个 git 文件有 100MB 上限：PC 安装包约 205MB，无法直接放进 git，
  所以安装包通过 **GitHub Releases** 资产发布；本仓库的 git 内容只放 README、校验和与发布说明。
- 只从本仓库 Releases 下载官方安装包；第三方转载/改包请勿轻信。
- 安装包更新后，同步更新 `SHA256SUMS.txt` 与 README 里的版本表。
