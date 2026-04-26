---
tags: [aosp, class, app]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/core/java/android/app/ActivityThread.java
created: 2026-04-26
---

# ActivityThread

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/core/java/android/app/ActivityThread.java`
- **Android 版本**: Android 15
- **继承关系**: `ActivityThread`（非继承类，但持有 `ApplicationThread` 内部类作为 Binder 服务端）

## 核心职责
`ActivityThread` 是 **应用进程的入口和主线程调度中心**。每个应用进程都有且只有一个 `ActivityThread` 实例，它负责与 AMS 通信、接收生命周期回调、管理 Activity 和 Application 的生命周期。

| 职责 | 说明 |
|------|------|
| 主线程 Looper | 持有 `Looper`，处理主线程消息队列 |
| AMS 通信 | 通过 `ApplicationThread` 接收 AMS 的跨进程调用 |
| Activity 生命周期 | 调度 `onCreate` / `onStart` / `onResume` / `onPause` / `onStop` / `onDestroy` |
| Application 管理 | 创建和管理 `Application` 实例 |
| Instrumentation | 持有 `Instrumentation`，代理生命周期方法 |
| 资源管理 | 管理 `LoadedApk`、`Resources`、`AssetManager` |
| ContentProvider | 启动和管理 ContentProvider |

## 核心成员

### 关键字段
| 类型 | 名称 | 说明 |
|------|------|------|
| `static ActivityThread` | `sCurrentActivityThread` | 当前进程的 ActivityThread 单例 |
| `Instrumentation` | `mInstrumentation` | 测试和生命周期代理 |
| `Looper` | `mLooper` | 主线程 Looper |
| `Application` | `mInitialApplication` | 当前 Application |
| `ArrayMap<IBinder, ActivityClientRecord>` | `mActivities` | 所有存活的 Activity |
| `ArrayMap<String, WeakReference<LoadedApk>>` | `mPackages` | 已加载的 APK |
| `H` | `mH` | Handler，处理 AMS 发来的消息 |
| `ClientTransactionHandler` | `mTransactionHandler` | 处理事务（Android 9+ 引入） |

### 关键内部类
| 类名 | 说明 |
|------|------|
| `ApplicationThread` | 继承 `IApplicationThread.Stub`，AMS 调用的 Binder 服务端 |
| `ActivityClientRecord` | 应用侧对 Activity 的封装，持有 Activity 实例和状态 |
| `H` | Handler，处理 `LAUNCH_ACTIVITY`、`RESUME_ACTIVITY`、`PAUSE_ACTIVITY` 等消息 |
| `ProviderClientRecord` | ContentProvider 的客户端封装 |

### 关键方法
| 方法 | 说明 |
|------|------|
| `main(String[])` | 应用进程入口，创建 ActivityThread 并启动 Looper |
| `attach(boolean, long)` | 绑定到 AMS，调用 `attachApplication()` |
| `handleLaunchActivity(ActivityClientRecord, ...)` | 处理 Activity 启动 |
| `performLaunchActivity(ActivityClientRecord, Intent)` | 真正创建并启动 Activity |
| `handleResumeActivity(IBinder, ...)` | 处理 onResume，触发窗口显示 |
| `handlePauseActivity(IBinder, ...)` | 处理 onPause |
| `handleStopActivity(IBinder, ...)` | 处理 onStop |
| `handleDestroyActivity(IBinder, ...)` | 处理 onDestroy |

## 主线程消息类型

```java
// frameworks/base/core/java/android/app/ActivityThread.java
class H extends Handler {
    public static final int BIND_APPLICATION        = 110;
    public static final int EXIT_APPLICATION        = 111;
    public static final int RECEIVER                = 113;
    public static final int CREATE_SERVICE          = 114;
    public static final int SERVICE_ARGS            = 115;
    public static final int STOP_SERVICE            = 116;
    public static final int CONFIGURATION_CHANGED   = 118;
    public static final int CLEAN_UP_CONTEXT        = 119;
    public static final int GC_WHEN_IDLE            = 120;
    public static final int BIND_SERVICE            = 121;
    public static final int UNBIND_SERVICE          = 122;
    public static final int DUMP_SERVICE            = 123;
    public static final int REMOVE_PROVIDER         = 131;
    public static final int DISPATCH_PACKAGE_BROADCAST = 133;
    public static final int DUMP_PROVIDER           = 145;
    public static final int UNSTABLE_PROVIDER_DIED  = 142;
    public static final int INSTALL_PROVIDER        = 145; // 注意版本差异
    public static final int EXECUTE_TRANSACTION     = 159; // Android 9+ 事务机制
}
```

## 关键源码片段

### 应用进程入口 main
```java
// frameworks/base/core/java/android/app/ActivityThread.java
public static void main(String[] args) {
    // ...
    Looper.prepareMainLooper();
    
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);
    
    if (sMainThreadHandler == null) {
        sMainThreadHandler = thread.getHandler();
    }
    
    Looper.loop();
    // ...
}
```

### attach 到 AMS
```java
private void attach(boolean system, long startSeq) {
    // ...
    final IActivityManager mgr = ActivityManager.getService();
    mgr.attachApplication(mAppThread, startSeq);
    // ...
}
```

### performLaunchActivity
```java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // 1. 创建 Activity 实例
    java.lang.ClassLoader cl = appContext.getClassLoader();
    activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
    
    // 2. attach（创建 PhoneWindow、WindowManager）
    activity.attach(...);
    
    // 3. onCreate
    mInstrumentation.callActivityOnCreate(activity, r.state);
    
    // 4. onStart
    activity.performStart("performLaunchActivity");
    
    return activity;
}
```

### handleResumeActivity
```java
@Override
public void handleResumeActivity(IBinder token, boolean finalStateRequest,
        boolean isForward, String reason) {
    // 1. 执行 onResume
    final ActivityClientRecord r = performResumeActivity(token, finalStateRequest, reason);
    
    // 2. 添加窗口到 WMS
    final Activity a = r.activity;
    if (r.window == null && !a.mFinished && willBeVisible) {
        r.window = r.activity.getWindow();
        View decor = r.window.getDecorView();
        ViewManager wm = a.getWindowManager();
        wm.addView(decor, l);  // <-- 触发 WMS
    }
    
    // 3. 执行 onPostResume
    r.activity.onPostResume();
}
```

## 关联流程
- [[04-Flows/Activity启动流程|Activity 启动流程]] — 核心执行者（应用侧）
- [[04-Flows/应用进程启动流程|应用进程启动流程]] — `main()` 是进程入口
- [[03-Classes/Instrumentation|Instrumentation]] — 生命周期代理
- [[03-Classes/ViewRootImpl|ViewRootImpl]] — `wm.addView()` 后触发的绘制

## 疑问 / TODO
- [ ] `ClientTransaction` 机制（Android 9+）如何替代旧的 Handler 消息？
- [ ] `ActivityClientRecord` 和系统侧的 `ActivityRecord` 如何对应？
- [ ] `LoadedApk` 的加载和资源管理细节？
