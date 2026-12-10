# Linux USB 设备驱动

> 面向在正式学习前建立可靠认知的知识地图。阅读完成后应能回答：USB 驱动是什么、在 USB 子系统中的位置、USB 拓扑层级、URB 如何驱动数据传输、probe/disconnect 如何处理热插拔，以及正式学习时该重点关注什么。

---

## 1. 先建立整体认知

### 1.1 一句话定义

**Linux USB 设备驱动** 是绑定到 USB 设备 **interface**（接口）上的内核模块，负责解析该接口的端点描述、用 URB（USB Request Block，USB 请求块）向设备收发数据、并可选地通过字符设备接口向用户空间暴露控制能力。它通过 `usb_driver` 结构体向 usbcore 注册自己支持哪些 USB 设备以及如何处理这些设备。

### 1.2 为什么需要专门的驱动

USB 协议规定了 **4 种传输类型**（控制/批量/中断/同步）和复杂的 **拓扑层级**（device → configuration → interface → endpoint），每种设备还有独立的厂商协议。内核提供 usbcore 作为统一框架，把这些共性问题抽象掉，让驱动只关心"我的设备用什么端点、发什么 URB"。

```text
用户空间 read/write/ioctl
    ↓
驱动的 file_operations（可选，仅当驱动自行注册字符设备时）
    ↓
驱动填充 URB（USB Request Block）
    ↓
usbcore 调度 URB
    ↓
主机控制器驱动（OHCI/UHCI/xHCI 等）
    ↓
USB 总线上传输
    ↓
USB 设备响应
```

### 1.3 在整个 USB 子系统中的位置

```mermaid
graph TD
    U["用户空间"]
    C["字符设备 文件操作 可选"]
    D["USB 设备驱动 驱动作者写的模块"]
    CORE["usbcore 统一框架"]
    HCD["主机控制器驱动 HCD xHCI OHCI UHCI EHCI"]
    HC["硬件 主机控制器"]
    B["USB 总线"]
    P["USB 外设 鼠标 网卡 U 盘"]

    U --> C
    C --> D
    D --> CORE
    CORE --> HCD
    HCD --> HC
    HC --> B
    B --> P

    subgraph 内核
    D
    CORE
    HCD
    end

    subgraph 硬件
    HC
    B
    P
    end
```

> 这张图说明了 USB 驱动只需要和 usbcore 打交道，**不直接操作硬件**。实际寄存器和 DMA 由主机控制器驱动完成。这和 PCI 驱动类似，都是在总线抽象之上。

### 1.4 USB 拓扑层级（关键概念）

USB 协议规定设备描述符是一棵层级树，Linux 内核完整建模了它。**驱动绑定的是 interface，不是 device**：

```mermaid
graph TD
    D["USB Device struct usb_device VID PID 产品信息"]
    C["Configuration struct usb_config_descriptor 电源与功能组合"]
    I["Interface struct usb_interface 驱动绑定在这里"]
    E["Endpoint struct usb_endpoint_descriptor 端点地址 类型 方向"]

    D --> C
    C --> I
    I --> E
```

常见设备的层级结构：

- **大多数简单设备**（如 USB 网卡、USB 转串口）：1 device → 1 configuration → 1 interface → N endpoints。
- **复合设备**（如 USB 摄像头）：1 device → 1 configuration → 2 个 interface（video + audio）。驱动会分别绑定到两个 interface。
- **Interface 有 alternate setting**：同一 interface 有多个备用设置（如 isochronous 端点需要改变带宽），驱动要处理 `altsetting` 切换。

> **直觉理解**：把 device 看作"整台设备"，configuration 看作"一种工作模式"（通常只有一个），interface 看作"设备的一个功能块"（驱动绑定到这个层级），endpoint 看作"数据进出的管道"。驱动不绑定到 device 是因为复合设备需要多个驱动分别处理不同功能。

### 1.5 知识地图

