---
path: zh/h3c/maintenance/replace-hotend
title: "拓竹H3C 热端更换指南"
description: "本文介绍了如何更换热端。"
tags: []
created: 2026-11-03T12:37:04.289Z
updated: 2026-12-07T07:53:16.239Z
source: https://wiki.bambulab.com/zh/h3c/maintenance/replace-hotend
---

## 热端

拓竹H3C 热端内置加热片、NTC温度传感器和硅胶保护套，用于将耗材加热到指定温度，熔化后的耗材以薄层的形式沉积来生成模型。  
![450.jpeg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/450.jpeg)

## 何时更换

- 热端加热功能异常
- 喷嘴自然磨损，影响打印质量
- 热端堵塞，清理失败
- 更换不同直径的热端

## 工具和材料

- H1.5 内六角扳手

## 安全提示

> 在对打印机及其电子设备（包括工具头线缆）进行任何维护工作之前，请关闭打印机电源并断开电源连接，以避免发生屏幕误触或电路短路从而引起额外的电子设备损坏和安全隐患。
>
> 在您对打印机进行维护或故障排查时，请先确认热端和热床的温度，避免在高温状态下操作，如果必须在高温状态下操作，请佩戴好隔热手套，以确保安全有效地执行维护工作。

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

## 移除热端

### 第 1 步 移除 AMS 左/右侧板

用手抓住左/右侧板扣手位，向外侧用力，将左/右侧板从 AMS 支架上分离，取下左/右侧板。

![001.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/001.jpg)

### 第 2 步 取出打印头

用手握住打印头组件的上部，斜向上提起，将打印头从挂架上取出。

![002.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/002.jpg)

将打印头组件从 AMS 3H 的左/右侧支架处伸出。

![003.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/003.jpg)

### 第 3 步 移除热端

用 H1.5 内六角扳手按下图标记的顺序移除 3 颗螺丝，然后拔出热端。

![004.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/004.jpg)

## 安装热端

### 第 1 步 安装热端

如下图，根据定位柱将热端安装到打印头基座上。

![005.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/005.jpg)

按照下图标记的顺序，依次锁入 3 颗螺丝固定热端。

![006.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/006.jpg)

### 第 2 步 放置打印头

将打印头收回到打印机腔体内，先对齐橙色安装导向槽，然后顺着磁铁吸附到位，放置到挂架上。

|  |  |
| --- | --- |
| 007.jpg | 008.jpg |

### 第3 步 安装 AMS 左/右侧板

对齐左/右框架下方的安装槽，将左/右侧板贴向 AMS 支架，按压左/右侧板确认无浮起。

![009.jpg](https://public-cdn.bblmw.com/wiki/new/h3c/maintenance/replace-hotend/zh/009.jpg)

## 功能验证

抓取更换热端的打印头组件并执行进料操作，耗材能正常挤出。
