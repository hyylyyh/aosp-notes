---
tags: [aosp, class, ams]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java
created: 2026-04-26
---

# ActivityStarter

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java`
- **Android 版本**: Android 15
- **继承关系**: 无（工具类 / 状态机类）

## 核心职责
`ActivityStarter` 是 **Activity 启动流程的核心决策引擎**。它负责从解析 Intent 到最终确定是否真正启动 Activity 的全过程，包含权限检查、Task 管理、进程判断等关键逻辑。

| 职责 | 说明 |
|------|------|
| Intent 解析 | 通过 `PackageManager` 解析目标 Component |
| 权限检查 | 检查调用方是否有权限启动目标 Activity |
| Task 策略 | 决定 Activity 放入哪个 `Task`，是否新建 Task |
| 启动模式处理 | 处理 `singleTop`、`singleTask`、`singleInstance` 等 |
| 进程判断 | 判断目标应用进程是否存在，决定冷启动或热启动 |
| 回调执行 | 调用 `ActivityTaskSupervisor.realStartActivityLocked()` |

## 核心成员

### 关键内部类
| 类名 | 说明 |
|------|------|
| `Request` | 封装一次启动请求的所有参数（caller、intent、userId 等） |
| `DefaultFactory` | 创建 ActivityStarter 实例的工厂 |

### 关键字段
| 类型 | 名称 | 说明 |
|------|------|------|
| `ActivityTaskManagerService` | `mService` | ATMService 引用 |
| `RootWindowContainer` | `mRootWindowContainer` | 窗口容器根 |
| `ActivityRecord` | `mStartActivity` | 本次要启动的目标 ActivityRecord |
| `Task` | `mTargetTask` | 目标 Task |
| `int` | `mLaunchFlags` | Intent 的 launch flags |
| `int` | `mLaunchMode` | Activity 的 launchMode |

### 关键方法
| 方法 | 说明 |
|------|------|
| `execute()` | 入口方法，调用 `executeRequest()` |
| `executeRequest(Request)` | 核心逻辑：解析 → 检查 → 决策 |
| `startActivityUnchecked()` | 不做额外检查的启动（内部调用） |
| `computeLaunchingTaskFlags()` | 计算 Task 相关的 launch flags |
| `setInitialState()` | 初始化启动状态 |
| `recycleTask()` | 复用已有 Task |
| `deliverNewIntent()` | 对于 singleTop 等模式，传递新 Intent |

## 启动模式处理

| LaunchMode | 行为 |
|-----------|------|
| `standard` | 每次新建 ActivityRecord，放入当前 Task |
| `singleTop` | 栈顶是同一类型则复用，否则新建 |
| `singleTask` | 全局唯一 Task，复用已有或新建 Task |
| `singleInstance` | 独占一个 Task，不与其他 Activity 共存 |

## 关键源码片段

### 入口 execute
```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java
int execute() {
    // ...
    return executeRequest(mRequest);
}
```

### 核心决策流程
```java
private int executeRequest(Request request) {
    // 1. 解析 Intent，获取 ActivityInfo
    // 2. 检查调用者权限
    // 3. 检查 Intent 防火墙 (Intent Firewall)
    // 4. 获取/创建 ActivityRecord
    // 5. 计算 LaunchFlags 和 Task 策略
    // 6. 判断进程是否存在
    // 7. 调用 realStartActivityLocked() 或 startProcessAsync()
}
```

### Task 复用逻辑
```java
private int startActivityUnchecked(...) {
    // ...
    // 根据 launchMode 和 flags 决定：
    // - 复用已有 Task
    // - 新建 Task
    // - 放入当前 Task
    // ...
}
```

## 关联流程
- [[04-Flows/Activity启动流程|Activity 启动流程]] — 核心执行者
- [[03-Classes/ActivityRecord|ActivityRecord]] — 创建的启动目标
- [[03-Classes/Task|Task]] — Task 策略决策对象
- [[03-Classes/ActivityTaskSupervisor|ActivityTaskSupervisor]] — 最终调用者

## 疑问 / TODO
- [ ] `executeRequest` 中各阶段的错误码具体含义？
- [ ] `computeLaunchingTaskFlags` 的 flags 组合逻辑？
- [ ] 多窗口/分屏场景下的 Task 选择策略？
