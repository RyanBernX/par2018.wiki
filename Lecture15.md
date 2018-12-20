# MPI IO（输入输出）

## 为什么要单独讨论输入输出
所有进程把数据按照某个规则存储在同一个文件里，进程之间需要相互配合。

## Get Started
Fortran 需要包含头文件 `mpiof.h`。使用 C 语言不需要。

## 打开与关闭
打开 MPI 专用的文件需要使用
```
int MPI_File_open(MPI_Comm, comm, char * filename, int amode, MPI_Info info,
    MPI_File * fh);
```
- `comm`：通讯器，包含所有进程。
- `filename`：文件名。
- `amode`：打开方式，即只读，读写等。
- `fh`：文件句柄，创建的时候可能会记载通讯器的某些信息。

关闭 MPI 文件需要使用
```
int MPI_File_close(MPI_File * fh);
```
所有进程必须同时调用。不关闭可能发生的问题：硬盘文件会数据缺失，程序会产生
内存泄露。

## 设定文件长度
```
int MPI_File_set_size(MPI_File fh, MPI_Offset size);
```
文件大小变成了 `size` 字节，但是不一定分配了空间。

## 文件视窗
```
int MPI_File_set_view();
```
每个进程看见的文件区域是不一样的，使得代码可读性变强。

## 文件读写

# POSIX 信号 SIGNAL
`kill` 是 UNIX 中向进程发送 signal 的命令。进程需要有相应的函数来处理接收的
信号，如果没有相应函数，进程将会自动终止。

```
#include <signal.h>
typedef void (*sighandler_t)(int);
/* 将信号和函数绑定 */
sighandler_t signal(int signum, sighandler_t hander);
```

# POSIX 线程

