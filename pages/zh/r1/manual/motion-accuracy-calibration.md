---
path: zh/r1/manual/motion-accuracy-calibration
title: "R1 运动精度校准"
description: "本文介绍了 R1 运动精度校准"
tags: []
created: 2026-09-22T12:52:56.699Z
updated: 2026-12-11T11:19:50.575Z
source: https://wiki.bambulab.com/zh/r1/manual/motion-accuracy-calibration
---

## 运动精度校准

打印机工具头的运动轨迹由机械传动系统精确控制，其运动精度对高精度加工过程至关重要。大多数机械运动系统运动的定位精度受到一系列运动偏差的影响，如：运动滞后、运动畸变等。

- **运动滞后**——机械运动双向传递的间隙，主要由装配间隙、磨损、部件弹性变形等引起；
- **运动畸变**——由螺杆组件非正交性、齿轮带节距均匀性引起的运动坐标系畸变。

运动精度校准的目的是为了解决打印过程中的绝对定位问题，以获得更高的加工精度。此校准为高级附加功能，专为有高精度打印要求的用户准备。通过此校准，可以明显抑制运动迟滞和运动畸变。

## 什么时候需要进行校准？

1. **打印机发生剧烈碰撞、搬运，或经过拆卸与重装后，** 可能影响畸变校准数据的准确性，**尤其是 XY 导轨的拆装或更换**，影响更为显著。
2. **调整过皮带张紧器后，** 皮带张紧状态的变化会直接影响运动系统的畸变特性，建议重新执行校准。
3. 随着使用时间增加，皮带可能松弛，从而影响精度校准数据的准确性，因此为保证校准数据的长期有效性，建议**每两周**执行一次校准。

## 所需的工具或配件

- 视觉编码板（[购买链接](https://item.jd.com/10235955321771.html?sdx=ehi-lLxFuZiE6JnKYoZVicMjsjGWDgwrsmpPsqpNYNSCPe_RLJRa73TirUDjV2WY&pcdk=vMyV-x_OtE9XjWnQl5igWIFqsv__KXBQ2Q11ixhMFYWXLnEYyu-l0jJWQ9hXT5JY.rQ4a.tlbT)）

![motion.jpg](https://wiki.bambulab.com/r1/manual/motion-accuracy-calibration/motion.jpg)

## 固件版本

01.01.01.00 及以上

## 校准步骤

1. 确保**工具头摄像头正常工作**，没有镜片脏污等 HMS 报错；
2. 在机器上**至少安装三条刀条**，位置分别为左侧第二个槽位、中部槽位和右侧倒数第三个槽位；

|  |  |
| --- | --- |
| 001.png | 002.png |

> 注意：
>
> - 如条件允许，建议从左到右**每隔一个槽位**放置一条刀条，以保证均匀支撑；  
>   ![003.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/002.png)
> - 刀条必须**完全压入槽位底部**，放置不当会导致标定板局部凸起，造成校准数据异常；  
>   ![004.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/003.png)
> - 刀条上**严禁放置任何物品**，以免影响标定板平整度。  
>   ![005.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/004.png)

3. 将视觉编码板放在刀条上；

> 注意：确保视觉编码板干净无脏污。

![encoder_compressed.jpg](https://wiki.bambulab.com/r1/manual/motion-accuracy-calibration/encoder_compressed.jpg)

4. 将编码板下方的凸起对准整机上的凹槽；

![006.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/006.png)

小心将标定板对准孔位后放置，并检查标定板是否放置稳固；

![008.webp](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/008.webp)

5. 点击屏幕，进入“设置”页面，点击“校准 < 运动精度校准”，即可进行校准。

|  |  |
| --- | --- |
| 009.png | 010.png |

## 校准动作

在校准过程中，工具头会移动至不同位置，利用摄像头扫描视觉编码板上的独特方块图案，以此识别工具头的**实际坐标**。其原理在于系统会将识别到的实际坐标与“理论坐标”进行对比，计算出位置误差。随后，通过对坐标点进行补偿计算，从而获得修正后的高精度坐标。

校准完成后，屏幕会显示校准前的运动精度，作为初始状态供您参考。需注意的是，每次校准完成后，**系统均以未校准的初始状态作为基准进行对比，而非与上一次的校准状态对比**。因此，若设备整体运行状态无明显变化，历次校准所呈现的结果会保持基本一致。

![011.png](https://public-cdn.bblmw.com/wiki/new/r1/manual/motion-accuracy-calibration/zh/011.png)

## 校准失败的可能原因

| **可能原因** | **解决方案** |
| --- | --- |
| 工具头摄像头镜片脏污或故障 | - 检查工具头摄像头镜片是否脏污 - 检查机器是否存在工具头摄像头相关报错 |
| 未放置视觉编码板、放置了错误的板子、视觉编码板未放置到位，导致机器无法正确识别到视觉编码板 | 检查是否放置了正确的视觉编码板且放置到位 |
| 视觉编码板上的某些方块团被污渍覆盖或损坏，导致工具头摄像头无法正确识别图案 | 检查视觉编码板上的方块图案是否完好无损 |
| 校准完成但结果显示“校准失败”，则表示校准后的运动精度不符合预期 | 重试，进行二次校准 |

## 运动精度校准的好处

1. 显著降低模型尺寸偏差，模型尺寸越大、几何形状越规则，精度提升效果越明显；
2. 对于需切割后拼接组装的模型，可实现更紧密的接缝和更佳的装配体验；
3. 维持机器长期稳定的加工表现，避免精度漂移；
4. 不同机器加工出的零件之间具备更高的装配匹配度；
5. 便于与螺丝、螺母、轴承等标准物理对象进行组装。
