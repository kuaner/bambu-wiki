---
path: zh/ams-lite/manual/ams-lite-cannot-be-detected
title: "打印机无法检测到AMS lite"
description: ""
tags: []
created: 2024-01-10T13:07:05.602Z
updated: 2026-12-07T03:54:54.078Z
source: https://wiki.bambulab.com/zh/ams-lite/manual/ams-lite-cannot-be-detected
---

## 故障现象

在使用 A 系列打印机和 AMS（AMS/AMS 2 Pro/AMS lite） 过程中，您可能会遇到 AMS 无法被打印机识别的问题，具体分为以下两种情况：

1. **AMS 上电失败**：在给打印机通电开机后，打印机正常启动，但 AMS 的\*\*四个槽的灯都不亮，屏幕上也未显示AMS 页面。**正常情况下，如果AMS lite四个槽都没插入耗材丝，四个槽应该依次闪烁白色走马灯**。
2. **AMS 通信丢失**：开机后，打印机和AMS lite都正常启动，但是AMS lite与打印机之间的通信丢失。**现象为AMS lite的4个槽同时闪红灯，且打印机屏幕上未显示AMS页面。**

![](https://public-cdn.bblmw.com/wiki/new/a1/refresh_assets/ams_aeac2d93.png)

如果您遇到上面这两种情况，可以参考本文的方法进行故障排查。

## 故障排查方法

### 上电失败

#### 测量打印机接口的电压

1. 首先拔下 AMS 一侧的线缆插头，AMS lite 需参考[AMS lite 主体拆装指南](../../ams/maintenance/ams-lite-body.md)拔下线缆。

![](https://wiki.bambulab.com/ams/ams-lite-body/%E6%96%AD%E5%BC%80ams%E4%B8%BB%E6%9D%BF%E4%B8%8A%E7%9A%844pin%E7%BA%BF.png)

测量线缆上的 **AB** 两个引脚输出电压是否大约是24V。

|  |  |
| --- | --- |
| pixpin_2026-12-07_10-48-47.jpg | pixpin_2026-12-07_10-47-36.jpg |

如果测得的电压是 24V，但是 AMS 仍然无法成功上电，请进行对应排查。

- AMS lite：对于 AMS lite，该情况可能是 AMS lite 主板出现故障，请联系客户支持团队。
- AMS 2 Pro：若您使用的是 AMS 2 Pro，可参考[打印机无法检测到 AMS 2 Pro](../../ams-2-pro/troubleshooting/ams-2-pro-communication-anomalies.md) 检查 AMS 2 Pro 相关内容。
- AMS：若您使用的是 AMS，可参考[打印机无法检测到 AMS](../../x1/troubleshooting/AMS_is_not_detected_by_the_printer.md) 检查 AMS 相关内容。

2. 若两个接口输出的电压都没有24V，可能是内部线路松动或故障，请参考下一步进行检查。

> 可根据机型选择对应的排查步骤，A1mini 可跳过检查。

- A1
- A2L
