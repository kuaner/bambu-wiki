---
path: zh/software/bambu-studio/conformal-infill
title: "贴形填充与周期性修改器"
description: "本文档介绍贴形填充与周期性修改器的功能及参数设置，并以鞋子模型为例，说明如何结合这两个功能调整鞋面的柔软度与透气性。"
tags: []
created: 2026-11-19T03:55:43.417Z
updated: 2026-12-03T12:40:40.320Z
source: https://wiki.bambulab.com/zh/software/bambu-studio/conformal-infill
---

## 贴形填充

贴形填充用来让稀疏填充跟着每层轮廓走，而不是打成一整片平行直线。鞋面一类外形上，线条从中心极点向外呈径向；圆心附近改走普通直线，避免射线挤在一起。**顶底壳、内部实心、桥接仍用原来的图案，不会被贴形。**

该功能位于 `强度 → 稀疏填充`，适用于工艺、物体、零件、修改器，只对当前区域的稀疏填充生效。

![switch_for_conformal_infill.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/switch_for_conformal_infill.png)

**贴形填充开启的条件**：

- 稀疏填充密度不为 0；
- 稀疏[填充图案](fill-patterns.md)为直线、直线排列、Zig Zag、Cross Zag，或 Locked Zag 的表皮区域;
- 开启贴形填充开关。

|  |  |  |
| --- | --- | --- |
| Torus model   **圆环模型** | Torus default Zig Zag   **默认 Zig Zag 填充** | Torus conformal Zig Zag   **贴形 Zig Zag 填充** |

### 层间错开

控制相邻层射线如何错开。错开层数由下面的正向 / 反向层数控制。

![Layer stagger alternate](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/layer-stagger-alternate.png)

- **关闭**：相邻层用同一组射线，各层走线上下对齐。
- **交替**：走线方向不变，但连线到对侧相邻线条，相邻层往相反方向折，有利于层间结合。

|  |  |
| --- | --- |
| Conformal layer stagger off   **贴形 Zig Zag** | Conformal layer stagger alternate   **贴形 Zig Zag+交替** |

### 正向层数 / 反向层数

控制锯齿连接方向的周期：先连续若干层正向，再连续若干层反向，然后重复。

![Forward and reverse layers](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/forward-reverse-layers.png)

- **正向层数**：连续多少层保持正向锯齿（从内圈往外圈连）。默认 1。填 0 则从第一层就开始反向。
- **反向层数**：连续多少层反向锯齿（从另一侧外圈起）。默认 0，表示不反向。正向 1、反向 1 就是隔层反向。

|  |  |
| --- | --- |
| Forward 1 reverse 0   **默认（正向1，反向0）** | Forward 16 reverse 16   **正向16，反向16** |

### 随形中心点

径向射线从哪一点出发。实际铺线只用当前选中的那一种。

- **逐层**：每一层单独取中心（有孔物体则为孔心，无孔物体则为包围盒中心）。截面变化大时，极点可能逐层跳动。
- **轴**：各层中心拟合成一条三维直线。适合大多数鞋面。
- **平滑曲线**：拟合成一条平滑曲线，减少中心跳层。适合斜管状、弯曲截面。

|  |  |  |
| --- | --- | --- |
| Radial center each layer   **分层** | Radial center axis   **轴** | Radial center smooth curve   **平滑曲线** |

### 径向线条数

设置围绕极点排列的径向线数量，默认为 0。

- 当径向线条数设置为 0 时，按稀疏填充密度自动计算。
- 当径向线条数设置为大于 0 时，软件会将输入值强制调整为不小于 4 的偶数。强制后，稀疏填充密度只影响圆心挖孔里的直线间距，不再决定径向条数。

|  |  |  |
| --- | --- | --- |
| Radial line count 0   **默认 0** | Radial line count 24   **径向线条数 24** | Radial line count 48   **径向线条数 48** |

### 中心区域半径

当模型是实心无孔洞时，截面极点落在截面内部。如果不加任何处理或中心区域半径设置过小，径向线会在极点处交汇，造成严重的堆料。

|  |  |
| --- | --- |
| Center region test model   **测试模型** | Center region radius 0.1 mm buildup   **圆心挖孔半径 0.1 mm** |

中心区域半径的作用是在极点周围挖一个圆：圆内走普通直线填充，圆外走径向贴形，避免圆心堆料。两区交界只在端点用短线铆住，不描圆周。默认为 0，当设置为 0 时，按锁定射线数自动算半径；当设置大于 0 时，以设置值为半径，单位是毫米。

|  |  |
| --- | --- |
| Center region radius 2 mm   **圆心挖孔半径 2 mm** | Center region radius 4 mm   **圆心挖孔半径 4 mm** |

## 修改器周期

修改器（Modifier） 是一种特殊的对象类型，用于修改模型重叠部分或指定高度范围内的参数。更多内容可以查看 Wiki：[Studio 修改器操作指南](modifier.md)

### 周期性修改器

周期性修改器可以使修改器按层周期生效，即连续套用若干层后，再连续跳过若干层，如此循环。若设置了跳过层数，跳过的层将当作这个修改器不存在，跳过的层父区域将按原来的参数切片。

