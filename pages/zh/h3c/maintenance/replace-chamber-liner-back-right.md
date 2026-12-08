---
path: zh/h3c/maintenance/replace-chamber-liner-back-right
title: "拓竹H3C 右后内衬更换指南"
description: "本文介绍了如何更换拓竹H3C 右后内衬"
tags: []
created: 2026-11-06T09:31:45.539Z
updated: 2026-12-07T07:55:11.742Z
source: https://wiki.bambulab.com/zh/h3c/maintenance/replace-chamber-liner-back-right
---

## 右后内衬

安装在打印机的右后侧，用于隔离打印区并为一些功能配件提供安装空间的塑料配件。

![001.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-chamber-liner-back-right/zh/001.jpg)

## 何时更换

左后内衬出现结构损坏或变形，影响其他配件的安装或干涉其他配件的运动。

## 工具和材料

- H2.0 内六角扳手
- H1.5 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 拆装提示

> 1. 打印机侧板的拆装需要提前移除 AMS 3H，请参考 WIKI： [AMS 3H 拆除与安装指南](replace-ams3.md)，将 AMS 3H 从打印机上移除和重新安装，本指南的操作均在已移除 AMS 3H 的场景下进行。
> 2. 根据更换侧板的操作指南，在断电前，先将热床下降到底部。

## 移除右后内衬

### 第 1 步 移除右自适应风道组件

请参考 WIKI：[右自适应风道组件更换指南](replace-adaptive-airflow-assembly-right.md) 的步骤，依次移除背板、右侧板和右自适应风道组件（不需要拆下风扇）。

![002.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-chamber-liner-back-right/zh/002.jpg)

### 第 2 步 移除右后内衬上的配件

请参考 WIKI：[电源开关插座更换指南](replace-power-socket.md)、[吐料组件更换指南](replace-purge-wiper.md)、[电源更换指南](replace-power-supply.md)、[AC 板更换指南](replace-ac-board.md) 和 [MC 板更换指南](replace-mc-board.md)，将右后内衬上的配件全部移除，并将上面的线缆清空。

![003.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-chamber-liner-back-right/zh/003.jpg)

### 第 3 步 移除右后内衬

用 H2.0 内六角扳手移除右后内衬底部的 3 颗固定螺丝（细牙螺丝），移除顶部的 3 颗固定螺丝（粗牙螺丝），侧面的 3 颗固定螺丝（细牙螺丝），然后先将顶部倒向前门方向，移除右后内衬。

|  |  |
| --- | --- |
| 004.jpg | 005.jpg |
| 006.jpg | 007.jpg |

## 安装右后内衬

### 第 1 步 安装右后内衬

将 Z 电机线缆 和Z 电机穿过右后内衬询问的预留孔。

|  |  |
| --- | --- |
| 008.jpg | 009.jpg |

从前往后将右后内衬放置到位，对齐螺丝孔，然后依次预锁入（即先不要直接锁紧）各位置的螺丝（顶部的 3 颗螺丝是粗牙螺丝），待 9颗螺丝都拧入后，再进行锁紧。

|  |  |
| --- | --- |
| 010.jpg | 011.jpg |
| 012.jpg | 013.jpg |

### 第 2 步 安装右后内衬上的配件

请参考 WIKI：[电源更换指南](replace-power-supply.md)、[AC 板更换指南](replace-ac-board.md) 、 [MC 板更换指南](replace-mc-board.md)、[电源开关插座更换指南](replace-power-socket.md) 和 [吐料组件更换指南](replace-purge-wiper.md) 将这些配件都依次安装到右后内衬上，整理好线缆。

### 第 3 步 安装右自适应风道组件、右侧板和背板

请参考 WIKI：[右自适应风道组件更换指南](replace-adaptive-airflow-assembly-right.md) 的步骤，依次右自适应风道组件、右侧板和背板安装到打印上。

## 功能验证

连接电源线并启动打印机，执行一次打印机回零的操作，确认能执行并通过。
