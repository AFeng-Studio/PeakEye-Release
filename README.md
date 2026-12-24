# PeakEye-Release

PeakEye 官方安装包与产品资料下载仓库（Windows 电脑端 + Android 手机端）。

- 源码仓库为私有仓库，不在此公开。
- 本仓库只分发编译产物与校验和；**不含商城目录**（静态商品目录在单独的公开仓库 `PeakEye-Catalog`）。
- 下载请到 [Releases](https://github.com/AFeng-Studio/PeakEye-Release/releases/latest)。

## 最新版本（v3.38.0 发行）

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows | `PeakEye-Setup-3.38.0.exe` | 电脑端安装包 |
| Android | `PeakEye-v3.32.4.apk` | 手机端安装包（覆盖安装请使用相同签名的正式包） |

## 产品资料

- [PeakEye 产品宣传文档（PDF，3 页，约 14.3 MB）](PeakEye-poster.pdf)
  - 第 1 页：产品概览与单设备直播真机实拍
  - 第 2 页：两台真机同时在线、多设备管理
  - 第 3 页：记录模式、原片回传与保存目录

本次更新要点：

- 软件全免费、无需登录（电脑端关闭登录入口；账号代码保留，仅代码开关关闭）。
- 电脑端关闭画面水印。
- 手机端商城改为启动后后台拉取公开静态 `catalog.json`（`PeakEye-Catalog`），不阻塞、无假商品占位；
  点击商品优先跳转对应购物 App（淘宝/京东/拼多多），失败再回退系统浏览器。
- 手机端隐私政策更新为 v1.2（静态目录、不收集设备标识、不做点击统计）。
- Android 3.32.1 修复商城顶部与系统状态栏重叠；3.32.2 修复录像首轮校验重试时短暂误报；3.32.3 暂时移除开屏图片与系统开屏大 logo；3.32.4 启动时保持空白遮罩，直到摄像头第一帧预览就绪才显示主界面（开屏代码保留，后续可换新素材）。

## 校验

`SHA256SUMS.txt` 列出当前版本安装包的 SHA-256。下载后可自行校验，例如 PowerShell：

```powershell
Get-FileHash .\PeakEye-Setup-3.38.0.exe -Algorithm SHA256
Get-FileHash .\PeakEye-v3.32.4.apk -Algorithm SHA256
Get-FileHash .\PeakEye-poster.pdf -Algorithm SHA256
```

## 注意

- GitHub 对单个 git 文件有 100MB 上限：PC 安装包约 205MB，无法直接放进 git，
  所以安装包通过 **GitHub Releases** 资产发布；本仓库的 git 内容只放 README、校验和与发布说明。
- 只从本仓库 Releases 下载官方安装包；第三方转载/改包请勿轻信。
- 安装包更新后，同步更新 `SHA256SUMS.txt` 与 README 里的版本表。
