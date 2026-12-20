# zcode-offline-windows
Offline Windows installation packages for ZCode desktop. Large binaries are stored as GitHub Release assets.

## 下载

安装包通过 [Releases](../../releases) 发布：

| 版本 | 文件 | 大小 | 架构 |
| --- | --- | --- | --- |
| 4.2.1 | `ZCode-4.2.1-win-x64.exe` | 238,829,072 字节（约 227.8 MiB） | Windows x64 |

## 校验

`ZCode-4.2.1-win-x64.exe` 的 SHA-256：

```
8278b01ca8a12abf2592d2680ff19870dfa0c0e2c39a8e3d94e1ba8c9882b0d8
```

在 PowerShell 中校验：

```powershell
Get-FileHash .\ZCode-4.2.1-win-x64.exe -Algorithm SHA256
```

## 安装

1. 下载 `ZCode-4.2.1-win-x64.exe`。
2. 双击运行安装程序，按向导提示完成安装。
