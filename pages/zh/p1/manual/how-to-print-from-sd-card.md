---
path: zh/p1/manual/how-to-print-from-sd-card
title: "P1 系列首次使用指南"
description: "本文介绍了 P1 系列打印机的首次打印方法，引导您通过打印机屏幕、Bambu Handy 和 Bambu Studio 软件发起打印任务。"
tags: ["p1", "p1p", "p1s", "sd卡"]
created: 2024-09-05T01:48:34.146Z
updated: 2026-12-14T09:13:45.024Z
source: https://wiki.bambulab.com/zh/p1/manual/how-to-print-from-sd-card
---

在本指南中，我们将介绍使用 P1 系列打印机进行打印的步骤。

## 适用打印机型号

- P1P
- P1S

## 何时使用?

- 打印机未联网时，可将文件导出至 SD 卡，并从中发起打印任务；
- 打印机联网时，可通过云端服务器发起打印任务，也可选择通过局域网将文件发送至 SD 卡，并从打印机屏幕发起打印任务。

## 仅使用 SD 卡

### 1. 弹出 SD 卡

> Bambu Lab P1 系列 3D 打印机**不支持热插拔卡**，因此每次取出 SD 卡时，**请务必从菜单中安全弹出**，具体步骤如下：

- 进入 **设置 → SD 卡**
- 在 SD 卡菜单中点击**弹出**
- 点击**是**，确认选项

![中-p1-弹出sd.jpg](https://wiki.bambulab.com/p1/screen-operation/%E4%B8%AD-p1-%E5%BC%B9%E5%87%BAsd.jpg)

只需按下 SD 卡再松开，即可将其从打印机中弹出。

![](https://wiki.bambulab.com/p1/manual/print-from-sd/remove_micro_sd_card_from_p1.jpeg)

### 2. 使用 Bambu Studio 对 3D 模型进行切片

打开 Bambu Studio，导入要打印的模型，按照以下步骤进行操作：

- 选择正确的**打印机型号**
- 选择正确的**打印板类型**
- 选择要打印的**耗材丝**
- 点击**切片单盘**

![p1-发送单盘.jpg](https://wiki.bambulab.com/p1/screen-operation/p1-%E5%8F%91%E9%80%81%E5%8D%95%E7%9B%98.jpg)

模型切片完成后，将显示模型预览。

- 选择打印单盘旁边的**小箭头**
- 点击**导出单盘切片文件**选项
- 再次点击**导出单盘切片文件**

![p-a_导出单盘切片.jpg](https://wiki.bambulab.com/studio-print-all/p-a_%E5%AF%BC%E5%87%BA%E5%8D%95%E7%9B%98%E5%88%87%E7%89%87.jpg)

系统会弹出提示，让您选择保存文件的位置。

### 3. 复制文件并将 SD 卡插入打印机

当电脑出现保存提示时：

- 请为模型**设置文件名**。
- 选择**文件保存的位置**。在本例中，文件保存在**打印机的 SD 卡**中。
- 点击**保存**

![保存文件.jpg](https://wiki.bambulab.com/studio-print-all/%E4%BF%9D%E5%AD%98%E6%96%87%E4%BB%B6.jpg)

> **注意： 不要将文件保存在 SD 卡的任何文件夹中，请保存在 SD 卡的根目录下。**

然后从电脑中取出 SD 卡，并将其插入打印机的 SD 卡插槽中。

![](https://wiki.bambulab.com/p1/manual/print-from-sd/remove_micro_sd_card_from_p1.jpeg)

### 4. 开始打印

- 点击屏幕上的文件夹选项
- 选择之前保存的文件
- 按 **OK 键**即可开始打印

![](https://wiki.bambulab.com/p1/manual/print-from-sd/start_the_print.jpeg)

## 远程发送

### 1. 使用 Bambu Studio 对 3D 模型进行切片

打开 Bambu Studio，导入要打印的模型，按照以下步骤进行操作：

- 选择正确的**打印机型号**
- 选择正确的**打印板类型**
- 选择要打印的**耗材丝**
- 点击**切片单盘**

![p1-发送单盘.jpg](https://wiki.bambulab.com/p1/screen-operation/p1-%E5%8F%91%E9%80%81%E5%8D%95%E7%9B%98.jpg)

### 2. 发送模型

模型切片完成后，将显示模型预览。

- 选择打印单盘旁边的**小箭头**
- 点击**发送**选项
- 再次点击**发送**

![a1-发送-中.png](https://wiki.bambulab.com/a1-sd/a1-%E5%8F%91%E9%80%81-%E4%B8%AD.png)

在弹出的窗口中选择想要发送的打印机，并点击**发送**。

![a1-发送2-中.png](https://wiki.bambulab.com/a1-sd/a1-%E5%8F%91%E9%80%812-%E4%B8%AD.png)

### 3. 打印模型

若设备和电脑连接了互联网，可点击“打印”，任务将通过云端发送给打印机并开启任务。

![pixpin_2026-12-14_16-59-02.jpg](https://wiki.bambulab.com/p1/manual/how-to-print-from-sd-card/pixpin_2026-12-14_16-59-02.jpg)

> ***注意**：强烈建议在开始打印前清洗打印表面。*  
> *这将最大限度地提高打印成功的几率，并将因附着不良导致打印失败的风险降到最低。*  
> *请关注[纹理PEI板清理指南](../../filament-acc/acc/pei-plate-clean-guide.md) 以了解更多信息*
