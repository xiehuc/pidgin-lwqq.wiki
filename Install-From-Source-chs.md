Build On Linux
--------------

### 编译依赖 ###

安装下列软件包(注意你的发行版可能使用与此不同的包名)

    gcc g++ make cmake pkg-config glib(开发包) curl(开发包) libpurple(开发包) sqlite3(开发包) zlib(开发包)

在 Ubuntu/Debian 上，可以用以下命令安装
    
    $ sudo apt-get install build-essential cmake pkg-config libglib2.0-dev libcurl4-openssl-dev\
      libpurple-dev libsqlite3-dev

注意编译需要 libpurple>=2.8。推荐使用 curl>=7.22.0，否则图片收发可能有问题。

在 Fedora 上，可以用以下命令安装

    $ sudo yum install gcc gcc-c++ make cmake pkgconfig glib-devel libcurl-devel libpurple-devel\
      sqlite-devel zlib-devel


### 编译安装 ###

    $ git clone https://github.com/xiehuc/pidgin-lwqq.git
    $ cd pidgin-lwqq
    $ git submodule init
    $ git submodule update
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make
    $ sudo make install

注意: 之后的版本不再需要制定*CMAKE_INSTALL_PREFIX*宏. pidgin-lwqq会自动侦测libpurple的插件的路径.

其他编译选项可以参考README.md文件

Build On Windows
----------------

### prepare ###

1. 参考[lwqq/wiki](https://github.com/xiehuc/lwqq/wiki/Build-From-Source#build-on-windows)配置好编译环境
2. 下载pidgin的源代码,并且解压缩到`lwqq_root/pidgin`目录下,根据[BuildWinPidgin](https://developer.pidgin.im/wiki/BuildingWinPidgin)编译Windows版本的Pidgin(其实主要是为了获取libpurple)
    编译完成之后把该文件夹复制到`lwqq_root/win32-dev/pidgin`目录下
3. 在第2步中就会获取glib的依赖,所以这里不用再做什么.

### build ###

打开一个MinGW Shell,进入`lwqq_root`目录,输入

    git clone https://github.com/xiehuc/pidgin-lwqq.git
    git submodule init
    git submodule update
    cd pidgin-lwqq
    mkdir build;cd build
    cmake .. -G "MSYS Makefiles" -DWIN32_LIBS_DIR=`lwqq_root/win32-dev`的绝对路径 -DNLS=Off
    make

绝对不要开NLS，在mingw编译下引用intl库会加载libgcc_s_dw2-1.dll 这会导致退出的时候的异常错误。
最后,就可以在`build/src`目录下获得libwebqq.dll

### install ###

将libwebqq.dll复制到pidgin程序目录下plugins文件夹,将libcurl.dll,sqlite3.dll,zlib1.dll复制到pidgin程序目录下,
执行pidgin就可以在协议中看到WebQQ协议了.