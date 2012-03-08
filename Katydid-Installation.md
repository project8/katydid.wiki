## Getting Katydid
### Distribution Tarball
These are produced automatically by github as https://github.com/project8/katydid/tarball/TAG_NAME.

* [v0.5](https://github.com/project8/katydid/tarball/v0.5)
* [v0.5.1](https://github.com/project8/katydid/tarball/v0.5.1)

### Github
Katydid source can be found on the [Project 8 Github repository](https://github.com/project8/katydid).  You will need to have CMake installed on your computer (version 2.6 or better).  It's also useful to have ccmake or cmake-gui to make the configuration step easier.

The master branch of the source code can be cloned from the Github repository in the standard way (assuming you have Git installed and configured on your computer):

    > git clone https://github.com/project8/katydid.git

## Installing Katydid
CMake allows you to create a variety of different build systems.  The only option supported here is for Unix Makefiles.

All commands to build Katydid are run from the top-level directory of the source tree.

### Configuring the Installation
The simplest way to configure Katydid is to use the `cmake` command:

    > cmake .

Alternatively you can use `ccmake` or `cmake-gui` to interactively select your configuration:

    > ccmake .

or

    > cmake-gui .

### Compiling and Installing
The following two command will, respectively, compile and install Katydid:

    > make
    > make install

If everything compiles and installs correctly, Katydid is ready to use.  If there were problems with the installation process, please see the Installation Problems section below.

## Installation Problems
* There's a bug in Boost that's a problem when compiling with LLVM (including using the default compiler in Mac OS X 10.7).  This was fixed in Boost 1.49.00.  If you don't have access to that version you can fix the problem by making the following change:  on line 565 of boost/signals2/detail/auto_buffer.hpp, change the word "size" to "size_arg" (not including the quotes).  Boost need not be recompiled.
