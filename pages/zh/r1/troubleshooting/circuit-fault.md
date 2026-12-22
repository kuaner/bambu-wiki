---
path: zh/r1/troubleshooting/circuit-fault
title: "R1 电路故障排查指南"
description: ""
tags: []
created: 2026-12-18T08:47:53.180Z
updated: 2026-12-22T01:32:43.887Z
source: https://wiki.bambulab.com/zh/r1/troubleshooting/circuit-fault
---

## 介绍

当设备外部或内部供电异常时，设备将无法正常工作，因屏幕与软件均无法显示故障信息，此时需依据主板灯语来判断故障。本文将根据电源输入顺序，进行系统性排查。

## 安全提示

> - 在对激光切割机及其电子设备（包括工具头线缆）进行任何维护前，请先关闭设备电源并断开电源连接，以防屏幕误触或电路短路造成额外的设备损坏与安全隐患。维护或排查故障前，请确认相关部件已冷却。
> - 通电确认指示灯状态时，请勿直接接触裸露的电子元器件，仅需从远处观察。

## 排查流程

设备无法上电的现象，通常会有两种可能性。

1. 市电输入设备时存在异常，如电源开关故障、电源线故障、急停按钮异常等。
2. 设备内部电源输出存在异常，如某一组件短路导致相连的主板或其他主板进入保护状态，暂停工作。

## 检查外部输入

- **检查开关白灯是否亮起**

正常情况下，设备接上电源线并按下开关后，白色灯会自动亮起。

![001.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/001.png)

若此处白灯正常亮起，则进行下一步检查。  
若此处白灯无法点亮，可能会是电源线故障、保险丝烧毁或开关故障。可更换其他最大通过电流为 10A 的电源线，若故障依旧，再拔下电源线后，从开关中撬开保险丝安装座，取出保险丝。

![002.gif](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/002.gif)

测试保险丝功能是否正常，若保险丝出现故障，可更换相同规格的保险丝或更换新的电源开关。

如果您的手机支持**多点触碰**，那么屏幕类型为“电容屏”。您就可以用手指捏住保险丝的一端，使用另一端触碰手机屏幕，观察屏幕是否能够被点击。如果可以的话那么保险丝就是正常的。

![003.webp](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/003.webp)

- **检查急停按钮**

使用或运输过程中，若误触导致急停按钮被按下，那么设备也将无法通电使用。

接上电源线并按下开关，然后再按下急停按钮，并顺时针旋转。当急停旋钮向外弹出后，观察设备供电是否恢复正常。

![004.gif](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/004.gif)

若急停旋钮已弹出，但设备仍无法通电使用，则进行下一步检查。

## 检查内部输出

首先断开增高架、旋转轴组件、净化器、灭火装置与主机的连接线，开机检查，确定故障仅与主机有关。

### 电源模块

电源模块的指示灯正常状态下常亮。

![005.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/005.png)

- 若指示灯常亮，请进行后续排查。
- 若指示灯闪烁，说明电源模块的输入正常，但输出可能存在异常。断开电源线后拆下输出线缆，再开机观察指示灯是否变为常亮，若仍然闪烁，则需要更换电源模块。

> 注意妥善固定拆下的线缆，避免线缆晃动触碰其他元器件。

![006.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/006.png)

- 若指示灯熄灭，说明电源模块的输入存在异常。断开电源线后重新连接电源模块线缆，再开机观察指示灯。若指示灯依然熄灭，请联系客户支持团队。

![007.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/007.png)

### 主控板

首先参考[左壳体更换教程](../maintenance/replace-left-shell.md)，拆卸左壳体，再开机观察主控板指示灯状态。

常亮的指示灯：2、3、5、6、7、8

1s 闪烁的指示灯：1、9

5s 闪烁的指示灯：4

![008.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/008.png)

1. 若指示灯均正常，则进行后续排查。
2. 若某一模块的指示灯出现异常，请断开电源线后拔下主控板上的所有插头，仅留下主控板供电线，开机观察指示灯是否恢复正常。

   - 若指示灯依旧异常，则主板可能烧毁，请联系客户支持团队获得帮助。

   ![009.gif](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/009.gif)

   - 若指示灯恢复正常，说明拔下的某一模块存在故障，请逐个装回插头，并开机查看指示灯。若某一插头装回后，指示灯变为异常，则需要更换该模块；若异常原因为“19 号” TH 板模块或“17/18 号”转接板模块，请继续后续排查。

![010.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/010.png)

### TH 板模块

使用 H1.5 内六角螺丝刀拆卸图示两颗螺丝。

|  |  |
| --- | --- |
| 011.jpg | 012.jpg |

取下工具头前盖。

![013.webp](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/013.webp)

开机观察指示灯状态。

- 正常指示灯状态：左侧两颗 LED 常亮，为通信指示灯；右侧一颗 LED 闪烁，为工作状态指示灯。

|  |  |
| --- | --- |
| 014.png | 015.gif |

若通信指示灯存在异常，请关机后重新连接 MC-TH 线缆接头，再开机观察指示灯。若指示灯依旧异常，建议优先更换 MC-TH 板线缆。

![016.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/016.png)

若工作状态指示灯存在异常，请关机后断开 TH 板上的所有接头，仅保留 MC-TH 线缆，再开机观察工作状态指示灯。

![017.gif](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/017.gif)

若指示灯依然异常，请联系客户支持团队获得帮助；若指示灯恢复正常，则需逐个装回每个插头，并开机观察指示灯是否因某个插头装上而异常，从而确定某个模块出现故障。

|  |  |
| --- | --- |
| 018.png | 019.png |

| 标号 | 插头定义 | 标号 | 插头定义 |
| --- | --- | --- | --- |
| 1 | 光路校准传感器信号线 | 6 | TH - 接口板 |
| 2 | MC-工具头相机 | 7 | MC - TH 线缆 |
| 3 | 接口板 - TH | 8 | 火焰传感器 |
| 4 | 工具头相机 | 9 | 红色指示激光 |
| 5 | Z 轴电机 | 10 | 蓝色测距激光 |

### 冷却组件转接板

首先参考[前后盖拆装指南](../maintenance/replace-front-rear-panel-set.md)，拆卸后盖板。

![020.webp](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/020.webp)

开机观察转接板的 24V 电源指示灯是否正常常亮。

> 注意：左侧冷却风扇将会开始转动，请移除周围的异物，禁止直接接触扇叶。

![021.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/021.png)

当指示灯异常时，请关机后断开转接板上的所有插头，仅保留 MC-转接板的供电线和信号线。

开机再次检查灯语，若指示灯依旧异常，则可能是液冷风扇或水泵出现短路，导致转接板上保险丝烧毁，请联系客户支持团队获得帮助。

![022.png](https://public-cdn.bblmw.com/wiki/new/r1/troubleshooting/circuit-fault/zh/022.png)

| **标号** | **插头定义** | **标号** | **插头定义** |
| --- | --- | --- | --- |
| 1 | 转接板控制线 | 7 | 水位计 |
| 2 | 24V 电源 | 8 | 散热风扇 2 |
| 3 | 散热风扇 1 | 9 | 冷却液温度传感器 |
| 4 | 火焰传感器 3 | 10 | 散热风扇 3 |
| 5 | 流量计 | 11 | 水泵 |
| 6 | 火焰传感器 4 |  |  |
