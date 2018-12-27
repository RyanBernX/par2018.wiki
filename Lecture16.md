# 进程组和通信器
## 一些概念
- 进程组：一组正在运行的进程，通过句柄进行操作。属于进程本身，不由进程组共享。
- 上下文(context)：通信器的附属品，包含一些额外信息。
- 域内通信器：进程组和上下文组成。
- 域间通信器：用于在分属于不同进程组之间进程的通信。不能定义拓扑，也不能进行
聚合通讯。

## 进程组
进程组之间可以进行交并补的运算，生成新的组。其中 incl 和 excl 函数中的参数
`n` 可以表示把多个进程添加到组或从组中剔除。

```
int MPI_Comm_group(MPI_Comm comm, MPI_Group * group);
int MPI_Group_intersection(MPI_Group group1, MPI_Group group2, MPI_Group * new_group);
int MPI_Group_difference(MPI_Group group1, MPI_Group group2, MPI_Group * new_group);
int MPI_Group_incl(MPI_Group group, int n, int * rank, MPI_Group * new_group);
int MPI_Group_excl(MPI_Group group, int n, int * rank, MPI_Group * new_group);
```

## 域内通信器
通信器可用多种方式创建，最简单的是从一个已知的通信器中复制出一个。
```
int MPI_Comm_dup(MPI_Comm comm, MPI_Comm * new_comm);
```
在多线程程序的时候尤其有用。

另一种创建的方式是已有通信器+进程组的方式，表示从进程组中选出一些进程来组成
新的通信器。
```
int MPI_Comm_create(MPI_Comm comm, MPI_Group group, MPI_Comm * new_comm);
```


附加属性(Caching)：将一些额外信息附加到通信器。


## 拓扑结构
这是域内通信器的附加属性，描述了进程之间的逻辑关系。例如一个进程的上下左右分别
是哪一个进程。

可使用已知通信器创建处一个具有笛卡尔拓扑结构的新通信器：
```
int MPI_Cart_create(MPI_Comm old_comm, int n_dim, int * dims, int * periods,
    int reorder, MPI_Comm * comm_cart);
```

此外，可以使用高维通信器产生低维通信器，从而使得不同通信之间不会相互干扰。例如：
二维笛卡尔拓扑结构，对每一行单独操作。

# 单边通信(One-Sided Communication)
通过一个进程直接读取或写入另一个进程的内存区域完成的通信。这种操作只跟一个进程
有关系，对方进程不需要相应函数进行配合。

单边通信通过所谓“窗口”完成。将自己的内存区设为一个窗口，表示允许其他进程来读写。
因此这种方式也叫“远程内存访问”。

创建窗口的函数
```
int MPI_Win_create(void * base, MPI_Aint size, int disp_unit, MPI_Info,
    MPI_Comm comm, MPI_Win * win);
```
这是一个聚合操作，窗口是建立在通信器上的概念，它不被某个进程的私有。创建窗口
后通信器的所有进程都知道了其他进程可读写的区域。

使用完毕后需要使用相应函数进行释放。

操作方式：
- 读(Get)
- 写(Put)
- 累加(Accumulate)

同步管理方式。单边通信不需要对面函数进行配合，对面函数对这种读写没有任何反应。
着可能会使得内存读写失控。
- 栅栏(Fence)：等待所有读写完成再继续。
- 握手模式：允许某几个进程之间同步，有一组 start 和 complete，post 和 wait。
- 加锁(Lock)：进程通过对窗口加锁来避免读写冲突。锁的种类有两种：排他锁(EXCLUSIVE)
和共享锁(SHARED)。排他锁的作用是在锁生效期间禁止其他进程访问该窗口，而共享锁
的作用是禁止其他进程添加排他锁。
