# 嵌入式 Linux rootfs 根文件系统

> 面向在正式学习前建立可靠认知的知识地图。阅读完成后应能回答 rootfs 是什么、为什么存在、在启动链中的位置、由什么组成、如何被挂载和切换，以及正式学习时该重点关注什么。

---

## 1. 先建立整体认知

### 1.1 一句话定义

**rootfs（Root Filesystem，根文件系统）** 是 Linux 内核启动后挂载的第一个文件系统，它提供 `/` 这个根目录，以及内核之外运行用户空间所必需的一切：`init` 程序、共享库、设备节点、配置文件和命令。

没有根文件系统，内核即使成功启动也无法进入用户空间。

### 1.2 为什么存在

Linux 内核本身只负责管理硬件、调度进程、提供系统调用，它**不包含任何用户空间程序**。内核启动完成后，必须找到并执行第一个用户空间进程（PID 1，通常是 `/sbin/init`）。这个进程从哪里来？它必须存在于某个被挂载为根目录的文件系统里。

所以根文件系统要解决的问题是：

```text
内核启动完成
    ↓
需要运行第一个用户进程 PID 1
    ↓
PID 1 的可执行文件 库 设备节点 配置 在哪
    ↓
必须有一个挂载到 / 的文件系统 即 rootfs
```

如果内核找不到可挂载的根文件系统，会直接崩溃并打印：

```text
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(...)
```

### 1.3 在整个启动链中的位置

嵌入式 Linux 的典型启动链如下，rootfs 是连接内核与用户空间的关键一环：

```mermaid
graph LR
    A[Bootloader U-Boot] -->|加载| B[Kernel Image]
    A -->|加载| C[initramfs cpio]
    B -->|解压到| D["rootfs 始终存在的内存根"]
    C -->|解压到| D
    D -->|运行 /init PID1| E[早期用户空间]
    E -->|挂载并切换根| F["真实根文件系统"]
    F -->|exec /sbin/init| G[用户空间 应用与服务]
```

> 这张图揭示了一个容易被忽略的事实：从内核的角度看，**rootfs 从开机那一刻起就存在**，只是大多数系统会立刻用另一个文件系统把它“盖住”。这一点在第 2 节详细说明。

### 1.4 知识地图

下面这张图展示 rootfs 这一主题的核心组成及其关系，后续章节逐一展开：

```mermaid
graph LR
    R["rootfs 根文件系统"] --> N["本质 内核始终存在的 tmpfs 实例"]
    R --> I["initramfs cpio 早期用户空间"]
    R --> M["真实根 root= 指定的分区或介质"]
    R --> D["目录结构 FHS 最小集合"]
    R --> P["init PID 1 与启动脚本"]
    R --> V["设备节点 /dev 管理"]
    R --> F["镜像格式与制作方式"]
```

---

## 2. rootfs 到底是什么

### 2.1 严格定义

根据 Linux Kernel 官方文档（`Ramfs, rootfs and initramfs`）：

