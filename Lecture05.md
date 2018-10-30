# 安装 mpich
以下主要介绍用源码的方式安装 mpich。mpich 是 MPI 的一种经典的实现，当前最新
的版本是 3.2.1(2018.10.30)。实际上，使用包管理器也可安装 mpich，例如 ubuntu
系统可以用 `sudo apt install mpich` 命令安装。既然有这么方便的安装方式，我们
为什么还要下载 mpich 的源码然后编译安装呢？其主要原因有以下几点：

1. 一些发行版安装源中的版本比较旧，而我们需要最新版的软件。
2. 安装源中预编译的版本没有打开我们需要的 feature，需要单独编译将这个 feature
打开。
3. 某些高级用户需要对软件包源码本身做修改然后使用，实际上他所使用的是其他人都
没有的“自用版”。
4. 使用包管理器需要动用管理员权限。

刚刚接触 Linux 我们可能更习惯于使用包管理器，而渐渐熟悉它之后，编译软件的场合
会逐渐增多。在本节我们就演示如何从源码安装 mpich。

## 安装步骤

### 下载源码
首先在 mpich 官网下载最新版的 mpich 源码。
```
wget http://www.mpich.org/static/downloads/3.2.1/mpich-3.2.1.tar.gz
```

然后我们使用 `tar` 命令将软件包解压。首先在 `HOME` 目录下创建一个 `tmp` 文件夹
用于存放解压后文件的位置。
```
user@localhost:~$ mkdir tmp && cd tmp
user@localhost:~/tmp$ tar -xzvf ../mpich-3.2.1.tar.gz
```
这里 `tar` 软件跟的几个参数含义如下：
- `x` 表示提取这个动作；
- `z` 表示在提取之前要对文件进行一次 gzip 解压缩；
- `v` 表示在解压过程中打印详细信息，是 verbose 这个词的缩写；
- `f` 表示输入是个文件，后面要紧跟文件名。

在这里请将 `mpich-3.2.1.tar.gz` 换成软件包的真实路径。

### 准备依赖
软件解压缩之后，在 `tmp` 文件夹应该会生成一个 `mpich-3.2.1` 的目录，进入这个
目录后会看到软件包里面的源码结构。打开压缩包后的第一件事就是阅读它的安装说明，
说明文件通常写在 `INSTALL` 或 `README` 或 `README.md` 中。

mpich 的依赖非常少，我们需要的有：
- gcc: GNU 的 C 编译器，用来编译 mpich 的 C 程序库；
- make: 用于解析 Makefile
- g++/gfortran: 可选，用来编译 mpich 的 C++/FORTRAN 程序库。如果不需要这两种
库可在 configure 阶段（下一部分）中禁用。

以上依赖都可以通过源进行安装。

### configure
在 mpich-3.2.1 目录下有一个名叫 `configure` 的文件。这个文件可以被执行，它的
作用是在编译之前检查系统里的环境和依赖，然后生成合适的 Makefile 文件。在这里
Makefile 和之前我们遇到的非常不同：它是通过别的程序生成出来的，而并非手写的。
所以当你看到这个文件有几万行的时候千万不要吃惊！机器生成的代码就是有很多冗余
的部分。

`configure` 作为编译之前的配置文件，它可以检测出你的系统是否具备了编译该软件
的条件，同时可以打开或关闭一些选项。如果系统通过一系列检查，它会生成对应的
Makefile，若系统不满足要求，它会报错并提示你系统缺少什么东西。使用 `configure`
的基本方式为
```
VARNAME=var ./configure [OPTIONS]
```
其中 `VARNAME` 为传递到 `configure` 里的环境变量，而 `OPTIONS` 为传递给
`configure` 的参数。常见的参数有以下几种：
- `--prefix=/path/to/dir`: 设置软件安装前缀，即最终软件要被安装到哪里去。默认值
通常是 `/usr/local`。当用户不具有该目录的写权限时，可以改变这个参数。
- `--enable-xxx`: 启用 xxx 的 feature（特性）。当显式启用某特性时，`configure`
会额外检查系统是否额外满足这些特性的要求。若要求不满足则 `configure` 会返回
错误信息。需要注意的是，有些软件特性在默认
情况下就已经打开了，而另一些特性默认情况下是关闭的。
- `--disable-xxx`: 禁用 xxx 的 feature（特性）。和 `--enable-xxx` 相反，
它明确禁用了软件不应该使用哪些特性。这样会跳过这些特性的检查。
- `--with-PACKAGE=arg`: 添加第三方库 `PACKAGE` 的支持。许多软件会依赖第三方的
库，可能是必需或非必需依赖。定义这种依赖需要给出这个选项。该选项后面还可以
增加参数，以便指定软件的位置方便 `configure` 进行查找。

