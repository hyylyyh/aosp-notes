---
tags: [aosp, class, wms, view]
android_version: Android 15
source_path: ~/root_dir/frameworks/base/core/java/android/view/ViewRootImpl.java
created: 2026-04-26
---

# ViewRootImpl

## 基本信息
- **源码路径**: `~/root_dir/frameworks/base/core/java/android/view/ViewRootImpl.java`
- **Android 版本**: Android 15
- **继承关系**: `ViewRootImpl implements ViewParent, View.AttachInfo.Callbacks`

## 核心职责
`ViewRootImpl` 是 **View 树的根节点，也是应用进程与 WMS/SurfaceFlinger 通信的桥梁**。每个 `Window`（如 Activity 的 PhoneWindow）都对应一个 `ViewRootImpl`。

| 职责 | 说明 |
|------|------|
| View 树管理 | 持有 DecorView，是整个 View 树的根 |
| 绘制调度 | 触发 `measure → layout → draw` 三大流程 |
| 与 WMS 通信 | 通过 `IWindowSession` 与 WMS 通信 |
| 输入事件分发 | 接收触摸/按键事件，分发给子 View |
| Surface 管理 | 通过 `Surface` / `SurfaceControl` 获取绘制缓冲区 |
| VSync 同步 | 通过 `Choreographer` 接收 VSync 信号，控制绘制节奏 |
| 焦点管理 | 管理窗口焦点状态 |

## 核心成员

### 关键字段
| 类型 | 名称 | 说明 |
|------|------|------|
| `View` | `mView` | DecorView，View 树的根 |
| `IWindowSession` | `mWindowSession` | 与 WMS 的会话（Binder 代理） |
| `IWindow` | `mWindow` | WMS 回调应用的 Binder 服务端 |
| `Surface` | `mSurface` | 绘制用的 Surface |
| `SurfaceControl` | `mSurfaceControl` | Surface 的控制句柄 |
| `Choreographer` | `mChoreographer` | VSync 接收器，控制帧率 |
| `ThreadedRenderer` | `mAttachInfo.mThreadedRenderer` | 硬件加速渲染器 |
| `boolean` | `mIsDrawing` | 是否正在绘制 |
| `boolean` | `mTraversalScheduled` | 是否已调度遍历 |

### 关键方法
| 方法 | 说明 |
|------|------|
| `setView(View, LayoutParams, View)` | 设置根 View，初始化绘制环境 |
| `requestLayout()` | 请求重新布局，调度遍历 |
| `scheduleTraversals()` | 向 Choreographer 注册 VSync 回调 |
| `doTraversal()` | 执行遍历（measure → layout → draw） |
| `performTraversals()` | 核心方法：执行 measure、layout、draw |
| `performMeasure(int, int)` | 执行测量 |
| `performLayout(LayoutParams, int, int)` | 执行布局 |
| `performDraw()` | 执行绘制 |
| `draw(boolean)` | 绘制逻辑，选择软件/硬件渲染 |
| `dispatchInputEvent(InputEvent)` | 分发输入事件 |
| `die(boolean)` | 销毁 ViewRootImpl，释放资源 |

## 绘制流程（Traversals）

```
requestLayout()
    └── scheduleTraversals()
            └── mChoreographer.postCallback(Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null)
                    └── doTraversal()  (VSync 到来时执行)
                            └── performTraversals()
                                    ├── relayoutWindow()   // 与 WMS 协商窗口大小/位置
                                    ├── performMeasure()   // measure()
                                    ├── performLayout()    // layout()
                                    └── performDraw()      // draw()
                                            ├── drawSoftware()
                                            └── drawHardware()  // ThreadedRenderer.draw()
                                                    └── SurfaceFlinger 合成显示
```

## 关键源码片段

### setView
```java
// frameworks/base/core/java/android/view/ViewRootImpl.java
public void setView(View view, WindowManager.LayoutParams attrs, View panelParentView) {
    synchronized (this) {
        if (mView == null) {
            mView = view;
            // ...
            // 向 WMS 注册窗口
            res = mWindowSession.addToDisplay(mWindow, mSeq, mWindowAttributes,
                    getHostVisibility(), mDisplay.getDisplayId(), mTmpFrame,
                    mAttachInfo.mContentInsets, mAttachInfo.mStableInsets,
                    mAttachInfo.mDisplayCutout, mInputChannel,
                    mTempInsets, mTempControls);
            // ...
            requestLayout();
        }
    }
}
```

### scheduleTraversals
```java
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
        mChoreographer.postCallback(
                Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
        // ...
    }
}
```

### performTraversals
```java
private void performTraversals() {
    // ...
    // 1. 与 WMS 协商窗口属性
    relayoutResult = relayoutWindow(params, viewVisibility, insetsPending);
    
    // 2. Measure
    if (mLayoutRequested) {
        performMeasure(childWidthMeasureSpec, childHeightMeasureSpec);
    }
    
    // 3. Layout
    if (mLayoutRequested) {
        performLayout(lp, mWidth, mHeight);
    }
    
    // 4. Draw
    if (!cancelDraw && !newSurface) {
        performDraw();
    }
    // ...
}
```

### performDraw
```java
private void performDraw() {
    // ...
    boolean canUseHardware = canUseHardware();
    if (canUseHardware) {
        mAttachInfo.mThreadedRenderer.draw(mView, mAttachInfo, this);
    } else {
        drawSoftware(...);
    }
    // ...
}
```

## 关联流程
- [[04-Flows/Activity启动流程|Activity 启动流程]] — `handleResumeActivity()` 中 `wm.addView()` 触发 |
- [[04-Flows/窗口添加流程|窗口添加流程]] — `setView()` 是窗口添加的核心 |
- [[04-Flows/VSync信号流转|VSync 信号流转]] — `Choreographer` 与 VSync 的关系 |
- [[03-Classes/ActivityThread|ActivityThread]] — `handleResumeActivity()` 调用方 |
- [[03-Classes/Choreographer|Choreographer]] — 帧率控制 |

## 疑问 / TODO
- [ ] `relayoutWindow` 与 WMS 的完整交互流程？
- [ ] 硬件加速（ThreadedRenderer）和软件绘制的选择条件？
- [ ] `SurfaceControl` 在 Android 15 中的新特性？
