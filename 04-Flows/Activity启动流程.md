---
tags: [aosp, flow, ams, activity]
system: AMS
android_version: Android 15
created: 2026-04-26
---

# Activity 启动流程

## 触发条件
- [ ] 用户点击桌面图标 / 通知
- [ ] `startActivity()` / `startActivityForResult()`
- [ ] 系统服务隐式拉起（如广播接收后启动）
- [ ] `Activity` 内部 `finish()` 后返回到上一个 Activity

## 时序图

```mermaid
sequenceDiagram
    actor User
    participant App as App Process
    participant ATM as ActivityTaskManagerService
    participant AS as ActivityStarter
    participant RWC as RootWindowContainer
    participant Task as Task
    participant ATS as ActivityTaskSupervisor
    participant AM as ActivityManagerService
    participant Zygote
    participant AT as ActivityThread
    participant WMS as WindowManagerService
    participant SF as SurfaceFlinger

    User->>App: 点击图标 / startActivity()
    App->>App: Instrumentation.execStartActivity()
    App->>ATM: startActivity()
    ATM->>AS: execute()
    AS->>RWC: 查找目标 Task
    AS->>Task: 获取/创建 Task（原 ActivityStack 职责）
    AS->>AS: 判断进程是否存在

    alt 进程不存在（冷启动）
        AS->>AM: startProcessAsync()
        AM->>Zygote: fork 新进程
        Zygote-->>AM: 进程创建完成
        AM->>AT: attachApplication()
        AT-->>AM: bindApplication 完成
        AM->>ATS: realStartActivityLocked()
    else 进程已存在（热启动）
        AS->>ATS: realStartActivityLocked()
    end

    ATS->>AT: scheduleLaunchActivity()
    AT->>AT: handleLaunchActivity()
    AT->>AT: performLaunchActivity()
    AT->>AT: Instrumentation.newActivity()
    AT->>AT: Activity.attach()
    AT->>AT: Activity.onCreate()
    AT->>AT: Activity.onStart()
    AT->>AT: Activity.onResume()
    AT->>AT: handleResumeActivity()
    AT->>WMS: addView() / WindowManager.addView()
    WMS->>WMS: ViewRootImpl.setView()
    WMS->>WMS: requestLayout()
    WMS->>WMS: performTraversals()
    WMS->>WMS: measure → layout → draw
    WMS->>SF: 提交 Buffer
    SF-->>User: 合成显示到屏幕
```

## 涉及类

| 类名 | 路径 | 职责 |
|------|------|------|
| `Instrumentation` | `frameworks/base/core/java/android/app/Instrumentation.java` | 应用端Activity生命周期钩子 |
| `ActivityTaskManagerService` | `frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java` | AMS中管理Activity任务栈的服务 |
| `ActivityStarter` | `frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java` | 负责启动Activity的核心逻辑 |
| `RootWindowContainer` | `frameworks/base/services/core/java/com/android/server/wm/RootWindowContainer.java` | 管理所有DisplayContent和窗口层级 |
| `ActivityTaskSupervisor` | `frameworks/base/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java` | 管理Activity启动状态机 |
| `ProcessList` | `frameworks/base/services/core/java/com/android/server/am/ProcessList.java` | 进程管理、OOM优先级 |
| `ActivityThread` | `frameworks/base/core/java/android/app/ActivityThread.java` | 应用主线程，处理生命周期回调 |
| `ViewRootImpl` | `frameworks/base/core/java/android/view/ViewRootImpl.java` | View树的根，负责绘制流程 |

## 关键日志

```log
# AMS 侧：开始启动
ActivityTaskManager: START u0 {act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER]...} from uid 1000

# 进程不存在，启动新进程
ActivityManager: Start proc 1234:com.example.app/u0a123 for activity {com.example.app/.MainActivity}

# App 进程 attach
ActivityManager: New app record ProcessRecord{... com.example.app}

# 真正启动 Activity
ActivityTaskManager: ACT-Launching activity com.example.app/.MainActivity

# 窗口添加
WindowManager: ADD starting com.example.app/.MainActivity
WindowManager: finishDrawingWindow: ...
```

## 源码追踪

### 1. 应用端入口

```java
// frameworks/base/core/java/android/app/Activity.java
@Override
public void startActivity(Intent intent) {
    startActivity(intent, null);
}

@Override
public void startActivity(Intent intent, @Nullable Bundle options) {
    if (options != null) {
        startActivityForResult(intent, -1, options);
    } else {
        startActivityForResult(intent, -1);
    }
}
```

### 2. Instrumentation 中转

```java
// frameworks/base/core/java/android/app/Instrumentation.java
public ActivityResult execStartActivity(
        Context who, IBinder contextThread, IBinder token, Activity target,
        Intent intent, int requestCode, Bundle options) {
    // ...
    int result = ActivityTaskManager.getService().startActivity(
        whoThread, who.getBasePackageName(), who.getAttributionTag(),
        intent, intent.resolveTypeIfNeeded(who.getContentResolver()),
        token, target != null ? target.mEmbeddedID : null,
        requestCode, 0, null, options);
    // ...
}
```

### 3. AMS 核心：ActivityStarter

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java
int execute() {
    // ...
    return executeRequest(mRequest);
}

