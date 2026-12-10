# Linux 块设备

> 面向在正式学习前建立可靠认知的知识地图。阅读完成后应能回答：块设备是什么、在整个存储栈中的位置、关键数据结构如何协作、驱动如何注册并处理 I/O，以及正式学习时该重点关注什么。

---

## 1. 先建立整体认知

### 1.1 一句话定义

**块设备（Block Device）** 是 Linux 中一类以固定大小数据块为单位、可以随机访问的硬件设备抽象。磁盘、SSD、eMMC、NAND flash、RAM disk 等都属于块设备。对块设备的读写不涉及文件系统时，本质是对它的某个扇区范围做物理存取。

> 与字符设备（Character Device）的对比：字符设备以字节流顺序访问（如串口、键盘），块设备以固定块为单位随机访问；字符设备驱动只需处理 open/release/read/write/ioctl，**块设备驱动不直接实现 read/write**——读写请求走块层（Block Layer）的 request queue 机制。

### 1.2 为什么需要块层（Block Layer）

块设备通常有以下特点：访问延迟高、吞吐重要、需要合并相邻请求、需要 I/O 调度。Linux 在内核中专门提供了一整套**块 I/O 子系统（Block Layer）**，在文件系统和块设备驱动之间充当中间层，负责：

```text
上层提交的大量随机 bio（I/O 请求单元）
    ↓
合并相邻请求（减少设备寻道）
    ↓
重排序（I/O 调度器，如 mq-deadline、kyber、none）
    ↓
分发到设备驱动
    ↓
驱动发给硬件
```

块层的存在把设备驱动从这些复杂性中解放出来：驱动只需按顺序处理到达的 request/bio，不用关心合并、调度、并发控制。

### 1.3 在整个存储栈中的位置

```mermaid
graph TD
    A[用户空间 read/write/open] --> B[VFS]
    B --> C[Page Cache Buffer Cache]
    C --> D["bio 结构体 I O 基本单元"]
    D --> E["块层通用路径 blk_mq_submit_bio"]
    E --> F["I O 调度与合并"]
    F --> G["硬件队列 blk mq hw ctx"]
    G --> H["块设备驱动 blk mq ops queue rq"]
    H --> I["硬件 磁盘 SSD eMMC"]

    subgraph 用户空间
    A
    end
    subgraph 文件系统
    B
    C
    end
    subgraph 通用块层
    D
    E
    F
    G
    end
    subgraph 设备驱动
    H
    end
    subgraph 硬件
    I
    end
```

> 这张图揭示了块设备与字符设备的核心差异：块设备驱动不实现 `file_operations.read/write`，这些由 VFS + Page Cache + 块层共同完成。驱动拿到的是已经合并/调度好的 bio 或 request。

### 1.4 知识地图

下面这张图展示块设备主题的核心组成及其关系：

```mermaid
graph LR
    R["Linux 块设备"] --> N["数据结构 gendisk bio request queue"]
    R --> B["注册流程 alloc_disk add_disk blk mq init"]
    R --> Q["队列机制 blk mq 多队列架构"]
    R --> D["驱动接口 blk mq ops queue rq submit bio"]
    R --> S["IO 调度与合并"]
    R --> H["硬件 NVMe SATA eMMC NAND"]
    R --> C["与 rootfs 连接 root= 指向这里的块设备"]
```

---

## 2. 关键数据结构

块层的核心数据结构有六个，理解它们的关系是入门的关键。

### 2.1 关系总览

```mermaid
classDiagram
    class gendisk {
        +int major
        +int first_minor
        +int minors
        +char disk_name[32]
        +struct request_queue *queue
        +struct block_device_operations *fops
        +sector_t capacity
        +void *private_data
    }
    class hd_struct {
        +int partno
        +sector_t start_sect
        +sector_t nr_sects
        +struct gendisk *disk
    }
    class block_device {
        +struct gendisk *bd_disk
        +struct hd_struct *bd_part
        +dev_t bd_dev
        +atomic_t bd_openers
    }
    class bio {
        +sector_t bi_sector
        +unsigned int bi_size
        +struct bio_vec *bi_io_vec
        +unsigned short bi_vcnt
        +bio_end_io_t *bi_end_io
        +struct block_device *bi_bdev
        +struct bio *bi_next
        +struct bvec_iter bi_iter
    }
    class bio_vec {
        +struct page *bv_page
        +unsigned int bv_len
        +unsigned int bv_offset
    }
    class request {
        +struct block_device *rq_bdev
        +sector_t __sector
        +unsigned int __data_len
        +struct bio *bio
        +struct bio *biotail
        +struct request_queue *q
    }
    struct bio --o struct bio_vec : 包含
    struct request --o struct bio : 由若干个组成
    struct gendisk --o struct request_queue : 拥有
    struct gendisk "1" --o "N" hd_struct : 每个分区一个
    struct block_device --> struct gendisk : bd_disk
    struct block_device --> struct hd_struct : bd_part
    struct block_device --o bio : bio 指向它
    struct gendisk --o block_device : fops.open 返回的实例关联
```

