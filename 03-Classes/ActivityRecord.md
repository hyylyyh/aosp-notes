---
tags: [aosp, class, ams]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
created: 2026-04-26
---

# ActivityRecord

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java`
- **Android 版本**: Android 15
- **继承关系**: `ActivityRecord extends WindowToken extends WindowContainer<WindowState>`
- **版本差异**: `WindowContainer` 层级在 AOSP 15 中已统一纳入 WM 包；Android 13 时部分逻辑分散在 `ActivityStack` 中，现全部由 `Task` + `ActivityRecord` 承担

## 核心职责
`ActivityRecord` 是 AMS/WMS 中对一个 **Activity 实例** 的系统侧抽象。每个启动的 Activity 在系统服务层都会对应一个 `ActivityRecord` 对象，负责维护该 Activity 的全部状态信息。

| 职责 | 说明 |
|------|------|
| 生命周期状态管理 | 维护 Activity 的当前状态（INITIALIZING → RESUMED → PAUSED → STOPPED → FINISHING） |
| 任务栈归属 | 记录所属 `Task`（原 ActivityStack）和 `TaskFragment` |
| 窗口管理 | 继承 `WindowToken`，作为 WMS 中该 Activity 窗口的标识 |
| 进程绑定 | 通过 `appToken` / `token` 绑定到应用进程的 `ActivityClientRecord` |
| 配置信息 | 持有 `ActivityInfo`、`Intent`、`Configuration` 等 |

## 核心成员

### 关键字段
| 类型 | 名称 | 说明 |
|------|------|------|
| `ActivityInfo` | `info` | AndroidManifest 中解析出的 Activity 信息 |
| `Intent` | `intent` | 启动该 Activity 的原始 Intent |
| `IBinder` | `appToken` | 应用进程侧 `Activity` 的 Binder token |
| `WindowProcessController` | `app` | 绑定的应用进程 |
| `Task` | `task` | 所属的任务 |
| `int` | `mUserId` | 所属用户 ID |
| `ActivityRecord.State` | `mState` | 当前生命周期状态 |
| `boolean` | `finishing` | 是否正在 finish |
| `boolean` | `visible` | 是否可见 |
| `boolean` | `fullscreen` | 是否全屏 |

### 关键方法
| 方法 | 说明 |
|------|------|
| `setState(State, String)` | 设置生命周期状态，触发状态转换 |
| `makeActiveIfNeeded(ActivityRecord)` | 判断是否需要设置为活跃状态 |
| `isFocusable()` | 是否可获取焦点 |
| `getUid()` / `getPid()` | 获取所属进程的 UID/PID |
| `createRemoteAnimationTarget()` | 创建远程动画目标 |

## 状态机

```
INITIALIZING → RESUMED → PAUSING → PAUSED → STOPPING → STOPPED → FINISHING
     ↑            ↓         ↓        ↓         ↓         ↓          ↓
     └────────────┴─────────┴────────┴─────────┴─────────┴──────────┘
     （任意状态可通过特定条件回到 RESUMED）
```

## 关键源码片段

### 状态定义
```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityRecord.java
enum State {
    INITIALIZING,
    STARTED,
    RESUMED,
    PAUSING,
    PAUSED,
    STOPPING,
    STOPPED,
    FINISHING,
    DESTROYING,
    DESTROYED,
    RESTARTING_PROCESS
}
```

### 构造与初始化
```java
static ActivityRecord getTaskTopActivity(...) {
    // 从 Task 顶部获取 ActivityRecord
}

private ActivityRecord(ActivityTaskManagerService _service, ...) {
    super(_service.mWindowManager, binder, type, true, ...);
    // ...
    mState = INITIALIZING;
}
```

## 关联流程
- [[04-Flows/Activity启动流程|Activity 启动流程]] — 启动过程中创建 ActivityRecord
- [[04-Flows/Activity销毁流程|Activity 销毁流程]] — finish 时状态变化
- [[04-Flows/窗口添加流程|窗口添加流程]] — 作为 WindowToken 参与窗口管理

## 疑问 / TODO
- [ ] `mState` 状态转换的完整条件是什么？
- [ ] `appToken` 与 `token` 的具体区别和使用场景？
- [ ] `makeActiveIfNeeded` 在多窗口场景下的行为？