```mermaid
graph LR
    R["USB 设备驱动"] --> U["URB USB Request Block"]
    R --> R2["注册 usb_driver usb_register"]
    R --> P["Probe Disconnect 热插拔处理"]
    R --> T["4 种传输类型 control bulk interrupt isochronous"]
    R --> E["端点查找 usb_find_common_endpoints"]
    R --> M["Match 宏 USB_DEVICE USB_INTERFACE_INFO"]
```

---

## 2. USB 传输类型与 Linux API

USB 协议定义 4 种传输，每种对应不同的用途、时序特性和 Linux 驱动 API。

| 类型 | 用途 | 方向 | 时序保证 | Linux 同步函数 | Linux 异步 URB 填充 |
|---|---|---|---|---|---|
| **Control** | 配置设备、发送命令、读状态 | 双向（端点 0） | 有保证 | `usb_control_msg()` | `usb_fill_control_urb()` |
| **Bulk** | 大批量数据传输 | 单向 in/out | 无保证，尽力而为 | `usb_bulk_msg()` | `usb_fill_bulk_urb()` |
| **Interrupt** | 周期性小量数据 | 通常 in | 有保证，有最大延迟 | `usb_interrupt_msg()` | `usb_fill_int_urb()` |
| **Isochronous** | 连续实时流式数据 | 双向 | 有保证，允许丢包 | 无同步封装 | `usb_fill_iso_urb()` |

典型应用：

- **Control**：所有 USB 设备必须提供一个 control endpoint（EP0），用于标准请求（如 set_configuration、get_descriptor）。驱动用它来配置设备、发送命令、查询状态。
- **Bulk in/out**：USB 网卡用 bulk in 收包、bulk out 发包；U 盘（USB Mass Storage）用 bulk 传数据块。**这是最常见的传输类型**。
- **Interrupt**：USB 鼠标/键盘的中断 in 端点，定期上报按键/移动数据；驱动通常用 int urb 持续提交以保持事件接收。
- **Isochronous**：USB 摄像头视频流、USB 音频——带宽大、延迟要求高、允许丢包不要求重传。Linux Audio 和 uvc 子系统驱动使用。

> **endpoint 方向**：IN 表示**从设备到主机**（驱动读），OUT 表示**从主机到设备**（驱动写）。这和驱动视角相反，容易搞反。`usb_rcvbulkpipe(udev, ep)` 对应 IN，`usb_sndbulkpipe(udev, ep)` 对应 OUT。

---

## 3. 核心数据结构

### 3.1 关系总览

```mermaid
classDiagram
    class usb_device {
        +struct usb_host_config *config
        +int bNumConfigurations
        +struct usb_device_descriptor descriptor
        +__u16 idVendor
        +__u16 idProduct
        +__u8 bDeviceClass
    }
    class usb_config_descriptor {
        +__u8 bNumInterfaces
        +struct usb_interface *interface[]
    }
    class usb_interface {
        +struct usb_device *dev
        +__u8 interface_number
        +__u8 altsetting
        +struct usb_interface_descriptor *cur_altsetting
        +struct usb_driver *driver
        +void *private_data
    }
    class usb_endpoint_descriptor {
        +__u8 bEndpointAddress
        +__u8 bmAttributes
        +__le16 wMaxPacketSize
    }
    class urb {
        +struct usb_device *dev
        +unsigned int pipe
        +void *transfer_buffer
        +int transfer_buffer_length
        +usb_complete_t complete
        +void *context
        +int status
    }
    usb_device --> usb_config_descriptor : contains
    usb_config_descriptor --> usb_interface : contains
    usb_interface --> usb_endpoint_descriptor : 每个 interface 有多个端点
    usb_interface --> urb : driver 提交 urb
```

### 3.2 各结构直觉理解

**`usb_device`**：对应物理 USB 设备的整体描述，包含 VID/PID、配置数组、速度（FS/HS/SS）等。驱动通过 `interface->dev` 拿到它。