### 2.2 各结构的直觉理解

**`gendisk`**：一个物理磁盘在块层的抽象。当驱动调用 `add_disk()` 后，系统里就多了一个 `gendisk`，对应 `/dev/sda` 这样的设备节点。`disk_name` 就是节点名，`capacity` 是以 512 字节为单位的扇区总数。

**`hd_struct`**：`gendisk` 可以包含多个分区，每个分区对应一个 `hd_struct`（`partno` 是分区号，从 1 开始；主分区的 `partno` 为 0 表示整个磁盘）。每个 `hd_struct` 有独立的 major/minor，对应 `/dev/sda1`、`/dev/sda2` 等。

**`block_device`**：打开的实例。用户态 `open("/dev/sda1")` 时，内核找到对应的 `gendisk`+`hd_struct`，创建或复用一个 `block_device` 结构体。它记录打开计数 `bd_openers`、关联的分区 `bd_part` 和磁盘 `bd_disk`。bio 完成回调就是通过它找到 gendisk 再找到驱动。

**`bio`**：一次 I/O 的基本单元。描述"从设备的哪个扇区开始，操作多少字节，数据在哪些 page 里"。一个 bio 不指定任何设备驱动操作，它是纯粹的 I/O 描述符。bio 完成时会调用 `bi_end_io` 回调，由提交者处理结果。

**`bio_vec`**：bio 内部的内存描述向量。bio 把要读写的数据描述为一串 `(page, offset, len)`，这样 bio 本身是**无虚拟地址**的，完全基于物理页，DMA 友好。一个 bio_vec 对应一个物理页的一部分（或全部）。

**`request`**：块层合并多个 bio 后的结果。一个 request 代表一段连续的、已经按 I/O 调度器排序过的 I/O，交给驱动处理。`request.bio` 和 `request.biotail` 指向它包含的 bio 链。

> **版本差异提醒**：旧式单队列路径下驱动拿到的是 `struct request`，需要手动从里面拆 bio 处理。blk-mq 新路径下驱动可以通过 `blk_mq_ops.queue_rq` 处理 request，也可以在现代 `blk_ops` 下直接处理 bio（如 NVMe 驱动直接从 bio 构造命令，跳过 request 阶段）。

### 2.3 bio 与 request 的关系

```mermaid
graph LR
    B1["bio 1 sector 100 size 4KB"] --> R["request 连续合并"]
    B2["bio 2 sector 108 size 2KB"] --> R
    B3["bio 3 sector 112 size 4KB"] --> R
    R --> D["驱动处理 一次"]
```

- 多个 bio（来源可能是多个文件、多次 read/write）如果扇区相邻或重叠，块层 I/O 调度器会把它们合并成一个 request。
- 合并减少了设备驱动被调用的次数和硬件交互次数。
- 对于 SSD/NVMe 这类无寻道开销的设备，I/O 调度器可以设为 `none` 以让 bio 更快直达驱动。

---

## 3. 块设备驱动的注册流程

块设备驱动注册并对外暴露一个磁盘的完整步骤。以下以 blk-mq 多队列驱动（现代标准路径）为例。

### 3.1 注册步骤总览

```mermaid
graph TD
    S1["步骤 1 register_blkdev<br/>分配 major 号 注册到 /proc/devices"] --> S2["步骤 2 blk_mq_alloc_tag_set<br/>配置硬件队列数 队列深度 queue depth"]
    S2 --> S3["步骤 3 blk_mq_init_queue<br/>创建 request_queue 并绑定 blk_mq_tag_set"]
    S3 --> S4["步骤 4 alloc_disk<br/>分配 gendisk 结构体"]
    S4 --> S5["步骤 5 填充 gendisk<br/>major first_minor disk_name fops queue capacity"]
    S5 --> S6["步骤 6 add_disk<br/>对外暴露 立刻可接收 I O"]
    S6 --> S7["驱动初始化完成<br/>bio 会通过 blk mq ops 到达 queue_rq"]
```

