---
tags: [aosp, binder, flow, interview]
android_version: Android 15
source_path: ~/root_dir/frameworks/native/libs/binder
created: 2026-04-27
---

# Binder 通信流程

## 触发条件
- Client 进程调用系统服务接口（如 `startActivity()`）
- Server 端回调 Client（如 `ApplicationThread.scheduleLaunchActivity()`）
- 获取系统服务（`ServiceManager.getService()`）

## 时序图

### 完整通信时序

```mermaid
sequenceDiagram
    participant Client as Client 进程
    participant Proxy as AIDL Proxy
    participant Bp as BpBinder
    participant IPC_C as IPCThreadState
    participant Driver as Binder 驱动
    participant IPC_S as IPCThreadState
    participant BBinder as BBinder
    participant Stub as AIDL Stub
    participant Server as Server 实现

    Note over Client,Server: === 发起请求 ===
    Client->>Proxy: 调用业务方法
    Proxy->>Proxy: 参数序列化到 Parcel
    Proxy->>Bp: transact(code, data, reply, flags)
    Bp->>IPC_C: transact(handle, code, data, reply, flags)
    IPC_C->>IPC_C: writeTransactionData()
    IPC_C->>Driver: ioctl(BINDER_WRITE_READ)
    Driver->>Driver: binder_thread_write()
    Driver->>Driver: binder_transaction()
    Driver->>Driver: 根据 handle 找 binder_ref
    Driver->>Driver: binder_ref → binder_node → target_proc
    Driver->>Driver: copy_from_user()（一次拷贝）
    Driver->>Driver: 生成 binder_transaction，插入 target_proc.todo
    Driver-->>IPC_S: 唤醒 Server 线程

    Note over Client,Server: === Server 处理 ===
    IPC_S->>IPC_S: talkWithDriver() 返回
    IPC_S->>IPC_S: read BR_TRANSACTION
    IPC_S->>BBinder: proc->obj->onTransact(...)
    BBinder->>Stub: onTransact(code, data, reply, flags)
    Stub->>Stub: 根据 code 分发
    Stub->>Server: 调用具体业务方法
    Server-->>Stub: 返回结果
    Stub->>IPC_S: sendReply(reply)
    IPC_S->>Driver: ioctl(BINDER_WRITE_READ)
    Driver->>Driver: 生成 BR_REPLY，插入 Client.todo
    Driver-->>IPC_C: 唤醒 Client 线程

    Note over Client,Server: === Client 接收 ===
    IPC_C->>IPC_C: read BR_REPLY
    IPC_C->>Bp: 返回 reply
    Bp-->>Proxy: 返回 reply
    Proxy->>Proxy: 反序列化返回值
    Proxy-->>Client: 返回业务对象
```

## 涉及类

| 类名 | 路径 | 职责 |
|------|------|------|
| `BpBinder` | `frameworks/native/libs/binder/BpBinder.cpp` | Client 端 Native 代理 |
| `BBinder` | `frameworks/native/libs/binder/Binder.cpp` | Server 端 Native 实体 |
| `IPCThreadState` | `frameworks/native/libs/binder/IPCThreadState.cpp` | 线程级与驱动交互 |
| `ProcessState` | `frameworks/native/libs/binder/ProcessState.cpp` | 进程级单例，管理 binder fd |
| `BinderProxy` | `frameworks/base/core/java/android/os/Binder.java` | Java 层代理 |
| `Binder` | `frameworks/base/core/java/android/os/Binder.java` | Java 层实体，Stub 继承它 |
| `Parcel` | `frameworks/base/core/java/android/os/Parcel.java` | 跨进程数据载体 |

## 关键源码

### Client 端：BpBinder::transact
```cpp
// frameworks/native/libs/binder/BpBinder.cpp
status_t BpBinder::transact(
    uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags) {
    if (mAlive) {
        status_t status = IPCThreadState::self()->transact(
            mHandle, code, data, reply, flags);
        return status;
    }
    return DEAD_OBJECT;
}
```

### IPCThreadState::transact
```cpp
// frameworks/native/libs/binder/IPCThreadState.cpp
status_t IPCThreadState::transact(int32_t handle,
                                  uint32_t code, const Parcel& data,
                                  Parcel* reply, uint32_t flags) {
    err = writeTransactionData(BC_TRANSACTION, flags, handle, code, data, NULL);
    if (err != NO_ERROR) return err;
    
    if ((flags & TF_ONE_WAY) == 0) { // 同步调用
        err = waitForResponse(reply);
    } else { // 异步调用
        err = waitForResponse(NULL);
    }
    return err;
}
```

### 驱动层：binder_transaction
```cpp
// kernel/drivers/android/binder.c
static void binder_transaction(struct binder_proc *proc,
                               struct binder_thread *thread,
                               struct binder_transaction_data *tr, int reply) {
    // 1. 找到目标进程
    if (reply) {
        target_proc = thread->transaction_stack->from->proc;
    } else {
        if (tr->target.handle) {
            // 根据 handle 找 ref
            ref = binder_get_ref(proc, tr->target.handle);
            target_node = ref->node;
        } else {
            target_node = binder_context_mgr_node; // ServiceManager
        }
        target_proc = target_node->proc;
    }
    
    // 2. 创建 transaction 结构
    t = kzalloc(sizeof(*t), GFP_KERNEL);
    
    // 3. 拷贝数据（一次拷贝）
    t->buffer = binder_alloc_buf(target_proc, tr->data_size);
    copy_from_user(t->buffer->data, tr->data.ptr.buffer, tr->data_size);
    
    // 4. 插入目标进程队列
    t->work.type = BINDER_WORK_TRANSACTION;
    list_add_tail(&t->work.entry, &target_thread->todo);
    wake_up_interruptible(&target_thread->wait); // 唤醒 Server
}
```

## 关联笔记
- [[02-Systems/Binder/Binder机制|Binder 机制]]
- [[03-Classes/ActivityRecord|ActivityRecord]]
