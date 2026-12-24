# PeakEye-Release

PeakEye 官方安装包下载仓库（Windows 电脑端 + Android 手机端）。

- 源码仓库为私有仓库，不在此公开。
- 本仓库只分发编译产物与校验和；**不含商城目录**（静态商品目录在单独的公开仓库 `PeakEye-Catalog`）。
- 下载请到 [Releases](https://github.com/AFeng-Studio/PeakEye-Release/releases/latest)。

## 当前版本

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows | `PeakEye-Setup-3.37.13.exe` | 电脑端安装包 |
| Android | `PeakEye-v3.31.9.apk` | 手机端安装包（覆盖安装请使用相同签名的正式包） |

## 校验

`SHA256SUMS.txt` 列出当前版本安装包的 SHA-256。下载后可自行校验，例如 PowerShell：

```powershell
Get-FileHash .\PeakEye-Setup-3.37.13.exe -Algorithm SHA256
Get-FileHash .\PeakEye-v3.31.9.apk -Algorithm SHA256
```

## 注意

- GitHub 对单个 git 文件有 100MB 上限：PC 安装包约 205MB，无法直接放进 git，
  所以安装包通过 **GitHub Releases** 资产发布；本仓库的 git 内容只放 README、校验和与发布说明。
- 只从本仓库 Releases 下载官方安装包；第三方转载/改包请勿轻信。
- 安装包更新后，同步更新 `SHA256SUMS.txt` 与 README 里的版本表。