### 3.2 各步骤详解与示例

#### 步骤 1：`register_blkdev()` —— 分配 major

```c
#define MY_BLOCK_MAJOR 240
#define MY_BLOCK_NAME  "mybdev"

int status = register_blkdev(MY_BLOCK_MAJOR, MY_BLOCK_NAME);
if (status < 0) {
    if (status == -EBUSY) {
        status = register_blkdev(0, MY_BLOCK_NAME);  // 让内核动态分配 major
    }
}
```

> **版本差异**：从 Linux 4.9 起，`register_blkdev()` 变成**可选**。它只做两件事：分配 major 号（如果传入 0 则动态分配）、在 `/proc/devices` 里注册一条记录。核心的设备注册实际由后续的 `add_disk()` 完成。但绝大多数驱动仍然调用它，以便从 `/proc/devices` 看到自己。

#### 步骤 2-3：blk-mq 队列配置

```c
static struct blk_mq_tag_set my_tag_set;
static struct request_queue *my_queue;

static blk_status_t my_queue_rq(struct blk_mq_hw_ctx *hctx,
                                const struct blk_mq_queue_data *bd)
{
    struct request *req = bd->rq;
    // 从 req 中提取 bio，构造硬件命令
    // 处理完后调用 blk_mq_complete_request(req);
    blk_mq_complete_request(req);
    return BLK_STS_OK;
}

static struct blk_mq_ops my_queue_ops = {
    .queue_rq    = my_queue_rq,
    .complete    = NULL,  // 可省略
    .map_queues  = blk_mq_map_queues,  // 默认队列映射
};

// 初始化 tag set
my_tag_set.ops           = &my_queue_ops;
my_tag_set.nr_hw_queues  = 1;       // 硬件队列数（NVMe 可多，ramdisk 通常 1）
my_tag_set.queue_depth   = 128;     // 每个硬件队列可同时处理的请求数
my_tag_set.numa_node     = NUMA_NO_NODE;
my_tag_set.cmd_size      = 0;       // 额外命令空间大小
my_tag_set.flags         = 0;

blk_mq_alloc_tag_set(&my_tag_set);
my_queue = blk_mq_init_queue(&my_tag_set);
blk_queue_logical_block_size(my_queue, 512);  // 逻辑块大小
my_queue->queuedata = mydev;  // 关联驱动私有数据
```

`blk_mq_tag_set` 是 blk-mq 的核心配置，它告诉块层：驱动支持多少个硬件队列、每个队列能同时挂起多少请求、处理函数是什么。`queue_depth` 直接影响并发能力（NVMe 可达数千，ramdisk 通常 1）。

#### 步骤 4-6：`gendisk` 创建与 `add_disk()`

```c
static struct gendisk *my_gd;

my_gd = alloc_disk(NR_MINORS);  // 分配 minors 数（允许的分区数 + 1）
my_gd->major         = MY_BLOCK_MAJOR;
my_gd->first_minor   = 0;
my_gd->fops          = &my_block_ops;
my_gd->queue         = my_queue;
my_gd->private_data  = mydev;
snprintf(my_gd->disk_name, sizeof(my_gd->disk_name), "myblock");
set_capacity(my_gd, NR_SECTORS);

add_disk(my_gd);
```

**关键约束**：`add_disk()` 调用的那一刻起，磁盘就对外暴露了，系统可能立刻开始向它发送 I/O（比如内核尝试识别分区表）。所以 `add_disk()` 必须在驱动完全准备好接收请求之后才能调用。

### 3.3 `block_device_operations` 里有什么

和字符设备的 `file_operations` 不同，块设备的 `block_device_operations` **不包含 read/write**：

```c
struct block_device_operations {
    int (*open)      (struct block_device *, fmode_t);
    int (*release)   (struct gendisk *, fmode_t);
    int (*locked_ioctl)(struct block_device *, fmode_t, unsigned, unsigned long);
    int (*ioctl)     (struct block_device *, fmode_t, unsigned, unsigned long);
    int (*getgeo)    (struct block_device *, struct hd_geometry *);
    // 6.x 内核新增：直接 bio 提交路径
    blk_qc_t (*submit_bio)(struct bio *bio);
    int (*poll_bio)  (struct bio *, struct io_comp_batch *, unsigned int);
    // ...
    struct module *owner;
};
```

