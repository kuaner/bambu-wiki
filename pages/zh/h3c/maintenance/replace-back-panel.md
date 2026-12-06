---
path: zh/h3c/maintenance/replace-back-panel
title: "拓竹H3C 背板更换指南"
description: ""
tags: []
created: 2026-11-03T12:40:31.131Z
updated: 2026-12-05T04:18:48.461Z
source: https://wiki.bambulab.com/zh/h3c/maintenance/replace-back-panel
---

## 背板

安装在打印机背面的金属板，起到封闭作用。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/73________back_panel_replacement_guide_ede6e2ecb1.jpg)

## 何时更换

运输损坏导致背板明显变形

## 工具和材料

- H2.0 内六角扳手
- H1.5 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。  
> ![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/01__________2012_toollock_motor_replacement_guide_01457bbe50.jpg)

> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 移除背板

### 第 1 步 移除缓冲器 或 6 pin 接口板

用 H2.0 内六角扳手移除 2 颗螺丝。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_a38bfe5197.jpg)

松出金属板，露出连接器。按压插头卡扣进行解锁，断开插头连接，移除6 PIN 接口板。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_0c2b4f2f08.jpg)

### 第 2 步 移除外挂料盘底座

外挂料盘底座由 2 颗螺丝固定，根据实际安装的数量进行拆除。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/11_h3c_____screws_kit_for_h3c_feb8a62660.jpg)

### 第 3 步 移除背板

用 H2.0 内六角扳手拆下机牙螺丝 10 颗（两侧蓝色圈）与自攻螺丝 12 颗（黄色圈）。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/11_h3c_____screws_kit_for_h3c_aa857027b3.jpg)

松开背板后，斜向上提起，移除背板。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/73________back_panel_replacement_guide_ed90a59e17.jpg)

## 安装背板

### 第 1 步 安装背板

对齐背板底部与打印机底部的卡口，将背板安装到打印机背面。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/73________back_panel_replacement_guide_7939e35b0b.jpg)

> **安装背板提示：请务必检查并确保热床线缆位于左右内衬锁螺丝的位置上方，以防止线缆被锁在下方而导致热床无法正常抬升。**  
> ![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/12_z________z_motor_replacement_guide_709dd1f927.jpg)

按下图编号的顺序先锁入 7 颗螺丝，其中 1~4 是机牙螺丝，5~7 是自攻螺丝。然后将将其他圈起的位置锁上螺丝，蓝色圈锁机牙螺丝，黄色圈锁自攻螺丝。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/73________back_panel_replacement_guide_064fb547da.jpg)

### 第 2 步 安装外挂料盘底座

外挂料盘底座可以安装在两个位置，并由 2 颗螺丝固定，可根据实际需求数量和位置进行安装。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/73________back_panel_replacement_guide_24ad7dc4e6.jpg)

### 第 3 步 安装缓冲器 或 6 pin 接口板

将线缆连接到6pin 接口板的连接器上，对齐安装缺口，将金属板安装到背板上  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_ff7ee8fc55.jpg)

用 H2.0 内六角扳手，锁入 2 颗螺丝固定。  
![图](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-back-panel/zh/68_____6pin_________filament_buffer_6pin_connector_board_replacement_guide_a38bfe5197.jpg)

## 功能验证

1. 检查确认没有漏锁螺丝；
2. 背板四周没有异常浮起；
3. 连接 AMS 3H 并启动打印机，确认 AMS 3H 供电响应正常。

## 结束语

> 我们希望本指南能为您提供有用的信息，帮助您解决问题。  
> 如果本指南未解决您的问题，[请联系在线技术支持（服务时间 9:00-21:00）](https://support.bambulab.cn/liveChat/?from=5)，我们随时准备为您解答疑问并提供帮助。  
> 如果您对本篇 Wiki 有任何建议或反馈，欢迎在评论区留言，感谢您的支持与关注！
