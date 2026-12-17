---
path: zh/h3c/troubleshooting/how-to-place-printtool
title: "拓竹H3C/P3C 如何手动解锁工具头上的打印头"
description: "本文将介绍如何手动解锁工具头上的打印头"
tags: []
created: 2026-11-09T02:52:41.119Z
updated: 2026-12-16T08:02:44.774Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/how-to-place-printtool
---

## 介绍

当打印头因耗材包裹而无法自动放置时，可参考本文尝试自动或手动解锁工具。

## 所需工具

- H2.0 内六角扳手
- H1.5 内六角扳手
- 工具头电机解锁套筒

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 操作步骤

> 若耗材包裹住打印头，请根据包裹耗材类型，提前预热打印头，再尝试自动解锁或手动解锁的方式，取下打印头并尝试清理耗材。  
> ![pixpin_2026-12-16_15-51-56.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/pixpin_2026-12-16_15-51-56.jpg)

### 通过屏幕解锁打印头

进入“打印头/挂架维护”中，可点击右下角的解锁工具。

![pixpin_2026-12-16_15-35-05.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/pixpin_2026-12-16_15-35-05.jpg)

若点击此处无法解锁，可尝试后文手动解锁方法。

## 手动解锁

### 拆卸工具头外壳

关机后参考[工具头外壳 (前盖/后盖) 更换指南](../maintenance/replace-toolhead-front-cover.md)，使用 H1.5 内六角扳手拆除工具头左侧外壳。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-toolhead-front-cover/zh/11_h3c_____screws_kit_for_h3c_79d20845a1.png)

### 解锁电机

将套筒装在 H2.0 内六角扳手上。

![0.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/0.jpg)

右手扶住打印头。

![0.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/1.jpg)

对准变距电机的电机轴，顺时针转动套筒，直到转不动为止。

![0.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/2.jpg)

再对准锁紧电机的电机轴，顺时针转动套筒，直到转不动为止。

![0.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/3.jpg)

取下工具并检查异常情况，完成后将工具重新放回挂架，并装回工具头外壳即可。

![0.jpg](https://wiki.bambulab.com/h3c/troubleshooting/how-to-place-printtool/4.jpg)
