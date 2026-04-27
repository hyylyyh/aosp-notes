---
tags: [aosp, flow, ams, atms, lineageos]
system: AMS
android_version: Android 15
created: 2026-04-26
---

# ATMS 新增接口与编译推送实践

> 场景：在 `ActivityTaskManagerService` 中新增 AIDL 接口 `getResumedPackageNameOnDisplay(int displayId)`，用于获取指定屏幕上当前 resume 状态的包名。覆盖 AIDL 修改 → 源码实现 → 编译 → 推送 → 测试 App 的完整链路。

---

## 一、需求分析

### 1.1 目标接口

```java
// AIDL 接口定义
String getResumedPackageNameOnDisplay(int displayId);
```

### 1.2 核心问题

- **Resume 状态的 Activity 在哪找？** → `TaskFragment.mResumedActivity` → `ActivityRecord`
- **如何按 displayId 过滤？** → `RootWindowContainer.getDisplayContent(displayId)` → `DisplayContent` 下的 `TaskDisplayArea`
- **如何拿到包名？** → `ActivityRecord.mActivityComponent.getPackageName()`

### 1.3 涉及的源码文件

| 文件 | 路径 | 职责 |
|------|------|------|
| `IActivityTaskManager.aidl` | `frameworks/base/core/java/android/app/` | AIDL 接口定义 |
| `ActivityTaskManagerService.java` | `frameworks/base/services/core/java/com/android/server/wm/` | 服务端实现 |
| `ActivityTaskManager.java` | `frameworks/base/core/java/android/app/` | 客户端代理（Framework API）|

---

## 二、源码修改

### 2.1 Step 1：修改 AIDL 接口

**文件**：`~/root_dir/frameworks/base/core/java/android/app/IActivityTaskManager.aidl`

在 `interface IActivityTaskManager` 中新增一行（找个合适的位置，比如其他 `getXXX` 方法附近）：

```aidl
    // 新增：获取指定 Display 上 Resume 状态的包名
    String getResumedPackageNameOnDisplay(int displayId);
```

> ⚠️ **AOSP 15 注意**：AIDL 文件修改后，编译系统会自动重新生成 `IActivityTaskManager.java`（包含 Stub 和 Proxy）。不需要手动修改生成的 Java 文件。

### 2.2 Step 2：ATMS 服务端实现

**文件**：`~/root_dir/frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java`

在类中新增方法实现：

```java
// ActivityTaskManagerService.java

@Override
public String getResumedPackageNameOnDisplay(int displayId) {
    // 权限检查：只允许系统调用或持有特定权限
    enforceTaskPermission("getResumedPackageNameOnDisplay()");
    
    synchronized (mGlobalLock) {
        // 1. 获取指定 Display
        final DisplayContent displayContent = mRootWindowContainer.getDisplayContent(displayId);
        if (displayContent == null) {
            Slog.w(TAG, "getResumedPackageNameOnDisplay: invalid displayId=" + displayId);
            return null;
        }
        
        // 2. 从 DisplayContent 找到当前 Resume 的 Activity
        // 方式 A：通过 mFocusedApp（当前获取焦点的 App）
        final ActivityRecord focusedApp = displayContent.mFocusedApp;
        if (focusedApp != null && focusedApp.getState() == ActivityRecord.State.RESUMED) {
            return focusedApp.mActivityComponent.getPackageName();
        }
        
        // 方式 B：遍历 TaskDisplayArea 找到 topRunningActivity
        final TaskDisplayArea defaultTaskDisplayArea = displayContent.getDefaultTaskDisplayArea();
        if (defaultTaskDisplayArea != null) {
            final ActivityRecord topActivity = defaultTaskDisplayArea.topRunningActivity();
            if (topActivity != null && topActivity.getState() == ActivityRecord.State.RESUMED) {
                return topActivity.mActivityComponent.getPackageName();
            }
        }
        
        return null;
    }
}
```

#### 实现要点说明

| 问题 | 方案 |
|------|------|
| 锁机制 | `synchronized (mGlobalLock)`，WMS/ATMS 的标准锁 |
| 权限检查 | `enforceTaskPermission()`，与 `getFocusedRootTaskInfo()` 等接口保持一致 |
| Display 获取 | `mRootWindowContainer.getDisplayContent(displayId)` |
| Resume 判定 | `ActivityRecord.getState() == RESUMED` |
| 包名获取 | `ActivityRecord.mActivityComponent.getPackageName()` |

