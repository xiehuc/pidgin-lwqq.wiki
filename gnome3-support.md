大家都知道，gnome3里面有一个集成聊天的特性。

什么？不知道？<del>百度</del>google去。

但是只有empathy才能使用这个特性，empathy上面又只有gtalk这种(忘记pidgin-lwqq在empathy上面的桥接吧)，天朝用得不广泛的。

要是QQ也能用上gnome3的继承聊天，那叫一个爽啊！

![gnome3](http://i.imgur.com/8kuEPHI.png)

### 安装 ###

为了实现上面的效果,需要准备以下材料：

*  gnome3
*  gnome-shell-extension-pidgin

嘛gnome3是必须的，不要傻傻的分不清楚gnome3和unity的区别啊。

第二个在有些发行版的源里面有。直接安装即可。

对于ubuntu，有一个webupd8team/gnome3的PPA里面有，
不过PPA速度比较坑爹啊。

也可以直接在下面下载。

*  [for gnome 3.12](https://github.com/xiehuc/gnome-shell-extensions-pidgin)
*  [for gnome 3.10](https://github.com/GutenYe/gnome-shell-extensions-pidgin/tree/bugfix)
*  [for gnome 3.8](https://github.com/Psykar/gnome-shell-extensions-pidgin)
*  [for gnome 3.6](https://github.com/thedeadparrot/gnome-shell-extensions-pidgin)
*  [for gnome 3.4](https://github.com/kagesenshi/gnome-shell-extensions-pidgin)

对于 gnome 3.14 及以上的, 可以直接在 extension.gnome.org 网站搜索 `pidgin-im-integration` 这是一个
长期有效的插件, 替代了原来的 gnome-shell-extensions-pidgin. 功能更强大.

安装过程就不用说了，该插件的实现原理是使用dbus通信的。

### 其他设置 ###

因为已经使用gnome3的集成聊天了，会和以前的通知机制冲突，
下面的设置都是在pidgin->工具->插件 中完成的

1. 去把libnotify插件给完全禁用了。
2. 把消息通知插件参考下图配置：

![setting](http://i.imgur.com/av6GwaI.png)

然后再pidgin->首选项->隐藏新的IM对话框 选择 总是

好了，测试一下效果吧 :)