**`usb_interface`**：驱动真正绑定的对象。内核匹配到合适的驱动后，会调用 `probe(interface, id)`。驱动用 `usb_set_intfdata(interface, mydev)` 把自己的私有数据挂上去，后续在文件操作里用 `usb_get_intfdata(interface)` 取回。

**`usb_endpoint_descriptor`**：每个端点的属性——地址（bit 7 = 方向 IN）、类型（control/bulk/interrupt/isochronous）、最大包大小。驱动在 probe 阶段遍历它来找到需要的端点。

**`urb`**：USB 世界的"一次传输请求"。类似于块层的 bio 或网络层的 skb。驱动**填充**它（指定设备、pipe（管道）、buffer、长度、完成回调），**提交**给 usbcore，USB 传输完成后**回调**被调用，驱动再**处理结果并释放/重提交**。URB 有明确的生命周期（见第 6 节）。

### 3.3 pipe 的理解

`pipe` 是一个压缩了端点地址、方向、类型和设备信息的整数。`usb_sndbulkpipe(udev, ep)` 和 `usb_rcvbulkpipe(udev, ep)` 两个宏根据端点地址和方向构造出一个 pipe 整数值，驱动把它放进 urb。内核底层再把它解码。

```c
urb->pipe = usb_sndbulkpipe(udev, dev->bulk_out_endpointAddr);  // 写
urb->pipe = usb_rcvbulkpipe(udev, dev->bulk_in_endpointAddr);   // 读
```

---

## 4. 驱动注册与 ID 匹配

### 4.1 `usb_driver` 结构体

驱动向 usbcore 注册时，必须提供一个 `usb_driver`：

```c
static struct usb_driver my_usb_driver = {
    .name           = "my_usb_dev",         // 驱动名，用于日志
    .probe          = my_probe,             // 匹配成功时调用
    .disconnect     = my_disconnect,         // 设备拔出时调用
    .suspend        = my_suspend,            // 电源管理（可选）
    .resume         = my_resume,             // 电源管理（可选）
    .pre_reset      = my_pre_reset,          // reset 前（可选）
    .post_reset     = my_post_reset,         // reset 后（可选）
    .id_table       = my_usb_ids,            // 支持的设备 ID 表
    .supports_autosuspend = 1,               // 允许 autosuspend（可选）
};
```

`probe` 和 `disconnect` 是必须的。其他都是可选的钩子，按需提供。

### 4.2 ID 匹配表与 Match 宏

USB 设备 ID 匹配表告诉 usbcore："我支持哪些设备"。每行是一个 `struct usb_device_id`，末尾用空项 `{}` 终止。

常用匹配宏：

| 宏 | 匹配对象 | 示例 |
|---|---|---|
| `USB_DEVICE(vid, pid)` | 指定 VID + PID 的具体设备 | 支持单一设备 |
| `USB_DEVICE_INFO(class, subclass, proto)` | 匹配整个设备 class 类别的设备 | 支持所有 HID 鼠标 |
| `USB_INTERFACE_INFO(class, subclass, proto)` | 匹配 interface 的 class | 支持所有 USB 网卡 interface |

典型写法：

```c
static struct usb_device_id my_usb_ids[] = {
    { USB_DEVICE(0x1234, 0x5678) },                  // 指定厂商
    { USB_DEVICE(0x1234, 0x9abc) },                  // 另一产品
    { USB_INTERFACE_INFO(USB_CLASS_NET, ...) },        // 或匹配整个 interface 类别
    { }  /* 必须终止 */
};
MODULE_DEVICE_TABLE(usb, my_usb_ids);  // 让 udev/hotplug 知道
```

> `MODULE_DEVICE_TABLE` 是关键：它让内核把这份表导出到用户态，udev/mdev 可以根据设备插入信息自动加载对应驱动。**没有它就不会自动加载**。

### 4.3 注册/注销

```c
static int __init my_usb_init(void) {
    return usb_register(&my_usb_driver);
}
module_init(my_usb_init);

static void __exit my_usb_exit(void) {
    usb_deregister(&my_usb_driver);
}
module_exit(my_usb_exit);
```

