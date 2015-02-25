pidgin的官网的 plugin__ 页面中列出了许多插件, 其中不乏十分有趣的一些小插件, 极
大的丰富了功能.

__ https://developer.pidgin.im/wiki/ThirdPartyPlugins

如果插件是单个的so文件, 并且又不怎么更新的, 可以直接放在 ~/.purple/plugins 目录
下面. 十分便利.

----------
Recommand
----------

群提醒功能
-----------

tony2001修改的 pidgin-libnotify__ 具有群聊天提醒功能

__ https://github.com/tony2001/pidgin-libnotify

如果是用gnome-shell, 那么修改的 gnome-shell-extensions-pidgin__ 也直接具有群
提醒的功能.  

__ https://github.com/xiehuc/gnome-shell-extensions-pidgin

另外一个新的 gnome-shell 的插件 pidgin-im-gnome-shell-extension__ 也是一个十分
不错的选择, 具有良好的活跃度, 是前者很好的替代. 可以在 extension.gnome.org 直接
搜索, 亦或者手动安装.

__ https://github.com/muffinmad/pidgin-im-gnome-shell-extension

发送截图+上传网盘
------------------

oglops修改的 pidgin-sendscreenshot__ 修正了一个发送link的错误, 众所周知, webqq现在
不能够发送图片了. pidgin-sendscreenshot不仅能够截图, 关键还能上传到网盘, 再把链
接发送到对方. 这样就绕过了webqq.

__ https://github.com/oglops/pidgin-sendscreenshot/tree/dev

Sqlite储存聊天记录
-------------------

很多人如果经常使用pidgin的话, 那可能很快聊天记录就会很大了. 并且pidgin使用直接
写html文件的方法来记录聊天记录, 不仅速度慢, 而且不便压缩. 

那么一个 pidgin-sqlite-log__ 的插件看名字就很有用了. 它用一个sqlite数据库来储存
所有聊天日志(目前似乎无法储存图像), 因此各方面都比之前的有很大提高.

__ https://github.com/EionRobb/pidgin-sqlite-log

=======================================================================================

pidgin-gnome-keyring__  : save your password in safe place.

__ https://code.google.com/p/pidgin-gnome-keyring/

librecent.so__ : provide recent contact function.

__ https://github.com/interskh/Recent-Contacts-Plugin-for-Pidgin

---------
Conflict
---------
