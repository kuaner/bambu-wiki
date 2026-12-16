---
path: zh/h2/maintenance/replace-ac-board-for
title: "更换 H2 系列 AC 板/AC 板理线盖"
description: "本文介绍了如何更换 H2 系列 AC 板/AC 板理线盖"
tags: []
created: 2025-03-25T01:57:19.202Z
updated: 2026-12-15T02:12:21.328Z
source: https://wiki.bambulab.com/zh/h2/maintenance/replace-ac-board-for
---

## AC 板/AC 板理线盖

AC 板是安装在打印机左内衬中，用于给热床和腔温加热模块提供电源的电路板。AC 板理线盖安装在 AC 板上方。

**AC 板盖**

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-13.png)

**AC 板**

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-12.png)

**如果您仅需更换 AC 板理线盖，则无需参考后续更换 AC 板的步骤。**

**AC 板的备件包含如下：**

1. AC 板 \* 1
2. BT2x5 螺丝 - 用于固定 AC 板 \* 2

**AC 板理线盖的备件包含如下：**

1. AC 板理线盖 \* 1
2. BT3x8 螺丝 - 用于固定 AC 板理线盖 \* 1

> **注意**：不同批次单品细节可能略有不同，不影响其功能及使用。新版本 AC 板删除下图位置元器件。  
> ![](https://wiki.bambulab.com/h2/maintenance/replace-ac-board/upgrade_ac_board.png)

## 视频指南

## 何时更换

- AC 板上有明显的烧毁或损坏；
- 热床或腔温加热模块无法正常加热时可能需要更换 AC 板；
- AC 板理线盖损坏

## 所需的工具和材料

1. 新的 AC 板/AC 板理线盖（请根据实际情况进行更换）
2. H2.0 内六角扳手
3. H1.5 内六角扳手
4. 十字螺丝刀
5. 镊子

**更换 H2D AC 板/AC 板理线盖所涉及的螺丝规格及数量（建议妥善保管拆下的螺丝，避免丢失）：**

| **螺丝规格** | **螺丝图片** | **用途** | **位置示意图** |  | **螺丝数量** |
| --- | --- | --- | --- | --- | --- |
| BT3x8 |  | 用于固定背板 |  |  | 12 |
|  |  | 用于固定废料滑梯 |  |  | 1 |
|  |  | 用于固定 AC 板理线盖 |  |  | 1 |
| ST3x8 |  | 用于固定背板 |  |  | 11 |
| ST3x12 |  | 用于固定料盘支架底座 |  |  | 2 |
| BT2x5 |  | 用于固定 AC 板（如无需更换 AC 板则不涉及该螺丝的拆装） |  |  | 2 |

## 安全提示

> **重要提醒 ！**
>
> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。
>
> 如果您对本指南有任何疑问，请点击此处联系在线技术支持 （服务时间 9:00-21:00），我们将及时回复并为您提供所需的帮助。

## 移除 AC 板/AC 板理线盖

### 步骤 1：移除背板

您可以参考这篇 Wiki 来移除 H2D 的背板：

[更换 H2D 背板](replace-rear-panel.md)

### 步骤 2：移除废料滑梯

使用 H2.0 内六角扳手移除 1 颗固定螺丝（BT3x8），然后向下拉动废料滑梯，直到可以看见废料滑梯的两个卡扣，然后向外取出废料滑梯。

> 废料滑梯除了通过顶部的螺丝固定外，底部也有两个卡扣扣在内衬上来进行固定。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-10.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-6.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-14.png)

### 步骤 3：移除 AC 板理线盖

1. 从 MC 板依次断开下图所示的 4 根线缆，并将线缆从 AC 板理线盖的线扣上取下，以便于后续移除 AC 板理线盖；

**断开线缆连接**  
![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-1.png)

**从线扣中移除**  
![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-5.png)

**移除后**  
![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-3.png)

22号插头有长线和短线两种版本。长线版本将多余线整理在AC理线盖的线扣中，短线版本则不整理。短线版本拆卸AC理线盖时无需拔插头；长线版本需拔掉插头并抽出线缆。

2. 使用 H2.0 内六角扳手移除一颗固定螺丝（BT3x8），然后拿住 AC 板理线盖，用拇指将 AC 板理线盖稍微往里按，同时向外拔出，以解锁两个卡扣；然后斜着将 AC 板理线盖取出。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-28.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-29.png)

> 注：在移除 AC 板理线盖的过程中要注意避让顶部的线缆和 MC 板散热片。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-26.png)

### 步骤 4：移除 AC 板

