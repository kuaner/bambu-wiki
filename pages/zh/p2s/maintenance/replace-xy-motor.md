---
path: zh/p2s/maintenance/replace-xy-motor
title: "更换 P2S/X2D  XY 电机"
description: ""
tags: []
created: 2025-10-14T13:14:02.903Z
updated: 2026-12-30T08:58:30.630Z
source: https://wiki.bambulab.com/zh/p2s/maintenance/replace-xy-motor
---

## XY 电机

XY 电机是安装在打印机背部，用于驱动工具头完成 XY 方向移动的步进电机。左右各一个，为了方便区分，根据位置分别称为 A 电机、B 电机。  
![38-ab-motor.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/38-ab-motor.png)

## 何时更换

- 电机烧坏
- 售后人员通过 log 分析，确认是 XY 电机故障。

> 更换 XY 电机后，需要重新对 XY 皮带进行张紧，具体的操作请查阅 [P2S 皮带张紧](belt-tension.md) / [X2D 同步带张紧](../../x2d/maintenance/belt-tension.md)。

## 需要的工具和材料

- H2.0 内六角扳手
- H1.5 内六角扳手
- 镊子
- 新的 XY 电机  
  ![fac173.jpg](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/p2s-sku-pics/fam020.jpg)

## 安全提示

> **重要提醒 ！**
>
> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 更换 A 电机

### 移除 A 电机

#### 步骤 1. 移除背板

请根据机型，参考对应指南移除打印机背板：

- [P2S](replace-rear-panel.md)
- [X2D](../../x2d/maintenance/replace-rear-panel.md)

|  |  |
| --- | --- |
|  |  |
| P2S | X2D |

#### 步骤 2. 移除废料滑梯

使用 H1.5 内六角扳手移除 4 颗废料滑梯固定螺丝，取下废料滑梯。

![excess_purge_026.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-mc-and-ac-boards/excess_purge_026.png)

#### 步骤 3. 松出 A 电机连接线

1. 从 MC 板上断开 A 电机连接线，再从右向左依次将线缆从线扣和胶带中松出。

|  |  |
| --- | --- |
|  |  |

2. 解开线缆上的胶布，将 A 电机连接线与其他线缆分离。

![03_003.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/03_003.png)

#### 步骤 4. 松出 XY 皮带张紧器

1. 移除 A 电机一侧 XY 皮带张紧器：先使用 H2.0 内六角扳手移除 2 颗**张紧器固定螺丝**（1#、2#，BT3×6），再移除 2 颗**张紧器支架固定螺丝**（3#、4#，BT3×8）。

> **⚠️ 注意**：移除 3# 4# 螺丝时，请用手按住张紧器支架，避免支架直接弹出。

|  |  |
| --- | --- |
|  |  |

2. 按住**张紧器支架**，缓慢松开后连同弹簧一起取下。再将**张紧器**移出，挂在皮带上。

|  |  |
| --- | --- |
|  |  |

#### 步骤 5. 移除 A 电机

1. 使用 H2.0 内六角扳手移除 A 电机的 4 颗固定螺丝。其中 2 颗螺丝（1#、2#）需使用较长的扳手**从上方穿破泡棉，再向下伸至螺丝位置**。

> **ℹ️ 提示**：移除最后一颗螺丝时，请**用手扶住电机**，避免电机掉落。

![09_009.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/09_009.png)

2. 将皮带从电机主动轮上取下，再将电机连接线从小孔中抽出，取下 A 电机。

|  |  |
| --- | --- |
|  |  |

### 安装 A 电机

#### 步骤 1. 安装 A 电机

1. 将 A 电机连接线穿过穿线孔，用手托住电机，将皮带套在主动轮上。

|  |  |
| --- | --- |
|  |  |

2. 使用 H2.0 内六角扳手拧紧电机的 4 颗固定螺丝。安装背面的 2 颗螺丝时，可先将扳手从上向下伸至螺丝孔位上方，再用镊子从后侧将螺丝放入孔位并拧紧。

![09_009.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/09_009.png)

![13_013.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/13_013.png)

#### 步骤 2. 安装 XY 皮带张紧器

1. 将张紧器与张紧器支架依次装回，并确认弹簧正确安装在支架上。

