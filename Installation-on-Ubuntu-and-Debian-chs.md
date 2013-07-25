## 通过 PPA 在 Ubuntu 上安装

添加仓库并更新

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

### 稳定版本

安装 pidgin-lwqq

    $ sudo apt-get install pidgin-lwqq

如需要调试，请安装

    $ sudo apt-get install pidgin-lwqq-dbg

### 测试版本

如果你想要参与测试计划或是早些用上新功能，请安装对应于 preview 分支的 unstable 版本

    $ sudo apt-get install libpurple0 pidgin-lwqq-unstable
    $ sudo apt-get install pidgin-lwqq-unstable-dbg # 调试信息

## 通过 PPA 在 Debian 上安装

对 Debian，需要手动添加 PPA。注意将 VERSION 改为和你所用的 debian 版本接近的 ubuntu 版本号，比如 precise。

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

获取 key

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 
更新

    $ sudo apt-get update

之后的方法和 Ubuntu 一样。