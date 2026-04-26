---
tags: [aosp, binder, system]
android_version: Android 15
source_path: ~/root_dir/frameworks/native/libs/binder
created: 2026-04-26
---

# Binder 机制

## 概述
Binder 是 Android 专属的进程间通信（IPC）机制，基于 OpenBinder 实现，采用 C/S 架构。

## 基本信息
- **Native 源码路径**: `~/root_dir/frameworks/native/libs/binder`
- **Java 源码路径**: `~/root_dir/frameworks/base/core/java/android/os/`
- **Android 版本**: Android 15

## 核心组件
| 组件 | 类/接口 | 说明 |
|------|---------|------|
| IBinder | 接口 | Binder 对象基接口 |
| BBinder | Native | Server 端 Binder 实体 |
| BpBinder | Native | Client 端 Binder 代理 |
| BinderProxy | Java | Java 层代理 |
| Parcel | 类 | 跨进程数据载体 |

## 子模块笔记
- 

## 关键流程
- [[04-Flows/Binder通信流程|Binder 通信流程]]
- [[04-Flows/服务注册与查询|服务注册与查询]]

## 参考
- 
