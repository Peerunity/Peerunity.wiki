## Peerunity Daemon and QT Client

### Retrieve Dependency Packages

```
$ sudo apt-get update
$ sudo apt-get install git build-essential g++ libssl-dev libboost-all-dev libqrencode-dev qt4-qmake libqt4-dev
```

### Installing Berkeley Database

```
$ cd ~
$ mkdir db-4.8.30.nc
$ cd db-4.8.30.nc
$ wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
$ tar -xzvf db-4.8.30.NC.tar.gz
$ cd db-4.8.30.NC/build_unix
$ ../dist/configure --enable-cxx
$ make
$ sudo make install
$ sudo ln -s /usr/local/BerkeleyDB.4.8/lib/libdb-4.8.so /usr/lib/libdb-4.8.so
$ sudo ln -s /usr/local/BerkeleyDB.4.8/lib/libdb_cxx-4.8.so /usr/lib/libdb_cxx-4.8.so
```

### Download and Install Mini-UPnPC

```
$ mkdir miniupnpc
$ cd miniupnpc
$ wget "http://miniupnp.tuxfamily.org/files/download.php?file=miniupnpc-1.9.tar.gz"
$ tar -zxvf download.php?file=miniupnpc-1.9.tar.gz
$ cd miniupnpc-1.9/
$ sudo make install
$ cd ~/
```

### Clone the [Peerunity Github Repository](https://github.com/Peerunity/Peerunity)

```
$ git clone https://github.com/Peerunity/Peerunity.git
```

> Note: If you run into an public key error while attempting to clone the repository, [follow these steps to set up a valid RSA keypair](https://help.github.com/articles/generating-ssh-keys). If you use Github, you can then add that pair to your account, for easier access in the future.


### Compile the Peerunity daemon (peerunityd)

```
$ cd ~/Peerunity/src
$ make -f makefile.unix BDB_INCLUDE_PATH="/usr/local/BerkeleyDB.4.8/include" BDB_LIB_PATH="/usr/local/BerkeleyDB.4.8/lib"

# daemon will be compiled, and can be started from the command line
```



### Compile the Peerunity Wallet Client

```
$ cd ~/Peerunity
$ qmake BDB_INCLUDE_PATH="/usr/local/BerkeleyDB.4.8/include" BDB_LIB_PATH="/usr/local/BerkeleyDB.4.8/lib"
$ make 

#qt wallet will be compiled, and can be run by double clicking peerunity executable
```

###Create Peerunity configuration file (ppcoin.conf)
In any text editor (vi, vim, nano, etc.) open the file and insert the following content:

```
# 'Clean' configuration file for Peershares development

server=1
testnet=1

rpcuser=pstn
rpcpassword=pstn1
rpcport=9923
```

Save the changes to the file.