# 配电电缆接头微弱缺陷定位与辨识

论文《计及传播漂移与噪声自校准的配电电缆接头微弱缺陷定位与辨识方法》配套仓库。

*Localization and identification of incipient defects in distribution cable joints considering propagation drift and noise self-calibration*

## 研究背景

配电电缆线路中的接头往往相距数公里。计划复检时，运维人员需要判断线路上是否出现微弱异常、哪个接头值得优先检查，以及异常更接近电阻变化还是电容变化。不同复检时刻的传播条件和噪声水平会改变首端观测到的反射信号，使早期缺陷更难辨认。

![含三个登记接头的配电电缆线路示意，从首端到末端依次经过 J1、J2、J3](cable-overview.png)

本文以含三个已知位置接头的配电电缆为研究对象，通过仿真考察单次首端扫频复检中的误报、接头定位和缺陷类型辨识。

## 代码与数据

**论文录用后，将在本仓库公开与录用稿对应的代码、仿真数据和复现说明。** 当前提供 2026 年 12 月 2 日修订稿的加密归档，供审稿期间留存和核对。[查看该版本及加密附件](https://github.com/Pham-Ba/WRPTF-C2-review/releases/tag/review-20261202)

## 核验审稿版本

下载 `WRPTF-C2_20261202.7z` 后，无需解压即可计算 SHA-256。在 Windows PowerShell 中运行以下命令，将输出与表中第一行比较。大小写不影响核对结果。

```powershell
Get-FileHash .\WRPTF-C2_20261202.7z -Algorithm SHA256
```

| 核验对象 | SHA-256 |
| --- | --- |
| 审稿版加密包 | `4d93dbd08ebabfd9cd2e7fd8096f3838db211f64658043105175e4494d5fbd57` |
| 包内文件清单 `WRPTF-C2/SHA256SUMS.txt` | `64e508c56445ea4c3ca4e50ab8810705e4e42ebd292166de4ba188b297d1164f` |

第一项可确认下载文件与本次上传的归档逐字节一致。取得解压权限后，可先核对第二项，再按清单核对其中的 173 个文件。论文结果的复核需要运行归档中的复算程序。
