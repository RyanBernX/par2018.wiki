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
