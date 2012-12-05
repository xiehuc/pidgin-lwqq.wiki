注意: 该文章已过时. 参见 **最新更新**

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


**最新更新**

目前已经实现编译ubuntu-online-account的支持了.
需要使用`cmake .. -DUOA=On`开启