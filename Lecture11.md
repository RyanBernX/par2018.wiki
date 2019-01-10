# MPI 数据类型

MPI 中的数据类型是 C 语言中的数据。C 语言的数据类型不能作为一个参数，但是
MPI 数据类型可以作为函数的参数，这说明了 MPI 数据类型实际是个**C 语言数据**。
这个数据出现在诸多 MPI 函数里，提供 `MPI_Datatype` 类型参数的实际值。
学习使用 MPI 数据类型可使得我们可以构造出 MPI 预定义类型之外的多种自定义类型。

## 抽象概念

MPI 数据类型是个抽象的概念，下面我们从抽象定义的角度理解它。它由两个 n 元
序列构成，第一个序列是一组**已经定义的数据类型**，第二个序列是一组整数，它
表示序列的**位移值**，该位移是以字节为单位表示的。我们用 `type(i)` 表示第
i 个分量的类型，用 `disp(i)` 表示第 i 个分量的位移，二者是一一对应的。

这个概念实际上是一个**递归定义**，即已经定义的数据类型本身就是 MPI 数据类型。
这可以是预先定义的**原始数据类型**（例如 `MPI_INT`），也可以是根据原始数据
类型定义的**复合数据类型**。因为有原始数据类型，这种递归的定义不会无休止
进行下去。

类型序列刻画了数据的类型，即它是什么类型的数据，包括它的种类和大小。位移
序列刻画了数据是怎么存放的。把类型序列和位移序列写成二元组形式
```
Typemap = {(type(0), disp(0)), (type(1), disp(1)), ..., (type(n-1), disp(n-1))}
```
这是一个**类型图**。它表示 `type(0)` 的起始位置是 `disp(0)`，以此类推。注意
这里的位移值可正可负。

一个新类型的大小为构成其所有的类型 `type(i)` 的和。注意，因为有位移量的存在，
整个新类型的跨度未必是这些类型的和，但是它实际占用的空间确实只有类型这么多，
中间由位移量产生的空隙可以巧妙地存放别的数据。此外我们可以定义数据的上界和
下界，数据下界的定义为所有位移量 `disp(i)` 的最小值，这个比较容易理解；数据的
上界定义乘所有位移量最大值加上它对应的数据类型大小**再加上一个内存对齐修正量**。
如下图所示 LB 和 UB 分别表示下界和上界。
```
      disp(0)     disp(1) alignment
      v               v   v~~~
LB  > xxxxxxxx--------yyyy.... < UB
      ^~~~~~~~        ^~~~
       type(0)        type(1)
```
内存对齐会使得数据读取有更好表现，因此会稍微浪费一点内存。这里注意到一个数据类型
的上界和下界之差被定义为这个数据类型的**域(extent)**。
## 创建 MPI 数据类型
MPI 提供了一组函数，以 `MPI_Type_` 为前缀，用于构造用户的自定义数据类型。

首先先看最容易理解的创建数据类型的函数
```
int MPI_Type_contiguous(int count, MPI_Datatype oldtype MPI_Datatype *newtype)
```
这个函数使用 count 个旧数据类型 oldtype 连续拼接成新数据类型 newtype。使用这个
函数可以轻松地创建连续数组类的数据类型，特别是需要进行传递的数组大小不变化
的时候。

接下来再来看看稍微复杂点的函数
```
int MPI_Type_vector(int count, int blocklen, int stride, MPI_Datatype oldtype,
                    MPI_Datatype *newtype)
```
上面提到的 `MPI_Type_contiguous` 只能创建连续的数据块，这是我们提到的抽象概念
的一个特例。一个一般情况就是每个数据块之间有缝隙，这个时候需要用到的就是
`MPI_Type_vector`，即创建向量类型的数据。它的定义为：新的类型 newtype 由
count 个数据块组成，每个数据块由 blocklen 个 oldtype 数据连续存放，相邻数据块
之间相隔 `stride x extent(oldtype)` 即 stride 个 oldtype 的域宽。

使用图形表示可见下图（每一个 `X` 表示一个 oldtype，一个 `-` 的长度等于一个 `X`
的域宽）
```
  XX----XX----XX

  count = 3,
  blocklen = 2,
  stride = 6
```
需要注意的是，利用这种结构我们可以把多个这样的数据这样交错叠在一起从而构造出
新的数据类型。
```
  XX----XX----XX
    YY----YY----YY
      ZZ----ZZ----ZZ
```
上图中展示了一种可能的堆叠情况，我们注意到第二个数据正好可以插入到第一个数据
的缝隙中。一个直接的应用就是构造矩阵的转置(transpose)，见例子 `src/mpi-datatype/04.c`。

