---
path: zh/h2d-pro/manual/firmware-release-history
title: "H2D Pro 固件发布记录"
description: "本指南提供 H2D Pro 所有固件发布记录。"
tags: []
created: 2025-08-11T12:10:13.071Z
updated: 2026-12-16T02:37:18.314Z
source: https://wiki.bambulab.com/zh/h2d-pro/manual/firmware-release-history
---

## 01.03.00.00 (20261216)

### 新功能

1. 新增对耗材变轨器的支持。  
   耗材变轨器专为双喷嘴打印机设计，配备 2 个进料口与 2 个出料口，可支持 AMS 与双喷嘴的任意映射。详见 Wiki：[耗材变轨器](../../general/manual/filament-track-switch-h2.md)。该功能需配合 Bambu Studio V2.5.3.61 或更高版本 / Bambu Handy V3.24.0 或更高版本。  
   ![01.03.00.00-track-switch-1.png](https://wiki.bambulab.com/h2d-pro/manual/firmware-release-history/01.03.00.00-track-switch-1.png)  
   ![01.03.00.00-track-switch-2.jpg](https://wiki.bambulab.com/h2d-pro/manual/firmware-release-history/01.03.00.00-track-switch-2.jpg)
2. 支持手动设置覆盖 AMS 中已 RFID 识别完毕的耗材颜色。  
   ![01.03.00.00-rfid-color-zh.png](https://wiki.bambulab.com/h2d-pro/manual/firmware-release-history/01.03.00.00-rfid-color-zh.png)
3. 增加异物检测开关。  
   ![01.03.00.00-foreign-object-zh.png](https://wiki.bambulab.com/h2d-pro/manual/firmware-release-history/01.03.00.00-foreign-object-zh.png)

### 功能优化

1. 优化升级页面。
2. 优化打印板在位检测，增加了对无打印板的场景检测。
3. 优化剩余材料量预估的准确度，需配合 AMS 01.00.07.00 版本、AMS 2 Pro 05.00.22.22 版本、AMS-HT 05.00.22.19 版本。
4. 优化圆孔精度补偿，生成的圆孔将与切片文件标准值更加贴合。对于已在进行中的项目，建议先完成所有相关打印任务，再更新至该固件版本，混用更新前后打印的零件可能会导致装配或适配问题。
5. 优化视觉检测展示效果，在实景图片上指示出异常发生的位置。
6. 优化打印后刀切功能，提升了刀切偏移检测的成功率，带来更优秀的加工质量。

### 已知问题

1. 料管脱落检测该版本暂时关闭。

## 01.02.00.00 (20260427)

### 新功能

1. 支持远程开启烘干功能。

|  |  |
| --- | --- |
|  |  |

2. 支持边烘边打功能，需要注意功率限制和烘干温度不能高于材料的热变形温度。
3. 支持左喷嘴（升降端）打印TPU（支持TPU硬度等级≥90A）。
4. 支持TPU高流量套件与TPU送料助力模块。
5. 支持局域网下不插入U盘发起打印。
6. 新增热床底部异物检测，需配合 Bambu Studio 2.6.1.55 版本。
7. AI检测报错弹窗中，新增显示实况图像。  
   ![ai弹窗.png](https://wiki.bambulab.com/h2/releasenote/ai%E5%BC%B9%E7%AA%97.png)
8. 新增热床低功率模式，以便于在用户打印机供电功率受限的情况下，通过延长热床升温时间降低峰值功率。
9. 新增认证电子标签信息页。  
   ![h2dpro电子标签.png](https://wiki.bambulab.com/h2/releasenote/h2dpro%E7%94%B5%E5%AD%90%E6%A0%87%E7%AD%BE.png)
10. 新增打印结束后净化空气选项。打印完成后，打印机会自动进行 3 分钟的空气净化。需配合 Bambu Studio 2.6.1.55 及以上版本。  
    ![打印结束后净化空气.png](https://wiki.bambulab.com/h2/releasenote/%E6%89%93%E5%8D%B0%E7%BB%93%E6%9D%9F%E5%90%8E%E5%87%80%E5%8C%96%E7%A9%BA%E6%B0%94.png)
11. 支持按动打印机右上角物理按键以暂停打印。
12. 调整操作响应逻辑，打印发起停止后，打印机将进入【停止中】状态。此时打印机会屏蔽操作输入直到停止动作结束，避免在停止动作进程中由于插入操作指令导致控制指令时序错乱的问题。
13. 新增冷却模式下开启自适应空气循环系统的过滤功能。该功能主要用于低温耗材打印过程中将空气通过过滤器过滤再排出，支持在切片软件中设置该选项或通过UI开关进行操作。切片设置该选项需要使用 Bambu Studio 2.6.1.55 版本 。  
    ![冷却模式下过滤.jpg](https://wiki.bambulab.com/h2/releasenote/%E5%86%B7%E5%8D%B4%E6%A8%A1%E5%BC%8F%E4%B8%8B%E8%BF%87%E6%BB%A4.jpg)
14. 新增刀切模式下的俯视摄像头初始化。
15. 优化耗材编辑页面耗材颜色显示框，新增展示渐变或双色耗材的能力。
16. 新增支持工程材料打印板和增稳低温打印板，需配合 Bambu Studio 2.6.1.55 版本 。
17. 新增支持旋转轴加工功能，需配合 Bambu Suite 01.02.02.00 版本。

- 新增结合旋转轴附件实现圆柱及旋转体工件的激光加工；结合无接触3D测高算法与运动规划算法，分别完成圆柱体与旋转体的加工路径生成与加工执行。整体流程简洁，将多项功能一键整合，并通过相机拍照实现所见即所得的加工效果。  
  ![旋转轴1.png](https://wiki.bambulab.com/h2/releasenote/%E6%97%8B%E8%BD%AC%E8%BD%B41.png)  
  新增页面可以实时查看旋转轴角度，雕刻前可以通过此页面调整旋转轴到水平，拍摄出更符合实物位置的展开图，并提升雕刻精度  
  ![旋转轴2.jpg](https://wiki.bambulab.com/h2/releasenote/%E6%97%8B%E8%BD%AC%E8%BD%B42.jpg)  
  ![旋转轴3.jpg](https://wiki.bambulab.com/h2/releasenote/%E6%97%8B%E8%BD%AC%E8%BD%B43.jpg)

### 功能优化

1. 提升打印板偏移检测的准确性。
2. 优化废料滑梯防撞检测。
3. 优化低速场景下电机纹表现，该优化需版本升级后重新进行电机降噪校准才能生效。注意：如从该版本回退到01.01.01.00 及其以下版本固件，需要重新进行电机降噪校准，才能确保电机降噪生效。
4. 解决喷嘴流量校准后首次打印堵嘴片弯曲的问题。

### 已知问题

1. 料管脱落检测该版本暂时关闭

## 01.01.01.00 (20260211)

### 问题修复

1. 解决低概率打印期间发生系统崩溃导致打印失败的问题,进一步提升了系统的稳定性。

## 01.01.00.00（20251104）

### 新功能

1. 新增打印板偏移检测功能  
   该功能在打印准备阶段通过实况摄像头和工具头摄像头捕捉热床限位块等特征检测打印板是否放到正确对齐的位置，防止打印板干涉、调平异常、打印板边沿打印时越界等问题，该功能需 Bambu Studio 更新到 V2.2.0.85 或更高的版本。

![打印板偏移cn.png](https://wiki.bambulab.com/h2/releasenote/%E6%89%93%E5%8D%B0%E6%9D%BF%E5%81%8F%E7%A7%BBcn.png)  
2. 新增触碰裹头检测功能  
该功能与喷嘴相机裹头检测功能配合，覆盖更全面的打印场景。该功能在打印的第4、11、20层，通过挤出力传感器对喷嘴是否被耗材包裹进行检测。执行检测时，工具头会运动到热床外进行试探触碰，此过程会占用部分打印空间并需由擦料塔吸收喷嘴漏料以防打印瑕疵，在已有擦料塔的模型中会复用擦料塔，在无擦料塔的模型中（如单色模型）中自动新增一个小擦料塔。该功能需 Bambu Studio 更新到 V2.2.0.85 或更高的版本，并在工艺预设下“其他-高级"中打开。更多信息请参考Wiki：[Bambu Studio 触碰裹头检测功能](../../software/bambu-studio/nozzle-clumping-detection-by-probing.md)。

![触碰裹头检测cn.png](https://wiki.bambulab.com/h2/releasenote/%E8%A7%A6%E7%A2%B0%E8%A3%B9%E5%A4%B4%E6%A3%80%E6%B5%8Bcn.png)  
3. 新增 XY 轴清洁与丝杆润滑的维护提醒  
在 XY 轴与丝杆达到维护周期时通过HMS提醒，打印机组件的使用时长从第一次使用开始计算，更新该版本后部分组件可能会弹出提醒，请按指引参考即可，更多清洁维护建议请参考该wiki：<https://wiki.bambulab.com/zh/h2/maintenance/period-maintenance>

![润滑提醒cn.png](https://wiki.bambulab.com/h2/releasenote/%E6%B6%A6%E6%BB%91%E6%8F%90%E9%86%92cn.png)  
4. 新增俯视摄像头偏移检测功能：系统检测到俯视摄像头由于长时间使用或震动而出现位置偏移时,会提示用户执行俯视摄像头初始化，以提升整机加工的位置精度。

### 功能优化

1. 优化运动精度校准的结果展示

![运动精度校准cn.png](https://wiki.bambulab.com/h2/releasenote/%E8%BF%90%E5%8A%A8%E7%B2%BE%E5%BA%A6%E6%A0%A1%E5%87%86cn.png)  
2. 优化节能模式，增加对主机状态灯与 AMS 指示灯的控制。  
3. 优化一代 AMS 的湿度显示。  
4. 优化挤出机控制，降低挤出机过载的出现概率。  
5. 优化 HMS 消息的提示，增加条数显示。  
![hms消息提示优化.png](https://wiki.bambulab.com/h2/releasenote/hms%E6%B6%88%E6%81%AF%E6%8F%90%E7%A4%BA%E4%BC%98%E5%8C%96-h2dpro.png)  
6. 优化含激光工艺的混合加工场景下的测厚精度和位置精度。  
7. 优化火焰检测精度。

### 已知问题

1. 该版本暂时关闭料管脱落检测功能。

## 01.00.01.00（20250811）

### 功能优化

1. 优化WIFI网络稳定性和状态显示
2. 修复历史版本页面二维码不正确问题
3. 修复新AMS接入时未弹引导HMS的问题

### 已知问题

1. 料管脱落检测该版本暂时关闭

### 注意事项

为确保兼容性,请确保以下软件更新到最新版本:

- Bambu Studio 2.2.0.85 或更高版本
- Bambu Suite 1.1.0.50 或更高版本
- Bambu Handy 3.5.0 或更高版本
