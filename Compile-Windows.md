#Building headless Peerunity and Peerunity Qt on Windows

## 1. Prepare your build system
I strongly suggest setting up a clean Windows 7 virtual machine via Virtualbox or similar, with 7zip and Notepad++ installed.

### 1.1 Install MinGW (MSYS) shell

http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe

From MinGW installation manager -> All packages -> MSYS -> mark the following for installation:

*msys-base-bin*

... then click on Installation -> Apply changes

Make sure no MinGW packages are checked for installation or present from a previous install. Only the above MSYS package should be installed. Also make sure that *msys-gcc* and *msys-w32api* packages are not installed.

### 1.2 Install Perl

http://downloads.activestate.com/ActivePerl/releases/5.18.2.1802/ActivePerl-5.18.2.1802-MSWin32-x86-64int-298023.msi

Install with defaults.

### 1.3 Install Python

http://www.python.org/ftp/python/3.3.3/python-3.3.3.amd64.msi

Install with defaults.

### 1.4 Install a toolchain from MinGW-builds project:

Download and unpack *i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z* to C:\

http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/4.8.2/threads-posix/dwarf/i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z

### 1.5 Set system PATH environment variable

Ensure that mingw-builds, MSYS, Perl and Python bin folders are set in your PATH environment variable. On Windows 7, your path should look something like:
```
C:\MinGW\msys\1.0\bin;C:\mingw32\bin;C:\Python33;C:\Perl\site\bin;C:\Perl\bin;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\
```

### 1.6 Additional checks

C:\MinGW\bin should contain nothing but mingw-get.exe.
Your gcc -v output should be:
```
$ gcc -v
Using built-in specs.
COLLECT_GCC=c:\mingw32\bin\gcc.exe
COLLECT_LTO_WRAPPER=c:/mingw32/bin/../libexec/gcc/i686-w64-mingw32/4.8.2/lto-wrapper.exe
Target: i686-w64-mingw32
Configured with: ../../../src/gcc-4.8.2/configure --host=i686-w64-mingw32 --build=i686-w64-mingw32 --target=i686-w64-mingw32 --prefix=/mingw32 --with-sysroot=/c/mingw482/i686-482-posix-dwarf-rt_v3-rev3/mingw32 --with-gxx-include-dir=/mingw32/i686-w64-mingw32/include/c++ --enable-shared --enable-static --disable-multilib --enable-languages=ada,c,c++,fortran,objc,obj-c++,lto --enable-libstdcxx-time=yes --enable-threads=posix --enable-libgomp --enable-libatomic --enable-lto --enable-graphite --enable-checking=release --enable-fully-dynamic-string --enable-version-specific-runtime-libs --disable-sjlj-exceptions --with-dwarf2 --disable-isl-version-check --disable-cloog-version-check --disable-libstdcxx-pch --disable-libstdcxx-debug --enable-bootstrap --disable-rpath --disable-win32-registry --disable-nls --disable-werror --disable-symvers --with-gnu-as --with-gnu-ld --with-arch=i686 --with-tune=generic --with-libiconv --with-system-zlib --with-gmp=/c/mingw482/prerequisites/i686-w64-mingw32-static --with-mpfr=/c/mingw482/prerequisites/i686-w64-mingw32-static --with-mpc=/c/mingw482/prerequisites/i686-w64-mingw32-static --with-isl=/c/mingw482/prerequisites/i686-w64-mingw32-static --with-cloog=/c/mingw482/prerequisites/i686-w64-mingw32-static --enable-cloog-backend=isl --with-pkgversion='i686-posix-dwarf-rev3, Built by MinGW-W64 project' --with-bugurl=http://sourceforge.net/projects/mingw-w64 CFLAGS='-O2 -pipe -I/c/mingw482/i686-482-posix-dwarf-rt_v3-rev3/mingw32/opt/include -I/c/mingw482/prerequisites/i686-zlib-static/include -I/c/mingw482/prerequisites/i686-w64-mingw32-static/include' CXXFLAGS='-O2 -pipe -I/c/mingw482/i686-482-posix-dwarf-rt_v3-rev3/mingw32/opt/include -I/c/mingw482/prerequisites/i686-zlib-static/include -I/c/mingw482/prerequisites/i686-w64-mingw32-static/include' CPPFLAGS= LDFLAGS='-pipe -L/c/mingw482/i686-482-posix-dwarf-rt_v3-rev3/mingw32/opt/lib -L/c/mingw482/prerequisites/i686-zlib-static/lib -L/c/mingw482/prerequisites/i686-w64-mingw32-static/lib -Wl,--large-address-aware'
Thread model: posix
gcc version 4.8.2 (i686-posix-dwarf-rev3, Built by MinGW-W64 project)
```

