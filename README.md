# software-installers

常用软件安装包归档（msi/exe），含校验值与来源说明。文件按软件名分目录存放，文件名保留官方版本号。

## 归档清单

| 软件 | 版本 | 文件 | 大小 | SHA256 |
| --- | --- | --- | --- | --- |
| Cloudflare WARP (Windows) | 2026.9.4083.0 | `cloudflare-warp/Cloudflare_WARP_2026.9.4083.0.msi` | 65.41 MB | `886A97433AFFFE0233EA61CFF18D6893EBE1586DF5A67DB5D8075385DB1E2C5E` |
| Cloudflare WARP (Windows) | 2026.6.850.0 | `cloudflare-warp/Cloudflare_WARP_2026.6.850.0.msi` | 56.29 MB | `C8814ECE9DD91948FE4080F8D1DD08AF328D6DB98656D118F043E6B94E222A56` |

## 校验方法

下载后在本机核对哈希，与上表一致即为完整文件：

```powershell
Get-FileHash .\Cloudflare_WARP_2026.6.850.0.msi -Algorithm SHA256
```

## 说明

- 安装包均来自厂商官方渠道，未做任何修改，仅作归档与分发便利之用。
- Cloudflare WARP 官方下载入口：<https://1.1.1.1/>（Windows 版）。
- 安装前请确认系统版本与架构；卸载可通过「设置 → 应用」或原 msi 的卸载项完成。
