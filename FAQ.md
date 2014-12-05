#### package lwqq not found ####
Q: 编译时提示找不到lwqq

A: ``package 'lwqq>=0.3.0' not found`` , 请先安装lwqq再重新编译。如果已经安装了，
    检查一下pkg-config是否能够找到lwqq: ``pkg-config --list-all | grep lwqq``, 找不到请网上阅读一下
    ``man pkg-config`` 了解其原理，确保安装的lwqq.pc文件是在 ``PKG_CONFIG_PATH`` 中

#### can't see webqq protocol ###
Q: 打开pidgin找不到webqq协议

A:  仔细阅读 [lwqq wiki](https://github.com/xiehuc/lwqq/wiki/Build-From-Source#build-1) 中build一小节的note部分的内容.

#### send err 1 ####
Q: 最近经常出现发送错误,错误号1,或者登录时出现未知错误

A: 请关闭SSL再重试,有一段时间腾讯的SSL抽风.主要是cfproxy.html的页面无法访问.SSL再账户的高级中设置.

Tip: Pidgin 快捷键，Ctrl + ↑ 可以直接调出历史消息

#### wrong password ####
Q:登录时出现用户名密码错误，但是我输入的是正确的密码

A: 您的密码是否超过16位，如果是，请尝试更换一个小于16位的密码，现在修改密码限制为6-16位，所以我没有办法测试大于16位的密码（可能是你以前修改的）

#### wrong hash ####
Q:出现Hash Function Wrong, WebQQ Protocol update怎么办

A:这是关于[hash过程](https://github.com/xiehuc/pidgin-lwqq/wiki/simple-user-guide#hash%E8%BF%87%E7%A8%8B)的内容。
简单说来就是

1.  等一段时间
2.  google搜索第三方hash.js发布页
3.  更新数据库链接。

#### no group member list after sometime ####
Q:登录一段时间后无法获取群员列表

A:这是关于[Relink](https://github.com/xiehuc/pidgin-lwqq/wiki/simple-user-guide#%E5%8F%91%E9%80%81relink%E9%97%B4%E9%9A%94m)的内容

#### close online hint ####
Q:上线提示 如何关闭？

A: pidgin的`工具`菜单,选择`插件`---`libnotify`取消`好友上线提示`的复选框即可

#### android qq cant recv pic ####
Q:手机端接受图片乱码

A: webqq协议缺陷，你用webqq.com发送也是一样的效果。无解。用图床发链接吧。

#### change verbose ####
Q：如何更改VERBOSE等级

A： 在pidgin下面帐号面板设置的高级中设置`Verbose`或者`输出等级`即可。可选数值0-4.

#### square message ####
Q:接受消息方框

A: 进入pidgin的首选项-会话，点击“默认格式”下的“字体”-“重置格式”，然后重新登录试试。

#### send offline file fail ####
Q: 发送离线文件失败

A: 现在不支持发送离线文件

A: 在高级选项卡之中有一个不使用Expected 100选项.可以试一下,
这个只是针对于一些开了HTTP缓存服务器的环境(如学校).服务器不支持Expected100,所以无法中转的情况.

#### set default font style ###
Q: 如何设置默认字体样式

A：推荐在pidgin的首选项的会话面板中设置。  
实际上，也可以直接设置lwqq的默认样式，但是不提供UI界面，要界面的话使用上面的方法。
方法是通过sqlite3直接写入数据库相应的数值。需要有SQL经验，下面是一个简单的样例：

    $ sqlite3 ~/.config/lwqq/[qqnum].db
    sqlite>insert into pairs (key,value) values ("f_family","微软雅黑");
    sqlite>insert into pairs (key,value) values ("f_size","13");
    sqlite>insert into pairs (key,value) values ("f_style","7");
    sqlite>.quit

style是(BOLD|ITALIC|UNDERLINE)的Flag，7就是0111，三个都启用。

#### input captcha without ui ####
Q:如何在finch下输入验证码

A: 验证码都会存放在/tmp/lwqq/[qqnum]下面。所以可以通过外界读取它，然后再输入进入finch

#### picture no see ####
Q:图片无法显示(#153) 图片无法显示（但是图片下载目录里存在图片）   
 
A: 試下關掉一個叫"Conversation Colors"的插件看看圖片能否正常顯示，参考 https://github.com/xiehuc/pidgin-lwqq/issues/153  

A: 把“显示消息的格式”等几个选择勾选，在插件里只保留几个不得不用的，其他全部取消。  

A: 反正大部分情况是某个插件导致的.  