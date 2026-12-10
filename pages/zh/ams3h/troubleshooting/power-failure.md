---
path: zh/ams3h/troubleshooting/power-failure
title: "AMS 3H 通电失败故障排查"
description: "将 AMS 3H 连接到设备上时，若 AMS 3H 指示灯、选料组件均无法工作，则可能是通电失败。"
tags: []
created: 2026-12-08T07:27:13.747Z
updated: 2026-12-09T02:30:31.334Z
source: https://wiki.bambulab.com/zh/ams3h/troubleshooting/power-failure
---

## 故障描述

AMS 3H 已用 6-pin 线接到拓竹H3C，但打印机无法识别这台 AMS 3H，屏幕上仅能够显示外挂耗材。

![pixpin_2026-12-09_09-52-07.jpg](https://wiki.bambulab.com/ams-3h/troubleshooting/power-failure/pixpin_2026-12-09_09-52-07.jpg)

### 可能的原因

- 打印机背面的 6-pin 插头松动
- 打印机的 6-pin 接口板线缆松动
- MC 板上 4 号连接器（缓冲器 / 6pin 接口板）松动
- AMS 3H 内部连接线松动
- 以上提及内容出现故障

## 所需工具

- H2.0 内六角扳手
- H1.5 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。  
> 查看是否识别、观察指示灯时，需要给对应设备上电。拆背板、插拔 MC 板插头，或打开 AMS 内部之前，先关机并断开电源。

## 故障排除

### 步骤 1. 重新插拔 6-pin 接口板线缆

关闭打印机电源，并断开电源连接。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-filament-buffer/zh/01__________2012_toollock_motor_replacement_guide_01457bbe50.jpg)

按压 6-pin 线顶部的卡扣，取下 6-pin 线缆。

![](https://public-cdn.bblmw.com/wiki/new/h3c/manual/unboxing-h3c-ams-combo/zh/082.png)

拧下 6-pin 接口板的固定螺丝。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-filament-buffer/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_a38bfe5197.jpg)

查看打印机背面 6-pin 接口板的插头是否松动。按住锁扣拔下插头，再装回，确认安装到位。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-filament-buffer/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_0c2b4f2f08.jpg)

接上 6-pin线并开机，查看打印机是否已识别 AMS 3H。

- 若已识别，则故障解决。
- 若仍无法识别，而且身边有其他 AMS（AMS 3P、AMS 2 Pro、AMS HT 或第一代 AMS），继续步骤 2。
- 若没有其他 AMS，但有其他拓竹打印机（X 系列、P 系列或 H2 系列），继续步骤 3。
- 若两种设备都没有，则建议参考步骤 2 中的 AB 两种故障可能，同时排查 AMS 3H 和 H3C，若排查无效，则联系客户支持团队。

### 步骤 2. 测试其他 AMS

1. 关闭打印机电源，并断开电源连接。
2. 卸下 AMS 3H 的 6pin 线。将另一台 AMS 的 6pin 线接到 H3C 背面的同一个 6pin 接口。

> 其他 AMS 装上 H3C 时需要使用外接 AMS 缓冲器，本次故障可连接验证，但无法使用。

![](https://public-cdn.bblmw.com/wiki/new/h3c/manual/unboxing-h3c-ams-combo/zh/082.png)

3. 接上电源并开机，查看这台 AMS 的入料口组件指示灯是否亮起。

![](https://wiki.bambulab.com/x1/troubleshooting/ams-power-failure/301px-led_flinkle_when_power_on.png)

#### 情况 A：AMS 入料口指示灯亮起

若打印机可以点亮另一台 AMS，则 AMS 3H 本身可能存在异常。

1. 关闭打印机和 AMS 的电源，并断开电源连接。
2. 参考[AMS 3H 电源插座组件及6PIN 接口板更换指南](../../ams3/maintenance/replace-power-socket.md)，检查 6-pin 接口板对应的插头是否松动或破损，若外观无损坏，则重新插紧插头。

![](https://public-cdn.bblmw.com/wiki/new/ams3/maintenance/replace-power-socket/zh/100_ams_3h________6pin_________ams_3h_power_socket_and_6pin_connector_board_replacement_guid_cfbeadbb79.jpg)

3. 再拧松 AMS 主板外壳固定螺丝，重新连接 #17 号线缆。

|  |  |
| --- | --- |
|  |  |

4. 接回 6-pin 线缆，开机后查看打印机是否识别到 AMS 3H。若仍无法识别，请联系客户支持团队。

![](https://public-cdn.bblmw.com/wiki/new/h3c/manual/unboxing-h3c-ams-combo/zh/081.png)

#### 情况 B：入料口指示灯没有亮起

若另一台 AMS 也没有被点亮，则说明打印机这一侧存在异常。

1. 关闭打印机电源，并断开电源连接。
2. 按[拓竹H3C MC 板更换指南](../../h3c/maintenance/replace-mc-board.md)拆除背板并露出 MC 板。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-mc-board/zh/18_mc_______mc_board_replacement_guide_eab5b83710.jpg)

3. 找到 MC 板上的 4 号连接器（缓冲器 / 6pin 接口板）。若插头松动或歪斜，重新插紧。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-mc-board/zh/18_mc_______mc_board_replacement_guide_813bf272b0.jpg)

4. 装回背板，并连接 6-pin 接口板线缆。

![](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_ff7ee8fc55.jpg)

5. 再开机上电，查看 AMS 3H 是否被识别。若仍无法识别，请联系客户支持团队。

### 步骤 3. 测试其他打印机

1. 关闭两台打印机的电源。
2. 将 AMS 3H 接到另一台可以正常使用的打印机（X 系列、P 系列、A2L 或 H2 系列）。
3. 开机查看 AMS 3H 槽位数字旁边的指示灯是否亮起，灯语可参考[AMS 3H 指示灯状态解析](../../h3c/troubleshooting/ams-led-status.md)。

> 该步骤仅查看灯语是否亮起，AMS 3H 的功能不支持其他型号打印机。

#### 情况 A：指示灯亮起

AMS 3H 能在另一台打印机上点亮，原来的 H3C 可能异常。请按[步骤 2 的情况 B](https://wiki.bambulab.com/zh/ams3h/troubleshooting/power-failure#replace-nozzle-step-1) 继续排查。

#### 情况 B：指示灯不亮

AMS 3H 在另一台打印机上也不亮，AMS 3H 本身可能异常。按[步骤 2 的情况 A](https://wiki.bambulab.com/zh/ams3h/troubleshooting/power-failure#replace-nozzle-step-2) 继续排查。