1. 使用镊子将腔温加热模块供电线的保护套拉出一点，然后用手将保护套移除，并用镊子按下接头上的卡扣，将线缆与 AC 板断开连接；

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-25.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-27.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-24.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-23.png)

2. 当加热模块供电线移除后，可以直接使用镊子顶住热床供电线接头上的卡扣，将供电线移除。依次将三根热床供电线（蓝色，棕色，红色）移除；

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-22.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-21.png)

> **ℹ️ 提示**：热床、腔温加热组件的**插簧绝缘保护套**（位于 AC 板上），已由原来的透明/蓝色变更为白色，部分保护套的安装方式有所变化。如您的机器使用白色保护套，请参考 [插簧绝缘保护套变更说明](../../filament-acc/acc/terminal-insulating-sleeve-change.md)。  
> ![note-type.png](https://wiki.bambulab.com/filament-acc/acc/terminal-insulating-sleeve-change/note-type.png)

3. 向上扣开电源线的保护盖，然后使用十字螺丝刀拧松拧松螺丝，将三根电源线向下抽出。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-19.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-20.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-17.png)

4. 使用 H1.5 内六角扳手移除两颗 AC 板固定螺丝（BT2x5），并从 AC 板上将 MC-AC 连接线断开，将 AC 板从打印机中取下。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-18.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-16.png)

## 安装 AC 板/AC 板理线盖

### 步骤 1：安装 AC 板

1. 将 MC-AC 线缆与新的 AC 板连接，然后先将 AC 板斜着插入左内衬中，AC 板内侧卡在内衬的两个卡扣下面，然后上下移动 AC 板，对准螺丝孔位后使用 H1.5 内六角扳手拧紧两颗固定螺丝（BT2x5）；

> 拧紧螺丝后请检查 AC 板是否会晃动。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-15.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-43.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-41.png)

2. 将电源线插入螺丝下方，使用十字螺丝刀将电源线拧紧。依次将 AC 板底部的三根电源线接入，并将螺丝拧紧。从左往右电源线的颜色依次为：棕色、蓝色、黄色。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-40.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-44.png)

3. 将热床电源线有卡扣的一侧朝外，依次将三根电源线（棕色、蓝色、红色）与 AC 板连接；

> 请参考下图连接，左上为棕色、右上为蓝色、下方为红色。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-39.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-36.png)

4. 将腔温加热模块电源线有卡扣的一侧朝上，依次将两根电源线（蓝色 - 上、红色 - 下）与 AC 板连接，然后将保护套套在接头上。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-38.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-35.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-37.png)

### 步骤 2：安装 AC 板理线盖

1. 将 AC 板理线盖斜着插入，以便于避开 MC 板散热片，然后将 AC 板理线盖向上推，确保线缆没有被 AC 板理线盖压住：

- 辅助部件冷却风扇连接线和左侧板霍尔连接线在 AC 板理线盖的右侧；
- 热床线缆连接线和状态灯连接线从 AC 板理线盖的底部穿出；
- MC-AC 线缆从 AC 板理线盖的左侧小孔穿出。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-33.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-32.png)

2. 先将 AC 板理线盖内侧的卡扣对准内衬上的卡扣，将 AC 板理线盖上的卡扣卡在内衬卡扣下方，然后将 AC 板理线盖外侧的两个卡扣与内衬上的小孔对准，并将卡扣扣入左内衬中，使用 H2.0 内六角扳手拧紧一颗固定螺丝（BT3x8）；

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-31.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-42.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-34.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-30.png)

3. 先将下图所示的 4 根线缆依次接回 MC 板，并将线缆扣入 AC 板理线盖的线扣中。

> 请参考下图将线缆依次扣入对应的卡扣中。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-54.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-58.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-55.png)

### 步骤 3：安装废料滑梯

1. 先将废料滑梯底部的两个卡扣对准内衬上的两个孔位；

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-52.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-59.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-56.png)

2. 然后将废料滑梯往上扣，确保底部的卡扣扣入内衬中，用手托住废料滑梯的顶部，将废料滑梯的顶部的螺丝孔位对齐，最后使用 H2.0 内六角扳手拧紧一颗固定螺丝，并将黄绿和红白两根线缆扣在废料滑梯顶部的线扣后。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-57.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-51.png)

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-49.png)

注：在安装废料滑梯的时候，需要注意将废料滑梯的两侧扣在内衬的外侧，如果扣在内侧可能无法正常安装。

![](https://wiki.bambulab.com/ams-2-pro/maintenance/replace-ac-board-for/image-53.png)

### 步骤 4：安装背板

您可以参考这篇 Wiki 来安装 H2D 的背板：

[更换 H2D 背板](replace-rear-panel.md)

## 如何验证成功

接通电源，打开打印机，运行自检。
