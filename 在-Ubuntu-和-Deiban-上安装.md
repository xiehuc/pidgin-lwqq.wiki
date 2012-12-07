## 通过 PPA 在 Ubuntu 上安装

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update
    $ sudo apt-get install libpurple0 pidgin-lwqq

注意：pidgin-lwqq 的包在 Ubuntu 上没有严格要求 pidgin 必须大于 2.8.0，所以安装时需要像上面那样同时更新 libpurple0。

如需要调试，请安装

    $ sudo apt-get install pidgin-lwqq-dbg

### Ubuntu 在线账户

对于 12.10 或以上版本，安装下面的包以支持 Ubuntu 在线账户

    $ sudo apt-get install account-plugin-webqq

## 通过 PPA 在 Debian 上安装

对 Debian，手动添加 PPA。对于 squeeze， 将 VERSION 替换为 lucid 或 natty。对于 wheezy/sid，你需要 precise 或是 quantal。 

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

获取 key

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 

之后通过下面的命令安装

    $ sudo apt-get update
    $ sudo apt-get install pidgin-lwqq

如需要调试，请安装

    $ sudo apt-get install pidgin-lwqq-dbg

如果你有任何问题或建议，请联系 lainme <lainme993@gmail.com>