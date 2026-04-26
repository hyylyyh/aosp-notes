---
tags: [aosp, pms, system]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java
created: 2026-04-26
---

# PackageManagerService

## 概述
PMS 负责应用包的管理，包括 APK 解析、权限管理、组件注册、安装/卸载等。

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/pm/PackageManagerService.java`
- **Android 版本**: Android 15

## 核心职责
| 职责 | 说明 |
|------|------|
| APK 解析 | 解析 AndroidManifest.xml |
| 权限管理 | 权限申请、授予、检查 |
| 组件注册 | Activity/Service/Broadcast/Provider |
| 安装/卸载 | APK 安装、更新、卸载 |
| 签名验证 | APK 签名验证 |

## 子模块笔记
- 

## 关键流程
- [[04-Flows/APK安装流程|APK 安装流程]]
- [[04-Flows/应用启动流程|应用启动流程]]

## 参考
- 
