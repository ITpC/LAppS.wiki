# Prerequisites

* crypto++ (latest available for your distribution)
* libressl (latest stable)
* LuaJIT (latest available for your distribution)

# Clone the sources

    mkdir workspace && cd workspace && \
    git clone https://github.com/ITpC/utils && \
    git clone https://github.com/ITpC/ITCLib && \
    git clone https://github.com/ITpC/Framework && \
    git clone https://github.com/ITpC/LAppS

# Download and build LibreSSL

Let suppose you are within `workspace' directory

     wget -d https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/libressl-2.7.2.tar.gz
     tar xzvf libressl-2.7.2.tar.gz
     cd libressl-2.7.2
     ./configure --prefix=$(pwd)/../libressl
     make -j4 && make install

# Build LAppS

Let suppose you are within `workspace' directory

    cd LAppS
    make clean
    make -j4
    make install
    make clone-libressl

The install and clone-libressl targets will populate /opt/lapps/{bin,etc,lib,share,man} with all required files.

    