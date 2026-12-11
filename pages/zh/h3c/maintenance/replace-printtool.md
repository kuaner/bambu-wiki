---
path: zh/h3c/maintenance/replace-printtool
title: "拓竹H3C打印头组件更换指南"
description: "本文介绍了如何更换打印头组件。"
tags: []
created: 2026-11-03T12:36:56.980Z
updated: 2026-12-10T11:22:22.624Z
source: https://wiki.bambulab.com/zh/h3c/maintenance/replace-printtool
---

## 打印头组件

由打印头基座、热端和 FEP 组成，由热端加热耗材并与工具头的挤出单元协同配合可完成耗材挤出，从而实现模型的打印。  
![451.jpeg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/451.jpeg)

## 何时更换

- 用户购买了新的打印头组件

## 工具和材料

- H2.0 内六角扳手
- H1.5 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。
>
> ![001.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/001.jpg)

> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作。如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

## 拆装提示

1. 在您准备拧热端螺丝时， 请注意观察螺丝孔边上是否有很靠近的连接线并进行避让，避免损坏线缆导致热端加热异常。![ntc_cable.jpeg](https://wiki.bambulab.com/ams-3h/replacement/ntc_cable.jpeg)
2. 请勿混装 1.75 mm 线径用热端和 2.85 mm 线径用热端，确保打印头基座和热端的适用线径完全对应，否则会造成如下后果：

- **将 1.75 mm 线径用热端安装到 2.85 mm 线径用基座上**

  - **若使用 2.85 mm 耗材（无法进料）：**  
    耗材无法通过 1.75 mm 的热端入口，进料受阻并会导致机器报错。
  - **若使用 1.75 mm 耗材（卡料与切料异常）：**  
    2.85 mm 基座的内部通道过宽，无法为 1.75 mm 细耗材提供有效导向，容易导致耗材在通道内弯折，引发切刀切不断料、退料卡死或挤出打滑。
- **将 2.85 mm 线径用热端安装到 1.75 mm 线径用基座上**

  - **装配干涉与进料卡顿：**  
    2.85 mm 热端自带一段 PTFE 导向管，用于降低 TPU 耗材进料时的摩擦阻力。若保留该管则存在结构干涉无法安装；若强行拆除，会导致挤出阻力过大，以及 TPU 进料卡滞。
  - **熔融耗材回流导致堵头：**  
    细耗材进入大内径热端后，四周缝隙过大。熔化的耗材容易顺着缝隙向上溢出，冷却凝固后会彻底堵塞热端。
  - **出料不稳定与打印瑕疵：**  
    由于热端内腔过大，挤出和回抽无法精准控制，容易出现打印起始阶段缺料、拉丝、漏料以及模型表面凸起等打印瑕疵。  
    ![printtool-intro-1.png](https://wiki.bambulab.com/h3c/manual/faq/printtool-intro-1.png)

## 移除打印头组件

### 第 1 步 移除 AMS 舱体

> 1. 如果只是拆装靠近左右两侧的打印头组件，可以只移除 AMS 的左(右)侧板而不移除 AMS 舱体进行操作。
> 2. 注意：在移除或安装 AMS 舱体前，请先执行退料操作，并取出舱内的所有料盘。若未退料，残留的耗材可能在安装时被夹断或卡住，导致后续进退料困难；同时，料盘的自重也会增加操作难度。
>
> |  |  |
> | --- | --- |
> | 002.jpg | 003.jpg |

请参考 [AMS 舱体拆装指南](replace-chamber.md)，将 AMS 舱体从 AMS 支架上移除。

![004.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/004.jpg)

### 第 2 步 移除 打印头组件

按压 6-pin 线缆插头进行解锁并断开连接。

![005.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/005.jpg)

将 6-pin 线从 4 个卡扣上松出，并将 6-pin 插头穿到与打印头组件同侧。

![006.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/006.jpg)

向前滑动料管支架滑块，露出气动接头。然后按压气动接头，将料管从滑块上断开。

![007.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/007.jpg)

用手握住打印头组件的上部，斜向上提起，卸载打印头组件。

![008.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/008.jpg)

### 第 3 步 移除料管和热端 （更换打印头基座时适用）

按压气动接头支架两侧进行解锁，拔出料管，然后将料管从卡扣及橡胶圈上松出，移除料管。

- 按压两侧料管卡扣，**先向下按压料管**，再将料管向外拔出；

|  |  |  |
| --- | --- | --- |
| 009.png | 010.webp | 011.jpg |

用 H1.5 内六角扳手按下图标记的顺序移除 3 颗螺丝，然后拔出热端。

|  |  |
| --- | --- |
| 012.jpg | 013.jpg |

## 安装打印头组件

### 第 1 步 安装热端和料管（更换打印头基座时适用）

如下图，根据定位柱将热端安装到打印头基座上。

|  |  |
| --- | --- |
| 014.jpg | 015.jpg |

将热端按压到位后，锁入 3 颗螺丝固定。

![016.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/016.jpg)

锁入 3 颗螺丝的顺序可参考下图的标记。

![017.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/017.jpg)

将料管穿过线缆上的橡胶圈并连接到打印头组件的气动接头上，同时，料管要卡到线缆的卡扣上。

|  |  |
| --- | --- |
| 018.jpg | 019.jpg |

调整 3 个橡胶圈的位置，使各个固定料管位置之间的距离均约为 60 毫米。

![020.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/020.jpg)

### 第 2 步 安装打印头组件

将打印头收回到打印机腔体内，先对齐橙色安装导向槽，然后顺着磁铁吸附到位，放置到挂架上。

|  |  |
| --- | --- |
| 021.jpg | 022.jpg |

向前移动滑块，将料管连接到料管支架上。

![023.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/023.jpg)

将 6-pin 线插头穿到另一侧，并将线缆固定到卡扣上。（注意实心橙标位置需要在卡扣的附近）

![024.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/024.jpg)

> 下图中右侧为橙色实心标记，可用于安装线缆时进行位置参考，标记在接近对应卡扣的范围即可。
>
> ![025.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/025.jpg)

连接 6-pin 线，可通过 6-pin 线的位置是否对齐来判断线缆是否插到位。

![026.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/026.jpg)

### 第 3 步 装回 AMS 舱体

参考 [AMS 舱体拆装指南](replace-chamber.md)，安装好 AMS 舱体。

![027.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-printtool/zh/027.jpg)

## 功能验证

工具头抓取打印头组件，并执行进退料操作，耗材能正常挤出和完成退料动作。

如遇报错，请检查该工具的连接线是否松动，插头是否未插入到位，并重新拔插，确保插头插紧。

![cable_connection.webp](https://wiki.bambulab.com/h3c/troubleshooting/hmscode/0300_0200_0001_000b/cable_connection.webp)

具体检查步骤如下：

- 解锁卡扣，将插头往前推紧，防止松动。
- 重新接上插头后，单独控制该热端升温，观察是否正常。

[cn-how\_to\_plug\_in\_properly.mp4](https://wiki.bambulab.com/h3c/troubleshooting/hmscode/0300_0200_0001_000b/cn-how_to_plug_in_properly.mp4)

您可以去摸一下 6-pin 插头解锁卡扣的状态来确认是否插到位：

- 如果已经插到位了：卡扣是有弹性的，用手是可以按动的；
- 如果没插到位：扣子因为被内部结构顶起来，摸起来会是硬的、按不动的。

> 💡 **小建议**：  
> 操作时，建议您稍微用点力将插头往里顶到位，同时可以顺手按一下扣子的尾部，这样能辅助它顺利弹回并卡到位。

您可以通过 6-pin 插头的位置是否对齐来判断线缆是否插到位。

![check_cable_fully_seated.png](https://wiki.bambulab.com/h3c/troubleshooting/hmscode/0300_0200_0001_000b/check_cable_fully_seated.png)
