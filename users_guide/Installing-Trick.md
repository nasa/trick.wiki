This section discusses the Trick system hardware and software requirements and preparations necessary for a Trick installation.

It also goes into a step-by-step explanation of how to install Trick.

### Trick System Hardware and Software Requirements

Trick runs on PCs running Linux and Macs running OSX. In general any System V/POSIX compatible UNIX workstation should accept the Trick software with very little source code porting.

### Prerequisite Packages

Trick makes use of some free third party utilities. All the following products are used by Trick and may be installed as part of your OS distribution or can be downloaded from the internet.

Product | Version | Description
------- | ------- | -----------
gcc and g++ | 4.8+ | Compiler
clang/llvm  | 3.4 | Compiler for Interface Code Generator
java        | 1.8  | Java virtual machine used for Trick GUIs
make        | 3.78 | Handles all makes within Trick
openmotif   | 2.2.0 | X Window stuff
perl        | 5.6  | Used for CP, ICG, MIS and various utilities
python      | 2.6 | Used for input processor
swig        | 1.3.40 | Used for input processor interface
udunits     | 2.x | Used for measurement units conversions

#### Clang/LLVM compiler and libraries

clang/llvm packages are available through the OS package managers.  clang/llvm may also be installed by downloading and installing it directly from the llvm website [http://llvm.org/releases/download.html](http://llvm.org/releases/download.html).  As of this writing (April 2016) clang/llvm version 3.4.2 is the minimum version.  To tell Trick where to find clang/llvm see the "--with-llvm" configure option below.

#### Java

The javac compiler must be installed.  The javac compiler is included with the Java Development Kit (JDK).  Trick will work with either the Oracle JDK or OpenJDK, but we prefer the Oracle JDK. 
At the time of this writing (March 2015) the Oracle JDK 1.8 is available from the [Oracle download site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

Note: Installing both the Oracle JDK and OpenJDK may lead to problems and confusion.  Both the Oracle JDK and OpenJDK use the alternatives program to tell the system which java to use.  But the OpenJDK packages are inconsistent in their alternatives priority settings, leading to unintuitive installation results.

#### RedHat Enterprise Linux (RHEL) 7

Trick requires the clang/llvm compiler to compile and link the Trick Interface Code Generator.  clang/llvm is available through the [Extra Packages for Enterprise Linux](https://fedoraproject.org/wiki/EPEL) repository.  Download and install the 'epel-release' package.

```bash
# From the EPEL repository
yum install llvm llvm-devel llvm-static clang clang-devel

```

Trick also requires development packages from the base and epel repositories

```bash
# From the base repository
yum install bison flex gcc gcc-c++ libxml2-devel make \
 openmotif openmotif-devel python-devel perl swig zlib-devel
#UDUnits is required and is in the EPEL repository
yum install udunits2 udunits2-devel
```

The javac compiler must be installed.  The javac compiler is included with the Java Development Kit (JDK).  Trick will work with either the Oracle JDK or OpenJDK, but we prefer the Oracle JDK. 
At the time of this writing (March 2015) the Oracle JDK 1.8 is available from the [Oracle download site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

Alternatively OpenJDK is available through yum

```bash
yum install java-1.8.0-openjdk
```

Trick makes use of several optional packages if they are present on the system.  These include using the HDF5 package for logging, the GSL packages for random number generation, and google test (gtest) for Trick's unit testing.  These are available from the EPEL repository

```bash
yum install hdf5-devel gsl-devel gtest-devel
```

#### RedHat Enterprise Linux (RHEL) 6

Trick requires gcc version 4.8+ to compile.  gcc 4.9 is available through RHEL's [Software Collections](https://access.redhat.com/documentation/en/red-hat-software-collections/) capability.  To install the software collections, the software collections reposotory needs to be added as a yum repository and the scl-utils package needs to be optionally installed.  The instructions below are specific to Scientific Linux 6, an RHEL derivative.  Repository location will be different for the official RHEL 6 and CentOS.

```bash
wget http://ftp.scientificlinux.org/linux/scientific/6x/external_products/softwarecollections/yum-conf-softwarecollections-1.0-1.el6.noarch.rpm
rpm -ivh yum-conf-softwarecollections-1.0-1.el6.noarch.rpm

# From the software collections repository
yum install devtoolset-3-gcc-c++
```

Trick requires the clang/llvm compiler to compile and link the Trick Interface Code Generator.  clang/llvm is available through the [Extra Packages for Enterprise Linux](https://fedoraproject.org/wiki/EPEL) repository.  Download and install the 'epel-release' package.

```bash
# From the EPEL repository
yum install llvm llvm-devel llvm-static clang clang-devel
```

Trick also requires development packages from the base and epel repositories

```bash
# From the base repository
yum install bison flex gcc gcc-c++ libxml2-devel make \
 openmotif openmotif-devel python-devel perl swig zlib-devel
#UDUnits is required and is in the EPEL repository
yum install udunits2 udunits2-devel
```

The javac compiler must be installed.  The javac compiler is included with the Java Development Kit (JDK).  Trick will work with either the Oracle JDK or OpenJDK, but we prefer the Oracle JDK. 
At the time of this writing (March 2015) the Oracle JDK 1.8 is available from the [Oracle download site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

Alternatively OpenJDK is available through yum

```bash
yum install java-1.8.0-openjdk
```

Trick makes use of several optional packages if they are present on the system.  These include using the HDF5 package for logging, the GSL packages for random number generation, and google test (gtest) for Trick's unit testing.  These are available from the EPEL repository

```bash
yum install hdf5-devel gsl-devel gtest-devel
```

#### Fedora 24

Trick requires development packages from the base repositories

```bash
# dnf commands are run as root or sudo
dnf install bison flex gcc gcc-c++ libxml2-devel make \
 openmotif openmotif-devel python-devel perl swig zlib-devel
dnf install llvm llvm-devel llvm-static clang clang-devel
dnf install perl-Text-Balanced perl-Digest-MD5
dnf install udunits2 udunits2-devel
```

The javac compiler must be installed.  The javac compiler is included with the Java Development Kit (JDK).  Trick will work with either the Oracle JDK or OpenJDK, but we prefer the Oracle JDK. 
At the time of this writing (March 2015) the Oracle JDK 1.8 is available from the [Oracle download site](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

Alternatively OpenJDK is available through yum

```bash
# dnf commands are run as root or sudo
dnf install java-1.8.0-openjdk-devel
```

Trick makes use of several optional packages if they are present on the system.  These include using the HDF5 package for logging, the GSL packages for random number generation, and google test (gtest) for Trick's unit testing.  These are available from the EPEL repository

```bash
dnf install hdf5-devel gsl-devel gtest-devel
```

#### Ubuntu 16.04, 15.10

All packages required for Trick may be installed through apt-get.

```bash
# These apt get commands can be combined as one
sudo apt-get install bison curl flex g++ libx11-dev libxml2-dev libxt-dev \
 libmotif-common libmotif-dev make openjdk-8-jdk python2.7-dev swig zlib1g-dev
sudo apt-get install llvm llvm-dev clang libclang-dev
sudo apt-get install libudunits2-dev
```

#### Ubuntu 15.04

Trick requires the clang/llvm compiler to compile and link the Trick Interface Code Generator.  The instructions below install clang 3.6. 

All of the packages required for Trick may be installed through apt-get. 

```bash
sudo apt-get install llvm llvm-dev clang libclang-dev
sudo apt-get install clang-3.6 llvm-3.6 llvm-3.6-dev
sudo apt-get install bison curl flex g++ libx11-dev libxml2-dev libxt-dev \
 libmotif-common libmotif-dev openjdk-8-jdk python2.7-dev swig zlib1g-dev
sudo apt-get install libudunits2-dev
```

#### Mac 10.12 (Sierra), 10.11 (El Capitan)

(June 2015)  This procedure worked starting with a clean machine and Yosemite (10.10).

(Update Feb 2016) It has been reported that llvm requires --with-libcxx

(Update Dec 2016) llvm installation requires no arguments, openmotif requires no arguments

1.  Download Xcode
2.  xcode-select --install
3.  open xcode, go to preferences->locations->select command line tools  
Install Homebrew (assumes bash)  
4.  ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
5.  brew install caskroom/cask/brew-cask
6.  brew cask install java
7.  brew cask install xquartz
8.  brew install llvm
9.  brew install swig
10. brew install udunits  
Optionally install openmotif.  OpenMotif dependencies are not installed, they are not required for Trick
11. brew install openmotif  

Openmotif may install dependent packages that conflict with other installations, fontconfig and freetype.  Use "brew install --ignore-dependencies openmotif" to skip installing these packages.

(Alex 12/20/16, What is this?  We don't need to do this if udunits is installed with brew. ) You also need to tell it the correct location for the udunits library when you run configure. For example, `./configure --with-udunits=/usr/local/Cellar/udunits/2.2.20`.

#### Windows 10 (Creator's Update spring 2017)

Trick runs with the Creator's Update, build 10.0.15063.

1.  Set up Windows Subsystem for Linux following these instructions: https://msdn.microsoft.com/en-us/commandline/wsl/install_guide

2. Open a bash shell and install the following packages.
```bash
# These apt get commands can be combined as one
sudo apt install bison curl flex g++ libx11-dev libxml2-dev libxt-dev \
 libmotif-common libmotif-dev make python2.7-dev swig zlib1g-dev
sudo apt install llvm llvm-dev clang libclang-dev
sudo apt install libudunits2-dev
```
3.  Install Java JDK 1.8 through the ppa repository
```bash
sudo apt-add-repository ppa:webupd8team/java
sudo apt-get update
sudo apt intssall oracle-java8-installer
```

4. Install an X-windows server.  Xming works, found at https://sourceforge.net/projects/xming/?source=typ_redirect

5. Ensure hostname resolves to an address.  
```bash
# Get name of machine
hostname
# Get IP of name
hostname -i
# If hostname -i returns an error find IP address
ifconfig
# Add an entry to /etc/hosts to associate IP address to hostname "numeric.ip.address hostname"
sudo <edit_cmd> /etc/hosts
```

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

The configuration script allows the user to specify the location of many of the compilation tools and libraries that Trick uses. The more common options are listed below.  For a full list of configure options run "./configure --help".

#### C compiler

Set the CC environment variable before running configure.  The TRICK_CC environment variable will override this value.

#### C++ compiler

Set the CXX environment variable before running configure.  The TRICK_CPPC environment variable overrides this value.

#### Clang/LLVM location

--with-llvm=/path/to/llvm_root []

The clang/LLVM root directory.  This specifies the root directory of the clang/llvm toolset.  clang/LLVM is required when building Trick from source.

#### GNU Scientific Library

--witn-gsl=/path/to/gsl []

The GNU scientific library provides random number generators used by the Trick math library. It is an optional package.

#### Google Test

--with-gtest=/path/to/gtest []

The Google Test application is used in Trick unit testing. Gtest is only required for Trick developers.

#### Installation Location Prefix

--prefix=/path/to/install/to [/usr/local]

The prefix is the root directory Trick will copy to with make install.

### Compiling Trick

To compile Trick:

```
UNIX Prompt> cd ${TRICK_HOME}
UNIX Prompt> make
```

### Installing Trick

Most users use Trick in the directory it is compiled in.  This allows multiple versions of Trick to exist on the same machine.  Add ${TRICK_HOME}/bin to the $PATH environment variable for convenient access to Trick's executables.

Alternatively you may want to install Trick on your system.

```
UNIX Prompt> make install
```

The configure script will default Trick installation to /usr/local.  That can be changed using the configure script.

### Uninstalling Trick

```
UNIX Prompt> make uninstall
```

### Cleaning Trick Object Code

```
UNIX Prompt> make clean
```