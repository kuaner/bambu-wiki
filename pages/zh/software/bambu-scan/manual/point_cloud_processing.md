---
path: zh/software/bambu-scan/manual/point_cloud_processing
title: "点云编辑"
description: ""
tags: []
created: 2026-11-26T14:02:05.519Z
updated: 2026-12-07T07:56:56.213Z
source: https://wiki.bambulab.com/zh/software/bambu-scan/manual/point_cloud_processing
---

## 介绍

点云编辑主要用于清理多余点云，并将多个扫描点云拼接为一个整体。拼接前以及拼接后，都能够根据实际的扫描情况“新建扫描”，补充缺失部分。

![001.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/001.png)

### 点云清理

使用“套索/多边形/矩形/裁切”工具，删除多余的点云。

> 其中，多边形框选后需双击确定。

![002.gif](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/002.gif)

### 离群项

软件会自动检测散布较为稀疏的孤立点或未相连的点云。通过调节识别敏感度，可以改变检测等级，从而更精准地剔除这些噪声点。

|  |  |
| --- | --- |
| 003.png | 004.gif |

### 点云拼接

#### 自动拼接

1. 特征拼接

软件将自动识别导入的点云特征，并根据特征自动拼接点云。

![005.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/005.png)

点击预览拼接，若拼接无误，可选择“锁定并拼接下一个”或右上角的“应用”。

![006.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/006.png)

2. 标记点拼接

在物体表面粘贴标记点进行扫描时，可使用“标记点拼接”。

![007.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/007.png)

软件将根据标记点分布，自动拼接点云。预览无误后，可选择“锁定并拼接下一个”或右上角的“应用”。

![008.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/008.png)

#### 手动拼接

该方法需要手动标记两个点云中的相似特征，配对点数量越多，覆盖角度越大，拼接的准确性就越高。

![009.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/009.png)

预览无误后，可选择“锁定并拼接下一个”或右上角的“应用”。

![010.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/010.png)

### 新建扫描

拼接完成后可检查生成的点云是否存在漏缺，若仍需补充可继续“新建扫描”。

![011.png](https://public-cdn.bblmw.com/wiki/new/software/bambu-scan/manual/point_cloud_processing/zh/011.png)
