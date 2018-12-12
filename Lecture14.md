# BLAS/LAPACK 的使用

BLAS 是 Basic Linear Algebra Subroutines 的缩写，LAPACK 是 Linear Algebra
PACKage 的缩写。这两个库专门为涉及到稠密矩阵的数值计算而设计，是数值计算所依赖
的**最基本的库**。这两个库都是使用 FORTRAN 编写，实现的接口非常底层。BLAS 包含
最基本的矩阵向量操作，例如向量内积，矩阵称向量，矩阵乘矩阵的操作；而 LAPACK
则包含更多运算（基本上是我们数值代数这门课上学过的东西），例如求解线性方程组，
正交分解，特征值问题等，需要注意 LAPACK 自身也需要依赖 BLAS。
一些同学可能并不知道这两个包的存在，他们可能最先接触
到 MATLAB 或者 numpy 这样的软件或者软件包。如果一开始接触的是这些软件，那么
调用数值计算库将会变得相当简单，但是这些软件在真正实现操作的时候，还是需要
调用某种 BLAS 和 LAPACK 的底层实现。因此**只要使用了数值计算软件，就相当于
直接或间接地使用了这两个包**。

## 为什么要用 BLAS/LAPACK

既然 BLAS/LAPACK 提供的是矩阵运算操作，我们能不能自己写个相关的函数呢？
**当然可以，只要你有神一般的优化技巧或你能忍受你所编写程序奇慢无比的速度。**

以矩阵乘法为例，我们自己使用 C 语言写的代码和 BLAS 相比到底差多少呢？
例子：`multiply.c`，使用完全一样的资源，BLAS 库仅用单线程。
```
[user@localhost ~]$ ./multiply 1000
BLAS: 0.488158
My BLAS: 1.367135
Error: 0.000000e+00
```
使用 LAPACK 情况也是类似的。为什么算法理论上复杂度一样，实现起来就差这么多？

