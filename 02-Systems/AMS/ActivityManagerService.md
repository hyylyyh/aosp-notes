---
tags: [aosp, ams, system]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java
created: 2026-04-26
---

# ActivityManagerService

## 概述
AMS 是 Android 最核心的系统服务之一，负责管理四大组件（Activity、Service、Broadcast、ContentProvider）的生命周期和调度。

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java`
- **Android 版本**: Android 15
- **继承关系**: `ActivityManagerService extends IActivityManager.Stub`

## 核心职责
| 职责 | 说明 |
|------|------|
| Activity 生命周期 | 启动、暂停、恢复、销毁 |
| Service 管理 | 启动、绑定、停止 |
| Broadcast 分发 | 有序/无序广播 |
| 进程管理 | OOM 优先级、进程启动/杀死 |
| 内存管理 | LRU、LowMemoryKiller |

## 子模块笔记
- 

## 关键流程
- [[04-Flows/Activity启动流程|Activity 启动流程]]
- [[04-Flows/Service启动流程|Service 启动流程]]
- [[04-Flows/Broadcast发送流程|Broadcast 发送流程]]

## 参考
- 