|  |  |
| --- | --- |
|  |  |

> **ℹ️ 提示**：张紧器支架后侧的凸起需卡入卡槽。  
> ![tensioner_bracket-install.webp](https://wiki.bambulab.com/p2s/maintenance/replace-xy-motor/tensioner_bracket-install.webp)

2. 使用 H2.0 内六角扳手安装 4 颗螺丝：

- 张紧器支架固定螺丝：拧紧时请用手扶住张紧器，避免其弹出。

![07_007.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/07_007.png)

- 张紧螺丝：先将银色防转垫按图示方向套在螺丝上，再拧入螺丝。暂时无需完全拧紧，待后续张紧皮带后再拧紧。

|  |  |
| --- | --- |
|  |  |

#### 步骤 3. 连接 A 电机线缆

1. 用胶布将 A 电机连接线与另外 2 根线缆固定在一起，再从左向右依次将线缆扣入线扣，并用胶布固定在框架上（编号 4 处）。

|  |  |
| --- | --- |
|  |  |

2. 将 A 电机连接线连接到 MC 板。

![01_001.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/01_001.png)

#### 步骤 4. 安装废料滑梯

将废料滑梯对准打印机上的螺丝孔位，使用 H1.5 内六角扳手依次拧紧 4 颗固定螺丝。

![excess_purge_026.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-mc-and-ac-boards/excess_purge_026.png)

#### 步骤 5. 安装背板

请根据机型，参考对应指南安装打印机背板：

- [P2S](replace-rear-panel.md)
- [X2D](../../x2d/maintenance/replace-rear-panel.md)

  

## 更换 B 电机

### 移除 B 电机

#### 步骤 1. 移除背板

您可以根据机型，参考对应 Wiki 来移除打印机背板：

- [P2S](replace-rear-panel.md)
- [X2D](../../x2d/maintenance/replace-rear-panel.md)

|  |  |
| --- | --- |
|  |  |
| P2S | X2D |

> ℹ️ 提示：更换 X2D 的 B 电机前，还需先**解除左侧内衬的结构胶粘接**，以便后续推开内衬、取出电机。请参考[更换 X2D 左侧板](../../x2d/maintenance/replace-left-side-panel.md) 移除腔温加热组件和左侧板，再借助内六角扳手松开图示的结构胶粘接处。  
> ![press_to_unlock.png](https://wiki.bambulab.com/x2d/maintenance/inner_lining/press_to_unlock.png)

#### 步骤 2. 移除 AP 板盖

AP 板盖会遮挡 B 电机的固定螺丝，请参考 [更换 P2S/X2D AP 板盖/LED 补光灯 - 左](replace-ap-board-cover-and-led-light-left.md)，移除 AP 板盖。

#### 步骤 3. 移除废料滑梯

使用 H1.5 内六角扳手移除 4 颗废料滑梯固定螺丝，取下废料滑梯。

![excess_purge_026.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-mc-and-ac-boards/excess_purge_026.png)

#### 步骤 4. 松出 XY 皮带张紧器

1. 移除 B 电机一侧的 XY 皮带张紧器。先使用 H2.0 内六角扳手移除两颗**张紧器固定螺丝**（1#2#，BT3x6），再移除两颗**张紧器支架固定螺丝**（3#4#，BT3x8）。在移除张紧器支架固定螺丝时，请用手按住张紧器支架，避免张紧器支架弹开。

|  |  |
| --- | --- |
|  |  |

2. 按住张紧器支架将其慢慢松开，再从从打印机上取下。

|  |  |
| --- | --- |
|  |  |

3. 最后将张紧器从框架上抽出，挂在皮带上即可。

![19_019.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/19_019.png)

#### 步骤 5. 移除 MC 板

请根据机型，参考对应指南移除 MC 板：

- [P2S](replace-mc-and-ac-boards.md)
- [X2D](../../x2d/maintenance/replace-mc-board-and-the-cooling-fan.md)

移除 MC 板时，可将 B 电机连接线从打印机内侧的线扣中取出。

![37_037.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/37_037.png)

#### 步骤 6. 移除 B 电机

1. 使用 H2.0 内六角扳手移除 3 颗内衬固定螺丝。

![20_020.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/20_020.png)

2. 移除 B 电机后侧的 2 颗固定螺丝：将较长的 H2.0 内六角扳手从上向下伸至螺丝位置，拧松螺丝后，用镊子夹住并取下。

![21_021.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/21_021.png)

|  |  |
| --- | --- |
|  |  |

3. 使用 H2.0 内六角扳手移除 B 电机前侧的 2 颗固定螺丝。移除最后一颗螺丝时，请用手托住电机，避免电机掉落。

|  |  |
| --- | --- |
|  |  |

4. 将皮带从 B 电机主动轮上取下，再将电机连接线从线槽中抽出。

|  |  |
| --- | --- |
|  |  |

5. 向下推动电机。由于电机底部受横梁阻挡，需将内衬向打印机内侧推开，再将 B 电机斜向下推出，以避开横梁。

|  |  |
| --- | --- |
|  |  |

### 安装 B 电机

#### 步骤 1：安装 B 电机

1. 将电机连接线从下往上穿过大线槽，再将线缆穿过左侧的小线槽。

![31_031.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/31_031.png)

2. 按图示方向，使电机连接线朝向右侧板。将内衬向打印机内侧推开，为电机留出空间，再将电机从下向上穿过内衬的小孔。

|  |  |
| --- | --- |
|  |  |

3. 将皮带套在电机主动轮上，用手扶住电机，使用 H2.0 内六角扳手拧紧前侧的 2 颗固定螺丝。

![34_034.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/34_034.png)

|  |  |
| --- | --- |
|  |  |

4. 拧紧后侧的 2 颗固定螺丝：将 H2.0 内六角扳手先穿过框架至螺丝孔位上方，然后依次用镊子将螺丝送至螺丝孔位处，再将螺丝拧紧。

![21_021.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/21_021.png)

|  |  |
| --- | --- |
|  |  |

5. 使用 H2.0 内六角扳手拧紧 3 颗内衬固定螺丝

![20_020.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/20_020.png)

#### 步骤 2. 安装 MC 板

请根据机型，参考对应指南安装 MC 板：

- [P2S](replace-mc-and-ac-boards.md)
- [X2D](../../x2d/maintenance/replace-mc-board-and-the-cooling-fan.md)

安装 MC 板时，可将 B 电机连接线扣入打印机内侧的线扣，并连接到 MC 板。

![37_037.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/37_037.png)

#### 步骤 3. 安装 XY 皮带张紧器

1. 将张紧器和张紧器固定支架依次装回，确保弹簧位于固定支架内。

![15_015.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-xy-motor/18_018.png)

2. 使用 H2.0 内六角扳手依次安装张紧器支架固定螺丝（3#4#）和张紧螺丝（1#2#）。

- 在拧螺丝（3#4#）时请用手扶住张紧器，避免张紧器弹出。
- 张紧螺丝（1#2#）暂时无需完全拧紧，待后续张紧皮带后再拧紧。

|  |  |
| --- | --- |
|  |  |

> **ℹ️ 提示**：银色防转垫套需按图示方向正确套在张紧器螺丝上。  
> ![screws.jpg](https://wiki.bambulab.com/p2s/maintenance/replace-xy-motor/screws.jpg)

#### 步骤 4. 安装废料滑梯

将废料滑梯对准打印机上的螺丝孔位，使用 H1.5 内六角扳手依次拧紧 4 颗固定螺丝。

![excess_purge_026.png](https://public-cdn.bblmw.com/wiki/new/p2s/maintenance/replace-mc-and-ac-boards/excess_purge_026.png)

#### 步骤 5. 安装打印机背板

请根据机型，参考对应指南安装打印机背板：

- [P2S](replace-rear-panel.md)
- [X2D](../../x2d/maintenance/replace-rear-panel.md)

#### 步骤 6. 安装 AP 板盖

请参考 [更换 P2S/X2D AP 板盖/LED 补光灯 - 左](replace-ap-board-cover-and-led-light-left.md)，安装 AP 板盖。

## 如何验证成功

连接电源并启动打印机，执行机器校准，检查是否出现报错。

如果出现报错，请排查组装是否有问题，并重新张紧皮带后，再次运行设备自检。如果问题仍然存在，请联系 Bambu Lab 服务团队寻求进一步的帮助。