## 安装 LAPACK
我们可以使用包管理器进行安装，但为了演示方便，我们这里统一使用 netlib 官网上
的 [LAPACK 源码](http://www.netlib.org/lapack/#_lapack_version_3_8_0_2)进行
演示，使用时的版本为 3.8.0

我们采取 cmake 的方式编译并安装 LAPACK，注意这个版本的 LAPACK 自动包含一个
BLAS 的实现，它不一定是最好的实现，不过已经足够我们演示了，它的效率也不算
很差。

下载 LAPACK 源码后进行解压缩
```
tar -xzf lapack-3.8.0.tar.gz
```

进入源码目录并进行编译
```
cd lapack-3.8.0
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/lapack-3.8.0 -DCBLAS=ON -DLAPACKE=ON ..
make -j 2     # 根据需求更改编译开的 threads 数
sudo make install
```
注意，上述命令在执行前依赖 `cmake` 和 `gfortran`，如果没有这两个程序的话
需要使用包管理器安装。除了 LAPACK 本身外，我们还额外指定编译了 CBLAS 和 LAPACKE。
上面说过，BLAS 和 LAPACK 使用 FORTRAN 编写，而在 C 代码中调用 FORTRAN 程序
需要进行一个转换。为了让我们编写程序更加舒服，这里也指定编译了这两个库对应的
C 接口。CBLAS 和 LAPACKE 只是 BLAS 和 LAPACK 的 C wrapper，本身并不包含任何
实现，也就是说真正用到的函数还是 BLAS 和 LAPACK 里的。

安装完成后我们在安装目录 `/opt/lapack-3.8.0` 下会找到 `include` 和 `lib` 两个
目录，其中 `lib` 下有四个库文件 `libblas.a`, `libcblas.a`, `liblapack.a`,
`liblapacke.a`，这四个库我们以后都需要用到。

## BLAS/LAPACK 数据结构

BLAS 和 LAPACK 对矩阵和向量的定义是相同的。在数学上矩阵是一个二维的数组，但是
在计算机中实际以一维的数组存储。由于 FORTRAN 本身支持超大二维数组的存储方式，因此
在 FORTRAN 中操作矩阵非常自然。在 C 语言中，我们一般用一个一维数组来保存矩阵，
而将二维数组变成一维需要经过“拉直”操作。具体的拉直方式有两种：

- Column Major：将矩阵所有**列**首尾相接拼在一起，这也是 FORTRAN 二维数组的存储
方式，使用 Column Major 的 C 代码和 FORTRAN 兼容。
- Row Major：将矩阵所有**行**首尾相接拼在一起。这种虽然不兼容 FORTRAN，但是这
通常是 C 语言数据的存储模式。

```
               |abc|
         A =   |abc|
               |abc|

  Row Major             Column Major
 *a = [abcabcabc]      *a = [aaabbbccc]
```

注意，如果使用 FORTRAN 版的 BLAS/LAPACK 不存在区分拉直方式的问题，因为 FORTRAN
只有 Column Major 这一种。而使用 CBLAS/LAPACKE 则需要指定矩阵是用哪个方式存的。

### 矩阵的首维数(Leading Dimension)
直观上看，描述矩阵的大小需要两个参数：行数和列数。但仔细思考一下发现仅有这两个
参数还是不能够满足我们的计算需求。例如：如果只是从矩阵 A 中取出它的一小块应该
如何表示呢？这就需要 Leading Dimension 的概念。

Leading Dimension 表示矩阵在内存**存储中第一个维度**所占的大小，在这里的
**第一个维度**和存储方式密切相关，它不一定是矩阵的行。一个比较直观的理解方式
是：如果把矩阵放在内存中，从首地址开始依次向后读取元素，并观察它在矩阵中的
位置 A(i, j)，那么第一个维度指的是增长**最慢的**那个维度。一般记 A 的首维度大小
为 `lda`。它的大小要求（设矩阵 A 为 m x n）
- lda >= m if Column Major
- lda >= n if Row Major
可以看到 lda 比第一个维度实际存放的数据要大，可用以下草图表示
```
      Column Major                  Row Major         
   ___ ___ _______________       ___ _______________
    ^   ^  |             |        ^  |         |   |
           |             |           |         | e |
   lda  m  |      A      |           |         | m |
           |             |        m  |    A    | p |
       _v_ |_____________|           |         | t |
    |      |    empty    |        |  |         | y |
   _v_     |_____________|       _v_ |_________|___|
           |<--   n   -->|           |<-  n  ->|   |
                                     |<-- lda   -->|
```

因此矩阵元素 A(i, j) 在内存中的位置为
- Column Major：`A[j * lda + i]`
- Row Major：`A[i * lda + j]`

### 特殊矩阵
对于一些特殊矩阵，BLAS/LAPACK 定义了自己的存储结构。在这里列出如下几种。

**三角矩阵/对称矩阵**  
这种矩阵只有 `n(n+1)/2` 个元素，因此计算的时候不会全部用到，做相应乘法的时候
也会省一部分计算量。如果按照标准模式储存，则仍然将其当成一般的满阵储存，只不过
在使用的时候不会访问“逻辑上”不存的数据。用户可决定是存储矩阵的那一部分（上三角
或下三角）
```
     Symmetric A / Triangle A
    ___________________________
    A11   A12   A13   A14   A15

     *    A22   A23   A24   A25
         
     *     *    A33   A34   A35
                
     *     *     *    A44   A45
                            
     *     *     *     *    A55
```
标有 `*` 的位置表示计算中不会使用的存储，用户可以把其他数据放在上面。

这样存储会有空间的浪费，因此软件包也提供了打包(Packed)的模式，在内存中压缩
这些空隙，以 Column Major 或 Row Major 的方式排列。例如上述矩阵 A 以 Column
Major 的顺序存成的 Packed 格式为
```
   [A11 | A12 A22 | A13 A23 A33 | A14 A24 A34 A44 | A15 A25 A35 A45 A55]
```

**带状矩阵**  
带状矩阵是一种特殊的稀疏矩阵，它只在对角线附近有非零元素。因此按照对角线存储
会比较合理。设矩阵 A 是 m x n 阵，它有 `kl` 个 subdiagonal 和 `ku` 个 superdiagonal，
则使用带状矩阵存储需要 `kl + ku + 1` 行和 n 列的二维数组。存放次序为
superdiagonal - diagonal -subdiagonal。如下面草图
```
    Band matrix A (3 x 4)       Band storage
    _____________________    _____________________
    A11   A12                      A12   A23   A34
    A21   A22   A23          A11   A22   A33
          A32   A33   A34    A21   A32
    _____________________    _____________________
```

## BLAS 库结构
BLAS 库主要有三个 Level 的计算函数组成。
- Level 1：向量-向量间的运算，例如向量内积 `?dot`，向量数乘 `?scal`，向量的
欧式模长 `?nrm2` 等。主要特点是运算复杂度为 O(n) 量级。
- Level 2：矩阵-向量间的运算，例如矩阵-向量乘法 `?gemv`，矩阵 rank 1 更新
`?ger` 也算在内。主要特点是运算复杂度为 O(n^2) 量级。
- Level 3：矩阵-矩阵间的运算，例如矩阵-矩阵乘法 `?gemm`，矩阵 rank k 更新
`?syrk` 等。主要特定是运算复杂度为 O(n^3) 量级。

Level 越高，对应其中的函数的效率也就越高。例如 n 个向量内积不如 1 个矩阵-向量
乘法，n 个矩阵-向量乘法不如 1 个矩阵-矩阵乘法。在使用上能看到明显差别。因此
在调用 BLAS 的时候，尽量用高 Level 的运算。

BLAS 的函数命名有一定特点，函数的名字大多为 `XZZZ` 或 `XYYZZ` 的形式。其中
- `X` 表示数据的类型，一共有四种。
  - `d`：双精度实数(double)
  - `s`：单精度实数(float)
  - `z`：双精度复数(complex16)
  - `c`：单精度复数(complex)
  由于 C 和 FORTRAN 相比 C++ 不够智能，因此分别为四个类型的数据做了四个接口。
  用法基本相同。
- `YY` 表示数据的结构，通常是涉及到矩阵的操作才会有。因此 Level 1 的函数大多
不是这样。例如矩阵是否对称，是否是三角，是否是带状。BLAS 根据矩阵的结构来设计
针对性更强的函数，进一步提高效率。以下列出几种常见的矩阵类型。
  - `ge`：一般矩阵，不带任何结构。
  - `sy`：对称矩阵。
  - `he`：复共轭对称矩阵。
  - `tr`：三角矩阵。
  - `sp`：对称矩阵的 Packed 格式。
- `ZZ` 表示具体的操作，在这里种类比较多不一一列举，BLAS 将名字起的尽量好记，
例如 `mv`，`mm` 等。某些函数也会用三个字母表示具体操作。

在 CBLAS 中，所有的函数前面都有一个前缀 `cblas_`。

例如，向量-向量内积函数
```
void cblas_ddot(const int n,
                const double *x,
                const int incx,
                const double *y,
                const int incy);
```
函数名是 `cblas_ddot`，即 CBLAS 中针对双精度实数向量的内积运算。它有五个参数，
第一个参数是向量长度，后面四个参数两个一组，用于表示向量 X 和 Y。这里 `incx`
和 `incy` 分别表示向量中相邻两个元素相差的位置。尽量使用连续存储的向量以提高
执行效率。

再例如，矩阵-矩阵乘法函数
```
void cblas_dgemm(const CBLAS_LAYOUT layout
                 const CBLAS_TRANSPOSE transa,
                 const CBLAS_TRANSPOSE transb,
                 const int m,
                 const int n,
                 const int k,
                 const double alpha,
                 const double *a,
                 const int lda,
                 const double *b,
                 const int ldb,
                 const double beta,
                 double *c,
                 const int ldc);
```
函数名是 `cblas_dgemm`，即 CBLAS 库中针对双精度实数一般矩阵的乘法运算。它总共有
14 个参数，似乎非常难记！如果查看这个函数定义的操作就会发现它实际可以处理
以下类型的乘法
```
C := alpha*op(A)*op(B) + beta*C
```
参数的第一部分需要写矩阵的结构，即是 Row Major 还是 Column Major。是否需要转置。
第二部分写的是数据的实际大小（不是 Leading Dimension），接下来是具体数据。参数
出现的顺序恰好就是定义式中的次序，即 alpha, a, b, beta, c。唯一需要注意的是
在矩阵数组后面要紧跟一个表示 Leading Dimension 的整数。

## LAPACK 库结构

### 函数分类
LAPACK 库的函数主要分为三种：
- Computational Routine：一些底层的计算函数，通过将这些计算函数组合来实现几乎
所有数值代数的运算。这些计算函数基本上是我们在数值代数课上学过的内容，例如
矩阵 LU 分解，QR 分解，将矩阵化为上 Hessenberg 等。
- Driver Routine：一些由底层函数拼接成的常用函数，较为上层，可满足一般的计算
需求。例如求解一般线性方程组，计算矩阵的特征分解。注意到求解一般线性方程组
大致可分为：LU 分解+使用 LU 分解的结果来求解三角方程。在 Computational Routine
中都有对应。
- Auxiliary Routine：辅助函数。一些其他功能的函数或 Computational Routine 的
非 Block 版本。在 LAPACKE 中的辅助函数会有相应拓展。

在函数作用上，无论是 Computational Routine 还是 Driver Routine，主要处理如下
的几方面问题：
- 线性方程组问题：包括矩阵的三角分解，线性方程组求解，矩阵条件数的估计等。
- 线性最小二乘问题：矩阵正交分解(QR, LQ)，选主元 QR 分解，求解最小二乘问题。
- 特征值问题：包括对称/非对称标准特征值问题，广义特征值问题，奇异值分解，
矩阵三对角/二对角化，计算给定区间内所有特征值。

### 命名规范
LAPACK 函数命名规范沿用 BLAS，函数主要形式为 `XYYZZZ`。
- `X` 表示数据的类型，一共有四种。和 BLAS 基本相同。
- `YY` 表示数据的结构，LAPACK 中矩阵有更丰富的类型。
  - `ge`：一般矩阵，不带任何结构。
  - `sy`：对称矩阵。
  - `he`：复共轭对称矩阵。
  - `tr`：三角矩阵。
  - `sp`：对称矩阵的 Packed 格式。
  - `or`：正交矩阵。
  - `gb`：一般带状矩阵。
  - `sb`：对称带状矩阵。
- `ZZZ` 表示具体的操作，在这里种类比较多不一一列举，例如 `trf`(三角分解)，
`qrf`(QR 分解)，`evd`(特征值分解，分治法)等。

### 例子
- 线性方程组求解(Newton 迭代)。
- 线性方程组求解(使用 Computational Routine)，ADMM 解 LASSO（TBA）。
- 正交分解和特征值问题(Chebyshev Iteration)？


