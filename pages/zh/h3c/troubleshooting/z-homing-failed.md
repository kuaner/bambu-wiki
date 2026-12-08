---
path: zh/h3c/troubleshooting/z-homing-failed
title: "03004030：拓竹H3C"
description: ""
tags: []
created: 2026-11-03T12:08:29.429Z
updated: 2026-12-07T07:52:34.109Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/z-homing-failed
---

## 故障描述

设备回零时需要先取用工具，然后控制热床上升，直到工具触碰热床。当工具脱落或热床固定件未拆卸时，将导致回零失败。

## 可能的原因

1. 某一工具脱落
2. 热床固定件未拆卸

## 排查步骤

### 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

### 步骤 1. 检查工具安装是否到位

确保报错工具及相邻工具放置到位，没有歪斜或翘起。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/z-homing-failed/zh/11_03004030_h3c-01.png)

### 步骤 2. 检查热床固定件是否拆除

- 使用工具盒里的 H2.0 内六角扳手拧下 4 颗红色标记的螺丝。

|  |  |
| --- | --- |
| 图 | 图 |

> - 工具盒内附赠一块磁铁，请将磁铁吸附在扳手长端附近，以防止操作过程中螺丝掉落。

- 取出热床固定件。  
  ![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/z-homing-failed/zh/11_03004030_h3c-04.png)
