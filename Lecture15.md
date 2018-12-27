# MPI IO（输入输出）

## 为什么要单独讨论输入输出
所有进程把数据按照某个规则存储在同一个文件里，进程之间需要相互配合。

## 打开与关闭
使用 MPIIO 在 FORTRAN 需要包含头文件 `mpiof.h`。使用 C 语言不需要。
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
内存泄露。在这里再一次看到虽然 MPIIO 依赖通讯器的选取，但是它的关闭文件函数
没有通讯器，这是因为通讯器的信息已经含在了 `fh` 中。

## 设定文件长度
```
int MPI_File_set_size(MPI_File fh, MPI_Offset size);
```
文件大小变成了 `size` 字节，但是不一定分配了空间。

## 文件视窗

```
int MPI_File_set_view(MPI_File fh, MPI_Offset disp,
                      MPI_Datatype etype, MPI_Datatype filetype,
                      char *datarep, MPI_Info info);
```
每个进程看见的文件区域是不一样的，使得代码可读性变强。这个函数最重要的作用是
将文件中不连续的区域定义成了逻辑上连续的区域，这使得每个进程中的数据能被写
到正确的位置上。两个参数 `etype` 和 `filetype` 起了决定性作用。
- `etype`：单个元素的类型是什么。
- `filetype`：它写在文件中是如何分布的。

我们举一个例子，假设 `etype` 是 `MPI_INT`，而 `filetype` 由两个连续的 `MPI_INT`
组成，并且第二个 `MPI_INT` 后有四个 `MPI_INT` 大小的空白。
```
  etype:     X
  filetype:  XX____
```
如果使用了这两个类型定义视窗，则对于这个进程来说，文件的数据和它们实际的位置
变为
```
  12____34____56____
```
即往文件的第三个位置写数据的时候，它会跳过 filetype 中的空白部分。

另外 `disp` 的所用是跳过文件开头的一些字节，这对构造不同的文件视窗非常有用。
结合 `disp`，`etype`，`filetype` 可以完成下面的任务，注意到以下这个任务如果
用普通的 C 语言函数比较难实现。
```
  process 0: 0 3 6 9  ...
  process 1: 1 4 7 10 ...
  process 2: 2 5 8 11 ...

  etype = MPI_INT
  filetype = [(MPI_INT, 0), (MPI_UB, 3)]
  disp = i * sizeof(int) (for process i)

  target file:
    0 1 2 3 4 5 6 7 8 9 10 11 ...
```


# POSIX 信号 SIGNAL
`kill` 是 UNIX 中向进程发送 signal 的命令。进程需要有相应的函数来处理接收的
信号，如果没有相应函数，进程将会自动终止。当一个程序接收到 signal 的时候，
若编写了对这个 signal 的响应函数，则程序会立即跳到这个函数执行里面的命令，然后
再继续原来的执行过程。

使用 signal 需要添加头文件 `signal.h`。处理 signal 的函数需要有原型
```
void (*sighandler_t)(int)
```
它的返回值为 `void` 类型，参数只有一个整数来表示需要处理的 signal，程序接收
signal 后会把表示该 signal 的值作为 handler 的唯一参数输入到函数中。

将 signal 和函数绑定需要调用
```
sighandler_t signal(int signum, sighandler_t handler);
```
它表示当程序遇到 `signum` 的信号时，程序的将会由 `handler` 处理。`handler` 可以
是预置的值，也可是用户自定义函数。
- `SIG_IGN`：接收到 signal 后什么都不做，直接忽略。
- `SIG_DFL`：接收到 signal 后采用和该 signal 相关联的预定义行为，例如终止，暂停，
挂起等。
- 用户自定义函数：执行用户定义的函数。

有两个特殊的 signal 不能被捕获和忽略，程序收到它的时候只能遵从预定义的行为。
不能捕获的 signal 是 SIGKILL 和 SIGSTOP。使用 `kill -l` 可以查看所有可用的
signal。

# POSIX 线程
使用 POSIX 线程需要头文件 `pthread.h`，使用线程的第一步是创建，这需要使用
```
int pthread_create(pthread_t * th, const pthread_attr_t * attr, 
    (void *)(*start)(void*), void * arg);
```
创建的时候需要绑定一个函数用于执行，这个函数的参数和返回值都是 `void *`。将
函数原型定义成这样是为了可将任何其它形式的函数包装成这个形式。最后一个 `arg`
参数是传递给 `start` 的实际参数。

创建成功与否依赖于系统当时的情况，例如用户最大进程数量等。thread 一旦创建成功，
其绑定的函数就会开始运行，主线程可继续完成自己的事情。

当需要获取 thread 的运行结果时，需要使用
```
int pthread_join(pthread_t th, void **retval);
```
将线程回收，如果和线程绑定的函数有返回值，那返回值会被存储在 `retval` 指向
的区域中。注意：只有处于 joinable 状态的线程能被回收，而处于 detached 状态的
线程不能被回收，它将在进程结束时自动释放资源。回收线程的作用是获取它的返回值，
当用户对函数返回值不关心时可以创建一个处于 detached 状态的线程。

注意事项：
- 多个线程同时回收同一个线程会导致未定义行为。
- 回收一个已经被 join 过的线程属于未定义行为。
- 当回收失败时，系统会产生僵尸线程(zombie thread)，这些进程没有实际作用但会
消耗系统资源。当僵尸线程过多时系统将不能创建新线程。

# External Data Representation (XDR)
XDR 用来对输入输出的包装，使得数据本身具有可移植性。使用它需要和 rpc 相关的
头文件。

从文件指针创建：
```
void xdrstdio_create(XDR *xdrs, FILE *file, enum xdr_op op);
```
- `xdrs`：xdrs 对象。
- `file`：C 语言的文件指针。
- `xdr_op`：打开方式，有 `XDR_ENCODE`（输出），`XDR_DECODE`（输入）。

使用完毕后使用 `xdr_destroy` 释放内存。

