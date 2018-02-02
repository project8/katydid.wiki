Jan 2018: this page is deprecated in favor of the online documentation built through the code. It's hosted at: http://katydid.readthedocs.io. This page is not included in those docs. 

Development and use of katydid happens on a variety of different systems. The list of versions known to work or not work will be kept here along with other potentially useful information.


# Version Lists
## Operating System
### Known to Work
* Linux (Gentoo) kernel 3.7.10 x86_64
* Mac OSX 10.7.5 x86_64
* Ubuntu 13.04

## Compilers
### Known to work
* gcc: 4.6.3
* clang: Apple 3.1 (based on LLVM 3.1svn)

### Known to not work
* gcc: 4.3.5

## Google Protocol Buffers (protobuf)
### Known to work
* 2.4.0a
* 2.4.1
* 2.5.0

## boost
### Known to work
* 1.49.0
* 1.52.0
* 1.55.0 [patched](Katydid-Installation#installation-problems)

## fftw
### Known to Work
* 3.3.3-r2

### Known to not work
* anything < 3.3

## log4cxx
### Known to Work
* 0.10.0

## ROOT
### Known to work
* 5.34.02
* 5.34.06

## Eigen
### Known to have issues
* 3.0.6 (warns that sparse module API is not stable and katydid does not build, have not tested further)


## Matlab
### Known to work

### Known to have issues
* R2014 - Requires C++11 (tested on a Mac)

## Matlab Compiler Runtime (MCR)
### Known to Work
* R2014a - works on both Linux and Mac systems
* R2012b - works on Mac systems

### Known to have issues
* R2013a - Requires C++11 (tested on a Mac)
* R2012b - Tested on a Linux system with a different boost version; segfaulted


# System Lists
## myrna
the following are installed from portage
* OS: Gentoo linux 3.7.10 x86_64
* gcc: 4.6.3
* protobuf: 2.4.0a
* boost: 1.49.0
* fftw: 3.3.3-r2
* log4cxx: 0.10.0

the rest are built from source
* root: 5.34.06