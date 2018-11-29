# MPI 聚合通信(Collective)

聚合通信是通信器共同参加的通信行为，所谓非局部通信。和点对点通讯有所区别，
点对点通讯是局部的。聚合通信有两种方式：一种方式所有进程之间关系对等，另一种
方式中有一个进程地位特殊，该特殊的进程叫做跟进程(root)。

- 一对多
- 多对一
- 多对多

## 障碍同步
```
int MPI_Barrier(MPI_Comm comm);
```
所有进程遇到这一行的时候就会停下，直到通讯器中所有进程都执行到了这一行。

## 广播
```
int MPI_Bcase(void *buffer, int count, MPI_Datatype data_type, int root, MPI_Comm comm);
```
根进程(root)将自己的数据发送给所有其他进程。对 root 进程来讲，`buffer` 存储
要发送的数据，而对其他进程来将 `buffer` 是存储要接收的数据。

注意：**所有进程调用的时候 root 必须是一样的**

发送的算法复杂度可以为 `log(n)` 量级。
```
Step 1:
0 -> 1

Step 2:
0 -> 2
1 -> 3

Step 3:
0 -> 4
1 -> 5
2 -> 6
3 -> 7

...
```

## 数据收集
```
int MPI_Gather();
int MPI_Gatherv();
```
root 进程自己也要收集自己的数据。

收集完毕后，数据存放的顺序是按照进程号存放的。当收集的数据不等长时，需要使用
其变体 `MPI_Gatherv`。

```
int MPI_Allgather();
int MPI_Allgatherv();
```
有时候我们需要所有的进程都把其他的进程数据收集起来，这时候就需要 `MPI_Allgather`
函数。函数结束后所有进程都会有一份按照顺序存放的全部数据。具体实现可以是
先收集数据再广播。

## 数据散发
```
int MPI_Scatter();
int MPI_Scatterv();
```
数据散发是数据收集的逆操作，根进程(root)发送自己数据的一部分到其他的进程。
分割的顺序也遵循进程号。当发给其他进程数据互不相同时，需要使用其变体
`MPI_Scatterv`。

## 数据全收集散发
```
int MPI_Alltoall();
int MPI_Alltoallv();
```
每个进程会把**自己的数据拆开发送给所有人**。即每个进程都会发送一些东西并同时
接收一些东西，实际上是数据的转置操作。

```
rank 0: aaabbbccc
rank 1: dddeeefff
rank 2: ggghhhiii

-----------------
After Alltoall
-----------------
rank 0: aaadddggg
rank 1: bbbeeehhh
rank 2: cccfffiii
```

`MPI_Alltoall` 是 MPI 聚合通讯中最复杂的函数，其算法也比较复杂。以下以 8 进程
为例解释 `MPI_Alltoall` 的原理。我们将八个进程放在立方体上。

第一轮：左右边收发(红色)，只发送对面立方体面上的所需数据。
```
0 <-> 1    2 <-> 3    4 <-> 5    6 <-> 7

```

第二轮：上下边收发(蓝色)


## 规约
```
int MPI_Reduce();
int MPI_Allreduce();
```
对一系列数据进行规约操作，若所有进程都要获得规约后的结果，则需要使用
`MPI_Allreduce`。

其中规约操作可以使用 MPI 预定义的操作，也可以自己创建 `MPI_Op`。