- `open`/`release`：`mount`、`fdisk`、格式化工具调用时触发，用于资源引用计数。
- `ioctl`：`BLKGETSIZE`（查询大小）、`BLKRRPART`（重新扫描分区表）、`BLKFLSBUF`（flush 缓存）等。
- `submit_bio`/`poll_bio`（6.x）：现代 blk_ops 路径，允许驱动绕过 request 层直接处理 bio，NVMe 等高性能驱动会使用。

> 为什么没有 read/write？对块设备的读写由 VFS → Page Cache → bio → request queue 的路径自动完成，驱动只需要在 queue_rq 或 submit_bio 里处理提交的 I/O 请求描述。

### 3.4 驱动卸载

```c
static void my_block_exit(void) {
    del_gendisk(my_gd);          // 标记为删除，阻止新的 open
    blk_cleanup_queue(my_queue); // 清理队列，等待在途 I/O 完成
    blk_mq_free_tag_set(&my_tag_set);
    unregister_blkdev(MY_BLOCK_MAJOR, MY_BLOCK_NAME);
}
```

`del_gendisk()` 后如果仍有进程持有设备（open 但未 close），`gendisk` 结构会存在但 `open` 会失败。驱动应该在确认没有用户后再释放资源。

---

## 4. blk-mq 多队列架构

### 4.1 为什么需要多队列

早期 Linux 块层是**单队列 + 大锁**：一个设备只有一个 request_queue，所有 CPU 提交的 I/O 都进同一个队列，靠一把全局锁串行化。这对 HDD（机械寻道是瓶颈）没问题，但对 SSD/NVMe（无机械瓶颈、CPU 成为瓶颈）会导致锁竞争严重，吞吐无法随 CPU 核数扩展。

blk-mq 就是为了解决这个问题。

### 4.2 架构

```mermaid
graph LR
    CPU0["CPU 0<br/>软件队列 0"] --> H0["硬件队列 0<br/>blk mq hw ctx 0"]
    CPU1["CPU 1<br/>软件队列 1"] --> H0
    CPU2["CPU 2<br/>软件队列 2"] --> H1["硬件队列 1<br/>blk mq hw ctx 1"]
    CPU3["CPU 3<br/>软件队列 3"] --> H1

    H0 --> D["块设备驱动<br/>nvme sda 等"]
    H1 --> D
    D --> H["硬件设备"]

    subgraph 每 CPU 一个
    CPU0
    CPU1
    CPU2
    CPU3
    end

    subgraph 每硬件队列一个
    H0
    H1
    end
```

核心思想：

- **软件队列（Software staging queue）**：每个 CPU 一个，锁粒度下降到 per-CPU，无跨核锁竞争。
- **硬件队列（Hardware dispatch queue）**：每个设备一个或多个（由 `nr_hw_queues` 指定），和硬件的并行提交通道一一对应。NVMe 通常每个硬件队列对应一个 SQ/CQ pair。
- 软件队列负责合并、调度；硬件队列负责 dispatch 到驱动。
- I/O 调度器（mq-deadline、kyber、none）运行在**软件队列**之上。

### 4.3 tag 并发控制

一个设备可以同时挂起多个请求（队列深度 > 1），`blk_mq_tag_set` 里的 `queue_depth` 就是每个硬件队列允许的最大并发数。每次提交请求会分配一个 tag，完成时回收。tag 池的大小限制了同时在空中的请求数，防止驱动被过多请求淹没。

### 4.4 与旧式单队列的关系

| 对比项 | 旧式单队列（legacy） | blk-mq 多队列 |
|---|---|---|
| 锁粒度 | per-queue 全局锁 | 软件队列 per-CPU |
| 并发能力 | 无法随 CPU 核数扩展 | 硬件队列数 × CPU 核数 |
| 驱动接口 | `request_fn` / `make_request_fn` | `blk_mq_ops.queue_rq` / `submit_bio` |
| 调度器 | CFQ、Deadline、NOOP | mq-deadline、kyber、none |
| 默认启用 | 内核 4.14 前可选 | 内核 4.14 后默认，legacy 标记 deprecated |

> NVMe 驱动是 blk-mq 的典型代表：nvme 子系统完全基于 blk-mq 实现，硬件队列直接对应 NVMe SQ/CQ。现代 Linux 安装 NVMe SSD 走的就是 blk-mq 路径。

---

## 5. I/O 从 bio 到驱动的完整路径

以用户态读文件为例，梳理完整的调用链：

