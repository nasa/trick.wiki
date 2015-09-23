<h2>General</h2>
* [What are the differences between Trick versions 13, 15, and 16?](#trickVersions)
* [Does Trick work with MATLAB/Simulink?](#trickMatlab)
* [Does Trick work with Core Flight Software (CFS)?](#trickCFS)
* [Will Trick be ported to Windows?](#trickWindows)
* [Which versions of Java work with Trick?](#trickJava)

<h2>Simulation Building</h2>
* [Do I need internet access to build Trick? (curl command fails)](#simBuildInternet)
* [How can I exclude code from being processed by Trick?](#simBuildExclude)
* [How can I create a model library to save compilation time?](#simBuildLibrary)

<h2>Input File</h2>
* [Can I access class protected/private variables?](#inputfilePrivate)
* [Are there faster ways to implement events?](#inputfileFasterEvents)
* [Are there input file template limitations?](#templateLimtations)
* [How do I use inherited templates in the input file?](#templateInherit)

<h2>Simulation Runtime</h2>
* [TODO: My simulation is overrunning realtime, how do I determine which job is causing the overrun?](#runtimeOverrun)

<h2>Miscellaneous</h2>
* [I have a new Mac, which package manager works best with Trick, Homebrew, Fink, or Macports?](#trickMacPackageManager)

---
<h3>General</h3>
<h4><a name="trickVersions">What are the differences between Trick versions 13, 15, and 16?</a></h4>
The difference between Trick 13 and 15 is Trick 13 is closed source, and Trick 15 is open source.
99% of Trick 13 matched Trick 15 with the exception of a couple of 3rd party directories we do now
maintain and cannot open source.  The main difference between Trick 15 and 16 (as of 9/22/15) is
the organization of files found in Trick.  We have moved many of the files in Trick to better match
the directory and file naming conventions of typical Linux/Mac OS X programs.  There is very little
functionality changes between 15 and 16.

<h4><a name="trickMatlab">Does Trick work with MATLAB/Simulink?</a></h4>
Yes, Trick and MATLAB/Simulink can work together.  MathWorks has developed a package to generate
Trick friendly code from their models.  MathWorks hosts an introduction [video to interface Trick
 with MATLAB/Simulink](http://www.mathworks.com/videos/connecting-simulink-with-other-simulation-frameworks-86546.html)

<h4><a name="trickCFS">Does Trick work with Core Flight Software (CFS)</a></h4>
Yes, Trick and CFS can work together.  However, the software interfacing Trick and CFS is not
actively maintained, nor is the software available as open source software at this time.

<h4><a name="trickWindows">Will Trick be ported to Windows?</a></h4>
Not an option until Windows is POSIX compliant.  POSIX compatibility in Windows is highly unlikely.

<h4><a name="trickJava">Which versions of Java work with Trick?</a></h4>
At the time of this writing (9/22/15) we only test with Java 1.8.  Although the current java code may compile under 1.7 or older, future compatibility is not guaranteed.

---
<h3>Simulation Building</h3>

<h4><a name="simBuildInternet">Do I need internet access to build Trick? (curl command fails)</a></h4>
Trick java GUIs rely on several 3rd party java jar files.  These are normally downloaded during
the initial compilation of Trick.  If you are compiling on a machine without internet access you
may copy the directory ${TRICK\_HOME}/libexec/trick/java/lib to a machine that does have internet
access and run make on that machine.  Copy the downloaded jar files back to the machine without
internet access.

<h4><a name="simBuildExclude">How can I exclude code from being processed by Trick?</a></h4>
Trick allows you to exclude header files from Trick processing at multiple levels

By directory using TRICK\_ICG\_EXCLUDE makefile or environment variable:

```
export TRICK_ICG_EXCLUDE = dir1:dir2
```
By file using Trick header comment tag

```c++
// Classic header
/*
PURPOSE: (some code)
ICG: (No)
*/

// Doxygen style header
/*
@trick_parse(dependencies_only)
*/
```
Ignore comments throughout the header
```c++
// Classic header
/*
PURPOSE: (some code)
ICG: (NO_COMMENT)
*/

// Doxygen style header
/*
@trick_parse(attributes)
*/
```
Ignore individual classes
```c++
// Classic header
/*
PURPOSE: (some code)
ICG_EXCLUDE_CLASS: (class_name)
*/

//Doxygen style header
/*
@trick_exclude_typename(class_name)
*/
```

<h4><a name="simBuildLibrary">How can I create a model library to save compilation time?</a></h4>
Collections of models, or even one model, may be compiled into a library to use with simulations.
Each model set may be organized differently, but all simulation compatible libraries follow the
same concepts.  These instructions were written 9/22/15.

* Create a file named S\_source.hh.  The contents of S\_source.hh contains a list of header files
a simulation may need input file and/or memory manager access.  Memory manager access includes
the ability to data record and checkpoint variables.

* Create a bootstrap Makefile that runs Trick's trick-ICG and convert\_swig utilities on the
S\_source.hh file to create the auto generated I/O code giving Trick input file and memory manager
access.  The bootstrap makefile should also include a rule to create a library specific makefile.
The library specific makefile will include rules to compile all of the library object code files
as well as rules to compile the auto-generated code outputted by trick-ICG and convert\_swig.
Here is an example of a bootstrap makefile.

```makefile
ICG_EXE = ${TRICK_HOME}/bin/trick-ICG
CONVERT_SWIG = ${TRICK_HOME}/libexec/trick/convert_swig

MY_MODEL_LIB_HOME = -I${MY_MODEL_LIB}/models
TRICK_CFLAGS += ${MY_MODEL_LIB_HOME}
TRICK_CXXFLAGS += ${MY_MODEL_LIB_HOME}

all: Makefile_my_model_lib
# create_my_model_object_code_rules is a script to create the library specific makefile
Makefile_my_model_lib: ICG convert_swig
    ./create_my_model_object_code_rules
    $(MAKE) -f Makefile_my_model_lib
ICG:
    $(ICG_EXE) ${TRICK_CXXFLAGS} S_source.hh
convert_swig: ICG
    ${TRICK_HOME}/libexec/trick/make_makefile_swig
clean:
    rm -rf build trick Makefile_my_model_lib
```
* A script to generate the makefile to compile the model source and auto-generated code as well
as bundle all objects into a library.  Here are some pseudo code makefile rules.

```makefile
# Some possible patterns to build library objects.  These lines will not work generically
objs/model_object0.o : model_src_file.cpp
    ${TRICK_CPPC) ${TRICK_CXXFLAGS) -I${<D} -I${<D}/../include -c $< -o $@
# For auto generated attribute code
objs/attr_object0.o : build/<path to model_home>/io_header.cpp
    ${TRICK_CPPC) ${TRICK_CXXFLAGS) -c $< -o $@
# For SWIG auto generated code
objs/swig_object0.o : build/<path to model_home>/header.i
    ${SWIG} ${TRICK_INCLUDE} ${TRICK_DEFINES} ${TRICK_VERSIONS} -c++ -python -includeall -ignoremissing -w201,362,389,451 -outdir ${PWD}/trick -o build/<path to model_home>/header.i
    ${TRICK_CPPC) ${TRICK_CXXFLAGS} ${SWIG_CFLAGS} -c build/<path to model_home>/py_header.cpp -o $@
```

* Create a makefile snippet to tell simulations to include your library.  This snippet is
usually included in the targeted simulation through the S\_overrides.mk file.  Here is an
example of some rules to of the snippet

```makefile
TRICK_USER_LINK_LIBS += $(LD_WHOLE_ARCHIVE) <path to my library> $(LD_NO_WHOLE_ARCHIVE)

# These rules copy the input file interface from the library to the sim.
S_main: copy_my_model_py_files
copy_my_model_py_files:
    @bin/cp <path_to_my_library>/trick/* trick
```

---
<h3>Input File</h3>
<h4><a name="inputfilePrivate">Can I access class protected/private variables?</a></h4>
If the Trick memory manager and init attribute function is made a friend of a class, we are able
to access protected/private variables in the input file through the memory manager.

```c++
class A {
  // This class triggers Trick to process protected/private variables
  friend class InputProcessor ;
  // This friend function follows this naming convention "void init_attr ## <class_name>()"
  friend void init_attrA() ;
  private:
    int ii ;
} ;
```

Input File statements
```python
# Direct access will fail
my_sim_object.a.ii = 1  #fails
var = my_sim_object.a.ii  #fails

# Use the var_set and var_get commands to access protected/private variables
trick.var_set("my_sim_object.a.ii", 1)
var = trick.var_get("my_sim_object.a.ii")
```
<h4><a name="inputfileFasterEvents">Are there faster ways to implement events?</a></h4>
Trick has a couple of alternatives to an input file events.  Each method is faster executing than
a regular input processor event, but are not as flexible.

1.  [Just in Time (JIT) input file](JIT-Input-Processor).  A JIT input file is C++ code that is
compiled and run during simulation execution.
2.  [Realtime Injection](Realtime-Injector).  The realtime injector stages variable assignments
and executes them in bulk at the top of a software frame.

<h4><a name="templateLimitations">Are there input file template limitations?</a></h4>
Trick input files understand a lot about templates, but there is a limitations when using them.
Input files cannot access a fixed array of template types directly.  There are memory manager
calls accessible from the input file that may be used to to read and write arrayed templates.

```c++
template < typename T > class A {
  public:
    T t;
} ;

class B {
  public:
    A<double> a[4] ;
} ;
```
Here is an input file accessing the template type

```python
# direct access to arrayed template class will fail
my_sim_object.b.a[1].t = 1  # fails
var = my_sim_object.b.a[1].t = 2 # fails

# use these memory manager calls instead
trick.var_set("my_sim_object.b.a[1].t", 1)
var = trick.var_get("my_sim_object.b.a[1].t")
```

<h4><a name="templateInherit">How do I use inherited templates in the input file?</a></h4>

First, here is some documentation on how [SWIG handles templates](http://www.swig.org/Doc1.3/SWIGPlus.html#SWIGPlus_nn30).
When inheriting from a template, we need to tell SWIG about the template using the SWIG %template
statement.  The %template statement gives each template/argument combination a name.  The name can
be anything, it only has to be unique.  In some cases Trick will write these %template lines out
for the user.  In other cases, the user will have manually write the %template statement themselves.

Here are some examples of inheriting from templates and shows where Trick will automatically write
the %template statements and when the user is responsible from writing them.

Below we have some classes and templates.  Class A is a normal class type.  Class B is a template
inheriting from A.  Class Ca is another template inheriting from B.  Class Cb is a normal class
inheriting from B.

When instantiating template typed variables, Trick will automatically create a %template statement
for the immediate type it can see.  Trick does not attempt to determine any lower level inheritance
to determine if further %template statements.  So in the below example in class D Trick will write
out %template statements for the top level of templates for variables my\_b (B<double>)and my\_ca
(Ca<float>). Trick will not follow the inheritance path of my\_ca and will not write out the lower
level (B<float>) that Ca<float> inherits from.  Therefore we have to write out a %template statement
for B<float> manually.

Additionally if we inherit from a specific template directly as is the case for class Cb, then again
Trick will not automatically write out the %template statement and it is the user responsibility
to write out the template statement.

```c++
class A {
    public:
        A(): a(2) {}
        int run_A() {
            return 0 ;
        }
        int a ;
} ;

template < typename T > class B : public A {
    public:
        B() : b(3) {}
        T run_B() {
            return b ;
        }
        T b ;
} ;

template < typename U > class Ca : public B<U> {
    public:
        Ca() : ca(4) {}
        U run_Ca() {
            return ca ;
        }
        U ca ;
} ;

// Trick does not currently write out the %template statement for specifically inherited template
#ifdef SWIG
%template(Bshort) B<short> ;
#endif

class Cb : public B<short> {
    public:
        Cb() : cb(5) {}
        double run_Cb() {
            return cb ;
        }
        double cb ;
} ;

// Trick does not create %template statements for lower level inherited classes.  B<float>
// is created by Cb<float>
#ifdef SWIG
%template(Bfloat) B<float> ;
#endif

class D {
    public:
        // Trick sees these template variables and auto generates
        // %template(Bdouble) B< double >
        // %template(Cafloat) Ca< float >
        B< double > my_b;
        Ca< float > my_ca;
        Cb my_cb;
} ;
```

---
<h3>Miscellaneous</h3>

<h4><a name="trickMacPackageManager">I have a new Mac, which package manager works best with Trick,
Homebrew, Fink, or Macports?</a></h4>
Homebrew.

