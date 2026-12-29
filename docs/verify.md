# 核对下载文件 / Verify a download

[返回 / Back](../README.md) · [Releases](https://github.com/IweirdoI/inkword-releases/releases/latest)

下载 EXE 和同一版本的 SHA256SUMS.txt。打开下载目录，在地址栏输入 powershell 并回车，只运行你下载版本对应的一行。把结果中 Hash 列与校验文件的同名行逐位比较。

Open PowerShell in the download directory. Run only the line for your file and compare the Hash column with SHA256SUMS.txt from the same release.

```powershell
Get-FileHash -Algorithm SHA256 .\Inkword-3.0.5-English-Windows-Portable.exe
Get-FileHash -Algorithm SHA256 .\Inkword-3.0.5-Multi-Windows-Portable.exe
```

安装包未签名。校验值不符请重新下载。

The portable builds are unsigned. If the hashes differ, download the file again from the release page.
