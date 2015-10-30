This page describes how to install the translation system with all dependencies. It assumes that all software is installed in the same directory.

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

## Install World-Aligner mgiza:
```bash
git clone https://github.com/moses-smt/mgiza
cd mgiza/mgizaapp
cmake .
make
make install
```

Moses will use mgiza to align words and needs some scripts from mgiza in a single directory. Big thanks to Daniel Seita mentioning this step in [this blog post](http://danieltakeshi.github.io/2014/11/19/brain-dump-successfully-installing-and-running-the-moses-statistical-machine-translation-system/)

Execute the following steps:
```bash
cd mosesdecoder
mkdir word_align_tools  
cp ~/mgiza/mgizapp/bin/* word_align_tools/  
cp ~/mgiza/mgizapp/scripts/merge_alignment.py word_align_tools/
```
Modify the paths if mgiza is not installed in your home directory.

## Apache Solr
```bash
wget http://www.us.apache.org/dist/lucene/solr/5.3.1/solr-5.3.1.tgz
tar zxf solr-5.3.1.tgz
rm solr-5.3.1.tgz
```

## Flask, python microframework

Flask is used by the web-app (frontend) to interact with the translation framework:
```bash
sudo apt-get install python-pip
pip install flask
```