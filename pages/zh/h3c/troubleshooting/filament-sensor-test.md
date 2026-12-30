---
path: zh/h3c/troubleshooting/filament-sensor-test
title: "拓竹H3C/P3C 打印头进料霍尔排查指南"
description: ""
tags: []
created: 2026-11-03T12:08:51.669Z
updated: 2026-12-29T12:04:04.868Z
source: https://wiki.bambulab.com/zh/h3c/troubleshooting/filament-sensor-test
---

## 进料霍尔传感器

打印头上的进料霍尔传感器用于检测耗材是否插入或退出打印头。当耗材插入打印头时，磁铁摇臂会更加靠近传感器，从而判断耗材已插入。

## 故障可能

- 磁铁摇臂被卡住，无法回弹
- 磁铁脱落
- 传感器故障

### 所需工具

- H1.5 内六角扳手
- H2.0 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 排查步骤

### 步骤一：故障确认

放置当前使用的打印头，等待降温。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-01.png)

当喷嘴温度降低到26℃左右后，拆卸左右两侧的 AMS 磁吸侧板，取下打印头。

|  |  |
| --- | --- |
| 图 | 图 |

按压打印头上的黑色压块，向前轻推料管，再向外拔出。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-04.webp)

将料管塞入侧孔备用。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-05.png)

使用一截耗材，观察插入/拔出后 AMS 页面的显示变化。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-06.png)

若插入后线条变成实线，拔出后线条变为虚线，则传感器工作正常。

|  |  |
| --- | --- |
| 图 | 图 |

若插入或者拔出耗材后，线条不发生变化，则进行后续故障排查。

### 步骤二：检查摇臂及其磁铁的状态

#### 拆卸前准备

关闭打印机电源后，拧下固定热端的3个螺丝，取下热端。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-09.png)

拧下打印头前盖的 4 颗固定螺丝，取下打印头前盖。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-10.png)

再拧下背面线缆盖的2颗固定螺丝，取下线缆盖。  
![pixpin_2026-12-21_10-10-38.jpg](https://wiki.bambulab.com/h3c/troubleshooting/filament-sensor-test/pixpin_2026-12-21_10-10-38.jpg)

拧下打印头电路板的 2 颗固定螺丝  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/troubleshooting/filament-sensor-test/zh/03_h3c___________-11.png)

小心翻折打印头电路板，避免排线破损。

![pixpin_2026-12-21_10-09-19.jpg](https://wiki.bambulab.com/h3c/troubleshooting/filament-sensor-test/pixpin_2026-12-21_10-09-19.jpg)

#### 检查磁铁

检查摇臂上的方形磁铁是否脱落；若脱落，需要[更换打印头基座](../maintenance/replace-printtool.md)。

![pixpin_2026-12-21_10-09-42.jpg](https://wiki.bambulab.com/h3c/troubleshooting/filament-sensor-test/pixpin_2026-12-21_10-09-42.jpg)

#### 测试回弹

磁铁正常时，插入并抽出一段耗材测试摇臂与磁铁的回弹情况（正常状态见下方视频）：

[hall-sensor-test.mp4](https://wiki.bambulab.com/h3c/troubleshooting/filament-sensor-test/hall-sensor-test.mp4)

若观察到明显有耗材丝或其他杂质卡住了摇臂，请拧下固定摇臂的两颗螺丝并清理内部杂质，以确保摇臂恢复正常回弹。

|  |  |
| --- | --- |
| 图 | 图 |

若无杂质但回弹卡顿/缓慢，可将2颗螺丝各拧松2圈再测；若拧松至 2 圈时恢复正常（属螺丝过紧所致），可直接在此状态下继续使用。  
![图](https://wiki.bambulab.com/h3c/troubleshooting/filament-sensor-test/pixpin_2026-12-21_10-09-56.jpg)

若拧松2颗螺丝2圈后仍然异常，可以拆下摇臂组件单体进行测试，从后侧轻轻按压摇臂，或从前侧吸引磁铁，观察摇臂组件单体是否正常回弹。

|  |  |
| --- | --- |
| 图 | 图 |

若拆卸摇臂组件后单独测试组件仍回弹异常或磁铁状态异常，请参考文末方式联系售后技术支持并说明情况，或按需[更换打印头基座](../maintenance/replace-printtool.md)
