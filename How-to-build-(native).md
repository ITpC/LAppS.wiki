# Prerequisites

* Linux (any distribution with 4.x kernel)
* C++17 (GCC-5.4 and above)
* crypto++ (latest available for your distribution, 7.0 is not supported)
* libressl (latest stable)
* LuaJIT (latest available for your distribution)

# Clone the sources

```bash
    mkdir workspace && cd workspace && \
    git clone https://github.com/ITpC/utils && \
    git clone https://github.com/ITpC/ITCLib && \
    git clone https://github.com/ITpC/Framework && \
    git clone https://github.com/ITpC/LAppS && \
    git clone https://github.com/ITpC/lar
```

# Download and build LibreSSL

Assuming you are within the `workspace' directory

Please download latest stable version here.

```bash     
     wget -d https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/libressl-2.7.4.tar.gz
     tar xzvf libressl-2.7.4.tar.gz
     cd libressl-2.7.4
     ./configure --prefix=$(pwd)/../libressl
     make -j4 && make install
```
# Build LAppS

Let's suppose you are within `workspace' directory

    cd LAppS
    make clean
    make -j4
    make install
    make clone-libressl

The install and clone-libressl targets will populate /opt/lapps/{bin,etc,lib,share,man} with all required files.

    