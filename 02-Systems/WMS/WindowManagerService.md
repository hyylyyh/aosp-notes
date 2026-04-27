---
tags: [aosp, wms, system, interview]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java
created: 2026-04-26
updated: 2026-04-27
---

# WindowManagerService

## 概述
WMS 负责 Android 系统中所有窗口的管理，包括窗口的添加、删除、更新、层级（Z-Order）以及动画等。它是连接应用窗口与 SurfaceFlinger 的桥梁。

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java`
- **Android 版本**: Android 15
- **继承关系**: `WindowManagerService extends IWindowManager.Stub`

## 核心职责
| 职责 | 说明 |
|------|------|
| 窗口管理 | 添加、删除、更新窗口 |
| 层级管理 | Z-Order、WindowContainer 层级树 |
| 动画管理 | 过渡动画、应用启动动画、窗口动画 |
| 输入事件分发 | 与 Input 系统协作，确定事件投递目标窗口 |
| 屏幕旋转 | Orientation 管理、Configuration 更新 |
| Surface 管理 | 为窗口创建 SurfaceControl，与 SurfaceFlinger 协作 |

## 核心面试题详解

### 1. Window、WindowManager、WMS 三者的关系

| 层级 | 代表 | 实际对象 | 职责 |
|------|------|---------|------|
| **抽象层** | `Window` | `PhoneWindow` | 代表窗口的**内容和属性**，持有 `DecorView` |
| **应用层接口** | `WindowManager` | `WindowManagerImpl` → `WindowManagerGlobal` | 应用端操作窗口的接口 |
| **系统服务** | `WMS` | `WindowManagerService` | 管理所有窗口的层级、大小、动画 |

**关系图**：
```
Activity
  └── PhoneWindow (Window)
        ├── DecorView (View 树根)
        └── WindowManagerImpl (WindowManager)
              └── WindowManagerGlobal (单例)
                    └── Binder → WMS
                          └── WindowState (系统侧窗口描述)
                                └── SurfaceControl → SurfaceFlinger Layer
```

**一个 Activity 对应的链条**：
`Activity` → `PhoneWindow` → `DecorView` → `ViewRootImpl` → `WindowManagerGlobal.addView()` → `WMS.addWindow()` → 创建 `WindowState` → 创建 `SurfaceControl` → SurfaceFlinger 创建 `Layer`

> 一个 Activity 一个 `PhoneWindow`，一个 `PhoneWindow` 一个 `DecorView`，一个 `DecorView` 一个 `ViewRootImpl`，一个 `ViewRootImpl` 对应 WMS 中一个 `WindowState`。

---

### 2. WindowToken、WindowState 是什么？

**`WindowToken`**：
- WMS 中用于**标识窗口的所有者**，是逻辑分组概念
- 每个 `WindowToken` 可持有多个 `WindowState`
- 常见子类：
  - `AppWindowToken`：代表一个 Activity
  - `WallpaperWindowToken`：壁纸
  - `ImeWindowToken`：输入法

```java
class WindowToken extends WindowContainer<WindowState> {
    IBinder token;      // 唯一标识，如 Activity 的 token
    int windowType;     // 窗口类型
    boolean paused;     // 是否暂停
}
```

**`WindowState`**：
- WMS 中对一个窗口的**完整描述**，相当于系统侧的"窗口档案"
- 包含：位置、大小、层级、可见性、Surface、动画状态、输入通道等

```java
class WindowState extends WindowContainer<WindowState> {
    final IWindow mClient;              // 指向应用侧 ViewRootImpl.W
    final WindowToken mToken;           // 所属 WindowToken
    final WindowManager.LayoutParams mAttrs;
    int mLayer;                          // Z-Order
    SurfaceControl mSurfaceControl;      // SurfaceFlinger Layer 控制
}
```

**关系**：
```
WindowToken (AppWindowToken - Activity)
    ├── WindowState (主窗口)
    ├── WindowState (Dialog)
    └── WindowState (PopupWindow)
