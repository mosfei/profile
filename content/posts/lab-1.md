---
title: "实验一：Linux安装及基本命令练习"
date: 2026-11-26
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "命令行"]
---
## 实验一：Linux安装及基本命令练习

### 一、 实验目的

- 掌握虚拟机软件（如 VMware Workstation 或 VirtualBox）的基本使用方法；
- 熟悉 Linux 操作系统（如 CentOS / Ubuntu）的安装流程；
- 学会通过虚拟机克隆 / 导入导出功能快速部署多台 Linux 系统；
- 掌握使用 SSH 命令实现 Linux 系统之间的远程连接。
- 掌握 Linux 系统的基本目录操作、文件操作命令

### 二、实验原理

#### 1. 虚拟机技术

​	虚拟机软件通过软件模拟具有完整硬件系统功能的计算机系统，在物理机上虚拟出多台独立运行的客户机（Guest OS），每台客户机可安装不同的操作系统。虚拟化层（Hypervisor）负责把宿主机的 CPU、内存、磁盘、网络等物理资源抽象并分配给各虚拟机，使多个系统可以在同一台物理机上并行运行而互不干扰。

#### 2. 虚拟网络模式

​	虚拟机常用的网络连接模式有桥接（Bridged）、NAT 与仅主机（Host-only）：

|    模式    |                             特点                             |              适用场景               |
| :--------: | :----------------------------------------------------------: | :---------------------------------: |
|  **桥接**  | 虚拟机与宿主机处于同一物理网段，拥有独立 IP，可被局域网其他机器访问 | 需要虚拟机像真实主机一样联网/被访问 |
|  **NAT**   | 虚拟机通过宿主机共享上网，外部不能直接访问虚拟机（可做端口映射） |    仅需虚拟机访问外网，搭建简单     |
| **仅主机** |         虚拟机仅与宿主机及同模式虚拟机互通，不连外网         |         封闭的实验/测试环境         |

#### 3. 虚拟机克隆与导入导出

​	克隆（Clone）可在不破坏原虚拟机的前提下生成一份完全相同的副本；导入 / 导出（Export / Import，常导出为 OVA/OVF 文件）则把整台虚拟机打包成文件，便于备份与迁移到其他宿主机。本实验用导出第一台虚拟机文件、再导入生成第二台的方式快速部署。

**4. SSH 远程连接**

​	SSH（Secure Shell）是一种加密网络协议，用于在不安全网络上安全地运行网络服务。通过 SSH，用户可以从一台 Linux 系统远程登录另一台 Linux 系统，执行命令和传输文件。其默认端口为 22，登录认证支持「口令」与「密钥对」两种方式，所有通信均经加密，因此比传统的 Telnet / FTP 更安全。

**5. Linux 文件系统结构**

​	Linux 采用树形目录结构，根目录为 /，常见目录包括：

*   **`/bin`**：基本命令文件
*   **`/etc`**：系统配置文件
*   **`/home`**：用户主目录
*   **`/root`**：超级用户主目录
*   **`/tmp`**：临时文件目录

### 三、实验仪器

|     类别     |                 名称 / 规格                  |                             说明                             |
| :----------: | :------------------------------------------: | :----------------------------------------------------------: |
|    宿主机    |             Windows 10/11 物理机             |           CPU 支持虚拟化（VT-x/AMD-V），≥8GB 内存            |
|  虚拟机软件  | VMware Workstation Pro 或 Oracle VirtualBox  |                     二选一，建议版本较新                     |
| 操作系统镜像 | CentOS 7/8 或 Ubuntu 20.04/22.04 的 ISO 文件 | 从官方渠道下载，或者中科大镜像源下载 https://mirrors.ustc.edu.cn/ |
|     网络     |            可访问局域网 / 互联网             |                   用于 NAT 上网与 SSH 互联                   |
|   辅助工具   |    SSH 客户端（系统自带 ssh / scp 命令）     |                        Linux 终端即可                        |

### 四、实验内容与步骤

#### （一）安装虚拟器软件并新建一台Linux虚拟机

注：本人这里已经完成相应操作，该内容只展示结果，后续操作将使用Ubantu20.04版本进行展示。

![image-20261125213021961](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213021961.png)

