---
path: zh/r1/manual/birdseye-camera-calibration
title: "R1 俯视摄像头校准指南"
description: ""
tags: []
created: 2026-12-11T09:58:27.983Z
updated: 2026-12-11T11:08:43.642Z
source: https://wiki.bambulab.com/zh/r1/manual/birdseye-camera-calibration
---

## 何时需要校准？

- 设备经过运输或框架维修
- X 轴歪斜维修完成后（参考 [R1 X 轴歪斜调整指南](../troubleshooting/x-axis-skew-adjustment.md)），需进行俯视摄像头校准。

![001.jpg](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/001.jpg)

## 所需的工具

- 300 x 300 mm木板
- 剪刀
- 固体胶/双面胶

## 准备工作

- 下载贴纸文件，打印出来；

[maker.pdf](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/maker.pdf)

- 从纸上剪下 6 个标记点。

![002.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/002.png)

## 校准步骤

### 放置木板

将上盖完全打开，准备两块 **300x300** **mm** 的木板，放置在刀条上。

![003.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/003.png)

### 粘贴标记点

手动粘贴标记点，注意需将**黑色部分朝向左上角**。

**📍标记点粘贴位置**

- **四角标记点（共 4 个）**：Y 向与舱内左右标记平齐，X 向位于从左、右两侧起数第 3 个齿槽内；
- **中部标记点（共 2 个）**：尽量贴近中部位置，与较近一侧的木板边缘保持约 2 cm 间距。

![004.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/004.png)

> **注意：**标记点的位置无需与指示图完全一致，允许存在一定偏差，设备会自动识别并完成校准，大致对准即可。

### 运行俯视摄像头校准

- 在屏幕点击“**设置 > 校准 > 俯视摄像头校准**”；

|  |  |  |
| --- | --- | --- |
| 005.png | 006.png | 007.png |

- 机器将开始自动校准，等待完成即可。

![008.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/008.png)

## 故障排除

- **弹窗报错：0C00-4067:俯视摄像头没有检测到全部的 marker**

请保证设备盖子打开到最大，俯视摄像头没有被遮挡，且六个标记都正确粘贴，在俯视相机视野内即可。

![009.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/birdseye-camera-calibration/zh/009.png)

- **弹窗报错：0C00-4065:工具头相机没有检测到全部的 marker**

请保证工具头摄像头没有被遮挡，且六个标记都正确粘贴。

![annotated_image_(5).png](https://wiki.bambulab.com/r1/manual/birdseye-camera-calibration/annotated_image_(5).png)
