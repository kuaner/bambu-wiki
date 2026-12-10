---
path: zh/ams3h/troubleshooting/rfid-failure
title: "AMS 3H 耗材信息识别异常指南"
description: "本文将介绍当 AMS 3H 无法识别耗材信息时的故障排查方法。"
tags: []
created: 2026-12-09T03:49:12.435Z
updated: 2026-12-09T03:55:39.713Z
source: https://wiki.bambulab.com/zh/ams3h/troubleshooting/rfid-failure
---

## 故障描述

支持放入 AMS 的拓竹官方耗材，其左右两侧都有 RFID 标签，因此放入不同槽位时都可以被读取。该类耗材在商品图右上角也附有 RFID 标识。

若 AMS 3H 无法读取耗材上的 RFID 标签，打印机屏幕将无法显示这卷耗材的官方信息，或者正确读取后，一段时间内信息丢失，需要点击重读。

![pixpin_2026-12-09_11-18-22.jpg](https://wiki.bambulab.com/ams-3h/troubleshooting/rfid-failure/pixpin_2026-12-09_11-18-22.jpg)

### 可能的原因

- 使用了非官方耗材
- 耗材没有插入上下料料嘴，或插入长度不足
- 进料识别异常
- 料盘左侧或右侧的 RFID 标签异常
- 对应槽位的 RFID 线圈插头松动、线缆断连或线圈损坏

## 所需工具

- H2.0 内六角扳手
- H1.5 内六角扳手

## 安全提示

> 重要提醒！在对 AMS 及其内部电子设备进行任何维护工作之前，请关闭 AMS 及打印机电源，并断开电源连接，以避免发生电路短路从而引起额外的电子设备损坏和安全隐患。拆装过程中请避免暴力操作，防止造成零部件或连接结构的二次损伤。断开插头前，建议拍照记录各插头的连接位置，便于后续按正确顺序恢复连接。
>
> 查看指示灯和屏幕上的耗材信息时，需要给设备上电。插拔 6-pin 线或 RFID 线圈插头之前，先关机并断开电源。

## 故障排除

### 步骤 1. 检查进料状态

仅当 AMS 3H 识别到某槽位已插入耗材时，才会对该槽位进行识别并匹配信息，当进料出现异常时，也会导致屏幕上不显示某槽位信息。

1. 确认耗材已经插入该槽位的上下料料嘴，长度至少 70 mm。

> 空闲状态下，耗材插入后会自动进行预上料，若耗材没有进行预上料动作，再检查后文指示灯状态。  
> ![](https://public-cdn.bblmw.com/wiki/new/ams3/manual/workflow-and-features/zh/011.webp)

2. 查看已经放入耗材的槽位，对应指示灯是否点亮，灯语见[AMS 3H 指示灯状态解析](../../h3c/troubleshooting/ams-led-status.md)。设备空闲且已插入耗材时，指示灯为白灯常亮。

![](https://public-cdn.bblmw.com/wiki/new/ams3/manual/workflow-and-features/zh/015.png)

- 若指示灯正常点亮，但耗材信息仍不能识别，继续步骤 2。
- 若所有槽位的指示灯都不亮，则可能是 AMS 3H 没有通电，请检查 6-pin 线是否安装，或参考[AMS 3H 通电失败故障排查](power-failure.md)进行排查。
- 若仅某几个槽位指示灯不亮，则可能是该槽位的进料识别异常，请尝试参考[AMS 3H 主板更换指南](../../ams3/maintenance/replace-mainboard.md)和[AMS 3H 接口板更换指南](../../ams3/maintenance/replace-connector-board.md)，重新安装对应槽位的入料口组件线缆插头。完成该操作后，若进料识别依旧异常，请联系客户支持团队。

> 1/3/5/7 槽位的入料口连接在主板上。  
> 2/4/6/8/9 槽位的入料口连接在接口板上。

### 步骤 2. 检查 AMS 3H 的 RFID 线圈

AMS 3H 的 RFID 线圈编号为 R1、R2、R4、R5、R6、R7、R8。

![图](https://public-cdn.bblmw.com/wiki/new/ams3/maintenance/replace-rfid-reader/zh/44_ams_3h_rfid_________ams_3h_rfid_reader_replacement_guide_deaff2441e.jpg)

其中:R1/R5/R7 线缆插头位于 AMS 主板；R2/R4/R6/R8 线缆插头位于 AMS 接口板。

|  |  |
| --- | --- |
| 图 | 图 |

将识别正常的耗材插入出现异常的槽位。

- 若原异常槽位恢复正常，则说明原耗材 RFDI 标签存在异常，请使用该卷耗材进行步骤3。
- 若某一槽位仍异常，则再尝试更换另一套识别正常的耗材。若表现依然异常，则可能是 AMS 3H 的 RFID 线圈存在故障，请参考[AMS 3H RFID 线圈更换指南](../../ams3/maintenance/replace-rfid-reader.md)重新连接对应线圈的线缆插头，完成后再次进行验证。若故障依旧，请联系客户支持团队。

### 步骤 3. 检查耗材的 RIFD 标签

取出 AMS 3H 所有槽位中的耗材，仅将识别异常的耗材装入 6 号槽

- 若 6 号槽不能识别，则说明这卷耗材的左侧 RFID 标签异常。

从 6 号槽取出这卷耗材，再放入 8 号槽。

- 若 8 号槽不能识别，则说明这卷耗材的右侧 RFID 标签异常。

![pixpin_2026-12-09_11-47-31.jpg](https://wiki.bambulab.com/ams-3h/troubleshooting/rfid-failure/pixpin_2026-12-09_11-47-31.jpg)