> 注意：**该功能只对修改器有效**。工艺、物体、普通零件上都没有这个开关。修改器覆盖到的体积才会按周期套用该修改器上的设置。

![switch_for_periodic_modifier.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/switch_for_periodic_modifier.png)

修改器需要作用于模型上，修改器的创建方式有以下几种方式：

- 右键需要创建修改器的模型，选择`添加修改器`。支持导入 Stl 模型为修改器。
- 在`工艺 - 对象`面板，右键需要创建修改器的对象，选择`添加修改器`。同样支持导入 Stl 模型为修改器。
- 在`工艺 - 对象`面板，右键希望作为修改器的零件，选择`更改类型 - 修改器`。

### 连续跳过/连续套用

开启周期性修改器后，可以设置跳过层数及套用层数：

- **连续跳过** ： 连续多少层忽略这颗修改器。默认 1。填 0 表示不跳过，即每层都生效。
- **连续套用** ： 连续多少层套用这颗修改器的全部设置。默认 1，至少为 1。

周期从第 0 层起算：先连续生效，再连续跳过，然后重复。例如当设置为：生效 1；跳过 1 时，则以 2 为周期，隔一层套用一次；当设置为生效 1；跳过 2 时，则以 3 为周期，每三层套用一次。

下面案例中，原模型墙层数为 0 并采用 Zig Zag 贴形填充。修改器墙层数设置为 2 并开启周期性修改器后，设置连续跳过和连续套用层数为 1 和 5 时效果如下。

|  |  |  |
| --- | --- | --- |
| Periodic wall none   **Zig Zag 贴形填充；墙层数 0** | Periodic wall apply 1 skip 1   **连续跳过 = 1； 连续套用 = 1** | Periodic wall apply 5 skip 5   **连续跳过= 5； 连续套用 = 5** |

### 忽略填充设置

打开后，这个修改器不覆盖内部填充（图案、密度、贴形填充等沿用父区域），墙圈数、隔层起效果等其它覆盖仍然生效。

适合「**只要隔层加墙、不要改的填充**」的墙修改器。若不开这项，修改器上的填充参数会盖掉原模型对应区域的填充。

> 注意：**该功能只对修改器有效**。工艺、物体、普通零件上都没有这个开关。

下面案例中，模型开启周期性修改器，隔 5 层加 5 层（连续跳过= 5； 连续套用 = 5），隔层修改器填充为螺旋体，未勾选或勾选该设置对比：

|  |  |
| --- | --- |
| Ignore infill settings unchecked   **未勾选“忽略填充设置”** | Ignore infill settings checked   **勾选“忽略填充设置”** |

## 应用于鞋类模型

下面我们以鞋子为例子，利用贴形填充和周期性修改器调整鞋面的柔软度与透气性，鞋子底板保留普通填充。在该案例中，我们使用了两个修改器：鞋面修改器及外墙修改器。

| 对象／修改器 | 作用 |
| --- | --- |
| 原始 STL | 提供鞋子的基础几何形状，修改器没有覆盖的区域，参数保持不变 |
| 鞋面修改器 | 划定鞋面区域，持续控制该区域的贴形填充 |
| 外墙修改器 | 在指定表面区域按周期调整墙圈数，形成间隔墙线或规律纹理 |

### 1. 添加修改器

右键需要创建修改器的模型，选择`添加修改器`。导入鞋面 Stl 模型为鞋面修改器，将修改器覆盖鞋面区域。

![import_modifier.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/import_modifier.png)

`Ctrl C + Ctrl V`，复制鞋子主体零件，并更改其类型为修改器，该修改器作为外墙修改器，用以实现隔层加墙。调整顺序，将其放置于鞋面修改器之后。

![order_modifier.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/order_modifier.png)

### 2. 设置鞋面修改器参数

在`工艺 - 强度` 中，`墙层数` & `顶部壳体层数` & `底部壳体层数` 均设置为 `0` 。

设置**填充图案**为 `Cross Zag` 或 `Zig Zag`，并勾选贴形填充。在 `层间错开` 中选择 `交替` ，并设置 `随形中心点` 为 `平滑曲线`。参考设置如下：

![modifier1.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/modifier1.png)

> **提示**：鞋面随形中心点一般选轴线。截面明显弯曲、倾斜时，建议选择平滑曲线。

### 3. 设置外墙修改器参数

选择 `工艺 - 对象 - 其他`，打开周期性修改器。设置 `连续跳过 & 连续套用` 并勾选忽略填充设置。

![modifier1.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/modifier4.png)

参数设置后，点击 `切片单盘` 即可发起切片，下面是使用修改器及未使用修改器的切片结果对比：

|  |  |
| --- | --- |
| Periodic wall none   **未使用修改器** | Periodic wall apply 1 skip 1   **使用修改器** |

> 若修改器没有起效，可能是修改器强层数未正确启用。将墙层数修改为 3 后，重新设置为希望设置的墙层数即可。（墙层数参数出现橘色锁图标，说明该参数生效）  
> ![modifier1.png](https://wiki.bambulab.com/software/bambu-studio/conformal-infill/modifier5.png)
