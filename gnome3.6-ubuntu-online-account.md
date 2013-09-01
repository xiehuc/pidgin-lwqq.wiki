（废弃)
========

pidgin-lwqq不再支持empathy了。

编译
----

目前已经实现编译ubuntu-online-account的支持了.
需要使用`cmake .. -DUOA=On`开启

使用
----

在ubuntu 12.10 中。开启在线账户。
如果出现只有账号输入框，没有密码输入框。可以按如下操作进行。

1. 输入qq号，点击继续。
2. 点击`授权访问`，此时再次进入输入对话框，并且有高级选项。
3. 点击`高级`，此时就有密码输入框了。

(废弃)
------

主要是这次empathy不能直接添加账户了.需要在在线账户中设置.比较麻烦.

临时的解决办法是:

/usr/share/accounts/providers/webqq.provider

    <?xml version="1.0" encoding="UTF-8" ?>
    <!-- Generated using empathy/ubuntu-online-accounts/cc-plugins/generate-plugins.py
    Do NOT edit manually -->
    <provider id="webqq">
    <name>WebQQ</name>
    <icon>webqq</icon>
    </provider>

/usr/share/accounts/services/webqq-im.service

    <?xml version="1.0" encoding="UTF-8" ?>
    <!-- Generated using empathy/ubuntu-online-accounts/cc-plugins/generate-plugins.py
    Do NOT edit manually -->
    <service id="webqq-im">
    <type>IM</type>
    <name>WebQQ</name>
    <icon>webqq</icon>
    <provider>webqq</provider>

    <!-- default settings (account settings have precedence over these) -->
    <template>
    <group name="telepathy">
    <setting name="manager">haze</setting>
    <setting name="protocol">webqq</setting>
    </group>
    <group name="auth">
    <setting name="method">password</setting>
    <setting name="mechanism">password</setting>
    </group>
    </template>

    </service>


前方高能

    cd /usr/lib/libaccount-plugin-1.0/providers
    sudo cp libyahoo.so libwebqq.so

临时凑合一下吧.