我们注意到在构造数据类型的时候域宽可能会包含内存对齐，因此有时候我们更喜欢相邻
两个数据块相差的大小直接用字节计算。这就要用该函数的一个变体
```
int MPI_Type_hvector(int count, int blocklen, MPI_Aint stride, MPI_Datatype oldtype,
                     MPI_Datatype *newtype)
```
这个函数和 `MPI_Type_vector` 的不同在于它的 stride 类型发生了变化，而且计算
间隔的方式改成了**字节数**，即 stride 的含义发生了改变。

我们注意到 `MPI_Type_vector` 所构造的数据类型复杂了一些，但是依然不够广泛。例如
它所构造的每个数据块的长度必须相同，而且每两个数据块之间的间隔也需要相同。实际
上我们的应用中这些的值未必都一样。要构造数据块长度不同且每两个数据块之间间隔
不同的数据类型需要用到 `MPI_Type_indexed`。
```
int MPI_Type_indexed(int count, int blocklens[], int indices[], MPI_Datatype oldtype,
                     MPI_Datatype *newtype)
```
它是创建新数据类型 newtype，由 count 个数据块构成，第 i 个数据块的长度是
`blocklens[i]` 个 oldtype，每个数据块的位移为 `indices[i] x extent(oldtype)` 字节。

使用这个函数可以构造“上三角矩阵数据类型”。例如构造 5 x 5 上三角矩阵
```
int blocklens[] = {5, 4, 3, 2, 1};
int indices[] = {0, 6, 12, 18, 24};
MPI_Datatype triangular_mat;

MPI_Type_indexed(5, blocklens, indices, MPI_DOUBLE, &triangular_mat);
```

同样的，如果以字节数指定位移，我们也可以使用其变体 `MPI_Type_hindexed`。我们
略去这个函数的说明。

`MPI_Type_indexed` 创建的数据类型只能使用同一组旧数据类型，如果要让新数据类型
包含不同的旧数据类型，需要使用函数 `MPI_Type_struct`。这也是 MPI 构造数据类型
的最一般的函数。
```
int MPI_Type_struct(int count, int blocklens[], MPI_Aint indices[], MPI_Datatype oldtypes[],
                    MPI_Datatype *newtype)
```
创建新数据类型 newtype，它由 count 个数据块组成，数据块 i 由 `blocklens[i]` 个
连续存放，类型为 `oldtypes[i]` 的数据构成，字节位移为 `indices[i]`。

主要的区别就是 `oldtypes` 这个参数是一个数组了，而不是原来只是一个数据类型。
其余的函数参数和之前的都类似。

在平时使用过程中，比较常用的是
```
MPI_Type_contiguous
MPI_Type_vector
MPI_Type_hvector
```
这些基本上能满足我们日常使用需求。

## 提交和释放
当使用任何函数创建新的数据类型时，MPI 程序必须通知和它配合的守护进程，这样负责
发送数据的守护进程才会明白新的数据类型到底是什么含义。

提交数据类型的函数为
```
int MPI_Type_commit(MPI_Datatype *datatype)
```
函数使用比较好理解，只需要将要提交的类型写在参数里即可。需要注意的是，如果一个
数据类型的所有只是**用于创建其他数据类型**，而不在通讯的过程中使用，则可不必
提交这个类型。因为当提交它所创建的数据类型时，守护进程仍然能正确理解它所创建
的数据类型的含义。只不过在这种情况下 MPI 程序不能直接使用中间的数据类型。

当一个数据类型不需要被使用的时候，可以将其释放来腾出资源。释放的函数为
```
int MPI_Type_free(MPI_Datatype *datatype)
```
需要注意的是，虽然程序在结束的时候，系统将会强制释放它占用的所有资源。但是
MPI 数据类型是用于告诉守护进程的，MPI 程序退出的时候，守护进程往往还在。在这个
时候守护进程为这个类型分配的空间不会释放，久而久之会使得系统变得卡顿。因此
为了程序的规范性建议在程序结束时释放所有已经创建的数据类型。

注意，如果一个数据类型只用于创建其他数据类型，释放这个数据类型不影响基于它
所创建的其他数据类型。
