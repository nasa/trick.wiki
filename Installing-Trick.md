This section discusses the Trick system hardware and software requirements and preparations necessary for a Trick installation.

It also goes into a step-by-step explanation of how to install Trick.

### Trick System Hardware and Software Requirements

Trick runs on PCs running Linux and Macs running OSX. In general any System V/POSIX compatible UNIX workstation should accept the Trick software with very little source code porting.

### Disk Space and Run-Time Memory Requirements

The current Trick Release with the "Ball" tutorial requires approximately 350 MB. External simulation packages may require several gigabytes. When users are developing simulations, their additional disk requirements will vary based on the size of the simulation.

Simulation run-time memory or Random Access Memory (RAM) requirements depend greatly on the models within the simulation. As of this writing in 2015, we recommend systems with 8Gb of RAM.

### Prerequisite Packages

Trick makes use of some free third party utilities. All the following products are used by Trick and may installed as part of your OS distribution or can be downloaded from the internet.

Product | Version | Description
------- | ------- | -----------
gcc and g++ | 4.x | Compiler
java        | 1.6  | Java virtual machine used for Trick GUIs
make        | 3.78 | Handles all makes within Trick
openmotif   | 2.2.0 | X Window stuff
perl        | 5.6  | Used for CP, ICG, MIS and various utilities
python      | 2.6 | Used for input processor
swig        | 1.3.29 | Used for input processor interface

#### Installing Linux Prerequisites

For rpm based Linux distributions this single yum statement will install all packages Trick depends on.  This set of prerequisites was taken from RedHat 6 OS.

```
yum install bison flex gcc gcc-c++ java-1.7.0-openjdk libxml2-devel make \
 openmotif openmotif-devel perl-Data-Dumper python-devel perl swig zlib-devel
```
Note: the java version may change from the time of this writing.

For dpkg based Linux distributions such as Ubuntu 14.10 this single apt-get statement will install all packages Trick depends on.

```
sudo apt-get install bison flex g++ libx11-dev libxml2-dev libxt-dev \
 libmotif-common libmotif-dev openjdk-7-jdk python2.7-dev swig zlib1g-dev
```
Note: the java version may change from the time of this writing.

#### Installing Mac Prerequisites

Lots of stuff here.

### Trick Installation

#### Install from GitHub source repository

#### Install from self inflating executable

### Configuration Options for Trick Installations.

To change the configuration options start in the ${TRICK_HOME} directory.

```
# The options are listed below
UNIX Prompt> ./configure [OPTIONS]
# Run confiugre with the help argument to see all available options.
UNIX Prompt> ./configure --help
```

The configuration script allows the user to specify the location of many of the compilation tools and libraries that Trick uses. Here are the current options in alphabetical order.

#### Bison

--bison=/path/to/bison [/usr/bin/bison]

Bison is parser generator. Bison is only required for Trick developers.

#### C compiler

--cc=/path/to/cc [/usr/bin/cc]

The C compiler. This specifies the default C compiler. The TRICK_CC environment variable overrides this value.

#### C++ compiler

--cxx=/path/to/cxx [/usr/bin/c++]

The C++ compiler. This specifies the default C++ compiler. The TRICK_CPPC environment variable overrides this value.

#### Distributed MultiThreaded Checkpointing

--dmtcp=/path/to/dmtcp []

The Distributed MultiThreaded Checkpointing (DMTCP) feature is an optional checkpoining tool used by Trick.

#### Flex

--flex=/path/to/flex [/usr/bin/flex]

Flex is the fast lexical analyser generator. Flex is only required for Trick developers.

#### GNU Scientific Library

--gsl=/path/to/gsl []

The GNU scientific library provides random number generators used by the Trick math library. It is an optional package.

#### Google Test

--gtest=/path/to/gtest []

The Google Test application is used in Trick unit testing. Gtest is only required for Trick developers.

#### Linker

--ld=/path/to/ld [/usr/bin/c++]

The linker defaults to the same as the C++ compiler.

#### Motif

--motif=/path/to/motif [/usr or /sw]

The openmotif home location. Motif is a required package for Trick compiles.

#### Perl

--perl=/path/to/perl [/usr/bin/perl]

Specify an alternative perl Interpreter.

#### Python

--python=/path/to/python [/usr/bin/python]

Specify an alternative python Interpreter.

#### SWIG

--swig=/path/to/swig [/usr/bin/swig]

The location of the SWIG executable. SWIG 1.3.29 or greater is required for Trick to compile.

### Recompiling Trick After Installing

To re-compile Trick post-install:

```
UNIX Prompt> cd ${TRICK_HOME}
UNIX Prompt> make clean
UNIX Prompt> make
```

### Trick Environment Variables

Now that Trick has been extracted and built into the desired location, the user must set his/her environment to run Trick. Trick runs with [t]csh and bash

#### Required Environment Variables

TRICK_HOME is the only required environment variable. TRICK_HOME is set to the root of the Trick distribution. Setting TRICK_HOME may be done in any number of startup files read by your shell of choice.

```
# bash
export TRICK_HOME=/path/to/trick

# [t]csh
setenv TRICK_HOME "/path/to/trick"
```

#### Optional Environment Variables

There are many environment variables that control the compilation and running of Trick. These environment varaibles may be set in your login startup file of choice. The most important environment variablse are listed below. See section Trick_Environment for more information on other environment varaibles.

###### Adding ${TRICK_HOME}/bin to PATH

${TRICK_HOME}/bin can be added to the PATH environment variable for convenience. It is not necessary for compiling or running sims.

```
# bash
PATH="${PATH}:/path/to/trick"

# [t]csh
setenv PATH "${PATH}:/path/to/trick"
```

##### TRICK_CFLAGS

TRICK_CFLAGS includes header file search directories, macro define variables, and compiler flags. TRICK_CFLAGS is used with each C file compilation.

```
# sets debug symbols on and activate lots of compiler warnings and a model include path
# bash
export TRICK_CFLAGS="-g -Wall -Wextra -I/path/to/my/models"

# [t]csh
setenv TRICK_CFLAGS "-g -Wall -Wextra -I/path/to/my/models"
```

##### TRICK_CXXFLAGS

TRICK_CXXFLAGS includes header file search directories, macro define variables, and compiler flags. TRICK_CXXFLAGS is used with each C++ file compilation.

```
# sets debug symbols on and activate lots of compiler warnings
# bash
export TRICK_CXXFLAGS="-g -Wall -Wextra -I/path/to/my/models"

# [t]csh
setenv TRICK_CXXFLAGS "-g -Wall -Wextra -I/path/to/my/models"
```
