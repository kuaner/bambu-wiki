---
path: zh/p3c/manual/batch-load-unload-filament-guide
title: "P3C 批量进退料指南"
description: "本文介绍 P3C 的批量快捷进料方式及退料方式。"
tags: []
created: 2026-12-04T09:37:24.343Z
updated: 2026-12-04T10:05:47.178Z
source: https://wiki.bambulab.com/zh/p3c/manual/batch-load-unload-filament-guide
---

AMS 3P 需要手动进退料，但可以一键全选耗材以实现批量进退料。进料时，可预先将耗材送到指定位置以缩短等待时间。退料时，可待批量切断耗材后集中收回所有耗材。

> 请升级至固件 01.01.00.00 或更高版本，以获得更流畅的进料体验。  
> ![P3C 批量进退料指南](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/p3c-batch-load-and-unload-filament-guide-01.png)

## 批量进料步骤

### 读取耗材信息

1. 将所有需要使用的料盘放进 AMS 3P 槽位。

   ![读取耗材信息](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/read-filament-information-01.png)
2. 在打印机屏幕进入①耗材页，点击②左下角刷新按钮，读取所有耗材信息。

   ![读取耗材信息](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/read-filament-information-02.png)

> AMS 3P 支持不插入耗材读取耗材信息。  
> 打印机仅支持读取官方耗材信息。如使用第三方耗材，需手动编辑耗材信息。

### 发起进料程序

点击 ②批量进料->③全选->④进料，启动进料流程。

|  |  |
| --- | --- |
| 发起进料程序 | 发起进料程序 |

### 手动送料

> 送料前如发现耗材末端弯曲或磨损严重，请剪去这一截后再送入耗材，以免挤出轮咬合失败。  
> ![手动送料](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/feed-filament-manually-01.png)

1. 在打印机加热并切换 1 号打印头期间，将 1 号槽位耗材插入上下料料嘴，向前推送至打印头进料口上方。

|  |  |
| --- | --- |
| 手动送料 | 手动送料 |

> 送料至打印头上方即可，请勿直接将耗材送入打印头。  
> ![手动送料](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/feed-filament-manually-04.png)

2. 待屏幕提示手动送料时，仅需向前推送一小段，直至无法继续推进为止。

   ![手动送料](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/feed-filament-manually-05.png)
3. 待 1 号打印头成功咬合的提示音响起后，继续将 2 号槽位耗材插入上下料料嘴，向前推送至打印头上方。

> 提前将 2 号槽位耗材送至打印头上方相当于并行执行手动进料流程，可有效缩短整体进料时间。

|  |  |
| --- | --- |
| 手动送料 | 手动送料 |

4. 待屏幕提示手动送料时，仅需向前推送一小段，直至无法继续推进为止。

   ![手动送料](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/feed-filament-manually-08.png)
5. 按此方法继续完成剩余耗材进料。

   ![手动送料](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/feed-filament-manually-09.png)

### 确认进料状态

正常送入耗材后，耗材从打印头顶部向下进入热端，此时打印机响起提示音。可在工具头上从挤出轮视窗观察到耗材，并能观察到喷嘴处耗材顺畅挤出。

|  |  |
| --- | --- |
| 确认进料状态 | 确认进料状态 |

若屏幕出现下图弹窗，说明在发起进料流程前，已将耗材送入打印头。此时工具头尚未夹取打印头，进料路径不够准确，后续可能无法被挤出轮咬合。

![确认进料状态](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/confirm-loading-status-03.png)

请先回转料盘，将耗材从打印头中拉出，再从屏幕发起进料流程。

|  |  |
| --- | --- |
| 确认进料状态 | 确认进料状态 |

## 批量退料步骤

1. 如需一次性退出多个耗材，可在屏幕点击②退料→③全选→④退料。

|  |  |
| --- | --- |
| 批量退料步骤 | 批量退料步骤 |

2. 待切断所有耗材后，屏幕将提示收回所有耗材。此时可依次旋转料盘收回所有耗材，并将耗材末端收纳在料盘上的固定孔位中。

   ![批量退料步骤](https://wiki.bambulab.com/p3c/manual/batch-load-unload-filament-guide/zhs/batch-unload-filament-03.png)

## 01.01.00.00 固件版本批量进退料流程详解

### 批量进料流程

| 步骤 | 机器动作 | 技巧 | 备注 |
| --- | --- | --- | --- |
| 加热并取用打印头 | - 将第一个打印头加热至目标进料温度。 - 工具头移动到挂架，取用该打印头，并提示送入耗材。 - 同时并行预热后续待进料的打印头。 | 1. 趁前一个打印头冲刷耗材期间，提前送入下一卷耗材至打印头上方，总进料时长可缩短 1 分钟。未提前插入且送料较慢时，耗时会更长。 批量进料流程 2. 等待工具头夹持打印头后再提示插入最后一小段耗材，快速完成进料。 批量进料流程   在未被夹取束缚进料路径的情况下， 提前送料有概率出现新旧料未对齐的可能，从而导致进料失败。 批量进料流程 | 为什么打印机屏幕提示后才能将耗材送入打印头？  - 此时工具头移动至挂架处，该位置料管最顺直、进料阻力小，体验更好。 - 此时工具头夹取打印头，可有效约束进料路径，确保耗材顺利进入打印头热端内部。 |
| 冲刷旧耗材 | - 确认耗材已推送至挤出机。 - 工具头返回吐料组件上方，冲刷旧耗材。 - 其余槽位重复以上流程：打印头已提前预热，工具头到挂架取用下一个打印头，提示送入耗材后，再返回吐料组件上方冲刷。 |  | 1. 全新打印头，或打印头内耗材与待进料耗材的流量参数相差较大时，冲刷量更多，耗时更长。这部分耗时会在后续版本中优化。 2. 使用 0.2 mm 热端，或进料耗材为 TPU 时，挤出流量较低，耗时也会更长。 |

### 批量退料流程

| 步骤 | 机器动作 | 备注 |
| --- | --- | --- |
| 加热打印头（热端）并取用该打印头 | - 取用第一个待退料的打印头。 - 将其加热至目标进料温度。 - 切断耗材并冲刷一小段。 - 将打印头送回挂架。 - 继续取用下一个待退料的打印头。该打印头已提前预热，无需等待加热。 - 提示用户拉出本次退料所选的全部耗材耗材。 | 批量退料流程  1. 打印头切刀 2. 冲刷掉的耗材段 |

## 结束语

> 我们希望本指南能为您提供有用的信息，帮助您解决问题。  
> 如果本指南未解决您的问题，[请联系在线技术支持（服务时间 9:00-21:00）](https://support.bambulab.cn/liveChat/?from=5)，我们随时准备为您解答疑问并提供帮助。  
> 如果您对本篇 Wiki 有任何建议或反馈，欢迎在评论区留言，感谢您的支持与关注！
