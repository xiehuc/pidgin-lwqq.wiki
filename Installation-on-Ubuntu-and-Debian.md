## Install on Ubuntu via PPA

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update
    $ sudo apt-get install libpurple0 pidgin-lwqq

Note: the pidgin-lwqq package donesn't strictly force the pidgin version>=2.8.0 on Ubuntu, you need to upgrade libpurple0 explictly as shown above.

For debugging,

    $ sudo apt-get install pidgin-lwqq-dbg

### Ubuntu online account

For 12.10(quantal) and above, install the following package to enable the support for Ubuntu online account

    $ sudo apt-get install account-plugin-webqq

## Install on Debian via PPA

First, manually add the PPA. For debian squeeze, you can replace VERSION with lucid or natty. For wheezy/sid, you need precise or quantal.

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

and retrieve the key via

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 

Then install via

    $ sudo apt-get update
    $ sudo apt-get install pidgin-lwqq

For debugging,

    $ sudo apt-get install pidgin-lwqq-dbg

This PPA is provided by lainme <lainme993@gmail.com>, feel free to contact if you have questions or suggestions.