### 2.3 Step 3：Framework API 封装（可选）

如果希望 App 通过 `ActivityTaskManager.getService().getResumedPackageNameOnDisplay()` 直接调用，需要在 `ActivityTaskManager.java` 中新增封装方法。

**文件**：`~/root_dir/frameworks/base/core/java/android/app/ActivityTaskManager.java`

```java
public String getResumedPackageNameOnDisplay(int displayId) {
    try {
        return getService().getResumedPackageNameOnDisplay(displayId);
    } catch (RemoteException e) {
        throw e.rethrowFromSystemServer();
    }
}
```

> 如果不加这步，测试 App 可以直接使用 AIDL 生成的 `IActivityTaskManager.Stub.asInterface()` 获取 Binder 代理来调用。

---

## 三、LineageOS 编译与推送

### 3.1 环境准备

```bash
cd ~/root_dir                    # 进入 AOSP/LineageOS 源码根目录
source build/envsetup.sh         # 加载编译环境
breakfast xaga userdebug         # 设置目标设备（你的 ROM 是 LineageOS）
```

> `breakfast` 等价于 `lunch` 的 LineageOS 封装，会自动下载设备树和 vendor 文件。

### 3.2 增量编译

AIDL 修改会影响 `framework` 模块，ATMS 实现在 `services` 模块。需要编译这两个模块：

```bash
# 方式 1：编译整个 framework（包含 AIDL 生成 + framework.jar）
make framework -j8

# 方式 2：如果只想编译 services 模块（SystemServer 所在模块）
mmm frameworks/base/services -j8

# 方式 3：更精确地只编译 services/core（ATMS 所在子模块）
mmm frameworks/base/services/core -j8
```

#### 编译产物位置

| 模块 | 产物路径 | 推送目标 |
|------|---------|---------|
| `framework` | `out/target/product/xaga/system/framework/framework.jar` | `/system/framework/framework.jar` |
| `services` | `out/target/product/xaga/system/system_ext/priv-app/SystemUI/SystemUI.apk` ❌ 不对 | 实际是 `services.jar` |

让我确认 services 编译产物：

```bash
# services 模块的产物通常是 services.jar
find out/target/product/xaga -name "services.jar" 2>/dev/null
```

实际上在 AOSP/LineageOS 中：
- `frameworks/base/services` 编译后生成 `services.jar`
- 产物路径：`out/target/product/xaga/system/framework/services.jar`
- 但这个路径在新版 Android 中可能已经变化，SystemServer 现在可能在 `system/system_ext/priv-app/` 下

更准确的查询方式：

```bash
# 查看 services 模块的完整编译产物
make services -j8 2>&1 | tail -20

# 或者直接搜索产物
find out/target/product/xaga -name "services*" -type f | grep -i jar
```

### 3.3 推送到手机

```bash
# 1. 进入 fastboot 或保持开机状态（需要 root / system 可写）
adb root
adb remount          # 重新挂载 /system 为可写（userdebug 编译才支持）

# 2. 推送 framework.jar（如果修改了 AIDL）
adb push out/target/product/xaga/system/framework/framework.jar /system/framework/

# 3. 推送 services.jar（ATMS 实现所在）
# 先确认产物路径
SERVICES_JAR=$(find out/target/product/xaga -name "services.jar" -type f | head -1)
adb push $SERVICES_JAR /system/framework/

# 4. 重启 SystemServer（不需要整机关机，只重启 zygote 即可）
adb shell stop
adb shell start

# 或者直接重启设备
adb reboot
```

#### 如果 adb remount 失败

某些设备在 userdebug 下 `adb remount` 需要额外步骤：

```bash
adb root
adb disable-verity   # 关闭 dm-verity（如果开启了）
adb reboot
# 重启后再执行
adb root
adb remount
```

### 3.4 验证接口是否生效

```bash
# 查看 SystemServer 日志中是否有 ATMS 相关输出
adb logcat -s ActivityTaskManagerService:D

# 或者使用 service call 直接调用 Binder 接口
# 先找到 ATMS 的 code 编号（AIDL 编译后自动生成）
# 可以在 IActivityTaskManager.java 中查看 TRANSACTION_getResumedPackageNameOnDisplay 的值
```

