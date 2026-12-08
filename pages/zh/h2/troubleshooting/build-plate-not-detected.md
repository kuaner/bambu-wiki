---
path: zh/h2/troubleshooting/build-plate-not-detected
title: "0500-4095：H2 系列"
description: ""
tags: []
created: 2025-12-26T01:36:38.366Z
updated: 2026-12-07T07:49:00.115Z
source: https://wiki.bambulab.com/zh/h2/troubleshooting/build-plate-not-detected
---

## 故障描述

打印板的定位标记未被检测到。Bambu Lab 打印板上印有定位标记，用于检测打印板正确放置和对齐。

**产生此告警的可能原因：**

- 放置打印板的时候没有对齐
- 标记被损坏或被阻挡

> 注意：若您使用的是第三方打印板，只需忽略该消息。

### 排故措施

#### 步骤1. 检查打印板放置状态

检查打印板是否放置在热床上。

![h2putplate.png](https://wiki.bambulab.com/h2/troubleshooting/calibrate-failed/h2putplate.png)

检查打印板边缘是否对齐热床边缘，是否与热床定位件契合。

![h2plateplacement.png](https://wiki.bambulab.com/h2/troubleshooting/calibrate-failed/h2plateplacement.png)

#### 步骤2. 检查打印板标记状态

检查打印板标记是否完好、无异物阻挡。

![h2marker.png](https://wiki.bambulab.com/h2/troubleshooting/calibrate-failed/h2marker.png)

#### 步骤3. 重新校准

完成以上排查步骤后，请在打印机屏幕上点击**重新校准**。