## 2. Download, unpack and build required dependencies

### 2.1 OpenSSL 

http://www.openssl.org/source/openssl-1.0.1g.tar.gz

From an MinGW shell (C:\MinGW\msys\1.0\msys.bat), unpack the source archive to C:\, rename the folder, then configure and make:

```
cd /<your download path>
tar zxvf openssl-1.0.1g.tar.gz -C /c
mv /c/openssl-1.0.1g /c/openssl-1.0.1g-mgw
cd /c/openssl-1.0.1g-mgw
Configure mingw
make
```

### 2.2 Berkeley DB

http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz

We'll use version 4.8 to preserve binary wallet compatibility.
From a MinGW shell unpack the source archive, configure and make:

```
cd /<your download path>
tar zxvf db-4.8.30.NC.tar.gz -C /c
mv /c/db-4.8.30.NC /c/db-4.8.30.NC-mgw
cd /c/db-4.8.30.NC-mgw/build_unix
../dist/configure --disable-replication --enable-mingw --enable-cxx
make
```

### 2.3 Boost

http://sourceforge.net/projects/boost/files/boost/1.55.0/

Download either the zip or the 7z archive, unpack Boost to C:\, rename, then bootstrap and compile from a Windows command prompt:

```
cd C:\
mv C:\boost_1_55_0 C:\boost_1_55_0-mgw
cd C:\boost_1_55_0-mgw
bootstrap.bat mingw
b2 --build-type=complete --with-chrono --with-filesystem --with-program_options --with-system --with-thread toolset=gcc stage
```

This will compile the required Boost libraries and put them into the stage folder (C:\boost_1_55_0\stage).
Note: make sure you don't use tarballs, as unix EOL markers can break batch files.

### 2.4 Miniupnpc

Download http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.tar.gz and unpack to C:\, then from a Windows command prompt:

```
cd C:\
mv C:\miniupnpc-1.9 C:\miniupnpc-1.9-mgw
cd C:\miniupnpc-1.9-mgw
mingw32-make -f Makefile.mingw init upnpc-static
mkdir C:\miniupnpc-1.9-mgw\miniupnpc
copy C:\miniupnpc-1.9-mgw\*.h C:\miniupnpc-1.9-mgw\miniupnpc
```

### 2.5 Qrencode

Download http://prdownloads.sourceforge.net/libpng/libpng-1.6.9.tar.gz then, from a MinGW shell, unpack, configure and make:

```
cd /<your downlaod path>
tar zxvf libpng-1.6.9.tar.gz -C /c
cd /c/libpng-1.6.9
configure
make
```

Download and unpack http://fukuchi.org/works/qrencode/qrencode-3.4.3.tar.gz inside your C:\ directory then configure and make:

```
cd /<your downlaod path>
tar zxvf qrencode-3.4.3.tar.gz -C /c
mv /c/qrencode-3.4.3 /c/qrencode-3.4.3-mgw
cd /c/qrencode-3.4.3-mgw

LIBS="../libpng-1.6.9/.libs/libpng16.a ../../mingw32/i686-w64-mingw32/lib/libz.a" \
png_CFLAGS="-I../libpng-1.6.9" \
png_LIBS="-L../libpng-1.6.9/.libs" \
configure --enable-static --disable-shared

make
```

## 3. Compile peerunityd
 
Download the Peerunity master at https://github.com/Peerunity/Peerunity/archive/master.zip and unzip to C:\

With a text editor, edit INCLUDEPATHS, LIBPATHS, and LIBS in your C:\Peerunity-master\src\makefile.mingw according to your dependency versions and locations:

