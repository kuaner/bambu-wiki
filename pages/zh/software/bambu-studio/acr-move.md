---
path: zh/software/bambu-studio/acr-move
title: "圆弧运动"
description: ""
tags: ["bambu studio"]
created: 2023-07-26T13:23:08.666Z
updated: 2026-12-29T12:16:04.747Z
source: https://wiki.bambulab.com/zh/software/bambu-studio/acr-move
---

## 圆弧拟合

3D 模型大多为三角形面组成的，这意味着所有 3D 模型中的圆弧，在STL文件中已经被转化为使用大量的短直线线段模拟而成的曲线。您可以在“简化模型”功能中勾选“显示线框”，就可以看到组成模型的三角形面以及组成圆弧的小线段（详见[简化模型 | Bambu Lab Wiki](simplify-model.md)），如下图所示。

![](https://wiki.bambulab.com/software/bambu-studio/arc-move/%E7%BA%BF%E6%AE%B5%E7%BB%84%E6%88%90%E5%9C%86%E5%BC%A7.png)

这样在最终的切片和实际打印中，也会按照这个规划路径进行运动和打印。当打印机速度较慢时，这些密集的线段对打印质量没有明显的不良影响。但当打印速度较高时，在线段的拐点处会产生大量的瞬态脉冲信号，从而带来噪声和振动。

为了改善这个问题，Bambu studio 通过在一定可接受的公差范围内拟合来生成圆弧运动路径，使得导出的 Gcode 支持 G2/G3 圆弧运动。这样可以减少线段拐点的数量，使路径更加平滑，减少快速打印时的振动。

圆弧拟合方法基于[ArcWelderLib](https://github.com/FormerLurker/ArcWelderLib)，衷心感谢您提供如此优秀的开源代码。

我们将一个模型打印两次，并录制视频，比较噪音、振动和质量。

视频前半段是禁用了此功能情况下拍摄的，后半段是启用了它的。

<https://public-cdn.bblmw.com/wiki/bambu-studio/arc-move.mp4>

## 工作原理

圆弧拟合的过程如下图所示，先找工具头移动路径上的三个连续点采用**取外接圆**的方式拟合成一个圆弧（P1-P2-P3），并确保创建的圆弧与原始路径最大的偏差小于圆弧拟合最大容许值（也就是分辨率值）。然后继续在之后的路径上继续寻找点，确认偏差值是否在最大拟合容许值范围内，直到找到超出范围的点后将其剔除（P6），完成之前这些点的圆弧拟合（P1-P5）。然后以此类推，重复之前的过程直到整个 Gcode 结束。

![](https://wiki.bambulab.com/software/bambu-studio/high-speed-at-quality/arc-creation-example.png)

图片来源:  <https://plugins.octoprint.org/assets/img/plugins/arc_welder/arc_creation_example.png>

## 操作指导

您可以在这里启用/关闭圆弧拟合功能，为了实现高速打印下更好的打印效果，**该功能是默认开启的。**

![](https://wiki.bambulab.com/software/bambu-studio/arc-move/%E5%BC%80%E5%90%AF%E5%9C%86%E5%BC%A7%E6%8B%9F%E5%90%88.png)

分辨率（精度）即为圆弧拟合路径与原始路径的最大偏差（弓高误差），您可以通过降低分辨率（增加这个值）来使原本精度较低的模型在切片后增加更多的圆弧。不过我们通常不建议把这个值设置太大。如果想要把精度较低的模型去强行成拟合圆弧而设置一个较大的分辨率，模型会出现明显的层间错位，甚至导致模型完全变形。

![](https://wiki.bambulab.com/software/bambu-studio/arc-move/%E5%88%86%E8%BE%A8%E7%8E%87%E8%AE%BE%E7%BD%AE.png)

以下对比了不同分辨率设置下模型圆弧表面的效果。

| 圆弧表面对比 |
| --- |
| 默认分辨率下的圆弧表面 **默认分辨率** |
| 分辨率为 0.03 mm 时的圆弧表面 **分辨率：0.03 mm** |
| 分辨率为 1 mm 时的圆弧表面 **分辨率：1 mm** |

将分辨率参数设为 `1 mm` 这类较大的值，会降低拟合精度。不同层拟合出的弧线形状可能不一致，导致模型表面出现错位或破损。

### 圆弧拟合设置

![arc_fitting_setting_zh.png](https://wiki.bambulab.com/bambu-studio/parameter/process-quality-settings/arc_fitting_setting_zh.png)

**设置位置：** 在**质量**选项卡的**精度**组中。

**功能说明：** 圆弧拟合将曲线上连续的短直线移动替换为圆弧移动，在 G-code 中以 G2 和 G3 指令表示。拟合后的圆弧与原始路径之间的偏差不超过**分辨率**设定值。

因此，圆形模型的 G-code 文件会明显缩小。以一个 20 mm 的圆形测试件为例，约 13,900 条直线移动指令减少到约 2,500 条移动指令，其中约一半是圆弧移动指令。

下面的示例对比了同一个圆孔在同一层上的孔壁路径，两次切片分别关闭和启用圆弧拟合。关闭时需要 69 条直线移动指令；启用后只需 11 条移动指令，其中两条 G3 圆弧指令就能覆盖整个圆周。

```
; Arc fitting off: 69 moves, the first three shown
G1 X170.833 Y159.396 E.01312
G1 X170.911 Y158.999 E.0127
G1 X171.031 Y158.594 E.01325

; Arc fitting on: two arcs cover the circle
G3 X174.798 Y155.795 I.184 J-4.206 E.40254
G3 X175.202 Y164.204 I.018 J4.21 E.40886
```

**适用场景：** 对于带有曲面壁的模型，可启用圆弧拟合，用圆弧替代大量短直线移动，从而缩小 G-code 文件。

> **💡 提示**
>
> - 圆弧拟合是否默认启用取决于打印机预设。选择打印机后，请查看该选项是否已勾选。
> - 如果模型网格精度较低，或**分辨率**设得过小，圆弧拟合可能失败。要拟合出更多圆弧，请以 STEP 文件格式导入模型，并保留默认分辨率。
> - 对于 3D 扫描模型等表面不平整的模型，启用圆弧拟合往往会影响打印效果。建议对此类模型关闭圆弧拟合。

**了解更多：** [高速高质量打印](high-speed-print-at-quality.md)、[修复模型](fix-model.md)

### 分辨率设置

![resolution_setting_zh.png](https://wiki.bambulab.com/bambu-studio/parameter/process-quality-settings/resolution_setting_zh.png)

**设置位置：** 在**质量**选项卡的**精度**组中。

**功能说明：** 模型的曲面轮廓由许多短线段近似表示。分辨率决定了打印路径与这些线段的贴合程度。生成 G-code 前，切片软件会简化每层轮廓，只保留打印所需的点。

数值越小，保留的细节越多，但 G-code 行数也会增加，切片耗时更长。数值越大，文件越小，但曲线和孔的形状可能会失真。

所有 Bambu Lab 工艺预设的分辨率均为 0.012 mm。最小可设为 0.001 mm。

分辨率也是**圆弧拟合**使用的公差。

**适用场景：** 大多数打印任务建议保留默认值，以保留更多模型细节，并让圆弧拟合生成更多圆弧。

> **💡 提示**
>
> - 在一个 20 mm 的圆形测试件上，将分辨率从 0.012 mm 调高到 0.1 mm 后，G-code 移动指令减少了一半以上，但孔的尺寸也略有变化。如果对孔和曲线的精度有要求，请保留预设值。
