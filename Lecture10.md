# FFTW 使用简介
FFTW (Faster Fourier Transform in the West) 是一个快速计算离散傅里叶变换的标准
 C 语言程序集，其由 MIT 的 M.Frigo 和S. Johnson 开发。可计算一维或多维实和复数据
 以及任意规模的 DFT。

在使用 FFTW 之前，首先要对其内部结构有个基本的认识，我们要明确的一点是：FFTW
不是在使用一个固定的算法来计算傅里叶变换。它会根据底层硬件的信息，自适应的采用
DFT 算法以便达到最大的性能。因此，FFTW 计算傅里叶变换分两步进行：第一步，FFTW
中的 planner 会根据机器的情况，“学习”到一个最快的方式来计算变换，在这一过程
Planner 会产生一个名为 plan 的数据结构来包含相关信息。第二步就是执行这个 plan
来对输入数据做变换。

## 安装
1. 下载 [fftw-3.3.8.tar.gz](http://www.fftw.org)
2. 解压 `tar zxvf fftw-3.3.8.tar.gz`
3. `./configure`
4. `make`
5. `make install`

在第 3 步可以加一些选项，比如：
```
--prefix=/usr/local/fftw(设定安装目录)
--disable-fortran(忽略Fortran调用的机制)
--enable-shared=yes(为了生成动态库文件)
--enable-threads(多线程FFTW)
--enable-mpi(mpi做并行变换)
```

## 使用方法

### 一维复数据 DFT
使用 FFTW 来计算长度为 N 的复数序列的 DFT，通常情况下代码具有如下形式：
```
#include <fftw3.h>
...
{
    fftw_complex *in, *out;
    fftw_plan p;
    ...
    in = (fftw_complex*) fftw_malloc(sizeof(fftw_complex) * N);
    out = (fftw_complex*) fftw_malloc(sizeof(fftw_complex) * N);
    p = fftw_plan_dft_1d(N, in, out, FFTW_FORWARD, FFTW_ESTIMATE);
    ...
    fftw_execute(p); /* repeat as needed */
    ...
    fftw_destroy_plan(p);
    fftw_free(in); fftw_free(out);
}
```

首先是一个新的数据类型，`fftw_complex`。在默认情况下 FFTW 的所有浮点数都是双精度
double，`fftw_complex` 实际上就是由两个 double 组成的：
```
typedef fftw_complex double[2]
```

\[0\]元素存储实部，\[1\]元素存储虚部。但如果你在 `#include<fftw3.h>` 之前先
`#include<complex.h>`，那么`fftw_complex` 的定义就是native complex type(c99)，
这样你就可以进行一些常规的运算操作，例如：`x=y*(3+4*I)`,其中，x 与 y 都是
`fftw_complex`，`I` 是虚数单位。

FFTW 使用 `fftw_malloc` 给输入输出数组分配内存，在最后使用 `fftw_free` 来释放
内存。这里也可以使用 `malloc` 来分配内存，但最后必须使用 `free` 来释放，不能混用。
这里推荐使用 `fftw_malloc`，这样传递给 FFTW 的数据在内存中是对齐的，保证了在一些
处理器上可以进行 SIMD，在某些情况下可以起到加速作用。

接下来调用 `fftw_plan_dft_1d` 创建一个 plan：
```
fftw_plan fftw_plan_dft_1d(int n, fftw_complex *in, fftw_complex *out,
                           int sign, unsigned flags);
```
第一个参数 n，表示数组长度。第二和第三个参数是指向输入数组与输出数组的指针。
第四个参数 sign 用来指示傅里叶变换的“方向”，正变换 `FFTW_FORWARD`(-1)，逆变换
`FFTW_BACKWARD`(+1)，指数的符号。最后一个参数 flags，它可以有多种选择，
我们这里列举若干个：

- `FFTW_ESTIMATE`，在创建 plan 的过程中不会实际测量不同算法的执行时间，
仅通过简单的启发式的方法来快速选择一个 plan (有可能是次优的)，这种 flag 在创建
plan 的过程中不会重写输入或输出数组。
- `FFTW_MEASURE`，通过实际计算几个 fft 并测量它们的执行时间来找到一个优化的计划，
这可能花费一些时间(通常几秒钟，取决于你的机器)。
- `FFTW_PATIENT`，与 `FFTW_MEASURE` 类似，但搜索的范围更大(会尝试更多 fft 算法)，
同时花费的时间也更多。
- `FFTW_EXHAUSTIVE`，与 `FFTW_PATIENT` 相似，搜索范围更广，耗时更多。

需要注意的一点是，上述这些 flags，除了 `FFTW_ESTIMATE`，其余的都会在创建 plan 
的过程中覆盖输入数组，因此我们最好在创建 plan 后再初始化输入。

当计划创建完成后，我们调用 `fftw_execute` 执行 plan，最后释放资源。

### 多维复数据的DFT
```
fftw_plan fftw_plan_dft_2d(int n0, int n1,
                           fftw_complex *in, fftw_complex *out,
                           int sign, unsigned flags);
fftw_plan fftw_plan_dft_3d(int n0, int n1, int n2,
                           fftw_complex *in, fftw_complex *out,
                           int sign, unsigned flags);
fftw_plan fftw_plan_dft(int rank, const int *n,
                        fftw_complex *in, fftw_complex *out,
                        int sign, unsigned flags);

```
多维复数据 DFT 与一维复数据 DFT 的流程基本相同：使用 `fftw_malloc` 分配内存，
创建 `fftw_plan`，执行计划 `fftw_execute`，最后 cleanup。不同之处在于 plan 的创建。

### 一维实数据的 DFT
在许多实际应用中，输入数据 `in[i]` 都是实数，在这种情况下，输出满足
`out[i]` 与 `out[n-i]` 是共轭的。FFTW 利用这些特性，在速度和内存使用上实现了一些改善。

与一维复数据不同，在对于实数据 DFT，输入与输出数组的类型(type)和大小(size)是不同的：
输入是 n 个实数，而输出是 n/2+1 个复数。

但是一维使数据DFT的算法流程与复数据基本相同：为数组分配内存(`double` 或 `fftw_complex`)，创建`fftw_plan`，执行 `fftw_execute(plan)`，最后 cleanup。
注意：在使用实数 DFT 时，**不需要**指定 sign，这是因为 FFTW 默认正向变换是
实数到复数(r2c)，而逆变换则是复数到实数(c2r)。
```
fftw_plan fftw_plan_dft_r2c_1d(int n, double *in, fftw_complex *out,
                               unsigned flags);
fftw_plan fftw_plan_dft_c2r_1d(int n, fftw_complex *in, double *out,
                               unsigned flags);
```

### 多维实数据的 DFT
```
fftw_plan fftw_plan_dft_r2c_2d(int n0, int n1,
                               double *in, fftw_complex *out,
                               unsigned flags);
fftw_plan fftw_plan_dft_r2c_3d(int n0, int n1, int n2,
                               double *in, fftw_complex *out,
                               unsigned flags);
fftw_plan fftw_plan_dft_r2c(int rank, const int *n,
                            double *in, fftw_complex *out,
                            unsigned flags);
```
多维实数的 DFT 的不同之处还是在创建 plan，并且创建 plan 的有一定的存储和
补零机制，具体可参考[在线文档](http://www.fftw.org/fftw3_doc/Multi_002dDimensional-DFTs-of-Real-Data.html#Multi_002dDimensional-DFTs-of-Real-Data)。

## FFTW 关于 DFT 的定义

FFTW 计算的是未标准化的变换，在 DFT 的求和号前面没有系数。换句话说，对输入 X
应用正变换和逆变换后将输入X将乘以 n。

### 一维实数 DFT
在 FFTW 中，real-input(r2c)DFT，对于一维的实数组X(size n)，做 forward transform，
定义与之前相同。假设输出数组为 Y，则Y具有“Hermitian” 对称性，即 `Y[k]` 与 `Y[n-k]`
共轭。由于这种对称性，输出的 Y 有一半是冗余的，因此 1d r2c transform 只输出
`Y[0]` 到 `Y[n/2]`，除法向下取整。

对于一个具有“Hermitian” 对称的复数组X(size n)，c2r transform 计算 backward DFT，
定义与之前相同。在这种情况下，输出的数组 Y 是一个实数组。

同样的，这里的变换也没有标准化，对输入X应用正变换和逆变换后将输入X将乘以n。

## FFTW Wisdom
FFTW 实现了将 plan 保存到磁盘并且可以重新加载的方法，这种机制被称为 wisdom。
当通过 `FFTW_MEASURE`，`FFTW_PATIENT`，或者 `FFTW_EXHAUSTIVE` 这些选项来创建
 plan 时，我们所创建的 plan 会具有比较好的性能，但是这会花费一些时间，因为 FFTW
必须测量许多可能的计划的运行时间，并选择最佳的计划。对于`FFTW_ESTIMATE`，虽然初
始化的时间短，但做变换时的效率并不高。而 wisdom 机制允许我们只计算好的 plan
(创建时耗时，但做变换时的效率高)一次，将它保存到磁盘中，之后根据需要可以重新加载若干次。

每当创建一个 plan，FFTW 的 planer 就会累计 wisdom(一些信息)。这些信息存储在
FFTW 自己维护的**内部数据**中，用户不能直接访问这些数据。在完成创建后，
可以将这些信息保存到磁盘中：
```
int fftw_export_wisdom_to_filename(const char *filename);
```
注意，这个函数只需要一个文件名参数，它不需要指定具体存储哪一个 plan。执行存储
命令后 FFTW 在运行过程中积累的 Wisdom 就会全部写入到文件里。

在下一次跑其他程序的时候，我们可以重新加载之前保存的 wisdom，然后重新创建 plan，
但要保证创建的 plan 与之前使用相同的 flags：
```
int fftw_import_wisdom_from_filename(const char *filename);
```

Wisdom 可以自动的用于任何合适的 size，也就是说在创建 plan 时参数 n 可以改变，
但 flags 不能比之前“强”。如果我们是在 `FFTW_MEASURE` 选项下保存的 wisdom，那么
之后新创建的 plan 必须是 `FFTW_ESTIMATE` 或者 `FFTW_MEASURE`，这样 wisdom 才会被使用。

Wisdom 所需的存储空间并不大，但如果想释放与其相关的内存，可以调用：
```
void fftw_forget_wisdom(void);
```
## 并行 FFTW
### 多线程 FFTW
多线程 FFTW 和之前相比只多了两步操作，第一就是线程的初始化：
```
int fftw_init_threads(void);
```

第二就是在创建一个 plan 之前，需要调用：
```
void fftw_plan_with_nthreads(int nthreads);
```

这里的参数 nthreads 是用来指定我们希望 FFTW 使用的线程数。


### FFTW with MPI
```
#include <fftw3-mpi.h>

int main(int argc, char **argv)
{
    const ptrdiff_t N0 = ..., N1 = ...;
    fftw_plan plan;
    fftw_complex *data;
    ptrdiff_t alloc_local, local_n0, local_0_start, i, j;

    MPI_Init(&argc, &argv);
    fftw_mpi_init();

    /* get local data size and allocate */
    alloc_local = fftw_mpi_local_size_2d(N0, N1, MPI_COMM_WORLD,
                                         &local_n0, &local_0_start);
    data = fftw_alloc_complex(alloc_local);

    /* create plan for in-place forward DFT */
    plan = fftw_mpi_plan_dft_2d(N0, N1, data, data, MPI_COMM_WORLD,
                                FFTW_FORWARD, FFTW_ESTIMATE);

    /* initialize data to some function my_function(x,y) */
    for (i = 0; i < local_n0; ++i) for (j = 0; j < N1; ++j)
       data[i*N1 + j] = my_function(local_0_start + i, j);

    /* compute transforms, in-place, as many times as desired */
    fftw_execute(plan);

    fftw_destroy_plan(plan);

    MPI_Finalize();
}
```

对于MPI程序，首先要使用 `MPI_Init` 进行初始化，之后我们要调用
`fftw_mpi_init()`。这步操作要在调用任何 `fftw_mpi_` 程序之前进行。

我们使用 `fftw_mpi_plan_dft_2d` 来创建一个 plan，相比之前，这里多了一个参数
`MPI_COMM_WORLD`，这个参数用来指示哪些进程将参与计算(`MPI_COMM_WORLD` 指示所有
进程都将参与计算)。

在 FFTW MPI 程序中，使用 `ptrdiff_t` 来代替 `int`。

最重要的一点是，我们使用 `fftw_mpi_local_size_2d` 来给数组分配内存，这个函数会
找出每个进程上包含了哪些数据，并且需要分配多少空间。在这个例子中，每个进程上都
包含了整个数组的一个切片(`local_n0 x N1`),并且索引是从 `local_0_start` 开始的。

例如，如果我们想执行一个分布在 4 个进程上的 100 x 200 二维复 DFT，每个进程将得到
25 x 200的切片。也就是说，进程 0 将得到 0 到 24 行的数据，进程 1 将得到行 25
至 49，进程 2 将得到行 50 至 74，进程 3 将得到行 75 至 99。
