## Install on Ubuntu via PPA

Add repository and update

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

### Stable version

Install the pidgin-lwqq package

    $ sudo apt-get install libpurple0 pidgin-lwqq

For debugging,

    $ sudo apt-get install pidgin-lwqq-dbg

For Ubuntu online account support,

    $ sudo apt-get install account-plugin-webqq

Note: the pidgin-lwqq package donesn't strictly force the pidgin version>=2.8.0 on Ubuntu, you need to upgrade libpurple0 explictly as shown above.

### Unstable version

If you want to test new functionalities of pidgin-lwqq, install the unstable version, which corresponding to the preview branch

    $ sudo apt-get install libpurple0 pidgin-lwqq-unstable
    $ sudo apt-get install account-plugin-webqq-unstable # Ubuntu online account
    $ sudo apt-get install pidgin-lwqq-unstable-dbg # debugging symbols

## Install on Debian via PPA

First, manually add the PPA. For debian squeeze, you can replace VERSION with lucid or natty. For wheezy/sid, you need precise or quantal.

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

and retrieve the key via

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 

Then update

    $ sudo apt-get update

Other steps are the same as Ubuntu.

This PPA is provided by lainme <lainme993@gmail.com>, feel free to contact if you have questions or suggestions.