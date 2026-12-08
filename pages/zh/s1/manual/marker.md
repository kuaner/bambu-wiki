---
path: zh/s1/manual/marker
title: "标记点使用教程"
description: "扫描前使用标记点，可提高扫描拼接精度以及流利度。本文将介绍如何使用标记点。"
tags: []
created: 2026-11-26T14:00:42.317Z
updated: 2026-12-07T08:15:22.745Z
source: https://wiki.bambulab.com/zh/s1/manual/marker
---

## 标记点

扫描仪通过识别圆形标记点的**空间几何分布**来建立坐标系。利用这些固定标记点，设备将确保每一帧的扫描数据都能被精准“拼接”在一起，扫描以及拼接点云都会更加稳定。

![001.jpg](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/001.jpg)

## 何时使用

1. 几何特征、纹理特征都较少的物体（光滑且单色）需使用标记点，这类物体在扫描过程中，较难找到用来对齐的几何特征（凹凸、转角）或纹理特征，扫描过程容易丢失。
2. 如果对本次扫描结果有较高的精度需求，建议使用标记点拼接。

## 安全提示

> 本设备采用红外散斑与蓝色激光双光源进行三维扫描。其中，红外散斑模式下支持扫描人体或人脸，无需闭眼或做特别防护。  
> 蓝色激光模式符合 Class 2 激光安全标准，**禁止长时间刻意直视激光束或其镜面反射光，同时避免或直接扫描人体**。  
> 扫描过程中投射的激光图案可能呈现闪烁或移动效果。患有光敏性癫痫或相关疾病、或对闪烁光敏感的用户，建议避免注视扫描光束及其投射图案，并在使用前咨询医生。若使用过程中感到头晕、视觉不适，请立即停止扫描并离开光照区域。

## 注意事项

1. 请勿**弯折或悬空**粘贴标记点，若 6 mm 标记点过大，可混合使用 3 mm 小标记点。
2. 若标记点上存在脏污，请更换干净的标记点。
3. 标记点**请勿遮挡孔洞或凸起、凹陷**等结构特征。

![002.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/002.png)

4. 由于 S1 扫描仪通过识别标记点的几何分布来建立坐标系，因此请**随机粘贴**标记点，按规律粘贴可能导致坐标异常，画面跳动。
5. 请确保标记点**粘贴牢固**，若扫描过程中标记点脱落，将影响坐标结果，进而影响扫描。
6. 标记点在软件的后处理过程中，会被当做完全水平的小圆片处理，因此**较大直径的圆孔可在内圈粘贴少量标记点**，直径过小的圆孔则不需要粘贴。

## 标记点扫描方式

![003.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/003.png)

### 同步采集

标记点与物体一起扫描，操作更连贯，适合大多数扫描场景，为各预设默认选项。

### 分步采集

先扫描标记点后，再扫描物体。适合对接拼接稳定性和精度要求较高的场景，可消除拼接过程中的累计误差，提升体积精度。

在分步采集标记点模式下，我们还提供了优质点功能和标记点删除功能。

#### 优质点

优质点（优质标记点）是从至少**四个角度**被扫描清晰并确定位置的标志点。其占比越高，可以获得更高的体积精度和细节还原能力，这尤其适用于部分追求极致精度的场景。

> 注意：
>
> 1. 该功能仅在标记点分步采集下启用，在扫描时按模式键进行切换。
> 2. 推荐将优质点比例控制在 50% 左右；超过 70% 后，精度增益相对于采集耗时的投入已明显递减，性价比显著下降。

![004.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/004.png)

#### 标记点删除

在"分步扫描"模式下，支持在采集标记点时，删除已采集的多余标记点。

例如，扫描薄壁件时，为了让扫描仪从正面移到背面时仍能跟踪物体，可以在平台上粘贴一些标记点作为过渡标记点。采集完物体两面的标记点后，可在软件中选中并删除平台上的临时标记点，再开始扫描点云。

> 注意：该功能仅在标记点分步扫描下启用。

|  |
| --- |
| 005.jpg |

## 使用教程

### 在物体上粘贴

对于偏大的模型，我们建议将标记点粘贴在物体上进行扫描；

1. **扫描时通常要求视野范围内至少包含4个标记点**。请按 **3-5 cm（约 3-5 指宽**） 的间距粘贴标记点。过密会降低有效覆盖范围，过疏则可能导致定位精度不足。