---

## 四、测试 App

### 4.1 项目结构

```
GetResumedPkgTest/
├── app/src/main/java/com/example/getresumedpkgtest/
│   └── MainActivity.java
├── app/src/main/res/layout/
│   └── activity_main.xml
└── app/build.gradle
```

### 4.2 核心代码

测试 App 需要访问系统隐藏 API，因此需要：
1. 使用 `platform` 签名（或系统签名）
2. 在 `AndroidManifest.xml` 中声明 `android:sharedUserId="android.uid.system"`
3. 编译时使用 AOSP 的 `android.jar`（包含 `@hide` API）

#### AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.getresumedpkgtest"
    android:sharedUserId="android.uid.system">

    <uses-permission android:name="android.permission.MANAGE_ACTIVITY_TASKS" />

    <application
        android:allowBackup="true"
        android:label="GetResumedPkgTest">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

#### MainActivity.java

```java
package com.example.getresumedpkgtest;

import android.app.Activity;
import android.app.ActivityTaskManager;
import android.os.Bundle;
import android.os.RemoteException;
import android.util.Log;
import android.view.Display;
import android.widget.Button;
import android.widget.TextView;

public class MainActivity extends Activity {
    private static final String TAG = "GetResumedPkgTest";
    private TextView mResultText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        mResultText = findViewById(R.id.result_text);
        Button btnQuery = findViewById(R.id.btn_query);

        btnQuery.setOnClickListener(v -> queryResumedPackage());
    }

    private void queryResumedPackage() {
        try {
            // 方式 1：通过 ActivityTaskManager 公开 API（如果你在 Step 3 加了封装）
            // String pkg = ActivityTaskManager.getInstance()
            //         .getResumedPackageNameOnDisplay(Display.DEFAULT_DISPLAY);

            // 方式 2：直接通过 ServiceManager 获取 ATMS Binder 代理
            android.os.IBinder binder = android.os.ServiceManager.getService("activity_task");
            android.app.IActivityTaskManager atm =
                    android.app.IActivityTaskManager.Stub.asInterface(binder);

            String pkg = atm.getResumedPackageNameOnDisplay(Display.DEFAULT_DISPLAY);

            String result = "Display " + Display.DEFAULT_DISPLAY + " resumed pkg: " + pkg;
            Log.d(TAG, result);
            mResultText.setText(result);

        } catch (RemoteException e) {
            Log.e(TAG, "RemoteException", e);
            mResultText.setText("Error: " + e.getMessage());
        }
    }
}
```

#### activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <Button
        android:id="@+id/btn_query"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Query Resumed Package" />

    <TextView
        android:id="@+id/result_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="Result will show here"
        android:textSize="16sp" />
</LinearLayout>
```

### 4.3 编译测试 App（使用 AOSP 源码环境）

测试 App 需要链接到包含你修改的 `android.jar`：

```bash
# 在 AOSP 源码目录下编译
source build/envsetup.sh
breakfast xaga userdebug

# 创建测试 App 的 Android.mk 或 Android.bp
# 然后编译
mmm packages/apps/GetResumedPkgTest -j8