```

> `WindowToken` 是"户口本"，`WindowState` 是"户口上的每个人"。Activity 的 `token` 在 `ActivityRecord` 创建时生成，贯穿 AMS 和 WMS。

---

### 3. SurfaceFlinger 和 WMS 是怎么协作的？

**职责分离**：

| 组件 | 负责 | 不关心 |
|------|------|--------|
| **WMS** | 窗口位置、大小、层级、可见性、动画、焦点 | 具体像素怎么绘制 |
| **SurfaceFlinger** | 把多个 Surface（Layer）合成到屏幕 | 窗口属于哪个应用 |

**协作流程**：

```mermaid
sequenceDiagram
    participant App as 应用进程
    participant VR as ViewRootImpl
    participant WMS as WMS
    participant SF as SurfaceFlinger
    participant HWC as HWComposer

    Note over App,HWC: 窗口添加
    App->>VR: setView(decor, params)
    VR->>WMS: addToDisplay()
    WMS->>WMS: 创建 WindowState
    WMS->>WMS: 创建 SurfaceControl (Layer)
    WMS-->>VR: 返回 Surface

    Note over App,HWC: 绘制
    App->>VR: performTraversals()
    VR->>VR: measure → layout → draw
    VR->>SF: 提交 BufferQueue

    Note over App,HWC: 合成
    WMS->>SF: Transaction (位置/大小/可见性)
    SF->>SF: VSync 到来
    SF->>SF: 按 Z-Order 合成所有 Layer
    SF->>HWC: 送显
```

**关键点**：
1. **Surface 创建**：WMS 通过 `SurfaceControl` 向 SurfaceFlinger 申请 `Layer`
2. **WMS 控制布局**：计算窗口位置、大小、透明度，通过 `SurfaceControl.Transaction` 提交给 SurfaceFlinger
3. **应用绘制内容**：`ViewRootImpl.performTraversals()` 绘制到 `Surface`，提交 `BufferQueue`
4. **SurfaceFlinger 合成**：每个 VSync 读取所有 Layer Buffer，按 Z-Order 合成，通过 `HWComposer` 送显

> WMS 是"导演"，决定每个演员站在哪、多大、谁在前；SurfaceFlinger 是"摄影师"，按导演要求把所有人拍进一张画面。

---

### 4. Activity 状态错乱问题分析框架

> 此为通用分析框架，需结合实际项目 case 补充。

**常见现象**：

| 现象 | 可能原因 |
|------|---------|
| onResume 后窗口不显示 | handleResumeActivity 中 wm.addView() 被异常跳过 |
| 旋转后状态丢失 | configChanges 未配置，或 onSaveInstanceState 未正确处理 |
| 快速切换闪退 | 生命周期并发，token 失效 |
| 多窗口/分屏异常 | Task 重构后窗口容器层级变化 |
| 后台启动失败 | Android 14+ 后台启动限制 |

**定位思路**：
1. `adb logcat | grep -E "ActivityTaskManager|WindowManager|AndroidRuntime"`
2. `dumpsys activity activities` 看 ActivityRecord 状态机
3. `dumpsys window windows` 看 WindowState 状态
4. 在 `ActivityThread.handleResumeActivity`、`Task`、`WindowState` 等位置断点

**关联笔记**
- [[04-Flows/窗口添加流程|窗口添加流程]]
- [[04-Flows/窗口刷新流程|窗口刷新流程]]
- [[03-Classes/ViewRootImpl|ViewRootImpl 类分析]]

## 子模块笔记
- 

## 关键流程
- [[04-Flows/窗口添加流程|窗口添加流程]]
- [[04-Flows/窗口刷新流程|窗口刷新流程]]
- [[04-Flows/屏幕旋转流程|屏幕旋转流程]]

## 参考
- 