usbcore 在 `usb_register` 时扫描系统中所有已连接的 USB 设备，对每个 interface 尝试匹配 `id_table`。匹配成功就调用 `probe`。

### 4.4 端点查找

probe 函数的核心动作之一是找到设备的端点。Linux 提供了两个方式：

**方式 1：遍历 `interface->cur_altsetting->endpoint[]`**

```c
struct usb_endpoint_descriptor *ep;
int i;
for (i = 0; i < iface->cur_altsetting->desc.bNumEndpoints; i++) {
    ep = &iface->cur_altsetting->endpoint[i].desc;
    if (usb_endpoint_is_bulk_out(ep))
        dev->bulk_out_ep = ep;
    if (usb_endpoint_is_bulk_in(ep))
        dev->bulk_in_ep = ep;
}
```

**方式 2：`usb_find_common_endpoints()`（更简洁，内核自带匹配）**

```c
struct usb_endpoint_descriptor *bulk_in, *bulk_out;
if (!usb_find_common_endpoints(iface->cur_altsetting,
                                &bulk_in, &bulk_out, NULL, NULL)) {
    return -ENODEV;  // 设备没有我们需要的端点
}
dev->bulk_in_ep = bulk_in;
dev->bulk_out_ep = bulk_out;
```

---

## 5. Probe 与 Disconnect

### 5.1 Probe 函数做什么

```c
static int my_probe(struct usb_interface *interface,
                    const struct usb_device_id *id) {
    struct usb_device *udev = interface->dev;
    struct my_dev *dev;
    int retval;

    // 1. 分配驱动私有数据结构
    dev = kzalloc(sizeof(*dev), GFP_KERNEL);
    if (!dev) return -ENOMEM;
    kref_init(&dev->kref);

    // 2. 保存关键指针
    dev->udev       = udev;
    dev->interface  = interface;

    // 3. 查找端点
    if (!usb_find_common_endpoints(interface->cur_altsetting,
                                    &dev->bulk_in_ep, &dev->bulk_out_ep,
                                    NULL, NULL)) {
        retval = -ENODEV;
        goto error;
    }

    // 4. 创建 URB、分配 DMA 缓冲
    dev->bulk_out_urb = usb_alloc_urb(0, GFP_KERNEL);
    dev->bulk_in_urb  = usb_alloc_urb(0, GFP_KERNEL);
    // ... 填充 urb、分配 buffer

    // 5. 关联私有数据
    usb_set_intfdata(interface, dev);

    // 6. 如果需要暴露字符设备给用户空间
    // dev->minor = usb_register_dev(interface, &my_fops);
    // if (dev->minor < 0) { retval = dev->minor; goto error; }

    return 0;

error:
    kfree(dev);
    return retval;
}
```

> **Probe 失败时必须完整回滚**：每个已做的分配/注册都要 undo，不能让系统处于半初始化状态。

### 5.2 Disconnect 函数做什么

设备拔出时 usbcore 调用 disconnect。**驱动必须在 disconnect 中处理"设备已经消失，但可能还有用户进程持有 open 句柄"这个情况**。

```c
static void my_disconnect(struct usb_interface *interface) {
    struct my_dev *dev = usb_get_intfdata(interface);

    // 1. 先断开引用：阻止新的文件操作访问
    usb_set_intfdata(interface, NULL);
    // 如果注册了字符设备，注销它
    // usb_deregister_dev(interface, &my_fops);

    // 2. 终止所有正在进行的 URB
    if (dev->bulk_out_urb)
        usb_kill_urb(dev->bulk_out_urb);
    if (dev->bulk_in_urb)
        usb_kill_urb(dev->bulk_in_urb);

    // 3. 唤醒所有在等待 URB 完成的进程
    // wake_up(&dev->waitq);

    // 4. 释放私有数据（在 open 计数归零后真正释放）
    if (kref_put(&dev->kref, my_dev_release))
        // 如果没有进程持有，kref_put 返回 1 触发 my_dev_release
        ;
}
```

