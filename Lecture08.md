# MPI 入门

## Helloworld
使用 `MPI_Init` 进行初始化。语法为
```
int MPI_Init(&argc, &argv)
```
这句话必须写在所有可运行的语句的**最前面**，因为 MPI 在运行的时候会给命令行加
参数，用户在命令行输入参数的时候经过 MPI 处理后会变得不同（参数个数会变多）。
而 `MPI_Init` 正是将命令行参数变成原来用户希望的样子。

在每个 MPI 程序结束后，需要使用 `MPI_Finalize` 结束调用。执行了这句话之后
就不要再调用和 MPI 相关的任何函数了。

MPI 的函数有许多成对出现的函数，`MPI_Init` 和 `MPI_Finalize` 就是其中一对。
每个 MPI 函数都是以 `MPI\_` 前缀开头，会有一个 int 类型的返回码，当 MPI 程序
不出错的时候返回 `MPI_SUCCESS`。

下面是最简单的 Helloworld 程序（源码 `001.c`）
```
#include <stdio.h>
#include <stdlib.h>
#include <mpi.h>

int main(int argc, char * argv[]){
    MPI_Init(&argc, &argv);
    printf("Hello!\n");

    MPI_Finalize();
    return 0;
}
```

编译使用 `mpicc` 命令，在 mpich 实现里它其实是个调用 C 编译器的脚本。
```
mpicc -g -o 001 001.c
```

直接使用 `gcc` 命令不能直接编译，需要指定编译和连接的参数。这里假定 mpich 的
安装位置为 `/opt/mpich-3.2.1/`。
```
gcc -g -o 001.c -I/opt/mpich-3.2.1/include -L/opt/mpich-3.2.1/lib -lmpi
```
注意：以上命令没有加 `-Wl,-rpath`。运行时需要设置 `LD_LIBRARY_PATH` 变量。

运行需要使用 `mpiexec` 命令。注意：编译，运行使用的 MPI 必须配套，否则会出问题。
```
mpiexec -np 2 ./001
Hello!
Hello!
```
以上最简单的 MPI 程序没有附加任何通讯功能，它并不是一个合格的 MPI 程序。

## 获取进程编号
进程之间通讯必须要知道自己的是哪个进程，获取自己在当前通讯器中的编号的函数
为 `MPI_Comm_rank`，语法为
```
int MPI_Comm_rank(MPI_Comm, int *)
```
它的第一个参数为通讯器 `MPI_Comm`，在缺省情况下可填写全部进程组成的通讯器
`MPI_COMM_WORLD`。第二个参数是输出参数，函数结束的时候它会变成当前进程的编号。

我们还需要一个函数来取出总共进程的个数，这个函数为 `MPI_Comm_size`，语法为
```
int MPI_Comm_size(MPI_Comm, int *)
```
它的第一个参数为通讯器 `MPI_Comm`，在缺省情况下可填写全部进程组成的通讯器
`MPI_COMM_WORLD`。第二个参数是输出参数，函数结束的时候它会变成当前进程的总数。

有了进程的编号和总数，进程之间就可以通讯了。

## 进程通讯
下面演示最基础的点对点(P2P)通讯。目标是让 0 号进程发送一条消息给 1 号，实际是
发送了一个整数 7。
点对点通讯使用的函数为 `MPI_Send` 和 `MPI_Recv`。
```
int MPI_Send(&buffer, count, MPI_TYPE, dest, tag, COMM);
int MPI_Recv(&buffer, count, MPI_TYPE, src,  tag, COMM, status);
```
具体参数的含义留给下一次课来讲，现在只需要把上面的内容抄下来即可。其中 `dest`
参数表示了要发送到哪，`src` 参数表示从哪里接收。程序中只有 0 号进程知道
变量 `buffer` 的值，1 号进程一开始不知道，它需要 0 号进程告诉它这个值。

```
#include <stdio.h>
#include <stdlib.h>
#include <mpi.h>

int main(int argc, char * argv[]){
    int rank, size, buffer;
    MPI_Status status;

    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    if (rank == 0){
        buffer = 7;
        MPI_Send(&buffer, 1, MPI_INT, 1, 99, MPI_COMM_WORLD);
    } else {
        MPI_Recv(&buffer, 1, MPI_INT, 0, 99, MPI_COMM_WORLD, &status);
        printf("Process %d:\"Got a %d\"\n", rank, buffer);
    }

    MPI_Finalize();
    return 0;
}
```

上述程序运行的结果是
```
Process 1: "Got a 7"
```

## MPI 进程调试
使用 gdb 可以调试 MPI 程序。和一般程序不同，由于 MPI 是多进程程序，所以在使用
gdb 的时候可以指定 gdb 进入到哪个进程进行调试。下面我们演示**在程序运行时**
使用 gdb 抓取程序。

首先临时打开 gdb 抓取运行中程序的权限
```
sudo su -
echo "0" > /proc/sys/kernel/yama/ptrace_scope
```

为了让我们有操作的空间，在程序进入 MPI 函数之前我们延时 60 秒，这需要使用
`sleep` 函数和 `unistd.h` 头文件。
```
#include <stdio.h>
#include <stdlib.h>
#include <mpi.h>
#include <unistd.h>

int main(int argc, char * argv[]){
    int rank, size, buffer;
    MPI_Status status;

    MPI_Init(&argc, &argv);

    sleep(60);

    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    if (rank == 0){
        buffer = 7;
        MPI_Send(&buffer, 1, MPI_INT, 1, 99, MPI_COMM_WORLD);
    } else {
        MPI_Recv(&buffer, 1, MPI_INT, 0, 99, MPI_COMM_WORLD, &status);
        printf("Process %d:\"Got a %d\"\n", rank, buffer);
    }

    MPI_Finalize();
    return 0;
}
```

使用两个进程启动 MPI 程序
```
mpiexec -np 2 ./001
```

使用 `ps` 命令查看进程编号，其中 `<username>` 为你在计算机上的用户名。由于
开启了两个进程，所以会看到两个编号。
```
ps -u <username> | grep 001
1234
1235
```

在 gdb 中使用 attach 即可抓取这两个进程。注意，初期操作可以开启两个 gdb 实例
来抓取不同进程，这对初学者是比较容易学的方式。
```
(gdb) attach 1234
```

成功抓取后，即可进行 gdb 的常规操作，例如查看变量，设置断点等。

