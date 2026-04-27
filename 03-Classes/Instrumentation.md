---
tags: [aosp, class, app, interview]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/core/java/android/app/Instrumentation.java
created: 2026-04-27
---

# Instrumentation

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/core/java/android/app/Instrumentation.java`
- **Android 版本**: Android 15
- **继承关系**: `Instrumentation`（无继承，可被测试框架继承）

## 核心职责
`Instrumentation` 是应用端的**生命周期代理和测试钩子**，每个 `ActivityThread` 持有一个实例。它负责代理 Application 和 Activity 的创建与生命周期调用。

| 职责 | 说明 |
|------|------|
| **创建 Activity** | 反射创建 Activity 实例 |
| **创建 Application** | 反射创建 Application 实例 |
| **代理生命周期** | 代理调用 onCreate / onStart / onResume / onPause / onStop / onDestroy |
| **性能监控** | 提供生命周期钩子供测试框架埋点 |
| **组件替换** | `newActivity()` 可被 override 返回自定义 Activity，用于插件化/热修复 |

## 核心方法

| 方法 | 说明 |
|------|------|
| `newActivity(ClassLoader, String, Intent)` | 反射创建 Activity 实例 |
| `newApplication(ClassLoader, String, Context)` | 反射创建 Application 实例 |
| `callApplicationOnCreate(Application)` | 代理调用 `Application.onCreate()` |
| `callActivityOnCreate(Activity, Bundle)` | 代理调用 `Activity.onCreate()` |
| `callActivityOnStart(Activity)` | 代理调用 `onStart()` |
| `callActivityOnResume(Activity)` | 代理调用 `onResume()` |
| `callActivityOnPause(Activity)` | 代理调用 `onPause()` |
| `callActivityOnStop(Activity)` | 代理调用 `onStop()` |
| `callActivityOnDestroy(Activity)` | 代理调用 `onDestroy()` |

## 关键源码

### 创建 Activity
```java
// frameworks/base/core/java/android/app/Instrumentation.java
public Activity newActivity(ClassLoader cl, String className,
        Intent intent) throws InstantiationException, ... {
    return (Activity) cl.loadClass(className).newInstance();
}
```

### 调用 onCreate
```java
public void callActivityOnCreate(Activity activity, Bundle icicle) {
    prePerformCreate(activity); // 测试钩子
    activity.performCreate(icicle);
    postPerformCreate(activity); // 测试钩子
}
```

### ActivityThread 中的使用
```java
// frameworks/base/core/java/android/app/ActivityThread.java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // 1. 创建 Activity
    java.lang.ClassLoader cl = appContext.getClassLoader();
    activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
    
    // 2. attach
    activity.attach(appContext, this, getInstrumentation(), r.token, ...);
    
    // 3. onCreate
    mInstrumentation.callActivityOnCreate(activity, r.state);
    
    // 4. onStart
    activity.performStart("performLaunchActivity");
    
    return activity;
}
```

## 测试框架中的应用

`AndroidJUnitRunner` 继承 `Instrumentation`，替换应用原有的 Instrumentation：

```java
public class AndroidJUnitRunner extends MonitoringInstrumentation {
    @Override
    public void onCreate(Bundle arguments) {
        // 初始化测试环境
        super.onCreate(arguments);
    }
    
    @Override
    public Activity newActivity(ClassLoader cl, String className, Intent intent) {
        // 可以在此处插入测试逻辑
        return super.newActivity(cl, className, intent);
    }
}
```

## 关联笔记
- [[03-Classes/ActivityThread|ActivityThread]] — Instrumentation 的持有者
- [[04-Flows/Activity启动流程|Activity 启动流程]] — 核心使用者