![007.jpg](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/007.jpg)

> Tip：当扫描距离较远（如交叉光），画面足够大时，可以贴得稀疏一些（5指），当工作距离较近（如平行光220±30 cm），则需要贴得更密一些（3指）。
>
> ![008.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/008.png)

2. 选择“汽车零部件”或其他蓝色激光模式并勾选标记点。

![009.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/009.png)

3. 按顺序扫描物体的不同面。

![010.jpg](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/010.jpg)

4. 扫描过程中可切换不同激光模式，满足不同应用场景。

- 交叉线：交叉线形成的网格交点能提供丰富的特征匹配点，对复杂曲面和细节（如凹槽、棱边）的还原度极高，扫描速度最快。
- 平行线：单帧覆盖面积大，多条平行线同时采集，大幅提升扫描效率。
- 单线：只有一条激光线，光束集中，可以深入其他模式难以触及的深孔、窄缝、凹槽内部。

![011.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/011.png)

5. 清理多余点云

![012.gif](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/012.gif)

6. 进行拼接

选择“拼接”。

![013.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/013.png)

选择“标记点拼接”，拼接精度更高。

![014.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/014.png)

预览无误后，点击“应用”。若点云中仍有较大面积的空洞，可继续新建扫描，然后拼接。

![015.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/015.png)

后续网格操作可参考首次使用处理，最终可得到一个完整模型。

![016.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/016.png)

### 在平台上粘贴

当模型较小，无法粘贴标记点时，可将标记点粘贴在平台上进行扫描。

> *❗️：禁止使用标定板作为扫描平台，标定板仅用于设备标定。*  
> ![annotated_pixpin_2026-12-07_16-11-52.jpg](https://wiki.bambulab.com/s1/manual/marker/annotated_pixpin_2026-12-07_16-11-52.jpg)

1. 将标记点粘贴在硬质平台上，再将物体放在平台上。

> 左侧图示的平台在一定 Z 范围内都贴有标记点，在该范围内，扫描仪视角可接近水平。

|  |  |
| --- | --- |
| 017.jpg | 018.jpg |

2. 开始扫描。

由于标记点坐标系与平台关联，因此扫描过程中需牢牢固定住物体，避免物体在平台上发生移动。

> 包括物体表面粘贴标记点，再将物体放在贴有标记点的平台上。推荐使用**蓝丁胶**或其他材料固定。

![019.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/019.png)

3. 每次扫描后可点击“创建背景平面”。

> 删除多余点云数据，可减轻后续操作的电脑资源占用。若使用“分布采集”，可提前设置背景平面。  
> ![background-plane.png](https://wiki.bambulab.com/s1/manual/marker/background-plane.png)

![020.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/020.png)

勾选距离最远的 3 个标记点，快速删除平台。

![021.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/021.png)

4. 快速删除平台后，可在该页面继续清理其他点云，或点击“完成扫描”，在下一个视窗中检查并清理。

![022.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/022.png)

5. 拼接

处理完成后，点击“拼接”。

![023.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/023.png)

由于所有物体都是放在平台上进行扫描的，因此这里需选择“特征拼接”或使用手动拼接。

![024.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/024.png)

拼接完成后，将得到一个相对封闭的点云。若点云中仍有较大面积的空洞，可继续新建扫描，然后拼接。

![025.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/025.png)

后续网格操作可参考首次使用处理，最终可得到一个完整模型。

![026.png](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/026.png)

### 两种方式的优缺点

| 粘贴方式 | 视角限定 | 物体是否可移动 | 后处理优势 |
| --- | --- | --- | --- |
| 在物体上 | 视角在物体上即可。 | 可随意移动物体，但标记点需粘贴牢固。 | 在“点云拼接”中可使用标记点拼接，拼接结果更加准确。 |
| 在平台上 | 扫描仪需探测到标记点，一次需时刻保持俯视视角。 | 不可在平台上移动、晃动物体，否则将影响扫描结果。 | 清理背景中的平台更加简单、准确，但点云拼接依赖于**物体表面的几何特征**。 |

## 常见情况以及解决措施

1. 非深孔、无遮挡的区域无法获取点云。

标记点密度过小，可在缺失区域附近粘贴标记点。

![027.jpg](https://public-cdn.bblmw.com/wiki/new/s1/manual/marker/zh/027.jpg)
