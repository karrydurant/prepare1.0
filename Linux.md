### 已知一个进程名，如何杀掉这个进程

在 Linux 操作系统上，可以使用 kill 命令来杀死进程，主要有以下几种方式：

1. ps + kill 两步走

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

### Linux 如何查看进程状态

可以通过 ps 命令或者 top 命令来查看进程的状态

