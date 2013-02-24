## From GUI 

* Search `pidgin-lwqq` in [`s.o.o`](https://software.opensuse.org/package/pidgin-lwqq?search_term=pidgin-lwqq).
* Click `show unstabe packages` and Use the `One Click Install` button to install in Firefox.

Or:

* Download RPMs there and open it using YaST. or `sudo zypper in pidgin-lwqq-*.rpm`.

## From Cli 

### Add opensuse_zh repository

    sudo zypper ar -f http://download.opensuse.org/repositories/home:/opensuse_zh/openSUSE_12.3/ opensuse_zh

You can change `openSUSE_12.3` to:

* `openSUSE_Factory`
* `openSUSE_Tumbleweed`
* `openSUSE_12.2`

and so on.

### Refresh it.

    sudo zypper ref

### Install Pidgin-LWQQ

    sudo zypper in pidgin-lwqq

Done, enjoy! :-)

