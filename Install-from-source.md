## Build dependencies

Install the following packages (Note that the package names may be different on your distribution)

    gcc g++ make cmake pkg-config glib(dev package) curl(dev package) libpurple(dev package) sqlite3(dev package)

On Ubuntu/Debian, you can use the followings
    
    $ sudo apt-get install build-essential cmake pkg-config libglib2.0-dev libcurl4-openssl-dev libpurple-dev libsqlite3-dev

If you want to enable the support for Ubuntu online account, also install

    $ sudo apt-get install libaccount-plugin-1.0-dev libaccounts-glib-dev empathy

Please note that the compilation requires libpurple>=2.8. And it's recommended to have curl>=7.22.0 to make the picture sending/receiving works as expected.    

## Build and install

    $ git clone https://github.com/xiehuc/pidgin-lwqq.git
    $ cd pidgin-lwqq
    $ mkdir build
    $ cd build
    $ cmake ..
    $ make
    $ sudo make install

If you want to install it into /usr instead of /usr/local, replace the previous cmake command as follows

    $ cmake -DCMAKE_INSTALL_PREFIX=/usr ..

If you want to enable Ubuntu online account support, replace the previous cmake command as follows

    $ cmake -DUOA=On ..