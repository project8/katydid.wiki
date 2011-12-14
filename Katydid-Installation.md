## Getting Katydid
### Distribution Tarball
This option is not yet available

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
Coming soon (sorry!)