```mermaid
sequenceDiagram
    participant U as 用户态 read()
    participant V as VFS
    participant PC as Page Cache
    participant BL as 块层 blk_mq_submit_bio
    participant SCH as IO 调度与合并
    participant HQ as 硬件队列
    participant DR as 驱动 queue_rq
    participant HW as 硬件设备

    U->>V: sys_read(fd, buf, size)
    V->>PC: 查找/创建 page cache 页
    alt Page Cache 命中
        PC-->>U: 直接从内存返回
    else 缓存未命中
        PC->>BL: 构造 bio 提交
        BL->>SCH: 进入软件队列 可能合并
        SCH->>HQ: dispatch 到硬件队列
        HQ->>DR: queue_rq(req)
        DR->>HW: 提交硬件命令
        HW-->>DR: 中断/DMA 完成
        DR-->>HQ: blk_mq_complete_request
        HQ-->>SCH: 请求完成回调链
        SCH-->>BL: bio->bi_end_io()
        BL-->>PC: 填充 page cache 页
        PC-->>U: 从 page cache 返回数据
    end
```

要点：

- **缓存命中**是绝大多数读请求的常态，块层根本不会被调到。
- **直接 I/O（O_DIRECT）** 绕过 Page Cache，直接构造 bio 提交块层。
- bio 的完成回调 `bi_end_io` 提交者在构造 bio 时设置，块层在请求真正完成后调用它。
- 设备驱动只需处理硬件提交和完成中断，I/O 合并、调度、重试、超时全部由块层处理。

---

## 6. 与之前 rootfs 笔记的连接

这是两份笔记直接交汇的地方：

```mermaid
graph LR
    R["root=/dev/mmcblk0p2<br/>内核命令行"] --> G["mmcblk0 gendisk"]
    G --> H["hd_struct 分区 1<br/>/dev/mmcblk0p2"]
    H --> B["block_device"]
    B --> Q["request_queue"]
    Q --> D["mmc 驱动 blk mq"]
    D --> F["eMMC 硬件"]
    F --> M["rootfs ext4 文件系统"]
```

- 内核命令行里的 `root=/dev/mmcblk0p2` 中的 `mmcblk0` 是 MMC 驱动创建的 `gendisk`，`p2` 是对应的 `hd_struct`（分区 2）。
- 内核挂载根文件系统时，通过 block device 找到对应的 `gendisk` 和 `request_queue`，然后通过这个队列向设备提交读请求，把 ext4 文件系统的元数据和数据块读进来。
- 理解块设备有助于理解：为什么 root= 参数要用 major/minor（或 UUID，最终仍映射到块设备）、为什么 rootfs 只能挂载在块设备上、为什么 initramfs 里需要先加载块设备驱动才能挂载真实根。

---

## 7. 常见误区

### 误区 1：块设备驱动也要实现 read/write

**为什么容易误解**：字符设备驱动要实现 `file_operations.read/write`，自然套用到块设备。

**正确理解**：块设备驱动**不实现** read/write。对块设备的读写由 VFS + Page Cache + 块层自动完成。驱动只需要实现 `blk_mq_ops.queue_rq` 或 `submit_bio` 来处理到达的 bio/request 即可。

### 误区 2：每个物理设备只有一个 minor

**为什么容易误解**：用户态看到 `/dev/sda` 是"整个磁盘"，以为它的 minor 唯一。

**正确理解**：一个 gendisk 必须至少分配一个 minor（给整个磁盘），**每个分区还会占用一个 minor**。`alloc_disk(NR_MINORS)` 里的 NR_MINORS 必须包含所有可能的分区数 + 1（磁盘自身）。所以常见的 `MKDEV(8, 0)` 是 sda 本体，`MKDEV(8, 1)` 是 sda1，`MKDEV(8, 2)` 是 sda2，以此类推。

### 误区 3：`register_blkdev()` 失败就不能创建设备

**为什么容易误解**：把 register_blkdev 等同于设备注册。

**正确理解**：从 Linux 4.9 起，`register_blkdev()` 只是分配 major 和 `/proc/devices` 登记，**创建设备的关键步骤是 `add_disk()`**。驱动可以完全省略 `register_blkdev()` 调用，只做 `alloc_disk` + 填字段 + `add_disk`，功能一样。现代驱动仍调用它是为了在 `/proc/devices` 上露个名，方便调试。

### 误区 4：blk-mq 的软件队列会做 I/O 调度，硬件队列也会

**正确理解**：I/O 调度器只运行在**软件队列**上。请求 dispatch 到硬件队列后就不再调度/合并了，直接交给驱动。硬件队列纯粹是并发通道。