```
INCLUDEPATHS= \
 -I"C:\boost_1_55_0-mgw" \
 -I"C:\db-4.8.30.NC-mgw\build_unix" \
 -I"C:\openssl-1.0.1g-mgw\include"

LIBPATHS= \
 -L"C:\boost_1_55_0-mgw\stage\lib" \
 -L"C:\db-4.8.30.NC-mgw\build_unix" \
 -L"C:\openssl-1.0.1g-mgw"

LIBS= \
 -l boost_system-mgw48-mt-s-1_55 \
 -l boost_filesystem-mgw48-mt-s-1_55 \
 -l boost_program_options-mgw48-mt-s-1_55 \
 -l boost_thread-mgw48-mt-s-1_55 \
 -l db_cxx \
 -l ssl \
 -l crypto
```

and...
```
ifdef USE_UPNP
 INCLUDEPATHS += -I"C:\miniupnpc-1.9-mgw"
 LIBPATHS += -L"C:\miniupnpc-1.9-mgw"
 LIBS += -l miniupnpc -l iphlpapi
 DEFS += -DSTATICLIB -DUSE_UPNP=$(USE_UPNP)
endif
```

Upnp support is disabled by default. If you want to compile with UPNP support set:

```
 USE_UPNP:=1
```

From MinGW shell, compile peerunityd:
```
cd /c/Peerunity-master/src
make -f makefile.mingw
strip peerunityd.exe
```

## 4. Compile peerunity-qt.exe with Qt 4.8

### 4.1 Download and unpack Qt 4.8

http://download.qt-project.org/official_releases/qt/4.8/4.8.5/qt-everywhere-opensource-src-4.8.5.zip

Assuming qt sources are unpacked to C:\Qt\4.8.5, from a Windows command prompt:

```
cd C:\Qt\4.8.5
configure -release -opensource -confirm-license -static -no-sql-sqlite -no-qt3support -no-opengl -qt-zlib -no-gif -qt-libpng -qt-libmng -no-libtiff -qt-libjpeg -no-dsp -no-vcproj -no-openssl -no-dbus -no-phonon -no-phonon-backend -no-multimedia -no-audio-backend -no-webkit -no-script -no-scripttools -no-declarative -no-declarative-debug -no-style-plastique -no-style-cleanlooks -no-style-motif -no-style-cde -nomake demos -nomake examples
mingw32-make
```
Now add **"C:\Qt\4.8.5\bin;"** to your system Path.

### 4.3 Edit C:\Peerunity-master\peerunity-qt.pro 

With your favorite text editor, add dependency library locations:

```
# Dependency library locations can be customized with:
#    BOOST_INCLUDE_PATH, BOOST_LIB_PATH, BDB_INCLUDE_PATH,
#    BDB_LIB_PATH, OPENSSL_INCLUDE_PATH and OPENSSL_LIB_PATH respectively

BOOST_LIB_SUFFIX=-mgw48-mt-s-1_55
BOOST_INCLUDE_PATH=C:/boost_1_55_0-mgw
BOOST_LIB_PATH=C:/boost_1_55_0-mgw/stage/lib
BDB_INCLUDE_PATH=C:/db-4.8.30.NC-mgw/build_unix
BDB_LIB_PATH=C:/db-4.8.30.NC-mgw/build_unix
OPENSSL_INCLUDE_PATH=C:/openssl-1.0.1g-mgw/include
OPENSSL_LIB_PATH=C:/openssl-1.0.1g-mgw
MINIUPNPC_INCLUDE_PATH=C:/miniupnpc-1.9-mgw
MINIUPNPC_LIB_PATH=C:/miniupnpc-1.9-mgw
QRENCODE_INCLUDE_PATH=C:/qrencode-3.4.3-mgw
QRENCODE_LIB_PATH=C:/qrencode-3.4.3-mgw/.libs
```

Flag for static build:
```
CONFIG += static
```

### 4.5 Compile peerunity-qt.exe

>Note that if you skipped peerunityd compilation or if you have cleaned up your source folder you will need to compile libleveldb.a and libmemenv.a libraries before proceeding. Skip this step if you did compile peerunityd.exe. 
>From MinGW shell:
>```
>cd /C/Peerunity-master/src/leveldb
>TARGET_OS=NATIVE_WINDOWS make libleveldb.a libmemenv.a
>``` 

From a Windows command prompt configure and make:
```
cd C:\Peerunity-master\
qmake "USE_UPNP=-" peerunity-qt.pro
mingw32-make -f Makefile.Release
```
