```
sudo apt-get install libcurl-ocaml-dev pidgin-dev
git clone https://github.com/xiehuc/pidgin-lwqq.git
cd pidgin-lwqq
mkdir build
cd build
cmake ..
make
sudo make install
```

note you also can installing by ppa;<br>
thanks lainme(lainme993@gmail.com)
```
sudo add-apt-repository ppa:lainme/pidgin-lwqq
sudo apt-get update
sudo apt-get install libpurple0 pidgin-lwqq
```
Note: the pidgin-lwqq package donesn't strictly force the pidgin version>=2.8.0 on Ubuntu, you need to upgrade libpurple0 explictly as shown above. For debian, ```sudo apt-get install pidgin-lwqq``` is sufficient