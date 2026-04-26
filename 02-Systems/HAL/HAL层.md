---
tags: [aosp, hal, system]
android_version: Android 15
source_path: ~/root_dir/hardware/interfaces
created: 2026-04-26
---

# HAL 层

## 概述
HAL（Hardware Abstraction Layer）是硬件抽象层，为 Android Framework 提供统一的硬件访问接口。

## 基本信息
- **HIDL 接口路径**: `~/root_dir/hardware/interfaces`
- **AIDL HAL 路径**: `~/root_dir/hardware/interfaces`
- **Vendor 实现路径**: `~/root_dir/hardware/`
- **Android 版本**: Android 15

## HAL 类型
| 类型 | 说明 |
|------|------|
| Binderized HAL | 独立进程，通过 Binder IPC |
| Passthrough HAL | 共享进程，直接调用 |
| Same-Process HAL | 同一进程内 |

## 核心 HAL
| HAL 名称 | 接口路径 | 说明 |
|----------|----------|------|
| graphics.composer | `hardware/interfaces/graphics/composer/` | 显示合成 |
| power | `hardware/interfaces/power/` | 电源管理 |
| sensors | `hardware/interfaces/sensors/` | 传感器 |

## 子模块笔记
- 

## 参考
- 