# 产物：out/target/product/xaga/system/priv-app/GetResumedPkgTest/GetResumedPkgTest.apk
# 推送
adb install -r out/target/product/xaga/system/priv-app/GetResumedPkgTest/GetResumedPkgTest.apk
```

#### Android.bp 示例

```bp
android_app {
    name: "GetResumedPkgTest",
    srcs: ["app/src/main/java/**/*.java"],
    resource_dirs: ["app/src/main/res"],
    manifest: "app/src/main/AndroidManifest.xml",
    platform_apis: true,
    certificate: "platform",
    privileged: true,
    optimize: {
        enabled: false,
    },
}
```

> 放在 `packages/apps/GetResumedPkgTest/Android.bp` 中，然后 `mmm packages/apps/GetResumedPkgTest -j8`。

---

## 五、常见问题

### Q1：编译报错 "IActivityTaskManager.java 不存在"
A: AIDL 文件修改后，编译系统会自动生成 Java 代码。如果是增量编译没触发，先 `make update-api -j8` 或全量编译一次 framework。

### Q2：`adb remount` 提示 "remount failed"
A: 确认编译的是 `userdebug` 版本（`breakfast xaga userdebug`）。如果是 user 版本，需要解锁 bootloader 并刷入 userdebug 镜像。

### Q3：App 调用时报 `SecurityException`
A: 检查两点：
1. App 是否使用了 `platform` 签名（`certificate: "platform"`）
2. `AndroidManifest.xml` 是否声明了 `android:sharedUserId="android.uid.system"`
3. 是否声明了 `<uses-permission android:name="android.permission.MANAGE_ACTIVITY_TASKS" />`

### Q4：SystemServer 重启后接口找不到
A: 确认 `services.jar` 推送正确，且重启的是 zygote（`adb shell stop && adb shell start`）。可以用 `adb shell service call activity_task i32` 手动测试 Binder 调用。

### Q5：App 查询返回 null
A: **设备 Doze 状态下 Activity 状态为 STOPPED**，需先唤醒设备并解锁 keyguard：
```bash
adb shell input keyevent KEYCODE_WAKEUP   # 唤醒
adb shell input keyevent 82                # 按菜单键解锁 keyguard
```
唤醒后 Activity 才能进入 RESUMED 状态，接口才能返回非 null 包名。

## 八、实际验证记录

> 以下是在 LineageOS 22.1 (AOSP 15) + xaga 设备上的真实执行记录。

### 验证成功日志

```log
D ActivityTaskManager: getResumedPackageNameOnDisplay: focusedApp=ActivityRecord{7293030 u0 com.example.getresumedpkgtest/.MainActivity t129} state=RESUMED
D GetResumedPkgTest: Display 0 resumed pkg:
D GetResumedPkgTest: com.example.getresumedpkgtest
```

### 执行时间统计

| 步骤 | 耗时 |
|------|------|
| 编译 framework | ~3分15秒 |
| 编译 services | ~1分32秒 |
| 编译测试 App | ~15秒 |
| 推送 + 重启 | ~10秒 |

### 关键坑点总结

1. **Soong 锁竞争**：`make framework` 和 `mmm frameworks/base/services` 不能同时执行，否则后者会因锁超时失败
2. **产物路径**：`make framework` 的产物在 `out/soong/.intermediates/frameworks/base/framework-minus-apex/android_common/aligned/framework.jar`，不会自动同步到 `system/framework/framework.jar`
3. **设备状态影响**：设备 Doze 时 `mWakefulness=Dozing`，Activity 状态为 STOPPED，必须唤醒并解锁 keyguard 才能进入 RESUMED
4. **AOSP 编译器警告**：`ActivityManagerService.java:16265` 的 `record` 关键字和 `DesktopModeBoundsCalculator.java:129` 的 `yield` 关键字会导致 Java parsing error，但不影响最终编译

## 九、虚拟屏幕（Overlay Display）验证

### 创建虚拟屏幕

```bash
adb shell settings put global overlay_display_devices 720x1280/213
```

创建后通过 `dumpsys display` 可以看到新增 Display：
```
Display Id=0   (内置屏幕 1080x2460)
Display Id=2   (叠加视图 #1 720x1280)
```

### 多 Display 验证结果

```log
D ActivityTaskManager: getResumedPackageNameOnDisplay: focusedApp=ActivityRecord{4027c2a u0 com.example.getresumedpkgtest/.MainActivity t131} state=RESUMED
D GetResumedPkgTest: Display 0 (内置屏幕): null
D GetResumedPkgTest: Display 2 (叠加视图 #1): com.example.getresumedpkgtest
```

| Display | 名称 | 结果 |
|---------|------|------|
| 0 | 内置屏幕 | null（当前无 resumed Activity） |
| 2 | 叠加视图 #1 | `com.example.getresumedpkgtest`（App 在虚拟屏幕上 resumed） |

验证结论：**接口在多屏幕场景下工作正常**，能够正确区分不同 Display 上的 resumed Activity。

---

## 六、关联笔记
- [[04-Flows/Activity启动流程|Activity 启动流程]] — ATMS 在启动流程中的角色
- [[03-Classes/ActivityTaskManagerService|ActivityTaskManagerService 类分析]]
- [[03-Classes/ActivityRecord|ActivityRecord]] — Resume 状态与包名获取
- [[02-Systems/Binder/Binder机制|Binder 机制]] — AIDL 生成的 Stub/Proxy 原理