> Rootfs is a special instance of ramfs (or tmpfs, if that's enabled), which is always present in Linux systems.

即：

- **rootfs 是 ramfs 的一个特殊实例**（如果启用了 `CONFIG_TMPFS`，则默认使用 tmpfs）。
- 它在 Linux 系统中**始终存在**，不可通过配置关闭。
- 大多数系统只是把另一个文件系统挂载到 rootfs 之上，然后忽略它；一个空的 ramfs 实例占用空间极小。

### 2.2 直觉理解与严格理解

**直觉理解**：可以把 rootfs 想象成内核启动时先在内存里铺好的一张“空白根目录画布”。后续要么直接在这张画布上放内容（即 initramfs 作为最终根），要么把一张“真实硬盘根”的画覆盖到它上面（即挂载真实根分区）。

**严格理解**：较新的内核使用一个不可变的空文件系统 **nullfs** 作为 VFS 层次的真正根，再把可变的 rootfs（tmpfs/ramfs）挂载在 nullfs 之上。这种设计让 `pivot_root()` 和卸载 initramfs 能够正常工作（内核文档，`docs.kernel.org` 当前版本）。

> **版本差异提醒**：在引入 nullfs 之前的内核文档中，描述是“rootfs 既不能被 pivot_root，也不能被 umount”，因此 initramfs 切换根必须使用 `switch_root`（见第 4 节）。引入 nullfs 之后，`pivot_root()` 从 initramfs 也可以正常工作。但 `switch_root` 仍是各发行版和 BusyBox 提供的标准工具，实际工程中最常见。

### 2.3 ramfs / tmpfs / ramdisk 的区别

理解 rootfs 必须先区分这三个相似概念：

| 概念 | 本质 | 大小限制 | 是否需要文件系统驱动 | VM 能否回收内存 |
|---|---|---|---|---|
| ramfs | 把 page cache 和 dentry cache 导出为 RAM 文件系统，无后端存储 | 不可限制，可写满内存 | 不需要 | 不能（页面永远不会标记为 clean） |
| tmpfs | ramfs 的衍生物 | 可限制大小，可写入 swap | 不需要 | 能（可换出到 swap） |
| ramdisk | 从 RAM 划出固定大小的合成块设备，再在其上格式化为 ext2 等 | 固定大小 | 需要 ext2 等驱动 | 间接 |

要点：

- rootfs 优先用 **tmpfs**（若 `CONFIG_TMPFS=y`），可用 `rootfstype=ramfs` 强制使用 ramfs。
- 老式 **ramdisk（initrd 的基础）** 已基本被 initramfs 取代：它需要文件系统驱动，且存在从假块设备到 page cache 的不必要内存拷贝。

---

## 3. 启动链中的两阶段根：initramfs 与真实根

### 3.1 内核启动时发生了什么

Linux 2.6 及以后的内核**必定**包含一个 gzip 压缩的 **cpio 归档**，在启动时被解压进 rootfs，这个归档就是 **initramfs（Initial RAM Filesystem）**。内核解压后会做一个判断：

1. 如果 rootfs 中存在 `/init` 文件 → 以 **PID 1** 执行它，由它负责后续启动（包括找到并挂载真实根）。
2. 如果不存在 `/init` → 内核回退到旧逻辑，根据命令行 `root=` 参数定位并挂载根分区，然后执行其中的 `/sbin/init`。

```mermaid
graph TD
    A[内核解压内置 initramfs 到 rootfs] --> B{"rootfs 中有 /init 吗"}
    B -->|有| C["执行 /init 作为 PID 1"]
    B -->|无| D["按 root= 参数挂载根分区"]
    D --> E["执行根分区中的 /sbin/init"]
    C --> F["/init 挂载真实根 并切换根"]
    F --> E
```

内置 initramfs **默认是空的**（x86 上约 134 字节），所以默认走第 2 条路径。通过 `CONFIG_INITRAMFS_SOURCE` 可以让内核构建时把一个目录、cpio 归档或文本说明打包进去，也可以由 bootloader 通过 initrd 机制传入一个外部 cpio.gz，内核会自动识别它是 initramfs 还是老式 initrd。

### 3.2 initramfs 与老式 initrd 的区别

这是学习时极易混淆的点，必须分清：

| 对比项 | initrd（老式） | initramfs（现代） |
|---|---|---|
| 打包形式 | gzip 后的文件系统镜像（如 ext2） | gzip 后的 cpio 归档 |
| 是否需要文件系统驱动 | 需要（内核必须内建 ext2 等驱动） | 不需要，内核自带 cpio 解析器 |
| 与内核镜像的关系 | 始终是 bootloader 加载的独立文件 | 默认链接进内核镜像，也可外部传入 |
| 切换根的方式 | `pivot_root` 后 umount ramdisk | `switch_root`（或新内核的 pivot_root） |
| init 是否返回内核 | `/initrd` 做完设置后返回内核 | `/init` 不返回，通过 exec 移交 |
| 内存效率 | 存在块设备到 page cache 的拷贝 | 直接使用 page cache，效率更高 |

> 现代嵌入式系统几乎都使用 initramfs。理解 initrd 主要是为了读懂旧资料和内核文档中的历史描述。

### 3.3 为什么需要早期用户空间

内核文档明确指出，找到并挂载真实根设备这件事很复杂：根分区可能跨多个设备（RAID）、可能在网络上（需要 DHCP、登录服务器）、可能在可移动介质上（需要动态设备号和持久化命名，即完整的 udev）、可能被压缩/加密/写时复制/loopback 挂载。这些复杂性（本质上是策略）应当在用户空间处理，而不是塞进内核。这就是 initramfs / early userspace 存在的根本原因。

---

## 4. 根切换：switch_root 与 pivot_root

当 initramfs 中的 `/init` 找到并挂载了真实根文件系统后，需要把根从内存中的 rootfs 切换到真实根，然后执行真实根里的 `/sbin/init`。这一步就是**根切换**。

### 4.1 为什么不能直接 umount rootfs

rootfs 是挂载在 nullfs 之上的特殊实例，进程默认就运行在它上面。无法简单地 umount 自己正在使用的根，也无法在旧内核中对 rootfs 调用 `pivot_root`。因此需要专门的机制。

### 4.2 两种方式

**`switch_root`**（BusyBox 和 util-linux 都提供，initramfs 最常用）：

它实际做了三件事：

1. 用 `find -xdev / -exec rm` 删除 rootfs 中除了切换目标之外的所有内容，释放内存；
2. 用 `mount --move` 把新根移动到 `/`，再 `chroot` 过去；
3. `exec` 新根里的 init 程序（PID 保持不变）。

典型用法：

```bash
exec switch_root /mnt/root /sbin/init
```

**`pivot_root`**：把当前根移动到新根下的某个目录，再把新根变成 `/`。引入 nullfs 之后，从 initramfs 也能正常使用；在容器（overlay 根）场景也常用。

> 工程结论：在 initramfs 场景下优先用 `switch_root`，它是为这个场景设计的标准工具。

---

## 5. 一个最小 rootfs 的组成：FHS 目录结构

rootfs 里该放什么，遵循 **FHS（Filesystem Hierarchy Standard，文件系统层次结构标准）**。当前版本为 FHS 3.0（Linux Foundation，2015）。

### 5.1 根目录主要内容

| 目录 | 作用 | 嵌入式是否必需 |
|---|---|---|
| `/bin` | 所有用户可用的基本命令二进制（如 sh、ls、mount） | 必需 |
| `/sbin` | 基本系统二进制（如 init、reboot、ifconfig） | 必需 |
| `/etc` | 主机特定的系统配置（inittab、fstab、passwd） | 必需 |
| `/dev` | 设备文件节点 | 必需（可用 devtmpfs 动态生成） |
| `/lib` | 基本共享库和内核模块 | 动态链接时必需 |
| `/proc` | 内核与进程信息虚拟文件系统（procfs） | 挂载点必需 |
| `/sys` | 内核与系统信息虚拟文件系统（sysfs） | 挂载点必需 |
| `/tmp` | 临时文件 | 建议 |
| `/usr` | 二级层级（/usr/bin、/usr/lib、/usr/share 等） | 视规模而定 |
| `/var` | 可变数据（日志、运行时状态） | 视规模而定 |
| `/run` | 运行时变量数据（FHS 3.0 新增，替代旧的 /var/run） | 现代系统建议 |
| `/root` | root 用户主目录 | 可选 |
| `/boot` | bootloader 静态文件 | 嵌入式常独立分区或省略 |

FHS 第 6 章还规定了根文件系统必须存在的最小集合，其中 `/proc` 和 `/sys` 是必须的挂载点。

### 5.2 嵌入式的简化：BusyBox 单二进制模式

嵌入式 rootfs 通常不会像桌面发行版那样放几百个独立二进制。BusyBox 官方文档的一句话概括了最小系统：

> To create a working system, just add /dev, /etc, and a Linux kernel.

BusyBox 把数百个命令（`sh`、`ls`、`mount`、`init`、`mdev`、`switch_root` 等）编译进**一个二进制文件** `/bin/busybox`，再通过符号链接访问：

```text
/bin/sh      -> /bin/busybox
/bin/ls      -> /bin/busybox
/sbin/init   -> /bin/busybox
/sbin/mdev   -> /bin/busybox
```

BusyBox 运行时根据 `argv[0]`（即被调用时的符号链接名）决定执行哪个子命令。这种模式把 rootfs 的 `/bin` 和 `/sbin` 压缩到极小体积，是嵌入式最常见的做法。

### 5.3 最小可启动 rootfs 的关键三件套

一个能启动到 shell 的最小 rootfs，核心是：

1. **`/init` 或 `/sbin/init`** — PID 1 入口；
2. **`/dev/console`**（字符设备，主设备号 5 次设备号 1）— 内核输出控制台，init 打开它作为标准输入输出；
3. **C 库与命令** — 静态链接的 BusyBox，或动态链接时的 `/lib/ld-*.so` 和 `/lib/libc.so`。

initramfs 配置文本中创建这些条目的典型写法（来自内核文档的 `gen_init_cpio` 格式示例）：

```text
dir     /dev            755 0 0
nod     /dev/console    644 0 0 c 5 1
dir     /bin            755 0 0
slink   /bin/sh         busybox 777 0 0
file    /bin/busybox    initramfs/busybox 755 0 0
dir     /proc           755 0 0
dir     /sys            755 0 0
file    /init           initramfs/init.sh 755 0 0
```

---

## 6. init 与启动脚本

### 6.1 PID 1 的责任

`init` 是系统的第一个用户空间进程（PID 1），它的特殊性在于：

- 内核启动后执行的第一个用户程序就是它；
- 它是所有其他用户进程的祖先；
- 它会收养（reparent）变成孤儿的进程；
- 如果它退出，内核会 panic。

它的核心工作是：挂载必要的文件系统、创建设备节点、启动系统服务和 getty/login、在进程退出时重启它们。

### 6.2 BusyBox init 与 /etc/inittab

嵌入式最常用的 init 是 BusyBox 自带的 init（Buildroot 的 `BR2_INIT_BUSYBOX` 即启用它）。它的行为由 `/etc/inittab` 控制。每条记录的格式为：

```text
id:runlevel:action:process
```

BusyBox 简化了 runlevel 概念，前两个字段常常为空。常用 `action`：

| action | 含义 |
|---|---|
| `sysinit` | 系统初始化时执行一次 |
| `respawn` | 进程退出后重新启动（如 getty/shell） |
| `askfirst` | 类似 respawn，但先提示“按回车继续” |
| `once` | 执行一次，不等待也不重启 |
| `wait` | 执行并等待其完成 |
| `ctrlaltdel` | 收到 Ctrl+Alt+Del 时执行 |
| `shutdown` | 关机时执行 |

一个典型的嵌入式 `/etc/inittab`：

```text
# /etc/inittab  BusyBox init
::sysinit:/etc/init.d/rcS
::respawn:-/bin/sh
ttyS0::respawn:/sbin/getty -L ttyS0 115200 vt100
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
```

其中 `/etc/init.d/rcS` 是启动脚本，负责挂载文件系统、启动 mdev、配置网络等：

```sh
#!/bin/sh
# /etc/init.d/rcS
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
echo /sbin/mdev > /proc/sys/kernel/hotplug
mdev -s
```

> 这份脚本对应知识地图中的“设备节点管理”和“虚拟文件系统挂载”：先把 proc/sys/devtmpfs 挂载好，再让 mdev 扫描并填充 `/dev`。

---

## 7. 设备节点从哪来：`/dev` 的管理方式

用户空间通过 `/dev` 下的设备节点访问硬件。这些节点从哪来，有三种主流方式，嵌入式从旧到新演进：

| 方式 | 节点来源 | 随硬件热插拔变化 | 典型场景 |
|---|---|---|---|
| 静态 device table | 制作 rootfs 时预先生成，持久存于镜像 | 否 | 最传统、最简单 |
| devtmpfs | 内核在运行时自动创建/删除 | 是 | 现代内核默认 |
| devtmpfs + 设备管理器 | devtmpfs 提供基础节点，mdev/udev 做额外配置 | 是 | 需要权限/符号链接/固件加载时 |

### 7.1 静态 device table

旧的经典方式：用一个设备表文件（如 Buildroot 默认的 `system/device_table_dev.txt`）在制作 rootfs 时一次性 `mknod` 出标准设备节点，持久保存在 rootfs 镜像里。设备不会随硬件增删而变化，适合设备固定的简单系统。

### 7.2 devtmpfs

根据 Buildroot 和 Yocto 的官方文档，`devtmpfs` 是内核提供的内存文件系统，挂载到 `/dev` 后，**内核会在设备注册/注销时自动创建和删除对应的设备节点**，无需用户空间介入。它不跨重启持久化（每次启动由内核重新填充）。需要内核开启：

```text
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y   # 让内核在启动早期自动挂载到 /dev
```

开启 `CONFIG_DEVTMPFS_MOUNT` 后，内核会在执行 init 之前就把 devtmpfs 挂到 `/dev`，这样即使 rootfs 里没有预先创建 `/dev/console`，init 也能正常打开控制台。

### 7.3 devtmpfs + mdev / udev

devtmpfs 只解决“节点存在”，但实际工程还常需要：设置节点权限和属主、创建有意义的符号链接（如 `/dev/disk/by-uuid`）、加载固件、执行热插拔动作。这些由用户空间的设备管理器完成：

- **mdev**：BusyBox 的一部分，轻量，配置文件 `/etc/mdev.conf`，通过内核 hotplug 机制（写入 `/proc/sys/kernel/hotplug`）被调用。适合嵌入式。
- **udev / eudev**：桌面/服务器主流，功能更强大；eudev 是 udev 脱离 systemd 的独立分支，常用于不需要 systemd 的嵌入式系统。

---

## 8. rootfs 镜像格式与制作方式

### 8.1 常见镜像格式对比

rootfs 最终要写入存储介质并被挂载，不同介质和需求选择不同格式：

| 格式 | 读写 | 压缩 | 典型介质 | 特点 |
|---|---|---|---|---|
| squashfs | 只读 | 高（比 JFFS2 省约 20% 到 30%） | NOR/NAND/eMMC 只读分区 | 体积最小，常作为只读根，配合 tmpfs/overlay 提供可写层 |
| ubifs | 读写 | 支持 | NAND/NOR flash（经 UBI 层） | 现代 flash 首选，挂载快、支持压缩、带损耗均衡 |
| jffs2 | 读写 | 支持 | NOR flash | 挂载慢（需扫描整片 flash），已逐步被 ubifs 取代 |
| ext4 | 读写 | 不支持 | eMMC/SD/块设备 | 嵌入式 eMMC 上的常见读写根 |
| cramfs | 只读 | 支持 | 旧 NOR flash | 老旧格式，已较少使用 |

选择要点：**先看介质（NOR/NAND/eMMC），再看是否需要写，最后看挂载速度和体积**。NAND flash 上优先 ubifs；需要只读根 + 极小体积用 squashfs；eMMC 上用 ext4。

### 8.2 制作方式

| 方式 | 说明 | 适用阶段 |
|---|---|---|
| 手工制作 | 用 BusyBox 编译出 `_install`，补 `/etc`、创建设备节点、打包 | 学习原理、最小系统 |
| BusyBox | 提供 `make install` 生成基础目录，再手工补齐 | 简单产品、学习 |
| Buildroot | 一键交叉编译工具链 + kernel + bootloader + rootfs，产出多种镜像格式 | 中小规模产品 |
| Yocto / OpenEmbedded | 完整的 Linux 发行版构建框架，灵活但复杂 | 中大型产品、长期维护 |

Buildroot 产出 rootfs 时，可通过配置选择 init 系统（BusyBox init / systemd / 无）、设备管理方式（静态 / devtmpfs / devtmpfs+mdev / udev）和镜像格式（`BR2_TARGET_ROOTFS_*`）。

### 8.3 内核如何找到真实根：命令行参数

bootloader（U-Boot 的 `bootargs`）通过内核命令行告诉内核根在哪：

```text
root=/dev/mmcblk0p2 rootfstype=ext4 rootwait rw init=/sbin/init
```

| 参数 | 作用 |
|---|---|
| `root=` | 指定根设备，如 `/dev/mmcblk0p2`、`UUID=...`、`/dev/nfs` |
| `rootfstype=` | 指定根文件系统类型，避免内核逐个尝试 |
| `rootwait` | 等待根设备出现（块设备枚举异步时必要） |
| `ro` / `rw` | 以只读或读写挂载根 |
| `init=` | 指定真实根上要执行的 init 程序，默认 `/sbin/init` |
| `rdinit=` | 指定 initramfs 中的 init 程序，默认 `/init` |

---

## 9. 常见误区

### 误区 1：rootfs 就是硬盘上的根分区

**为什么容易误解**：日常在 PC 上，根分区 `/dev/sda1` 被挂载到 `/`，看起来 rootfs 就是那块硬盘分区。

**正确理解**：rootfs 本质是内核中**始终存在的内存文件系统实例**（ramfs/tmpfs）。硬盘上的根分区是后来挂载到 rootfs 之上的“真实根”。平时看到的 `/` 是真实根分区盖在 rootfs 上之后的样子。

### 误区 2：initramfs 是可有可无的

**正确理解**：initramfs 机制（内核内置 cpio 解压进 rootfs）在 2.6 以后的内核中**始终存在、必定执行**，只是默认归档为空。可以不提供外部 initramfs，但不能说“没有 initramfs 这一步”。

### 误区 3：`/dev` 下的节点必须预先做进 rootfs 镜像

**正确理解**：开启 `CONFIG_DEVTMPFS_MOUNT` 后，内核会在启动早期自动用 devtmpfs 填充 `/dev`，rootfs 镜像里可以完全没有设备节点。只有在不使用 devtmpfs 的老系统上，才需要在镜像里静态 `mknod`。

### 误区 4：initrd 和 initramfs 是一回事

**正确理解**：两者都用于早期启动，但 initrd 是需要文件系统驱动的块设备镜像，用 pivot_root 切换；initramfs 是无需驱动的 cpio 归档，用 switch_root 切换。现代系统用 initramfs。

---

## 10. 相关知识连接

rootfs 不是孤立知识，它与以下主题紧密相连（后续按需深入）：

- **VFS（虚拟文件系统）**：rootfs 是 VFS 根的承载者，挂载、切换根都在 VFS 层完成。
- **procfs / sysfs**：rootfs 中 `/proc` 和 `/sys` 的挂载点，init 脚本负责挂载。
- **kmod 与内核模块**：initramfs 的经典用途之一就是加载访问真实根所需的驱动模块。
- **C 库选择**：glibc 体积大，uClibc-ng / musl 适合嵌入式；静态链接可省掉 `/lib` 依赖。
- **overlayfs**：只读 squashfs 根 + 可写 overlay 层，是嵌入式“可升级、可恢复”根文件系统的常见方案。
- **NFS root**：开发阶段常用 `root=/dev/nfs` 通过网络挂载根，免反复烧写。
- **systemd**：大型嵌入式（如车载、工控）会用 systemd 替代 BusyBox init，rootfs 结构随之变化。
- **设备树与内核启动参数**：`bootargs` 中的 `root=` 等参数常来自设备树的 `chosen` 节点。

---

## 11. 正式学习时重点关注

1. **rootfs 的内存本质**：为什么它始终存在，nullfs / rootfs / tmpfs 三者是什么关系。
2. **initramfs 的执行路径**：内核解压后如何决定执行 `/init` 还是回退到挂载根分区。
3. **initrd 与 initramfs 的区别**：各自的打包形式、是否需要驱动、切换根的方式。
4. **根切换的细节**：`switch_root` 具体做了哪几步，为什么不能直接 umount 当前根。
5. **最小 rootfs 的组成**：为什么 `/dev/console`、`/init`、C 库三者缺一不可。
6. **`/etc/inittab` 的运行机制**：sysinit / respawn / askfirst 各自在什么时机触发。
7. **`/dev` 的三种来源**：静态节点、devtmpfs、devtmpfs+mdev/udev 的差异，内核配置项是什么。
8. **镜像格式与介质的匹配**：什么情况下选 squashfs / ubifs / ext4。
9. **内核命令行 `root=` 系列参数**：`rootwait`、`rootfstype` 解决什么实际问题。
10. **从 0 手工做一个能启动的最小 rootfs**：用 BusyBox 静态编译 + cpio 打包 initramfs，在 QEMU 中验证。

---

## 12. 参考资料

只列最值得继续阅读的权威来源：

1. Linux Kernel 官方文档：Ramfs, rootfs and initramfs — https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html
2. Linux Kernel 官方文档：Using the initial RAM disk (initrd) — https://www.kernel.org/doc/html/v5.15/admin-guide/initrd.html
3. Filesystem Hierarchy Standard 3.0 — https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html
4. Linux Kernel 官方文档：UBI File System (UBIFS) — https://docs.kernel.org/filesystems/ubifs.html
5. Buildroot 用户手册（init 系统、设备管理、rootfs 镜像）— https://buildroot.org/downloads/manual/manual.html
6. Yocto Project 设备管理文档 — https://docs.yoctoproject.org/5.3/dev-manual/device-manager.html
7. BusyBox 官方说明 — https://www.busybox.net/downloads/BusyBox.html
8. Linux Kernel 文档：Mounting the root filesystem via NFS (nfsroot) — https://www.kernel.org/doc/html/v5.9/admin-guide/nfs/nfsroot.html
