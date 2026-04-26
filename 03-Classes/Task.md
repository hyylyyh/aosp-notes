---
tags: [aosp, class, ams]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/services/core/java/com/android/server/wm/Task.java
created: 2026-04-26
---

# Task（原 ActivityStack）

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/services/core/java/com/android/server/wm/Task.java`
- **Android 版本**: Android 15
- **继承关系**: `Task extends TaskFragment extends WindowContainer<WindowContainer>`
- **历史背景**: 在 Android 12 之前，此类职责由 `ActivityStack` 承担，后被合并到 `Task`

## 核心职责
`Task` 是 **Activity 任务栈的系统侧抽象**。它维护了一个有序的 `ActivityRecord` 列表，管理 Activity 的后退栈（Back Stack）行为，决定用户按返回键时的导航路径。

| 职责 | 说明 |
|------|------|
| Activity 栈管理 | 维护 `ActivityRecord` 列表，管理入栈/出栈 |
| 返回导航 | 决定按返回键时销毁哪个 Activity |
| Task 复用 | 根据 `taskAffinity` 和 `launchMode` 复用已有 Task |
| 窗口层级 | 继承 `WindowContainer`，参与窗口层级（Z-Order）管理 |
| 多窗口支持 | 管理分屏、画中画、自由窗口模式下的 Task 边界 |
| 最近任务 | 与 `RecentTasks` 交互，出现在最近任务列表 |

## 核心成员

### 关键字段
| 类型 | 名称 | 说明 |
|------|------|------|
| `int` | `mTaskId` | 全局唯一的 Task ID |
| `String` | `affinity` | Task 的 affinity，用于 Task 分组 |
| `Intent` | `intent` | 创建该 Task 的根 Intent |
| `ComponentName` | `realActivity` | 根 Activity 的 Component |
| `int` | `mUserId` | 所属用户 ID |
| `boolean` | `mReuseTask` | 是否被复用 |
| `boolean` | `mNeverRelinquishIdentity` | 是否保持 Task 身份 |
| `int` | `mLockTaskAuth` | 锁定任务模式授权状态 |
| `ActivityRecord` | `mRootActivity` | 该 Task 的根 Activity |
| `TaskFragment` | `mTaskFragment` | 子 TaskFragment |

### 关键方法
| 方法 | 说明 |
|------|------|
| `getTopMostActivity()` | 获取栈顶 ActivityRecord |
| `getBottomMostActivity()` | 获取栈底 ActivityRecord |
| `addChild(WindowContainer, int)` | 添加 ActivityRecord 到栈 |
| `removeChild(ActivityRecord)` | 移除 ActivityRecord |
| `performClearTask(String, int)` | 清除 Task 中匹配的 Activity |
| `moveToFront(String)` | 将 Task 移到前台 |
| `moveToBack(String)` | 将 Task 移到后台 |
| `setWindowingMode(int)` | 设置窗口模式（全屏/分屏/PIP/自由窗口）|
| `getWindowingMode()` | 获取当前窗口模式 |
| `setBounds(Rect)` | 设置 Task 边界（多窗口）|

## 窗口模式（WindowingMode）

| 模式 | 常量 | 说明 |
|------|------|------|
| 全屏 | `WINDOWING_MODE_FULLSCREEN` | 默认模式 |
| 分屏 | `WINDOWING_MODE_SPLIT_SCREEN` | 左右/上下分屏 |
| 画中画 | `WINDOWING_MODE_PINNED` | PIP 模式 |
| 自由窗口 | `WINDOWING_MODE_FREEFORM` | 可缩放窗口（平板/桌面）|
| 多窗口 | `WINDOWING_MODE_MULTI_WINDOW` | 通用多窗口 |

## 层级结构

```
RootWindowContainer
    └── DisplayContent
            └── TaskDisplayArea
                    └── Task (原 ActivityStack)
                            └── TaskFragment
                                    └── ActivityRecord
```

## 关键源码片段

### 获取栈顶 Activity
```java
// frameworks/base/services/core/java/com/android/server/wm/Task.java
ActivityRecord getTopMostActivity() {
    for (int i = mChildren.size() - 1; i >= 0; i--) {
        final WindowContainer child = mChildren.get(i);
        if (child.asTaskFragment() != null) {
            final ActivityRecord r = child.asTaskFragment().getTopNonFinishingActivity();
            if (r != null) return r;
        } else if (child.asActivityRecord() != null) {
            final ActivityRecord r = child.asActivityRecord();
            if (!r.finishing) return r;
        }
    }
    return null;
}
```

### Task 复用检查
```java
static Task findOrCreateRootTask(...) {
    // 1. 根据 taskAffinity 查找已有 Task
    // 2. 检查 launchMode 和 flags
    // 3. 如果找到则复用，否则创建新 Task
}
```

### 清除 Task
```java
ActivityRecord performClearTask(String className, int flags) {
    // 从栈顶开始遍历，清除匹配的 Activity
    // 处理 CLEAR_TOP、CLEAR_TASK 等 flags
}
```

## 版本差异与架构演进

### Android 13 → Android 15 的移除

| 旧类 (Android 13) | 新类 (Android 15) | 变更说明 |
|-------------------|-------------------|----------|
| `ActivityStack.java` | **已移除** | 职责完全合并到 `Task.java` |
| `ActivityStackSupervisor.java` | `ActivityTaskSupervisor.java` | 类名变更，职责精简 |
| `TaskRecord.java` | **已移除** | 合并到 `Task.java`，`Task` 自身承担记录职责 |

> **注意**: 在 Android 13 源码中搜索 `ActivityStack` 仍能命中大量代码；到 AOSP 15 中该类已彻底删除，`grep -r "class ActivityStack" frameworks/base/services/core/java/com/android/server/wm/` 返回空。

### 与旧架构对比

| 特性 | 旧架构 (Android 13) | 新架构 (AOSP 15) |
|------|---------------------|------------------|
| 类名 | `ActivityStack` | `Task` |
| 父类 | 独立类 | `extends TaskFragment` |
| 层级 | `ActivityStack → TaskRecord → ActivityRecord` | `Task → TaskFragment → ActivityRecord` |
| 窗口管理 | 通过 `ActivityStackSupervisor` | 直接继承 `WindowContainer` |
| 多窗口 | 辅助类支持 | 原生支持 `WindowingMode` |

## 关联流程
- [[04-Flows/Activity启动流程|Activity 启动流程]] — `ActivityStarter` 决定放入哪个 Task
- [[04-Flows/返回键处理流程|返回键处理流程]] — `Task` 决定出栈顺序
- [[03-Classes/ActivityRecord|ActivityRecord]] — Task 管理的元素
- [[03-Classes/ActivityStarter|ActivityStarter]] — 创建/选择 Task
- [[03-Classes/RootWindowContainer|RootWindowContainer]] — Task 的父容器

## 疑问 / TODO
- [ ] `TaskFragment` 的具体职责？与 `Task` 的分工边界？
- [ ] `taskAffinity` 匹配逻辑的完整规则？
- [ ] 多窗口模式下 `Task` 的 `setBounds` 与 WMS 的协作？
