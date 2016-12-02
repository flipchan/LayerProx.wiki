### leveldb is a pretty new and fast database that doesnt use sql developed by google [Leveldb git](https://github.com/google/leveldb)

`apt-get install libsnappy-dev`

`wget http://pkgs.fedoraproject.org/repo/pkgs/leveldb/leveldb-1.9.0.tar.gz/12f11385cb58ae0de66d4bc2cc7f8194/leveldb-1.9.0.tar.gz`

`tar -xvzf leveldb-1.9.0.tar.gz`

`cd leveldb-1.9.0/`

`./configure `

`make`

`make install`


after you have installed leveldb we need to install plyvel the python bindings to leveldb

`pip install plyvel`



and now you got leveldb up and running and can configure layerprox to use leveldb