> **关键顺序**（来自工程经验）：disconnect 必须按"**先断引用 → 再 kill URB → 再唤醒等待者 → 最后释放资源**"的顺序执行。如果先 kill URB 再断引用，完成回调可能还在访问已经断开的私有数据，造成 Use-After-Free。

---

## 6. URB 生命周期

URB 是 USB 驱动和 usbcore 之间传输请求的载体。理解它的完整生命周期是 USB 驱动的核心。

```mermaid
graph TD
    A["创建<br/>urb = usb_alloc_urb<br/>或 usb_get_from_anchor"] --> B["填充<br/>usb_fill_bulk_urb / usb_fill_int_urb<br/>设置 pipe buffer length completion callback"]
    B --> C["提交<br/>usb_submit_urb"]
    C --> D["usbcore 排队分发到 HCD"]
    D --> E["USB 总线传输完成"]
    E --> F["完成回调被调用<br/>在中断上下文"]
    F --> G["驱动处理结果"]
    G --> H{"还需要吗"}
    H -->|继续持续传输<br/>如 interrupt in| I["重新 submit_urb"]
    H -->|单次传输完成| J["取消 或 释放<br/>usb_kill_urb / usb_free_urb"]
    I --> C
    J --> K["生命周期结束"]
```

### 6.1 创建

```c
struct urb *urb = usb_alloc_urb(iso_packets, GFP_KERNEL);
// iso_packets 是 isochronous 的子包数，其他传输传 0 即可
```

### 6.2 填充

**Bulk 写**（主机 → 设备）：

```c
usb_fill_bulk_urb(urb,
                  dev->udev,
                  usb_sndbulkpipe(dev->udev, dev->bulk_out_ep->bEndpointAddress),
                  buffer, length,
                  my_write_callback,
                  dev);   // context 指针，完成时传回给 callback
```

**Bulk 读**（设备 → 主机）：

```c
usb_fill_bulk_urb(urb,
                  dev->udev,
                  usb_rcvbulkpipe(dev->udev, dev->bulk_in_ep->bEndpointAddress),
                  buffer, length,
                  my_read_callback,
                  dev);
```

**Interrupt** 类似 bulk，多了一个 `interval` 参数（每间隔多少帧触发一次）。**Control** 用 `usb_fill_control_urb`，传入 setup packet 和 payload。

### 6.3 提交

```c
int rc = usb_submit_urb(urb, GFP_KERNEL);
// GFP_KERNEL 在进程上下文使用；中断上下文只能用 GFP_ATOMIC
```

提交成功（返回 0）后，URB 生命周期结束前的所有处理都是异步的——返回值只代表"排队成功"，不代表"传输完成"。传输完成后，驱动设置的 `completion callback` 会被 usbcore 在中断上下文调用。

### 6.4 完成回调

```c
static void my_write_callback(struct urb *urb) {
    struct my_dev *dev = urb->context;
    int status = urb->status;

    if (status == 0) {
        // 传输成功
        // 通知等待者：wake_up(&dev->waitq);
        // 或者继续下一次：usb_submit_urb(urb, GFP_ATOMIC);
    } else {
        // 传输失败（设备断开、超时、错误）
        dev_err(&dev->interface->dev, "urb failed: %d\n", status);
    }
}
```

> **重要约束**：完成回调运行在**中断上下文**。里面不能做耗时操作、不能睡眠、不能调用可能阻塞的函数（如 `kmalloc(GFP_KERNEL)`、`mutex_lock`）。如果需要处理耗时逻辑，应该在回调里唤醒等待队列，由进程上下文去做。

### 6.5 取消与释放

设备可能在任意时刻断开，驱动需要**主动终止所有进行中的 URB**。有两种方式：

| 函数 | 行为 | 适用场景 |
|---|---|---|
| `usb_unlink_urb(urb)` | 通知 usbcore 异步取消，不等待完成回调返回 | 不关心取消时机 |
| `usb_kill_urb(urb)` | 同步取消，等待完成回调彻底结束，标记 urb 为不可再提交 | disconnect 中、cleanup 阶段 |

