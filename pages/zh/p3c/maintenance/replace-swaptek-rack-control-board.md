---
path: zh/p3c/maintenance/replace-swaptek-rack-control-board
title: "P3C 闪切挂架控制板更换指南"
description: "本文主要介绍更换 P3C 闪切挂架控制板的具体操作方式。"
tags: []
created: 2026-11-24T14:06:52.717Z
updated: 2026-12-04T08:36:46.509Z
source: https://wiki.bambulab.com/zh/p3c/maintenance/replace-swaptek-rack-control-board
---

## 闪切挂架控制板

简述：闪切挂架控制板是打印机闪切挂架的核心控制电路板。

![001.jpg](https://public-cdn.bblmw.com/wiki/new/p3c/maintenance/replace-swaptek-rack-control-board/zh/001.jpg)

> **闪切挂架控制板连接器说明如下：**
>
> ![002.png](https://public-cdn.bblmw.com/wiki/new/p3c/maintenance/replace-swaptek-rack-control-board/zh/002.png)
>
> | **序号** | **连接对象** | **序号** | **连接对象** | **序号** | **连接对象** |
> | --- | --- | --- | --- | --- | --- |
> | 1 | 挂架升降电机 | 4 | 挂架防撞检测传感器 | 7 | MC 板 |
> | 2 | 热端挂架校准传感器 | 5 | 前门检测传感器 | 8 | 空 |
> | 3 | 腔温 NTC | 6 | LED 灯-右 | 9 | 空 |

## 何时更换

1. 闪切挂架控制板出现明显的物理损坏，如连接器损坏、元器件脱落或烧坏；
2. 经 Bambu Lab 技术支持分析需更换闪切挂架控制板。

## 所需工具和材料

- H2.0 内六角扳手
- H1.5 内六角扳手
- 闪切挂架控制板

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 拆装提示

> 更换闪切挂架、闪切挂架框架或闪切挂架控制板后，需运行下方特定的 G-code 文件重置挂架位置传感器标定参数！  
> [sensor\_hall\_cali.gcode](https://wiki.bambulab.com/h3c/hmscode/0300_e200_0001_0002/sensor_hall_cali.gcode)

## 移除闪切挂架控制板

### 步骤 1. 移除维修盖板

您可以参考WiKi：[维修盖板更换指南](replace-service-panel.md)，使用 H2.0 内六角扳手移除右侧板上维修盖板 4 颗螺丝后将其取下，露出闪切挂架控制板；

|  |  |
| --- | --- |
| 003.png | 004.png |

### 步骤 2. 移除闪切挂架控制板

按压线缆端子解锁卡扣，将线缆逐一断开连接；

|  |  |
| --- | --- |
| 005.jpg | 006.jpg |

使用 H1.5 内六角扳手移除闪切挂架控制板 4 颗螺丝，取下闪切挂架控制板；

|  |  |
| --- | --- |
| 007.jpg | 008.jpg |

## 安装闪切挂架控制板

### 步骤 1. 安装闪切挂架控制板

对齐打印机上的定位柱，安装闪切挂架控制板，随后使用 H1.5 内六角扳手锁入 4 颗螺丝固定；

|  |  |
| --- | --- |
| 009.jpg | 010.jpg |

将线缆接头逐一连接到控制板对应连接器中；

![011.jpg](https://public-cdn.bblmw.com/wiki/new/p3c/maintenance/replace-swaptek-rack-control-board/zh/011.jpg)

> **闪切挂架控制板连接器说明如下：**
>
> ![002.png](https://public-cdn.bblmw.com/wiki/new/p3c/maintenance/replace-swaptek-rack-control-board/zh/002.png)
>
> | **序号** | **连接对象** | **序号** | **连接对象** | **序号** | **连接对象** |
> | --- | --- | --- | --- | --- | --- |
> | 1 | 挂架升降电机 | 4 | 挂架防撞检测传感器 | 7 | MC 板 |
> | 2 | 热端挂架校准传感器 | 5 | 前门检测传感器 | 8 | 空 |
> | 3 | 腔温 NTC | 6 | LED 灯-右 | 9 | 空 |

### 步骤 2. 安装维修盖板

安装维修盖板，并使用 H2.0 内六角扳手锁入 4 颗螺丝固定。

|  |  |
| --- | --- |
| 013.png | 014.png |

### 步骤 3. 运行 G-code 文件

启动打印机，下载并运行下方特定的 G-code 文件重置挂架位置传感器标定参数。  
[sensor\_hall\_cali.gcode](https://wiki.bambulab.com/h3c/hmscode/0300_e200_0001_0002/sensor_hall_cali.gcode)

## 功能验证

打印机自检过程没有弹出关联报错。

## 所涉及到的螺丝（非必要）

更多关于螺丝相关内容介绍可参考 [Bambu Lab 常见螺钉](../../knowledge-sharing/common-screws.md)。

## 结束语

> 我们希望本指南能为您提供有用的信息，帮助您解决问题。  
> 如果本指南未解决您的问题，[请联系在线技术支持（服务时间 9:00-21:00）](https://support.bambulab.cn/liveChat/?from=5)，我们随时准备为您解答疑问并提供帮助。  
> 如果您对本篇 Wiki 有任何建议或反馈，欢迎在评论区留言，感谢您的支持与关注！
