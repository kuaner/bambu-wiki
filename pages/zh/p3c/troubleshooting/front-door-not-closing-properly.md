---
path: zh/p3c/troubleshooting/front-door-not-closing-properly
title: "P3C 玻璃前门异常排查指南"
description: "本文介绍 P3C 玻璃前门上下门缝不均、无法关严的排查方法。"
tags: []
created: 2026-12-16T02:11:02.738Z
updated: 2026-12-23T07:51:45.867Z
source: https://wiki.bambulab.com/zh/p3c/troubleshooting/front-door-not-closing-properly
---

## 故障现象

关闭 P3C 的玻璃前门时，门体上沿和下沿的间隙高度可能不一致。部分情况下，前门在关闭过程中会碰到上边框或下边框，出现摩擦、卡顿，甚至无法完全关严。

如果只是上下门缝不一致，但前门可以顺畅开关并完全关严，则为正常情况，无需根据本文进行排查和调整。

|  |  |
| --- | --- |
|  |  |

## 可能的原因

前门铰链与左前立柱连接处的钣金定位片可能发生变形，导致前门安装位置偏移。变形可能由运输损伤或钣金定位片本身的变形缺陷引起。

## 所需工具和材料

- H2.0 内六角扳手

## 排查步骤

### 安全提示

> **重要提醒！**
>
> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作。如果必须在高温状态下操作，请佩戴隔热手套。
>
> 拆卸铰链螺丝时，请始终托住玻璃前门，尤其是在拆下最后一颗螺丝时，防止前门跌落。

### 步骤 1. 确认干涉位置

缓慢开关前门检查门体边沿的阻碍点：

- **仅上下门缝不一致：** 若开关顺畅且前门能完全关严，则为正常情况，无需根据本文进行排查和调整。
- **前门碰到上边框或下边框：** 若前门无法关严，请确认前门边沿干涉位置出现在 **上边框** 还是 **下边框**，再继续下一步。

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/door-frame-contact-areas.png)

### 步骤 2. 拆下前门

1. 打开前门，用手托住前门，使用 H2.0 内六角扳手，拆下上下两个铰链固定螺丝，共4颗。

> **注意：**
>
> - 拆卸前门固定螺丝时，务必持续用手托住前门，直至将其取下并平稳放置。
> - 螺丝细小，拆卸后请妥善放置，以免丢失。

|  |  |
| --- | --- |
|  |  |

2. 取下玻璃前门，将其平稳放在干净的工作台上，避免玻璃接触硬物，出现划痕。

|  |  |
| --- | --- |
|  |  |

### 步骤 3. 微调钣金定位片

1. 根据下方说明判断需要微调的钣金定位片：

- 若前门上沿碰到上边框，请仅微调下方钣金定位片。
- 若前门下沿碰到下边框，请仅微调上方钣金定位片。

钣金定位片位置如下：

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/sheet-metal-locations.png)

2. 将扳手插入待调整钣金定位片的一个铰链固定螺丝孔。

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/insert-wrench-into-hole.png)

3. 按下图所示方向 **轻微向左** 发力撬动，使钣金定位片 **略微向外** 翘起。

> **注意：仅需小幅调整定位片，请勿施力过大，避免定位片变形过量。**

|  |  |
| --- | --- |
|  |  |

3. 对同一钣金定位片上的另一个固定螺丝孔重复上述操作。**只需小幅调整，不要用力过大。**

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/insert-wrench-second-hole.png)

### 步骤 4. 装回前门

1. 用手托住玻璃前门，将上下铰链对准机身上的固定孔。上下两个铰链先各装入一颗螺丝。

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/install-first-hinge-screws.png)

2. 缓慢合上前门，观察是否正常关闭。

- 若能够关严，请继续下一步。
- 若仍旧无法关严，请参考步骤2-3重新调整定位片。

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/close-front-door.webp)

3. 使用 H2.0 内六角扳手装回剩余的 2 颗螺丝。

|  |  |
| --- | --- |
|  |  |

## 功能验证

缓慢开关前门，确认门体不再碰到边框，且无需额外用力即可完全关严。

![](https://wiki.bambulab.com/p3c/troubleshooting/front-door-not-closing-properly/close-front-door.webp)

若调整后仍有干涉或无法关严，请联系技术支持，具体步骤请参考这篇 Wiki 教程：[如何创建工单及上传日志](../../x1/troubleshooting/how-to-upload-log.md) 。建议提供前门开关的视频及干涉位置的近照，以便进一步排查。
