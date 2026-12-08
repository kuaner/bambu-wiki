---
path: zh/software/bambu-studio/release/release-note-2-9-2-65
title: "Bambu Studio 2.9.2.65 版本说明"
description: ""
tags: []
created: 2026-12-07T11:39:57.329Z
updated: 2026-12-08T03:48:17.146Z
source: https://wiki.bambulab.com/zh/software/bambu-studio/release/release-note-2-9-2-65
---

本次 Bambu Studio 版本更新修复了几个已知问题。

## Bug 修复

1. 修复同步耗材后切片 filament\_volume\_map 映射越界
2. 修复打印历史中“打开模型“按钮不使能的问题
3. 修复部分情况下 Windows 11 拦截 Bambu Studio 签名问题

## 旧版 Windows 版本维护说明

Bambu Studio 的官方推荐运行环境要求为 Windows 10 64 位及以上系统。考虑到部分用户仍有在 Windows 7 下使用的需求，为了尽可能保障大家的日常使用体验，技术团队本次对 Win7 系统下出现的问题专门进行了专项兼容性优化。

受 Windows10 以下老旧系统底层能力限制，我们无法保证各项功能在该类系统环境下长期稳定运行。如条件允许，建议更新至 Windows 10（64 位）/Windows 11，以获得更完整、流畅的打印切片体验。

## 已知问题

1. 本版本安装后可能需要重启系统才能完成更新。
2. 使用 zip 免安装包的部分用户，首次启动时可能出现闪退（错误码 0xc0000005），通常与系统缺少或版本过旧的 Microsoft Visual C++ 可再发行组件包（简称 VC++ Redist，即 VC 运行库）有关。建议改用 .exe 安装版，安装程序会自动完成运行库安装；如确需使用 zip 版，请先手动安装 [Microsoft Visual C++ 2015–2022 可再发行组件包（x64，14.40 及以上）](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version)后重新启动。
