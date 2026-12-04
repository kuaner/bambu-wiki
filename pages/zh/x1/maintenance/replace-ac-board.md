---
path: zh/x1/maintenance/replace-ac-board
title: "更换 X1 系列打印机 AC 板"
description: "本指南介绍更换 X1 系列打印机 AC 板的详细步骤。"
tags: ["x1", "ac 电源板"]
created: 2022-08-04T14:12:57.818Z
updated: 2026-12-03T02:41:32.235Z
source: https://wiki.bambulab.com/zh/x1/maintenance/replace-ac-board
---

## 什么是 AC 电源板

该 AC 电源板是专门为 X1 打印机的 V2 版本热床提供交流电源的电路板。

![](https://wiki.bambulab.com/x1/maintenance/replace-ac-board/414px-ac_board.png)

## 何时更换

当 AC 电源板不能为热床提供正常的加热电源，或电板上有元器件明显烧坏的现象时，有很大的可能需要更换 AC 电源板。

## 需要的工具和材料

- 一块新的 AC 电源板
- H1.5 和 H2.0 内六角扳手
- 十字螺丝刀

## 开始操作前的安全警告和机器状态

关闭电源，从电源插座上拔下电源线。

## 操作指南

### 步骤 1 - 断开电源线

关闭电源，从电源插座上拔下电源线。

![](https://wiki.bambulab.com/x1/maintenance/replace-ac-board/377px-disconnect_the_power.png)

### 步骤 2 - 拆卸螺丝

注意：这个过程涉及到很多螺丝，请将它们区分开来，并把它们放在不同的区域，以免弄混。

如图所示，取下后盖上的 10 颗螺丝和 4 颗螺丝。这是两种类型的螺丝，所以要把它们分开。

|  |  |
| --- | --- |
|  |  |

### 步骤 3 - 拆除后盖

拆下后盖，先将后盖从左侧（面向后盖）皮带张紧口的位置松开，再松开右侧（面向后盖）皮带张紧口的位置，以免卡住。

|  |  |
| --- | --- |
|  |  |

### 步骤 4 - 移除废料滑梯

拧下固定螺丝，并拆下废料滑梯。

> **请注意，有一些打印机使用2颗螺丝固定废料滑梯，而有些打印机使用了3颗螺丝固定废料滑梯，具体使用了几颗螺丝，请检查您的打印机。**

注意：早期的版本，滑梯底下有用卡扣固定的热床线缆，取下滑梯时不要用力过猛。

2 颗螺丝的情况：

|  |  |
| --- | --- |
|  |  |

3 颗螺丝的情况：

|  |  |  |
| --- | --- | --- |
|  |  |  |

### 步骤 5 -移除保护盖

拆下 6 颗螺丝，将电源模块保护盖移到一边，并断开加热床的电源线。

|  |  |
| --- | --- |
|  |  |

### 步骤 6 -断开电缆

打开接口盖，拧松 3 颗螺丝，断开 3 根电缆。

![](https://wiki.bambulab.com/x1/maintenance/replace-ac-board/mc-ac.png)

### 步骤 7 -移除 AC 电源电路板

如图所示，拆下 4 颗螺丝，然后拆下 AC 电源板。

|  |  |
| --- | --- |
|  |  |

### 步骤 8 - 安装 AC 电源电路板

> 最新的 AC 板包装中增加云母片，对折过程中可能产生掉屑，属于正常情况。  
> {.is-info}  
> 取出云母片，并将云母片对折成方盒结构，

|  |  |
| --- | --- |
| yunmu1.jpg | yunmu2.jpg |

再将新 AC 板放在云母片上。  
![yunmu3.jpg](https://wiki.bambulab.com/p1/maintenance/ac-board/yunmu3.jpg)

将 AC 电源板安装到内衬对应的位置上，用 4 颗螺丝进行固定。

![anzhuang1.jpg](https://wiki.bambulab.com/p1/maintenance/ac-board/anzhuang1.jpg)

### 步骤 9 -连接电缆

连接 AC-MC 连接电缆，以及 3 根电源线并拧紧固定螺丝，合上接口盖。

![anzhuang2.jpg](https://wiki.bambulab.com/p1/maintenance/ac-board/anzhuang2.jpg)

### 步骤 10 -连接热床电源线

检查热床电源线插头，如有问题需要先进行处理。然后插到 AC 板对应接口上，装好保护胶套。

|  |  |
| --- | --- |
|  | anzhuang2.jpg |

完成以上步骤后，盖上云母片。

![anzhuang2.jpg](https://wiki.bambulab.com/p1/maintenance/ac-board/anzhuang4.jpg)

### 步骤 11 -安装电源模块保护盖

安装电源模块保护盖，并锁紧 6 颗螺丝。

![](https://wiki.bambulab.com/x1/maintenance/replace-ac-board/318px-6_screw.png)

### 步骤 12 -安装废料滑梯

安装废料滑梯，注意两边的卡扣，锁紧 2 颗螺丝。

|  |  |
| --- | --- |
|  |  |

### 步骤 13 -安装后盖

安装后盖时，应首先穿过PTFE管支架和装好右侧的皮带张紧口位置。

|  |  |
| --- | --- |
|  |  |

### 步骤 14 -锁紧螺丝

用螺丝将后盖重新固定。注意使用的不同类型的螺丝(如下图所示的 10 颗螺丝和 4 颗螺丝)。

|  |  |
| --- | --- |
|  |  |

## 如何验证完成/成功

连接电源线并打开电源。在 LCD 屏幕上点击运行设备自检。如果自检完成后没有错误提示，则替换完成并成功。

|  |  |
| --- | --- |
|  |  |

否则，请检查所有连接，然后重试。如果问题仍然存在，请联系 Bambu Lab 服务团队寻求进一步帮助。
