# WSL 命令（在 PowerShell / CMD 执行，**不是WSL内部bash**）

> 简写：`-l` = `--list`；`-v` = `--verbose`；`-d` = `--distribution`；`-u` = `--user`

## ✅ 查看、状态

```
wsl --version          # 查看WSL内核、版本
wsl --status           # 查看默认发行版、默认版本WSL1/WSL2
wsl -l -v              # 列出已安装发行版 + 版本/运行状态（最常用）
wsl --list --online    # 查看可在线安装的发行版
wsl --help             # 帮助
```

## ✅ 安装、启动、切换

```
wsl --install                          # 默认安装Ubuntu
wsl --install -d Ubuntu-18.04          # 指定发行版安装
wsl                                    # 启动默认子系统
wsl -d Ubuntu-18.04                    # 启动指定发行版
wsl -d Ubuntu-18.04 -u root            # 以root启动
wsl --set-default Ubuntu-18.04        # 设置默认启动的发行版
wsl --set-default-version 2           # 默认使用WSL2
wsl --set-version Ubuntu-18.04 2       # 将某个发行版切换为WSL2
```

## ✅ 停止、重启（你开发Tina经常用到）

```
wsl --terminate Ubuntu-18.04    # 单独关闭某个发行版
wsl --shutdown                  # 全部关闭WSL虚拟机（解决interop、网络、vhdx卡死）
```

## ✅ 备份 & 迁移（解决C盘爆满）

```
# 导出快照
wsl --export Ubuntu-18.04 D:\wsl_backup\ubuntu18.tar
# 导入到D盘（名字 存放路径 tar包 --version 2）
wsl --import Ubuntu-18.04 D:\wsl\Ubuntu18 D:\wsl_backup\ubuntu18.tar --version 2
# 卸载（删除）发行版
wsl --unregister Ubuntu-18.04
```

## ✅ 更新WSL内核

```
wsl --update
wsl --update --web-download
```

## ✅ 在Windows直接跑Linux命令（不用先进入wsl）

```
wsl ls ~
wsl grep xxx file.txt
```

------

# 🟢 WSL Linux 内部（bash 里）实用配套

```
# 退出wsl
exit

# 查看Windows主机IP（WSL访问Windows服务用）
cat /etc/resolv.conf

# 查看WSL自身IP
hostname -I

# 调用Windows程序（explorer、notepad、code.exe）
explorer.exe .
notepad.exe xxx.txt
```

# 🟡 配套你刚才遇到的 code . 报错

> 不要在WSL里直接调用 `/mnt/d/.../code`，优先：Windows VSCode → Remote-WSL扩展 → Connect to WSL: Ubuntu-18.04

# 🟡 补充：usbipd（嵌入式串口透传，你调试Tina必备，Windows管理员）

```
usbipd list
usbipd bind --busid 3-4
usbipd attach --wsl --busid 3-4
usbipd detach --busid 3-4
```

# 🟡 两个配置文件位置

1. `%UserProfile%\.wslconfig`：全局WSL2内存、CPU限制（Windows）
2. `/etc/wsl.conf`：子系统内部，systemd、interop开关（WSL内）

```
[boot]
systemd=true
[interop]
enabled=true
appendWindowsPath=true
```

改完后必须 `wsl --shutdown` 生效。

------

### 速记优先级（你日常开发顺序）

1. `wsl -l -v` 看状态
2. `wsl --shutdown` 卡死/网络/interop异常时
3. `wsl -d Ubuntu-18.04` 启动
4. 迁移备份：`export / import`

