# Installation

This section describes how to install the translation system with all dependencies. It assumes that all software is installed in the same directory.

Clone this repository
```git clone https://github.com/wanze/AppTranslator.git```

## Install Moses

Clone Moses repository:
```git clone https://github.com/moses-smt/mosesdecoder.git```

Install the following packages:
```bash
sudo apt-get install build-essential git-core pkg-config automake libtool wget
zlib1g-dev python-dev libbz2-dev libboost-all-dev cmake
```

Compile Moses:
```bash
cd mosesdecoder
./bjam
```

**Note:** If building Moses fails because of a too old version of Boost, you must download and compile a recent version of Boost by yourself:
```bash
wget -O boost_1_59_0.tar.gz http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.tar.gz/download
tar xzvf boost_1_59_0.tar.gz
cd boost_1_59_0
./bootstrap.sh --prefix=/usr/local/boost_1_59_0
./b2
```

Grab a coffee, it takes a while ;-) If compiling Boost was successful, you should now be able to compile Moses as well by telling it where to find Boost:
```bash
cd mosesdecoder
./bjam --with-boost=/usr/local/boost_1_59_0
```

Install World-Aligner mgiza:
```bash
git clone https://github.com/moses-smt/mgiza
cd mgiza/mgizaapp
cmake .
make
make install
```
