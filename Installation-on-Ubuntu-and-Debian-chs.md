## 通过 PPA 在 Ubuntu 上安装

添加仓库并更新

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

### 稳定版本

安装 pidgin-lwqq

    $ sudo apt-get install libpurple0 pidgin-lwqq

如需要调试，请安装

    $ sudo apt-get install pidgin-lwqq-dbg

如果需要 Ubuntu 在线账户支持，请安装

    $ sudo apt-get install account-plugin-webqq

注意：pidgin-lwqq 的包在 Ubuntu 上没有严格要求 pidgin 必须大于 2.8.0，所以安装时需要像上面那样同时更新 libpurple0。

### 测试版本

如果你想要参与测试计划或是早些用上新功能，请安装对应于 preview 分支的 unstable 版本

    $ sudo apt-get install libpurple0 pidgin-lwqq-unstable
    $ sudo apt-get install account-plugin-webqq-unstable # Ubuntu 在线账户
    $ sudo apt-get install pidgin-lwqq-unstable-dbg # 调试信息

## 通过 PPA 在 Debian 上安装

对 Debian，手动添加 PPA。对于 squeeze， 将 VERSION 替换为 lucid 或 natty。对于 wheezy/sid，你需要 precise 或是 quantal。 

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

获取 key

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 
更新

    $ sudo apt-get update

之后的方法和 Ubuntu 一样。

如果你有任何问题或建议，请联系 lainme <lainme993@gmail.com>