---

## 8. 版本演进与差异速查

块层 API 变动较频繁，正式学习时务必确认自己针对的内核版本。

| 内核版本 | 变化 | 影响 |
|---|---|---|
| 4.9 起 | `register_blkdev` 变为可选 | 驱动可省略此调用 |
| 4.14 起 | blk-mq 成为默认路径，legacy 单队列标记 deprecated | 新驱动必须用 blk-mq |
| 5.0 起 | 块层废弃 `make_request_fn` 回调（旧式 bio 直接提交） | 只能走 blk-mq 路径 |
| 5.x 起 | `blk_mq_ops.queue_rq` 成为标准驱动接口 | NVMe、sd 等全部迁移 |
| 5.x 起 | `submit_bio` 添加到 `block_device_operations`，现代 blk_ops 接口可用 | 驱动可直接处理 bio，绕过 request |
| 6.x 起 | `poll_bio` 添加到 `block_device_operations`，用于轮询完成模式 | 高性能应用可选 |

---

## 9. 相关知识连接

- **字符设备驱动**：对比学习，理解为什么块设备要有专门的 API。
- **VFS 与文件缓存**：Page Cache、Buffer Cache 在 bio 提交前缓存数据，对性能影响极大。
- **I/O 调度器**：mq-deadline、kyber、bfq、none 各有适用场景，SSD 通常设为 none。
- **NVMe 驱动**：现代高性能块驱动的最佳示例，完全基于 blk-mq + blk_ops。
- **存储栈堆叠（md/LVM/dm）**：md RAID、LVM、dm-crypt 等都是块层上的堆叠设备。
- **用户态块设备（loop device / nbd）**：块设备的 bio/request 可以发给用户态处理。
- **文件系统（ext4/XFS）**：文件系统提交的底层 I/O 就是 bio。
- **与 rootfs 的关系**：见第 6 节。

---

## 10. 正式学习时重点关注

1. **bio 结构体**：`bio_vec[]` 为什么是 page 向量？`bi_end_io` 完成回调的调用链怎么跑的？
2. **gendisk / hd_struct / block_device**：三者是什么关系？一次 open `/dev/sda1` 会创建哪些对象？
3. **blk-mq 架构**：软件队列和硬件队列各自的职责边界在哪？为什么 mq-deadline 只能作用在软件队列？
4. **驱动注册的真正入口**：为什么 `add_disk()` 比 `register_blkdev()` 更关键？加 disk 之前驱动必须准备好什么？
5. **队列深度与并发**：`queue_depth` 太小会怎样？太大又会怎样？NVMe 的 64K 队列深度意味着什么？
6. **submit_bio 与 queue_rq 的差异**：两种驱动路径（bio 直接 vs request 合并）各自的权衡？
7. **I/O 调度器选型**：HDD 和 SSD 分别应该用哪个？为什么 `none` 适合 NVMe？
8. **bio 完成回调链**：从硬件中断 → 驱动 → blk_mq_complete_request → bi_end_io 的完整路径。
9. **动手写一个 ramdisk 驱动**：最小的 blk-mq 驱动，用 `brd.c`（内核自带的 RAM disk）做参考。
10. **NVMe 驱动源码**：`drivers/nvme/host/` 是学习现代 blk 驱动的最佳案例。

---

## 11. 参考资料

只列最值得继续阅读的权威来源：

1. Linux Kernel 官方文档：blk-mq Multi-Queue Block IO — https://www.kernel.org/doc/html/latest/block/blk-mq.html
2. Linux Kernel Labs：Block Device Drivers — https://linux-kernel-labs.github.io/labs/block_device_drivers.html
3. Linux Kernel 官方文档：Notes on bio rewrite（过时但对 bio 设计动机有帮助）— https://www.kernel.org/doc/Documentation/block/biodoc.rst
4. Linux 内核源码 `include/linux/blkdev.h`、`include/linux/genhd.h`、`include/linux/blk_types.h` — 所有结构体和 API 的权威定义
5. Linux 内核源码 `drivers/block/brd.c`（RAM disk）— 最小 blk-mq 驱动参考
6. Linux 内核源码 `drivers/nvme/host/` — 现代高性能块驱动参考
7. LWN.net 经典专栏：Driver porting: a simple block driver — https://lwn.net/Articles/25415/
8. Bootlin：Block device drivers（旧但有图示）— https://bootlin.com/doc/legacy/block-drivers/block_drivers.pdf
