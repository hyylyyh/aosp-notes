---
tags: [aosp, wms, system]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java
created: 2026-04-26
---

# WindowManagerService

## 概述
WMS 负责 Android 系统中所有窗口的管理，包括窗口的添加、删除、更新、层级（Z-Order）以及动画等。

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java`
- **Android 版本**: Android 15
- **继承关系**: `WindowManagerService extends IWindowManager.Stub`

## 核心职责
| 职责 | 说明 |
|------|------|
| 窗口管理 | 添加、删除、更新窗口 |
| 层级管理 | Z-Order、WindowContainer 层级 |
| 动画管理 | 过渡动画、应用启动动画 |
| 输入事件分发 | 与 Input 系统协作 |
| 屏幕旋转 | Orientation 管理 |

## 子模块笔记
- 

## 关键流程
- [[04-Flows/窗口添加流程|窗口添加流程]]
- [[04-Flows/窗口刷新流程|窗口刷新流程]]
- [[04-Flows/屏幕旋转流程|屏幕旋转流程]]

## 参考
- 
