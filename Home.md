# Katydid

Jan 2018: This is page is deprecated in favor of the in-code documentation. See Doxygen, READMEs, and tutorials. 

## [[katydid_logo_small.png|alt=Katydid logo|width=100px|align=middle]] v1.6.0

### Katydid is a C++-based analysis toolkit for the Project 8 experiment.

## Resources
* Wiki -- this document
* [Reference Manual](http://project8.github.com/katydid/index.html) -- Doxygen class documentation included with the package

## Contents
* [[Getting and Installing Katydid|Katydid Installation]]
* For Users
  * [[Proto-Quick-Start Guide]]
  * [[The Big Idea]]
  * [[User Interface]]
    * [Configuration Files](https://github.com/project8/katydid/wiki/User-Interface#configuration-files)
    * [Command-Line Options](https://github.com/project8/katydid/wiki/User-Interface#command-line-options)
  * [[Executables]]
  * [[Processors]]
  * [[Setting up a Config File]]
  * [[Output Formats]]
* For Developers
  * [[Contributing to Katydid]]
  * [[Modules]]
  * [[Configuration]]
  * [[Developer's Guide]] (outdated)
* [[Configuration File Options]]
* [[Command Line Options]]
* [[Known Issues]]

## Getting Help
* Send your question by email to Noah Oblath: nsoblath-at-mit.edu
* For installation problems: [[Katydid Installation]]
* Found a bug or have a suggestion: submit an [issue](https://github.com/project8/katydid/issues)
* For ROOT problems: [ROOT Website](http://root.cern.ch/drupal/)

## Requirements
* Tested on: Mac OS X and Linux
* Compilers tested: gcc (4.6 or higher) and LLVM (3.1 or higher)
* [CMake](http://www.cmake.org) 2.8 or higher
* Monarch (included as a submodule of Katydid)
* Protobuf
* Boost -- headers, plus the following libraries: date_time, filesystem, program_options, system, thread
* FFTW3 -- version 3.3 or newer
* Eigen -- optional, though some functionality will not be available without it
* ROOT -- optional, though some functionality will not be available without it
* Matlab or Matlab Compiler Runtime (MCR) -- optional, though some functionality will not be available without it.  Please see [[Library-Version-Information|https://github.com/project8/katydid/wiki/Library-Version-Information#matlab]] for version compatibility.
* log4cxx -- optional

More detailed information can be found on the [[Library-Version-Information]] page.

## Copyright and Licensing
* The copyright for all original code in Katydid belongs to the the authors of Katydid and their institutions.
* Katydid is an open-source distribution.  See the LICENSE file in the distribution for the full license text.