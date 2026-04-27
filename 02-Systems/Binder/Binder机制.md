---
tags: [aosp, binder, system, interview]
android_version: Android 15
source_path: ~/root_dir/frameworks/native/libs/binder
created: 2026-04-26
updated: 2026-04-27
---

# Binder 机制

## 概述
Binder 是 Android 专属的进程间通信（IPC）机制，基于 OpenBinder 实现，采用 C/S 架构。它是 Android 系统服务间通信的基石，具有**一次拷贝**、**身份自动校验**、**基于对象的引用管理**等核心优势。

## 基本信息
- **Native 源码路径**: `~/root_dir/frameworks/native/libs/binder`
- **Java 源码路径**: `~/root_dir/frameworks/base/core/java/android/os/`
- **驱动源码路径**: `~/root_dir/kernel/drivers/android/binder.c`
- **Android 版本**: Android 15

## 核心组件

| 组件 | 类/接口 | 说明 | 所在端 |
|------|---------|------|--------|
| `IBinder` | 接口 | Binder 对象基接口 | — |
| `BBinder` | Native | Server 端 Binder 实体 | Server |
| `BpBinder` | Native | Client 端 Binder 代理 | Client |
| `Binder` | Java | Java 层 `BBinder` 对应，`Stub` 继承它 | Server |
| `BinderProxy` | Java | Java 层 `BpBinder` 对应 | Client |
| `Parcel` | 类 | 跨进程数据载体 | 双方 |
| `IPCThreadState` | 类 | 管理线程与 Binder 驱动的交互 | 双方 |
| `ProcessState` | 类 | 进程级单例，管理 `/dev/binder` 的 fd 和映射 | 双方 |

## 核心面试题详解

### 1. Binder 通信的整体流程

**核心链路**：`Client 进程 → BpBinder → IPCThreadState → /dev/binder → Binder 驱动 → Server 进程 → BBinder → 业务实现`

```mermaid
sequenceDiagram
    participant Client as Client 进程
    participant Proxy as BpBinder / Proxy
    participant IPC_C as IPCThreadState
    participant Driver as Binder 驱动
    participant IPC_S as IPCThreadState
    participant BBinder as BBinder / Stub
    participant Server as Server 实现

    Client->>Proxy: 调用接口方法
    Proxy->>Proxy: 参数打包进 Parcel
    Proxy->>IPC_C: transact(handle, code, data, reply, flags)
    IPC_C->>Driver: ioctl(BINDER_WRITE_READ)
    Driver->>Driver: 根据 handle 查找 binder_node
    Driver->>Driver: copy_from_user（一次拷贝到目标缓冲区）
    Driver->>Driver: 生成 binder_transaction，插入 todo 队列
    Driver-->>IPC_S: 唤醒 Server 线程
    IPC_S->>BBinder: BR_TRANSACTION 回调
    BBinder->>BBinder: onTransact(code, data, reply, flags)
    BBinder->>Server: 分发到具体业务方法
    Server-->>BBinder: 返回结果写入 reply
    BBinder->>IPC_S: sendReply()
    IPC_S->>Driver: ioctl(BINDER_WRITE_READ)
    Driver-->>IPC_C: 唤醒 Client，BR_REPLY
    IPC_C-->>Proxy: 返回 reply Parcel
    Proxy-->>Client: 解析返回值
```

**详细步骤**：
1. **Client 准备数据**：把参数打包进 `Parcel`
2. **BpBinder::transact()**：Client 持有的代理对象，内部调用 `IPCThreadState::transact(handle, code, data, reply, flags)`
3. **IPCThreadState**：通过 `ioctl(mProcess->mDriverFD, BINDER_WRITE_READ, &bwr)` 陷入内核
4. **Binder 驱动**：
   - 根据 `handle` 在 `refs_by_desc` 红黑树查找 `binder_ref`
   - `binder_ref → binder_node → binder_proc` 找到目标进程
   - 把 Client 的 `Parcel` 数据从用户空间拷贝到内核空间（**一次拷贝**）
   - 生成 `binder_transaction` 结构，插入目标进程的 `todo` 队列
   - 唤醒 Server 进程
5. **Server 端唤醒**：`IPCThreadState` 从 `talkWithDriver()` 返回，读取到 `BR_TRANSACTION`
6. **BBinder::onTransact()**：驱动把 `binder_node` 映射为 Server 端的 `BBinder` 实体，回调到具体业务
7. **返回结果**：Server 把 reply 写回驱动，驱动再唤醒 Client，完成同步调用

> 同步调用时 Client 阻塞在 `waitForResponse()`，直到 Server 处理完返回 `BR_REPLY`。

---

### 2. Binder 相比其他 IPC 方式的优势

| IPC 方式 | 拷贝次数 | 原理 | 缺点 |
|---------|---------|------|------|
| **管道/消息队列** | 2 次 | 用户态 → 内核态 → 用户态 | 效率低，不适合大数据 |
| **Socket** | 2 次 | 同上，还要走网络协议栈 | 额外开销大，延迟高 |
| **共享内存** | 0 次 | 双方映射同一块物理内存 | 没有同步机制，需自行设计 |
| **Binder** | **1 次** | `mmap()` 建立用户空间与内核空间的直接映射 | 兼具效率与安全性 |

**"一次拷贝" 原理**：
- Binder 驱动通过 `mmap()` 在内核空间创建一块接收缓冲区，同时映射到接收方进程的用户空间
- 发送方调用 `copy_from_user()` 把数据拷贝到内核缓冲区时，**这块缓冲区对接收方进程是可见的**
- 接收方无需再次拷贝，直接读取映射过来的内存即可

