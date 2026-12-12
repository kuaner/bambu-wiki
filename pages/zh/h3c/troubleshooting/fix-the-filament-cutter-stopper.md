---
path: zh/h3c/troubleshooting/fix-the-filament-cutter-stopper
title: "拓竹H3C/P3C 切料顶杆跳齿修复教程"
description: "切料顶杆出现异常时，会导致设备的 XY 轴移动出现阻碍，本文将介绍如何复原切料顶杆。"
tags: []
created: 2026-11-03T12:08:55.849Z
updated: 2026-12-11T09:31:20.579Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/fix-the-filament-cutter-stopper
---

## 切料顶杆功能介绍

拓竹H3C/P3C 右侧有一个切刀顶杆，用于触发工具头上的切刀实现切料。切刀顶杆通过 X 轴整体在 Y 方向上的移动自动切换位置，在打印过程中有两种状态：

- **零点位置**：当 X 轴沿 Y 轴移动到机箱前侧时，切刀顶杆会顺势收回，避免干涉打印区域；

|  |  |
| --- | --- |
| 图 | 图 |

- **工作位置**：X 轴沿 Y 轴移至机箱后侧时，切刀顶杆会自动弹出。执行切料时，工具头移动至指定坐标并向顶杆方向推进；此时，工具头刀柄受顶杆反作用力驱动，从而完成切料动作。

> 注意：切刀顶杆弹出后，不能对顶杆施加任何外力，避免损伤内部结构，导致功能失效。

## 切料顶杆跳齿原因及后果

日常使用打印机的过程中，若用户违规操作导致切刀顶杆意外受外力冲击，易导致内部齿轮错位，致使切料功能异常。严重情况下，会引发工具头 XY 坐标回零错误，甚至导致打印机闪切挂架故障。

|  |  |
| --- | --- |
| 图 | 图 |

## 修复方式

找到切刀顶杆下方的顶块，用力向前拉动。当听到咔哒一声，说明齿轮重新对齐了。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/fix-the-filament-cutter-stopper/zh/05_h3c__________-05.gif)

## 验证

前后推拉工具头，观察到顶杆被完全回收即可。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/fix-the-filament-cutter-stopper/zh/05_h3c__________-06.gif)
