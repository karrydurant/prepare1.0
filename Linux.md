### Linux 的常用命令了解过哪些

文件相关（mv mkdir cd ls）

进程相关（ps top kill pkill）

权限相关（chmod chown useradd groupadd）

网络相关（netstat ip addr）

测试相关（测试网络连通性：ping 测试端口连通性：telnet）

### ps 命令里都有哪些选项，ps 展示哪些东西

ps 命令展示内容：

PID：进程 ID

PPID：父进程 ID

USER：进程所属用户

%CPU：CPU占用率

%MEM：内存占用率

VSZ：虚拟内存大小

RSS：物理内存大小

TTY：终端设备

STAT：进程状态

START：进程启动时间

TIME：进程累计 CPU 占用时间

COMMAND：进程命令或可执行文件

ps 命令选项：

-a：显示与终端关联的所有进程（包括其他用户的进程，但不含会话首进程），注意它并不等同于 -e

-u：显示用户相关的进程信息



### 已知一个进程名，如何杀掉这个进程

在 Linux 操作系统上，可以使用 kill 命令来杀死进程，主要有以下几种方式：

1.ps + kill 两步走

先用 ps 找到进程的 PID，再用 kill 发送信号

```sh
ps -ef | grep <进程名>  # 查找进程的 PID
kill <PID>             # 发送 SIGTERM 信号（15）优雅终止
kill -9 <PID>            # 发送 SIGKILL 信号（9）强制终止
```

2.直接按进程名杀

如果已经知道进程名，可以直接用 pkill 或 killall，不用手动查 PID：

```sh
pkill <进程名>           # 按进程名模糊匹配并杀死
pkill -9 <进程名>        # 强制终止
killall <进程名>         # 按进程名精确匹配并杀死所有同名进程
```

一般优先用 SIGTERM（kill <PID>）让进程做一些清理工作再退出；只有在进程不响应或卡死时才使用 SIGKILL（kill -9），
因为它会直接强制终止进程，来不及释放资源

### ✔️Linux 如何查看进程状态

可以通过 ps 命令或者 top 命令来查看进程的状态。

比如我想看 nginx 进程的状态，可以在 linux 输入这条命令：

<img width="1714" height="158" alt="1719562019344-201a0458-0570-4c11-bd23-24c4b69b9fbe" src="https://github.com/user-attachments/assets/14493fb3-287c-4913-a8bb-80066a6bb57f" />

top 命令除了能看进程的状态，还能看到系统的信息，比如系统负载、内存、cpu 使用率等

<img width="1406" height="888" alt="1719562060724-817a7dec-504b-43de-81f3-69df765cf834-20240725230928565" src="https://github.com/user-attachments/assets/0b6a9151-5b27-4a03-9369-1e18cb23cc39" />

### Linux 如何查看线程状态

在 ps 和 top 命令后加一下参数即可：

top -H

ps -et | grep <进程名或线程名>
