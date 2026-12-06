---
path: zh/h3c/maintenance/replace-status-indicator
title: "拓竹H3C 状态指示灯更换指南"
description: ""
tags: []
created: 2026-11-03T12:48:16.079Z
updated: 2026-12-05T08:23:54.975Z
source: https://wiki.bambulab.com/zh/h3c/maintenance/replace-status-indicator
---

## 状态指示灯

状态指示灯安装在热床的前方，用于显示打印机的状态。本指南不包括更换连接线的内容，一般情况下也不需要更换连接线。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/90___________status_indicator_replacement_guide_d718b7e07d.jpg)

## 何时更换

- 状态灯部分不亮或闪烁
- 状态灯不亮。
- 状态灯外壳破损

## 工具和材料

- H1.5 内六角扳手
- H2.0 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> ![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/01__________2012_toollock_motor_replacement_guide_01457bbe50.jpg)

> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 拆装提示

> 1. 状态灯通过卡扣固定在热床上，靠外的卡扣较粗，靠内的卡扣有斜面，内侧的卡扣宜先拆后装。  
>    ![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/90___________status_indicator_replacement_guide_0d3c79f4ea.jpg)

> 1. 状态指示灯的连接线，被遮盖在热床底下并连接到 MC 板上，如果明确是线缆损坏，请参考 WIKI ：[热床组件更换指南](replace-heatbed-assembly.md)， 将热床从打印机上拆下来后，再进行更换。

## 移除状态指示灯

### 第 1 步 抬升热床

在开启打印机的状态下，在屏幕上执行一次回零操作，或移动 Z 轴，使热床抬升到较靠上部的位置，然后关闭打印机电源。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/90___________status_indicator_replacement_guide_89efd8148f.jpg)

### 第 2 步 断开连接线

从热床底部找到状态指示灯的连接器，断开连接。

|  |  |
| --- | --- |
| 图 | 图 |

### 第 3 步 移除状态指示灯

**握住状态指示灯前后两侧，从后面用力掰解锁后面的卡扣**，当卡扣解锁后再将状态灯往后推，以解锁前面的卡扣，取出状态灯。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/90___________status_indicator_replacement_guide_ac204b6d29.jpg)

## 安装状态指示灯

### 第 1 步 连接线缆

状态指示灯未安装到热床前，可以很清楚看到插头和连接器的方向，可以先将线缆进行连接。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-status-indicator/zh/90___________status_indicator_replacement_guide_366ffa1ea0.jpg)

### 第 2 步 安装状态指示灯

热床上有两排安装槽，靠前的一排面积较大，先将状态指示灯上靠前较粗的一排卡扣对准热床上的这一排孔位，插入后往前拉少许将卡扣完全扣入，然后再将状态指示灯的后侧往上扣，让后排的卡扣也扣到位。

|  |  |
| --- | --- |
| 图 | 图 |

## 功能验证

启动打印机，状态指示灯能正常点亮。

## 结束语

> 我们希望本指南能为您提供有用的信息，帮助您解决问题。  
> 如果本指南未解决您的问题，[请联系在线技术支持（服务时间 9:00-21:00）](https://support.bambulab.cn/liveChat/?from=5)，我们随时准备为您解答疑问并提供帮助。  
> 如果您对本篇 Wiki 有任何建议或反馈，欢迎在评论区留言，感谢您的支持与关注！
