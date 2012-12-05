**该文章仅针对ubuntu 12.04及以前版本.**

在/usr/share/telepathy/managers
建立haze.manager

输入以下内容.

    [ConnectionManager]
    BusName=org.freedesktop.Telepathy.ConnectionManager.haze
    ObjectPath=/org/freedesktop/Telepathy/ConnectionManager/haze
    
    [Protocol webqq]
    param-account=s required
    param-password=s required