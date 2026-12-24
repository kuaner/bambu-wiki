---
path: zh/p3c/manual/deep-unload-guide
title: "P3C 完整退料指南"
description: ""
tags: []
created: 2026-12-21T12:37:05.979Z
updated: 2026-12-23T06:27:31.525Z
source: https://wiki.bambulab.com/zh/p3c/manual/deep-unload-guide
---

## P3C 退料方式介绍

P3C 支持两种退料方式：**标准退料**与**完整退料**，具体介绍如下。

### 标准退料

**标准退料**即常规退料方式，操作路径：**「耗材 > 退料/批量退料」**。

![001.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/001.png)

标准退料时，机器会先用切刀切断耗材并冲刷一小段。手动回收耗材后，仍有一小段耗材留在打印头通道内。由于耗材被切刀切断，手动拉出后无需再修剪末端。

![002.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/002.png)

重新进料时，根据程序的进料指引，工具头会夹取打印头，限制送料路径，通常不会有进料失败的风险。

![003.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/003.png)

但如果想手动为所有打印头插入耗材，由于热端与打印头的连接处仍残留一小段耗材，手动插入时，新耗材无法顺利穿过热端，可能出现新旧料未对齐的情况，导致进料失败。

![004.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/004.png)

### 完整退料

**完整退料**是一种无需切刀的退料方式，操作路径：**「耗材 > ... > 完整退料 」**。

![005.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/005.png)

退料时，通过加热热端，挤出机回抽，机器会将耗材拉出。退料完成后，打印头空隙下方的耗材通道会被清空，下次进料时，可直接手动将新耗材穿过空隙插入热端，缩短进料时间。

![006.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/006.png)

## 完整退料步骤

- 在屏幕点击**「耗材 > ... > 完整退料 」**，选中需要完整退料的耗材；

|  |  |
| --- | --- |
| 007.png | 008.png |

机器将加热该热端，挤出机回抽，退出耗材，此时需手动抽出耗材。

![009.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/009.png)

- 完整退料后，耗材端头会发生变形，**请务必将变形部分剪掉**，以免导致后续进料异常。

|  |  |
| --- | --- |
| 010.png | 011.png |

## 重新进料步骤

### 方式 A：手动插入热端

将耗材插入上下料料嘴并向下推送。推送时，建议通过 AMS 侧板观察料头位置，避免料头偏移。

> 注：将耗材前端 5cm 掰直后再插入，可显著提高进入热端的成功率。

若料头直接进入热端，则继续推送耗材，**直至无法推入为止**。

若料头抵在打印头空隙下方的进料口边缘，请卸下 AMS 侧板并取出打印头，随后手动或借助工具轻拨调整，**使其顺畅进入热端内部，直至无法继续推入为止。**

> **安全提示：**
>
> - **严禁在打印机运行过程中将手伸入设备内部；**
> - **取出打印头时，请注意防烫！**

- **正确插入状态：**耗材已完全进入热端，直至无法推入，避免刀架上下运动过程中耗材跑出；

![012.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/012.png)

- **错误插入状态：**料头偏移，需手动或借助工具调整；

|  |  |
| --- | --- |
| 013.png | 014.png |

耗材成功插入热端后，屏幕将出现**“i”**标识，表示该耗材为手动插入，并可能出现弹框，提示需要正确插入；若耗材已经完全插入热端内，可忽略此提示。

> 关于**“i”**标识：如果点击进料或者发起打印走完进料流程，机器将自动判断是否进料成功；成功后，**“i”**标识会自动消失。

![015.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/015.png)

AMS 3P 内的官方耗材将自动读取信息，第三方耗材则需手动确认或编辑耗材信息。

确认耗材类型后，可直接发起打印，或点击批量进料，打印机将自动完成进料流程。

### 方式 B：使用“批量进料”功能

若不想观察并手动调整耗材的进料路径，也可使用耗材页面的**「批量进料」**功能。

在耗材信息刷新或编辑完成后，点击**「耗材 > 批量进料」**进行批量进料，并按屏幕提示操作即可。设备将自动判断是否需要等待升温，并减少不必要的耗材冲刷动作，从而缩短进料等待时间。

![016.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/016.png)

例如，待 1 号打印头成功咬合的提示音响起后，可继续将 2 号槽位耗材插入上下料料嘴，向前推送。

|  |  |
| --- | --- |
| 017.png | 018.png |

打印头完整退料后，再使用方式 B 进料时，无需等待升温到位，进料流程更快。

## 注意事项

在连接 AMS 3P 的情况下，请勿直接将设备背板的外挂耗材插入打印头。否则打印机无法识别耗材来源，会误判其来自 AMS 3P，进而影响耗材槽位的信息管理。如需使用外挂耗材，请通过**「耗材 > ... > 外挂进料」**入口，并严格按照屏幕进料提示插入耗材。

![019.png](https://public-cdn.bblmw.com/wiki/new/p3c/manual/deep-unload-guide/zh/019.png)
