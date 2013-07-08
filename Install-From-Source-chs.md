## 编译依赖

安装下列软件包(注意你的发行版可能使用与此不同的包名)

    gcc g++ make cmake pkg-config glib(开发包) curl(开发包) libpurple(开发包) sqlite3(开发包) libev(开发包) zlib(开发包)

在 Ubuntu/Debian 上，可以用以下命令安装
    
    $ sudo apt-get install build-essential cmake pkg-config libglib2.0-dev libcurl4-openssl-dev\
      libpurple-dev libsqlite3-dev libev-dev

如果想启用 Ubuntu 在线账户支持，同时安装

    $ sudo apt-get install libaccount-plugin-1.0-dev libaccounts-glib-dev empathy

注意编译需要 libpurple>=2.8。推荐使用 curl>=7.22.0，否则图片收发可能有问题。

在 Fedora 上，可以用以下命令安装

    $ sudo yum install gcc gcc-c++ make cmake pkgconfig glib-devel libcurl-devel libpurple-devel\
      sqlite-devel libev-devel zlib-devel


## 编译安装

    $ git clone https://github.com/xiehuc/pidgin-lwqq.git
    $ cd pidgin-lwqq
    $ git submodule init
    $ git submodule update
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make
    $ sudo make install

注意: *之后的版本不再需要制定CMAKE_INSTALL_PREFIX宏. pidgin-lwqq会自动侦测libpurple的插件的路径.*

如果你想启用 Ubuntu 在线账户支持，使用下面命令取代之前的 cmake 命令

    $ cmake -DUOA=On ..

其他编译选项可以参考README.md文件

## 调试

拷贝libwebqq.so到～/.purple/plugins/目录
