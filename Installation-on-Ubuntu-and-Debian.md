## Install on Ubuntu via PPA

Add repository and update

    $ sudo add-apt-repository ppa:lainme/pidgin-lwqq
    $ sudo apt-get update

### Stable version

Install the pidgin-lwqq package

    $ sudo apt-get install pidgin-lwqq

For debugging,

    $ sudo apt-get install pidgin-lwqq-dbg

### Unstable version

If you want to test new functionalities of pidgin-lwqq, install the unstable version, which corresponding to the preview branch

    $ sudo apt-get install libpurple0 pidgin-lwqq-unstable
    $ sudo apt-get install pidgin-lwqq-unstable-dbg # debugging symbols

## Install on Debian via PPA

First, manually add the PPA. Note that you need to change **VERSION** to an Ubuntu release that is closest to your Debian release, such as precise.

    deb http://ppa.launchpad.net/lainme/pidgin-lwqq/ubuntu VERSION main

and retrieve the key via

    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 949045F5 

Then update

    $ sudo apt-get update

Other steps are the same as Ubuntu.