## 图形界面

* 在 Firefox 中访问 [`s.o.o`](https://software.opensuse.org/package/pidgin-lwqq?search_term=pidgin-lwqq) 并搜索 `pidgin-lwqq`。
* 点击 `显示不稳定软件包` 并使用 `一键安装` 按钮来安装。

或

* 从那里下载 RPMs 并使用 YaST 打开。或者 `sudo zypper in pidgin-lwqq-*.rpm`。

## 命令行 

### 添加 opensuse_zh 源

    sudo zypper ar -f http://download.opensuse.org/repositories/home:/opensuse_zh/openSUSE_12.3/ opensuse_zh

您可以将 `openSUSE_12.3` 改成：

* `openSUSE_Factory`
* `openSUSE_Tumbleweed`
* `openSUSE_12.2`

等等。

### 刷新源

    sudo zypper ref

### 安装 `pidgin-lwqq`

    sudo zypper in pidgin-lwqq

好了，玩去吧 :-)
