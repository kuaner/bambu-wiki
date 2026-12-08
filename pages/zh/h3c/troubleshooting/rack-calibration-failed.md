---
path: zh/h3c/troubleshooting/rack-calibration-failed
title: "1A004007：拓竹H3C"
description: ""
tags: []
created: 2026-11-03T12:08:14.254Z
updated: 2026-12-07T07:52:31.593Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/rack-calibration-failed
---

## 故障描述

开启对位校准前，设备会检查要标定的工具是否放置在挂架上，如果挂架上没有安装工具，则提示该错误信息。

## 可能的原因：

- 工具脱落
- 安装工具时没有放到挂架上
- 工具放到挂架上了，但是没有正确放置。

## 故障排除

### 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

#### 步骤1. 检查提示序号的工具是否掉落

如果掉落，重新放回对应序号的挂架泊位即可。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/rack-calibration-failed/zh/06_1a004007_h3c-01.png)

#### 步骤2. 检查工具头是否正确放置

放置到位时，泊位灯应该处于亮起状态。  
如果泊位灯处于熄灭状态，说明没有放置到位，请尝试重新安装。

> 工具与挂架吸合后比较稳固，可轻轻晃动工具检查安装是否到位。

如下图所示，左侧两个泊位灯处于熄灭状态，右侧泊位灯处于亮起状态：  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/rack-calibration-failed/zh/06_1a004007_h3c-02.png)

若确定安装到位，请检查步骤 3。

#### 步骤3. 检查磁铁

若泊位磁铁脱落或存在异物，那么工具可能无法牢牢固定在挂架上，造成该报错。

|  |  |
| --- | --- |
| 图 | 图 |
