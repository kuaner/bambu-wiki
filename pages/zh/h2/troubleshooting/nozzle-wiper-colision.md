---
path: zh/h2/troubleshooting/nozzle-wiper-colision
title: "H2D 吐料组件错位引发擦嘴异常的故障排查指南"
description: "针对吐料组件位置偏移导致擦嘴异常的原因分析与排查步骤"
tags: []
created: 2025-07-10T01:21:40.704Z
updated: 2026-12-16T03:13:03.540Z
source: https://wiki.bambulab.com/zh/h2/troubleshooting/nozzle-wiper-colision
---

## 何时使用？

如果您遇到以下问题，可以参考本文：

- 喷嘴擦拭器的硅胶垫过高，撞击喷嘴
- 吐料组件外表面有划痕
- 吐料组件安装不正确

> **重要提示**  
> 在按照以下故障排除步骤操作之前，请确保您的 H2D 已更新至最新固件版本。

## 1. 喷嘴擦拭器的硅胶垫过高，撞击喷嘴

### 问题描述

在某些情况下，喷嘴擦拭器的硅胶垫可能安装不正确，会干扰喷嘴擦拭过程，如下图所示：

![](https://wiki.bambulab.com/h2/wipe_failure.gif)

发生此类问题时，喷嘴及其他打印头组件可能会损坏。

### 解决方案

为解决此问题，请目视检查硅胶擦拭器和吐料组件，确认其安装是否正确。  
吐料组件的塑料侧边应与打印机的塑料后盖齐平，且硅胶喷嘴擦拭器应完全嵌入橙色支架中。

![pixpin_2025-07-10_16-13-32.jpg](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/pixpin_2025-07-10_16-13-32.jpg)

## 2. 吐料组件外表面有划痕

### 问题描述

通过目视检查，可发现吐料组件上有明显的划痕，如下图所示：

![image-4.png](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/image-4.png)

### 解决方案

导致此类损坏的最常见原因是热床上打印板的安装不正确。如果打印板未与热床后部的定位凸片对齐，当打印机在 Z 轴上归零时，会撞击吐料组件，如下图所示：

![image-5.png](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/image-5.png)

为避免此问题，请确保打印板始终小心安装，并与塑料定位凸片对齐，如下图所示。  
这将确保热床与吐料组件之间有足够的间隙，避免任何划痕。

![pixpin_2025-07-10_16-11-57.jpg](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/pixpin_2025-07-10_16-11-57.jpg)

## 3. 吐料组件安装不正确

### 问题描述

在极少数情况下，吐料组件可能会被错误安装。这种情况通常在对打印机进行操作后发生。  
塑料定位凸片暴露在外部，导致擦拭器呈倾斜状态并被划伤，如下图所示：

![image-3.png](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/image-3.png)

### 解决方案

为解决此问题，需将吐料组件重新安装到正确位置。[请参考 Bambu Lab Wiki 文章，获取分步指导](../maintenance/replace-purge-wiper.md)，了解如何拆卸擦拭器并正确安装。

简而言之，需拆卸擦拭器，并在重新安装时，确保塑料定位凸片正确朝向打印机后盖的内部。

操作完成后，擦拭器将如下图所示，问题将得到解决。

![pixpin_2025-07-10_16-09-32.jpg](https://wiki.bambulab.com/h2/troubleshooting/discharge-fault-troubleshooting/pixpin_2025-07-10_16-09-32.jpg)

## 4. 工具头丢步或坐标偏移

### 所需文件

校准文件: [calibration.rar](https://wiki.bambulab.com/h2/troubleshooting/purge-wiper-position-calibration/calibration.rar)

### 验证是否存在吐料偏移

通过屏幕选择进料，观察进料冲刷过程中，喷嘴是否对齐吐料组件。  
![function.png](https://wiki.bambulab.com/h2/troubleshooting/purge-wiper-position-calibration/function.png)

**不同的偏移程度，对应不同故障排查方法。**

| 轻微偏移 | 较大偏移 |
| --- | --- |
| pixpin_2026-12-16_10-59-03.jpg | pixpin_2026-12-16_10-57-36.jpg |

### 较大偏移：工具头回中异常

- 请检查下图框出的位置是否有物体阻碍工具头回中，特别注意排查光轴后方的视线遮挡区域，确认是否存在磁铁等异物吸附的情况。

|  |  |
| --- | --- |
| pixpin_2026-12-16_10-58-35.jpg | pixpin_2026-12-16_10-58-22.jpg |

### 轻微偏移：工具头坐标偏移

#### 1. 准备校准文件

解压校准文件，并将解压后的所有 G-code 文件复制至 U 盘根目录。该文件包包含适配不同喷嘴与垃圾桶偏移量的专用校准文件。

#### 2. 插入 U 盘

将存储有校准文件的 U 盘正确插入打印机的 USB 接口。

![u.jpg](https://public-cdn.bblmw.com/wiki/new/p2s/manual/offline-firmware-update/u.jpg)

#### 3. 执行校准文件

先运行基准校准文件（offset -0\_0mm），运行该文件后喷嘴会自动完成坐标设定，并移动至垃圾桶吐料位置；  
此时观察喷嘴与吐料组件凹槽的实际偏移量，根据偏移方向选择对应校准文件进行精准修正。

> 例如:  
> “offset (-3\_0mm)\_cali” 表示喷嘴组件向左偏移 3mm，  
> “offset (+3\_0mm)\_cali” 则表示喷嘴组件向右偏移 3mm。

|  |  |
| --- | --- |
|  |  |

示例： 如下图所示，喷嘴在吐料组件凹槽位置明显偏右，请执行 -3\_0mm 对应的校准文件，以将喷嘴的目标坐标向左侧修正。

|  |  |
| --- | --- |
|  |  |

> 如果喷嘴位于凹槽左侧，请选择正值的校准文件向右，例如 offset（+2\_0mm）。

确保喷嘴与下方吐料组件的凹槽保持中心对齐后，正确坐标信息将自动保存至打印机的固件中。