private int executeRequest(Request request) {
    // 1. 解析Intent，查找目标Activity
    // 2. 检查权限
    // 3. 查找/创建 Task
    // 4. 判断进程是否存在
    // 5. 如果不存在，调用 startProcessAsync()
    // 6. 如果存在，直接 realStartActivityLocked()
}
```

### 4. 进程启动

```java
// frameworks/base/services/core/java/com/android/server/am/ProcessList.java
boolean startProcessLocked(...) {
    // ...
    final Message msg = mPidsSelfLocked.obtainMessage(
            PROC_START_MSG, app.processName, app.uid, app);
    mService.mProcessStarter.startProcess(...)
    // ...
}
```

### 5. 应用进程 attach

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private void attach(boolean system, long startSeq) {
    // ...
    final IActivityManager mgr = ActivityManager.getService();
    mgr.attachApplication(mAppThread, startSeq);
    // ...
}
```

### 6. AMS 侧 attachApplication

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
@Override
public final void attachApplication(IApplicationThread thread, long startSeq) {
    synchronized (mGlobalLockWithoutBoost) {
        attachApplicationLocked(thread, startSeq);
    }
}

private boolean attachApplicationLocked(@NonNull IApplicationThread thread, long startSeq) {
    // ...
    if (app.mActivities.size() > 0) {
        mTaskSupervisor.realStartActivityLocked(...);
    }
    // ...
}
```

### 7. 真正启动 Activity

```java
// frameworks/base/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java
boolean realStartActivityLocked(ActivityRecord r, WindowProcessController proc,
        boolean andResume, boolean checkConfig) throws RemoteException {
    // ...
    proc.getThread().scheduleLaunchActivity(new Intent(r.intent), ...);
    // ...
}
```

### 8. 应用端处理 Launch

```java
// frameworks/base/core/java/android/app/ActivityThread.java
@Override
public final void scheduleLaunchActivity(Intent intent, IBinder token, int ident,
        ActivityInfo info, Configuration curConfig, ... ) {
    ActivityClientRecord r = new ActivityClientRecord();
    // ...
    sendMessage(H.LAUNCH_ACTIVITY, r);
}

public Activity handleLaunchActivity(ActivityClientRecord r,
        PendingTransactionActions pendingActions, Intent customIntent) {
    // ...
    final Activity a = performLaunchActivity(r, customIntent);
    // ...
    return a;
}

private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // 1. 创建 Activity 实例
    java.lang.ClassLoader cl = appContext.getClassLoader();
    activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);

    // 2. attach
    activity.attach(appContext, this, getInstrumentation(), r.token,
            r.ident, app, r.intent, r.activityInfo, title, r.parent,
            r.embeddedID, r.lastNonConfigurationInstances, config,
            r.referrer, r.voiceInteractor, window, r.activityConfigCallback,
            r.assistToken);

    // 3. onCreate
    if (r.isPersistable()) {
        mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);
    } else {
        mInstrumentation.callActivityOnCreate(activity, r.state);
    }

    // 4. onStart
    if (!r.activity.mFinished) {
        activity.performStart("handleLaunchActivity");
        r.setState(ON_START);
    }
    // ...
}
```

### 9. onResume 与窗口显示

```java
// frameworks/base/core/java/android/app/ActivityThread.java
@Override
public void handleResumeActivity(IBinder token, boolean finalStateRequest,
        boolean isForward, String reason) {
    // ...
    // 执行 onResume
    final ActivityClientRecord r = performResumeActivity(token, finalStateRequest, reason);

    // 获取 WindowManager
    final Activity a = r.activity;
    if (r.window == null && !a.mFinished && willBeVisible) {
        r.window = r.activity.getWindow();
        View decor = r.window.getDecorView();
        decor.setVisibility(View.INVISIBLE);
        ViewManager wm = a.getWindowManager();
        WindowManager.LayoutParams l = r.window.getAttributes();
        a.mDecor = decor;
        l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
        // ...
        wm.addView(decor, l);  // <-- 这里触发 WMS 添加窗口
    }
    // ...
}
```

## 版本差异

| 版本 | 变化 |
|------|------|
| Android 15 | 移除 `ActivityStack`、`TaskRecord`、`ActivityStackSupervisor`；`Task` 全面接管栈管理职责；`ActivityTaskSupervisor` 精简状态机；继续优化启动延迟，引入改进的预加载机制 |
| Android 14 | 后台Activity启动限制增强；引入了更严格的 `LAUNCH_BACKGROUND_ACTIVITY` 权限检查 |
| Android 13 | 分区存储进一步收紧；Notification trampoline 限制（禁止从通知 Service/Broadcast 直接启动 Activity）|
| Android 12 (S) | `SplashScreen` API 正式化；后台启动限制初版；WindowContext 引入 |
| Android 11 (R) | 一次性权限；分区存储强制执行；后台定位限制 |
| Android 10 (Q) | 手势导航；暗黑模式；分区存储引入 |

## 关联笔记
- [[02-Systems/AMS/ActivityManagerService|AMS - ActivityManagerService]]
- [[02-Systems/WMS/WindowManagerService|WMS - WindowManagerService]]
- [[03-Classes/ActivityRecord|ActivityRecord 类分析]]
- [[03-Classes/ActivityStarter|ActivityStarter 类分析]]
- [[03-Classes/ActivityThread|ActivityThread 类分析]]
- [[03-Classes/ViewRootImpl|ViewRootImpl 类分析]]
- [[03-Classes/Task|Task 类分析（原 ActivityStack）]]
- [[04-Flows/窗口添加流程|窗口添加流程]]
- [[04-Flows/应用进程启动流程|应用进程启动流程]]