在配置 mpich 时，我们使用如下命令：
```
user@localhost:~/tmp$ cd mpich-3.2.1
user@localhost:~/tmp/mpich-3.2.1$ ./configure --prefix=/opt/mpich-3.2.1 2>&1 | tee c.txt
```
在这里我们指定安装位置为 `/opt/mpich-3.2.1`，后面跟的 `2>&1` 的含义是将所有
标准错误重定向到标准输出。`tee` 命令可以将所有输入给它的东西重定向到**屏幕上**
和**文件中**，因为命令行显示的输出行数有限，重定向到文件中可方便出错的时候
及时查阅。而 `tee` 命令保证同样的输出在屏幕和文件里**各有一份**。

在执行 `configure` 时屏幕可看到大量输出，多数情况下可以不管这些输出。当它
正常结束后，`mpich-3.2.1` 下会生成 Makefile。如果出错，可以根据输出的 log
查看出错原因。

### make & make install
`configure` 步骤没有问题后，可以使用 `make` 命令进行编译。
```
user@localhost:~/tmp/mpich-3.2.1$ make -j 4 2>&1 | tee m.txt
```
这里 `-j 4` 的作用是启动四个编译进程，在多核计算机上可显著提升编译速度。需要
注意的是编译进程的数量不要超过计算机核心数。

编译根据机器性能不同，执行时间长短也有差异。通常来讲，`make` 这步是从源码安装
软件**最消耗时间**的步骤。这是因为计算机要根据源码来产生目标文件和库文件，
而编译任务本身是非常消耗 CPU 的。

当 `make` 执行完毕后，使用如下命令安装 mpich
```
user@localhost:~/tmp/mpich-3.2.1$ sudo make install 2>&1 | tee mi.txt
```
这里指定 `make install` 为安装目标。这个目标实际上是将编译产生的程序可执行
文件，程序库安装到 `--prefix` 指定的目录下。由于普通用户无法写入 `/opt/mpich-3.2.1`
这个目录，因此需要 `sudo` 来进行权限提升。

### 配置环境变量
安装在非标准目录下的软件不能直接使用，因为它们的可执行文件**不在**系统的可执行
文件路径 PATH 中。需要配置环境变量使得系统能正确找到这些文件。其他的一些变量
也需要进行相关配置。
```
export PATH=/opt/mpich-3.2.1/bin:$PATH
export MANPATH=/opt/mpich-3.2.1/share/man:$MANPATH
```
上面两句话是将 mpich 的 `bin` 和 `share/man` 目录添加到系统环境变量里。我们
可以把这两句添加到用户家目录的 `~/.bashrc` 的最末尾。这样每次开启命令行系统
都会自动配置这两个变量。

### 测试
我们使用 mpich 软件包提供的例子来测试安装正确性。在 mpich 编译目录的 `examples`
文件夹下会生成一个叫 `cpi` 的小程序，这个程序是并行计算圆周率 PI 的值。使用
下面命令可以执行它：
```
user@localhost:~/tmp/mpich-3.2.1$ mpiexec -n 4 examples/cpi
```
可以看到正常输出说明 mpich 已经安装成功。若提示找不到 mpiexec 命令，则需要检查
环境变量 `PATH` 是否配置正确，详见上面一个小节。


# 有限元小程序测试
这里介绍如何使用目录 `src/scl` 下的部分小程序。
## easymesh & showeasymesh.m
`easymesh` 是一个将给定区域剖分成有限元网格的工具。

首先使用 gcc 编译（编译会出一堆 Warnings，可不管，这个软件代码比较老旧）
```
gcc -o easymesh easymesh.c -lm
```

`easymesh` 的输入文件是 `D.d`，根据 `D.d` 文件可生成一个网格。
```
./easymesh D
```
注意 easymesh 可自动识别扩展名 `D.d`，生成成功后会在当前文件夹看到多出的三个
文件 `D.e`, `D.s`, `D.n`。

运行 `showeasymesh.m` 中的代码可以将网格对应的图生成出来。注意，这个文件
里面的代码是 GNU Octave 的语法，虽然看起来很像 MATLAB，但是**实际并不是**。
```
>> showeasymesh D
```
可看到 easymesh 产生的网格：

![mesh](mesh.png)

## opendx
opendx 是 **Open** **D**ata e**X**plorer 的缩写，由 IBM 开发。最新的版本是 4.4.4，不过
距今已经长达 12 年之久。

使用 ubuntu 的包管理器可安装 opendx。
```
sudo apt install opendx
```

opendx 需要一些系统字体才能正确显示，如有需要可安装系统字体（不安装也不影响使用）
```
sudo apt install xfont-*
```
安装完系统字体后要重启 Xserver，或更省事的办法是重启系统。

安装成功后，使用命令行 `dx` 可打开 opendx 软件。接下来我们示范如何使用 opendx
查看 `src/scl/D.dx` 文件。

- 打开 opendx 软件后选择 `New Visual Program` 打开可视化编程窗口。
- 选择 `FileSelector`, `Import`, `ShowConnections`, `Image` 四个单元并按照下图
的方式将它们连接到一起。  
![VPE](editor.png)
- 双击 `FileSelector` 在 `Import Name` 输入框里输入 `D.dx` 的路径。
- 在 Visual Program Editor 的菜单栏点击 `Execute->Execute Once`。显示输出如下  
![D.dx](mesh-dx.png)