```
发送方用户空间          内核空间                接收方用户空间
    [数据]  ──copy_from_user──→ [内核缓冲区] ←──mmap── [虚拟地址]
                                    ↑
                              物理页框（同一块内存）
```

**其他优势**：
- **身份校验**：驱动自动携带调用方 `UID/PID`，Server 通过 `Binder.getCallingUid()` / `getCallingPid()` 读取，无法伪造
- **基于对象的引用计数**：Binder 实体可在进程间安全传递，驱动自动管理 `binder_node` 生命周期
- **C/S 架构清晰**：天然适合 Android 的系统服务模型

---

### 3. AIDL 生成的 Java 代码里，Stub 和 Proxy 分别是什么角色？

AIDL 编译后生成 `IXxx.java`，内部包含两个核心类：

| 类 | 角色 | 运行位置 | 核心方法 |
|---|------|---------|---------|
| **`Stub`** | **Server 端骨架（Skeleton）** | 系统服务进程 | `onTransact(int code, Parcel data, Parcel reply, int flags)` |
| **`Proxy`** | **Client 端代理** | 应用进程 | 把参数打包成 Parcel，调用 `mRemote.transact()` |

**Stub 工作流程**：
```java
public static abstract class Stub extends android.os.Binder implements IMyService {
    @Override
    public boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
        switch (code) {
            case TRANSACTION_doSomething:
                String arg = data.readString();
                String result = this.doSomething(arg); // 调用实现类
                reply.writeString(result);
                return true;
        }
        return super.onTransact(code, data, reply, flags);
    }
}
```

**Proxy 工作流程**：
```java
private static class Proxy implements IMyService {
    private IBinder mRemote; // BinderProxy → BpBinder
    
    @Override
    public String doSomething(String arg) throws RemoteException {
        Parcel _data = Parcel.obtain();
        Parcel _reply = Parcel.obtain();
        _data.writeInterfaceToken(DESCRIPTOR);
        _data.writeString(arg);
        mRemote.transact(Stub.TRANSACTION_doSomething, _data, _reply, 0);
        _reply.readException();
        return _reply.readString();
    }
}
```

> 记忆口诀：**Stub 是服务端骨架，Proxy 是客户端代理。Stub 收包分发，Proxy 打包发包。**

---

### 4. ServiceManager 是做什么的？Binder 驱动里怎么找到目标 Service？

**ServiceManager（SM）的职责**：
- Android 的"DNS 服务器"：负责**注册**和**查询**系统服务
- 本身也是一个 Binder Server，但它的引用地址固定为 `handle = 0`（所有进程都知道）
- 系统服务启动时注册：`ServiceManager.addService("activity", ams)`
- Client 使用时查询：`IBinder binder = ServiceManager.getService("activity")`

**Binder 驱动如何找到目标 Service？**

| 层级 | 机制 |
|------|------|
| **ServiceManager 层** | Client 通过 `handle = 0` 与 SM 通信，查询 `name → handle` 映射 |
| **Binder 驱动层** | 真正通信时，驱动通过 `handle` 找到目标进程的 `binder_node` |

**驱动内部查找过程**：
1. Client 的 `ProcessState` 维护 `handle → binder_ref` 映射表
2. `IPCThreadState::transact(handle, ...)` 把 `handle` 传给驱动
3. 驱动在 Client 进程的 `binder_proc.refs_by_desc` 红黑树中查找 `binder_ref`
4. `binder_ref → binder_node`（通过 `node` 指针），`binder_node` 记录所属进程 `binder_proc`
5. 驱动把 transaction 插入该进程的 `todo` 队列，唤醒对应线程

> `handle` 是进程本地引用编号，不同进程对同一 Binder 实体的 `handle` 不同。驱动维护 `handle → node → proc` 映射。

---

### 5. BBinder 和 BpBinder 的区别？

| 维度 | **BBinder** | **BpBinder** |
|------|-------------|--------------|
| **全称** | Binder Basic / Binder 实体 | Binder Proxy / Binder 代理 |
| **所在端** | Server 端 | Client 端 |
| **Native 层** | `frameworks/native/libs/binder/Binder.cpp` | `frameworks/native/libs/binder/BpBinder.cpp` |
| **Java 层对应** | `android.os.Binder`（Stub 继承它） | `android.os.BinderProxy` |
| **核心方法** | `onTransact()` — 接收并处理请求 | `transact()` — 发送请求到驱动 |
| **与驱动关系** | 对应内核 `binder_node`，驱动持有其引用 | 对应内核 `binder_ref`，持有对远端 `node` 的引用 |
| **生命周期** | 驱动维护引用计数，为 0 时销毁 | 客户端代理，通常随 Java 对象 GC 而释放 |

**关系图**：
```
Client 进程                    Binder 驱动                  Server 进程
  BpBinder  ---- binder_ref ----> binder_node <---- BBinder
    |                              |                        |
BinderProxy                   refs_by_desc               Binder
    |                                                       |
  Proxy (AIDL)                                           Stub (AIDL)
    |                                                       |
  调用 transact()                                       onTransact() 回调
```

> 简单记：**B 开头是服务端实体（Binder Basic），Bp 开头是客户端代理（Binder Proxy）。**

## 子模块笔记
- 

## 关键流程
- [[04-Flows/Binder通信流程|Binder 通信流程]]
- [[04-Flows/服务注册与查询|服务注册与查询]]

## 参考
- 
