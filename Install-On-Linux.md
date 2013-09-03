Ubuntu And Debain via PPA
--------------------------

添加仓库并更新

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

### 稳定版本 ###

安装 pidgin-lwqq

    $ sudo apt-get install pidgin-lwqq

如需要调试，请安装

    $ sudo apt-get install pidgin-lwqq-dbg

### 测试版本 ###

如果你想要参与测试计划或是早些用上新功能，请安装对应于 preview 分支的 unstable 版本

    $ sudo apt-get install libpurple0 pidgin-lwqq-unstable
    $ sudo apt-get install pidgin-lwqq-unstable-dbg # 调试信息

### 通过 PPA 在 Debian 上安装 ###

对 Debian，需要手动添加 PPA。注意将 VERSION 改为和你所用的 debian 版本接近的 ubuntu 版本号，比如 precise。

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

获取 key

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 
更新

    $ sudo apt-get update

之后的方法和 Ubuntu 一样。

Arch Linux via 
---------------------

### via Yaourt ###

You can use the [pidgin-lwqq-git](https://aur.archlinux.org/packages.php?ID=61348) package on AUR (provided by Felix Yan <felixonmars@gmail.com>)

    yaourt -S pidgin-lwqq-git

### via Pacman ###

On 2012-12-21, Felix Yan started to maintain a [community] version of pidgin-lwqq. They are compiled binary packages. You can simply install it by:

    pacman -S pidgin-lwqq

OpenSuse
------------------

### 图形方式 ###

* 在 Firefox 中访问 [`s.o.o`](https://software.opensuse.org/package/pidgin-lwqq?search_term=pidgin-lwqq) 并搜索 `pidgin-lwqq`。
* 点击 `显示不稳定软件包` 并使用 `一键安装` 按钮来安装。

或

* 从那里下载 RPMs 并使用 YaST 打开。或者 `sudo zypper in pidgin-lwqq-*.rpm`。


### 命令方式 ###

#### 添加 opensuse_zh 源 ####

    sudo zypper ar -f http://download.opensuse.org/repositories/home:/opensuse_zh/openSUSE_12.3/ opensuse_zh

您可以将 `openSUSE_12.3` 改成：

* `openSUSE_Factory`
* `openSUSE_Tumbleweed`
* `openSUSE_12.2`

等等。

#### 刷新源 ####

    sudo zypper ref

#### 安装 `pidgin-lwqq` ####

    sudo zypper in pidgin-lwqq

好了，玩去吧 :-)