disconnect 中**必须用 `usb_kill_urb`**，确保 URB 彻底停止后再释放 buffer 和 urb 本身：

```c
usb_kill_urb(dev->bulk_out_urb);  // 同步等待完成回调结束
usb_free_urb(dev->bulk_out_urb);
usb_free_coherent(dev->udev, size, buffer, dma_addr);
```

### 6.6 持续接收（interrupt in 模式）

很多 USB 设备需要驱动**持续接收事件**（如鼠标按键、网络数据包）。典型做法是：完成回调里检查设备是否仍然 present，如果是就重新提交同一个 URB：

```c
static void my_int_callback(struct urb *urb) {
    struct my_dev *dev = urb->context;

    if (urb->status)
        return;  // 失败就放弃，让 disconnect 处理 cleanup

    // 处理收到的数据
    // ... 解析 payload ...

    // 重新提交，保持事件接收
    if (!usb_ifnode_to_phys(dev->interface))  // 检查设备还在
        usb_submit_urb(urb, GFP_ATOMIC);
}
```

---

## 7. 两种传输实现：异步 URB vs 同步 msg

USB 驱动有两种发数据的方式，各有适用场景：

| 方式 | 函数 | 特点 | 适用 |
|---|---|---|---|
| **异步 URB** | `usb_submit_urb` + completion callback | 非阻塞，传输在后台，完成时回调 | 持续接收、高频、需要精细控制 |
| **同步 msg** | `usb_bulk_msg` / `usb_control_msg` / `usb_interrupt_msg` | 阻塞等待传输完成，简单 | 一次性读写、配置操作、低频率 |

### 同步 msg 的写法

```c
// bulk in：阻塞读取
int count = 0;
int rc = usb_bulk_msg(dev->udev,
                      usb_rcvbulkpipe(dev->udev, dev->bulk_in_ep->bEndpointAddress),
                      rx_buffer, rx_size,
                      &count, 5000);  // timeout ms

// control：发送控制命令
rc = usb_control_msg(dev->udev,
                     usb_sndctrlpipe(dev->udev, 0),
                     0x40,     // bRequest
                     0,        // wValue
                     0,        // wIndex
                     NULL, 0,
                     1000);    // timeout
```

### 选择建议

- **一次性操作**（配置设备、发命令、读状态）→ 用同步 msg，代码简单。
- **持续传输**（网络收发包、中断事件接收、批量数据）→ 必须用异步 URB。
- **同步 msg 内部其实也用 URB**：usbcore 内部创建并提交 urb，然后等待完成。所以它本质上是 URB 的封装。

---

## 8. 热插拔处理（Disconnect 的核心难题）

USB 最大的特点就是**设备随时可能拔掉**。这意味着驱动必须处理"设备消失了但还有用户在 open"的情况。

```mermaid
sequenceDiagram
    participant U as 用户进程
    participant D as USB 设备
    participant DC as 主机控制器
    participant C as usbcore
    participant Dr as 驱动

    U->>Dr: open() 设备
    U->>Dr: read() 提交异步 URB
    Dr->>C: usb_submit_urb
    C->>DC: 排队
    D-->>DC: 物理拔出 总线重置

    Note over C,D: 设备消失
    C-->>Dr: disconnect() 被调用
    Dr->>Dr: 先 set_intfdata NULL 断引用
    Dr->>Dr: usb_kill_urb 同步终止
    Dr->>Dr: wake_up 等待者
    Dr->>Dr: kref_put 释放私有数据

    U->>Dr: read() 返回 -ENODEV
    U->>Dr: release() open 计数归零触发真正 kfree
```

关键点：