![image-20261125213134083](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213134083.png)

#### （二）配置网络并验证虚拟机

1. 登录后，`Ctrl+Alt+T` 打开终端并输入以下命令查看 IP 地址：

```
ip addr        # 或 ifconfig
hostname -I    # 直接显示 IP
```

![image-20261125213506795](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213506795.png)   

![image-20261125213521167](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213521167.png)

![image-20261125213545258](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213545258.png)

2.测试外网连通性：

```
ping -c 4 www.baidu.com
```

![image-20261125213604114](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213604114.png) 

  3.确保 SSH 服务已启动（若未安装则先安装 openssh-server）：

```
# 安装 openssh-server 命令
sudo apt install openssh-server


systemctl status sshd    # CentOS/RHEL
systemctl status ssh     # Ubuntu

# 如未运行：
systemctl start sshd && systemctl enable sshd
```

![image-20261125213647612](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125213647612.png)

#### （三）基础命令练习

| 目录操作命令 |            用途            |                 示例                  |
| :----------: | :------------------------: | :-----------------------------------: |
|   **pwd**    | 显示当前工作目录的绝对路径 |                 `pwd`                 |
|    **cd**    |          切换目录          |      `cd /etc`、`cd ..`、`cd ~`       |
|    **ls**    |        列出目录内容        | `ls -la` （显示所有文件包括隐藏文件） |

```
# 查看当前目录
pwd
# 切换到 /etc 目录
cd /etc
# 查看目录内容（详细信息）
ls -l
# 返回用户主目录
cd ~
```

![image-20261125214106933](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125214106933.png)

![image-20261125214116294](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125214116294.png)

#### （四）克隆/导入导出生成第二台虚拟机

这里使用方法B进行操作，具体介绍如下：

**方法 B（克隆，推荐在同一宿主上使用。基于 VMware workstation 虚拟机软件）：**

- 关闭第一台虚拟机（关机，不要仅挂起）。
- 右键第一台虚拟机 →「管理」→「克隆」→ 选择「完整克隆」→ 命名第二台虚拟机。

![image-20261125214939260](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125214939260.png)

**启动第二台虚拟机，修改其 IP（避免与第一台冲突）与主机名：**

```
hostnamectl set-hostname node2    # 第二台改名，第一台可改 node1
ip addr                           # 确认两台 IP 不同且可互通
```

![image-20261125215402241](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125215402241.png)

![image-20261125215536551](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125215536551.png)

![image-20261125215413807](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125215413807.png)

#### （五）使用SSH从另一台虚拟机远程连接另一台

```
1.在第一台（node1）上，以第二台（node2）的用户远程登录： 
ssh 用户名@第二台 IP        # 例如：ssh hanmei@192.168.1.102
# 首次连接输入 yes 接受指纹，再输入对端用户密码即可登录

2. 登录成功后，在对端执行命令验证（如 uname -a、hostname），然后 exit 退出。
```

![image-20261125221523530](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125221523530.png)

![image-20261125221548949](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125221548949.png)

```
3. （可选）配置 SSH 密钥免密登录，体验更安全的认证方式：
ssh-keygen -t rsa -b 2048   # 一路回车生成密钥对
ssh-copy-id 用户名@第二台 IP  # 把公钥推送到对端
ssh 用户名@第二台 IP          # 再次连接免输密码
```

![image-20261125221905717](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125221905717.png)

![image-20261125221918030](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125221918030.png)

![image-20261125221926788](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125221926788.png)

### 五、思考题

#### 1. 为什么要使用虚拟机安装 Linux？直接安装双系统有什么优缺点？

**答案：**
使用虚拟机的主要目的是**安全、隔离、方便**。在虚拟机中做实验即使弄坏了系统，删掉重新建一个就行，完全不影响宿主机的正常使用。

**虚拟机 vs 双系统 优缺点对比：**

- **虚拟机（推荐实验用）：**
  - *优点*：无需重启即可切换系统；宿主机与虚拟机可以无缝复制粘贴文件；快照功能方便回滚；资源（CPU/内存）可动态分配。
  - *缺点*：性能有损耗（因为经过虚拟化层）；无法直接调用显卡硬件加速（不适合打游戏或做重度3D渲染）。
