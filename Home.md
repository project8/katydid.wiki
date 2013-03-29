# Katydid

## [[katydid_logo_small.png|alt=Katydid logo|width=100px|align=middle]] v1.0.0

### Katydid is a C++-based analysis toolkit for the Project 8 experiment.

## Resources
* Wiki -- this document
* [Reference Manual](http://project8.github.com/katydid/index.html) -- Doxygen class documentation included with the package

## Contents
* [[Getting and Installing Katydid|Katydid Installation]]
* [[Contributing to Katydid]]
* [[User's Guide]]
* [[Developer's Guide]]
* [[Configuration File Options]]
* [[Command Line Options]]
* [[Modules]]
* [[Executables]]
* [[Known Issues]]

## Getting Help
* Send your question by email to Noah Oblath: nsoblath-at-mit.edu
* For installation problems: [[Katydid Installation]]
* Found a bug or have a suggestion: submit an [issue](https://github.com/project8/katydid/issues)
* For ROOT problems: [ROOT Website](http://root.cern.ch/drupal/)

## Requirements
* Tested on: Mac OS X and Linux
* Compilers tested: gcc and LLVM
* [CMake](http://www.cmake.org) 2.6 or higher
* Monarch (included as a submodule of Katydid)
* Protobuf
* Boost -- headers, plus the following libraries: date_time, filesystem, program_options, system, thread
* FFTW3 -- version 3.3 or newer
* Eigen -- optional, though some functionality will not be available without it
* ROOT -- optional, though some functionality will not be available without it
* log4cxx -- optional

## Copyright and Licensing
* The copyright for all original code in Katydid belongs to the Project 8 collaboration and the authors of the code.
* Katydid is licensed under the [GNU General Public License v3.0](http://www.gnu.org/licenses/gpl-3.0.txt)