1. **用户态 open 计数**：驱动用 `kref` 或 `atomic_t open_count` 管理。disconnect 时 open_count > 0 说明还有进程持有句柄，不能立即释放私有数据。
2. **私有数据生命周期**：典型做法是 `disconnect` 里**只做断引用 + kill urb + 唤醒等待者**，真正释放在 `release` 或 `kref_put` 回调里（当 open_count 归零后触发）。
3. **文件操作检查 device present**：每个 file_operations（read/write/ioctl/release）里都要检查 `dev->device_present` 或类似标志，disconnect 时把它置 false，后续所有操作返回 `-ENODEV`。

---

## 9. `usb_find_interface` 的反查坑

驱动可能需要在文件操作的 `open` 里，从 minor 号反查到 `usb_interface` 对象。正确写法：

```c
static int my_open(struct inode *inode, struct file *file) {
    struct usb_interface *intf;
    struct my_dev *dev;

    // 必须用全局 usb_driver 对象地址
    intf = usb_find_interface(&my_usb_driver, iminor(inode));
    if (!intf) return -ENODEV;

    dev = usb_get_intfdata(intf);
    if (!dev) return -ENODEV;
    // ...
}
```

> **坑点（来自工程经验）**：必须传入驱动**注册时用的那个同一个全局 `usb_driver` 变量的地址**，不能用 `__this_module` hack，不能构造临时对象。否则 usb_find_interface 会找不到，返回 NULL，后续 `usb_get_intfdata` 就会空指针或返回垃圾。

---

## 10. 常见误区

### 误区 1：USB 驱动绑定到 usb_device

**为什么容易误解**：USB 设备看起来是一个整体。

**正确理解**：Linux USB 驱动**绑定的是 `usb_interface`**，不是 `usb_device`。probe/disconnect 的第一个参数是 `struct usb_interface *`。复合设备有多个 interface，需要多个驱动分别绑定。

### 误区 2：endpoint 的 IN/OUT 方向

**为什么容易误解**：站在驱动或主机的角度容易搞反。

**正确理解**：USB 协议里的 IN = **从设备到主机**（驱动读），OUT = **从主机到设备**（驱动写）。`usb_rcvbulkpipe` 是读（IN），`usb_sndbulkpipe` 是写（OUT）。

### 误区 3：probe 里只做匹配，disconnect 里只做释放

**正确理解**：probe 里**除了匹配还要完整初始化**（分配 buffer、填充 urb、查找端点、关联私有数据）；disconnect 里要处理**设备可能还在被使用**的情况，不能简单 kfree，必须先断引用、kill urb、唤醒等待者、等 open 计数归零再释放。

### 误区 4：中断上下文里不能提交 URB

**为什么容易误解**：看到 GFP_ATOMIC 的限制。

**正确理解**：`usb_submit_urb` **可以**在中断上下文调用，内存标志传 `GFP_ATOMIC` 即可。这正是中断 in 端点持续事件接收的常见做法（在 int 回调里用 GFP_ATOMIC 重新提交 urb）。回调里不能调用可能睡眠的函数（`mutex_lock`、`kmalloc(GFP_KERNEL)`），但 submit 本身是安全的。

### 误区 5：`usb_kill_urb` 和 `usb_unlink_urb` 随便用

**正确理解**：`usb_unlink_urb` 是异步取消，不等待完成回调结束；`usb_kill_urb` 是同步取消，等待回调彻底结束且标记 urb 不可再提交。disconnect 和 cleanup 阶段必须用 `usb_kill_urb`，否则完成回调可能在 urb 释放后还在访问它（UAF）。

---

## 11. 版本演进与差异速查

USB core API 总体稳定，但需要注意几个版本点：

| 内核版本 | 变化 | 影响 |
|---|---|---|
| 4.15 起 | USB 3.0 支持成熟，`struct usb_host_endpoint` 扩展 | 驱动需要检查 endpoint descriptor 的 wMaxPacketSize 时注意 |
| 5.0 起 | `usb_find_common_endpoints()` 辅助函数稳定 | 驱动用它代替手写遍历 |
| 5.x 起 | autosuspend 和 runtime PM 成为默认推荐 | 新驱动应设 `supports_autosuspend = 1` |
| 6.x 起 | 内核内联函数变化，部分 USB API 签名微调 | 编译时可能遇到"implicit declaration"，检查头文件版本 |

