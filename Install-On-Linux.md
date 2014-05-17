Ubuntu via PPA
--------------------------

添加仓库并更新

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

安装

    $ sudo apt-get install pidgin-lwqq

PPA 也可以用于 Debian，但不保证一定能工作。另外，pidgin-lwqq-unstable 已经不再支持和更新。如果你遇到任何问题，请联系 lainme <lainme993@gmail.com>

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