- **双系统（推荐日常主力用）：**
  - *优点*：性能100%发挥，直接调用底层硬件。
  - *缺点*：每次切换必须重启电脑；硬盘分区需要提前规划；安装过程稍有不慎可能导致引导损坏，丢失数据。

#### 2. 如果两台虚拟机无法互相 ping 通，如何解决？

**答案：**
排查步骤按照网络层级从下往上进行：

1. **检查网络模式**：确保两台虚拟机的网卡设置为**同一网络模式**（例如都选了“桥接”，或者都在同一个“NAT 网络”或“仅主机网络”中）。
2. **检查 IP 地址**：使用 `ip addr` 查看两台机器是否在**同一网段**，且 IP 地址**没有冲突**。如果冲突了，重启网络或手动配置不同 IP。
3. **检查防火墙**：Linux 的防火墙可能拦截了 ping 请求。可以临时关闭防火墙测试（Ubuntu: `sudo ufw disable`，CentOS: `sudo systemctl stop firewalld`）。
4. **检查虚拟机软件的网络设置**：在 VMware 的“虚拟网络编辑器”中，确认相关的虚拟网卡（如 VMnet8）没有被禁用，且 DHCP 服务正常开启。

#### 3. 导出 OVF 和直接克隆虚拟机有什么区别？各适用于什么场景？

**答案：**

- **克隆 (Clone)**：是直接在 VMware/VirtualBox 软件内部生成一份当前系统的完整副本。速度快，保留原虚拟机的硬件配置。
  - *适用场景*：**在同一台物理宿主机上**快速搭建多台环境进行组网实验（如集群搭建）。
- **导出 OVF/OVA**：将虚拟机打包成一个标准的文件格式（通常是一个包含磁盘文件、配置文件的压缩包），它脱离了具体的虚拟机软件限制。
  - *适用场景*：**跨平台迁移、备份归档或分享**。例如，把做好的实验环境发给同学，或者换新电脑时迁移虚拟机。

#### 4. 阐述下 Linux 目录树结构以及常用的目录操作命令。

**答案：**
**Linux 目录树结构**：Linux 只有一个根目录 `/`，所有文件和目录都挂载在这棵树下。常见目录含义：

- `/bin`：存放普通用户可用的基本命令。
- `/etc`：存放系统和软件的配置文件。
- `/home`：普通用户的主目录。
- `/root`：超级管理员（root）的主目录。
- `/var`：存放经常变化的文件，如日志（log）。
- `/tmp`：存放临时文件。

**常用目录操作命令**：

- `pwd`：查看当前所在目录的绝对路径。
- `cd 目录名`：切换目录（`cd ~` 回家目录，`cd ..` 退到上级）。
- `ls`：列出目录内容（`ls -l` 详细信息，`ls -a` 显示隐藏文件）。
- `mkdir`：创建新目录（`mkdir -p` 递归创建）。
- `rmdir`：删除空目录（不常用，一般用 `rm -rf`）。

#### 5. 虚拟机（Virtual Machine）与容器（如 Docker）在技术原理和主要用途上有何区别？

**答案：**

- **技术原理区别**：
  - **虚拟机 (VM)**：属于**硬件级虚拟化**。它通过 Hypervisor 虚拟出 CPU、内存、网卡等硬件，每台虚拟机里都需要安装一套**完整的操作系统（Guest OS）**。所以体积大（通常几GB），启动慢（需几十秒到几分钟）。
  - **容器 (Docker)**：属于**操作系统级虚拟化**。它直接共用宿主机的内核（Kernel），利用 Namespace（隔离资源）和 Cgroups（限制资源）技术来实现进程级别的隔离。容器里不包含操作系统内核。所以体积小（通常几MB到几百MB），启动极快（秒级甚至毫秒级）。
- **主要用途区别**：
  - **虚拟机**：适合需要运行**不同操作系统**的场景（例如在 Windows 上跑 Linux），适合做隔离性极高的安全实验，或传统的单体应用部署。
  - **容器**：适合**微服务架构**、快速迭代开发和 CI/CD 自动化部署。在同一台物理机上，可以运行成百上千个容器，资源利用率极高。