---

## 12. 相关知识连接

- **PCI 驱动**：结构类似（probe/disconnect、id_table、设备注册），但 PCI 是总线枚举而非用户插拔。
- **字符设备驱动**：USB 驱动常通过 `usb_register_dev` 在 USB 子系统下暴露字符设备接口，file_operations 与字符设备驱动相同。
- **网络设备驱动**：USB 网卡驱动（如 r8152）同时是 USB 驱动 + 网络驱动，probe 里还要注册 net_device。
- **块设备驱动**：少见但存在（如 USB Mass Storage），通过 SCSI 层把 USB 设备当作块设备。
- **URB 与 bio 的类比**：USB 驱动里的 URB ≈ 块层的 bio，都是"一次异步传输请求"；USB pipe ≈ request queue 的队列。
- **设备树与 USB PHY**：嵌入式平台上 USB host controller 的配置常用 DT，PHY 初始化可能在驱动外完成。
- **User Space USB（libusb）**：如果写内核驱动太复杂，可以考虑用 libusb 在用户态通过 `/dev/bus/usb/*/*` 操作设备——绕过 usbcore 但失去内核的性能和稳定性。

---

## 13. 正式学习时重点关注

1. **USB 拓扑层级**：device → configuration → interface → endpoint，为什么驱动绑定 interface。
2. **4 种传输类型与驱动选型**：什么时候用 control、什么时候 bulk in/out、什么时候 interrupt、什么时候 isochronous。
3. **URB 完整生命周期**：从创建 → 填充 → 提交 → 回调 → 取消/释放，每个阶段的约束。
4. **disconnect 的正确顺序**：先 `usb_set_intfdata(NULL)` → 再 `usb_kill_urb` → 再 `wake_up` → 最后 kref_put 触发真正释放。
5. **两种传输实现的边界**：同步 msg vs 异步 URB 各在什么场景最合适。
6. **endpoint descriptor 的遍历**：`usb_find_common_endpoints` 和手动遍历两种方式，哪种更稳。
7. **热插拔并发场景**：多个进程同时 open + 设备突然断开，驱动如何保证不崩溃。
8. **完成回调的中断上下文约束**：里面能做什么不能做什么，必须用 wait queue 唤醒进程上下文处理的场景。
9. **动手写一个 USB skeleton 驱动**：参考内核 `drivers/usb/usb-skeleton.c`，用 usb_find_interface 反查 + kref 管理，在 Buildroot/QEMU 下验证。
10. **阅读具体驱动**：`drivers/usb/net/r8152.c`（USB 网卡）或 `drivers/usb/serial/ch341.c`（USB 转串口），看真实驱动是如何把 USB + 其他子系统结合的。

---

## 14. 参考资料

1. Linux Kernel 官方文档：Writing USB Device Drivers — https://www.kernel.org/doc/html/latest/driver-api/usb/writing_usb_driver.html
2. Linux Kernel 官方文档：The Linux-USB Host Side API — https://www.kernel.org/doc/html/latest/driver-api/usb/usb.html
3. Linux Kernel 官方文档：USB Request Blocks (URB) — https://www.kernel.org/doc/html/latest/driver-api/usb/URB.html
4. Linux 内核源码 `include/linux/usb/usb.h`、`include/linux/usb/ch9.h` — 所有结构体和 API 的权威定义
5. Linux 内核源码 `drivers/usb/usb-skeleton.c` — 官方 skeleton 驱动模板
6. Linux Kernel Labs USB Device Drivers Lab — https://linux-kernel-labs.github.io/labs/usb.html
7. Linux USB Project — https://www.linux-usb.org/
8. Greg Kroah-Hartman：Linux USB Device Drivers（LWN 经典系列）— https://lwn.net/Articles/29575/
