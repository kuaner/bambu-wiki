---
path: zh/h3c/troubleshooting/nesting-toolhead-step-loss
title: "2A008049：拓竹H3C"
description: ""
tags: []
created: 2026-11-03T12:08:23.508Z
updated: 2026-12-07T07:52:32.891Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/nesting-toolhead-step-loss
---

## 故障描述

放置工具过程中XY电机检测到丢步，机器自动进行回中、重试后，仍然检测到丢步，已无法继续进行放置动作，此情况下设备会提示该错误信息。  
**可能的原因：**

1. 此工具、以及相邻工具没有放置到位,歪斜,导致工具头进入泊位途中发生干涉。

## 故障排除

### 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

#### 步骤 1. 检查相邻工具

确保该工具以及相邻工具均放置到位。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/nesting-toolhead-step-loss/zh/08_2a008049_h3c-01.png)

#### 步骤 2. 对位校准

设备空闲状态下，进入设备校准页面，进行对位校准。

|  |  |
| --- | --- |
| 图 | 图 |

若对位校准失败，请联系客户支持团队为您提供帮助。
