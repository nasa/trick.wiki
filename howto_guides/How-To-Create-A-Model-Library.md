| [Home](Home) → [How‐To Guides](How‐To-Guides) → Create A Model Library |
|--------------------------------------------------------------------|

# How do I create a model library to save compilation time?

Collections of models, or even one model, may be compiled into a library to use with simulations. Each model set may be organized differently, but all simulation compatible libraries follow the same concepts.

1. Create a file named S\_source.hh. The contents of S\_source.hh contains a list of header files a simulation may need input file and/or memory manager access.  Memory manager access includes the ability to data record and checkpoint variables.

2. Create a bootstrap Makefile that runs Trick's trick-ICG and convert\_swig utilities on the S\_source.hh file to create the auto generated I/O code giving Trick input file and memory manager access. The bootstrap makefile should also include a rule to create a library specific makefile. The library specific makefile will include rules to compile all of the library object code files as well as rules to compile the auto-generated code outputted by trick-ICG and convert\_swig. Here is an example of a bootstrap makefile.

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
3. Create a script to generate the makefile to compile the model source and auto-generated code as well as bundle all objects into a library.  Here are some pseudo code makefile rules.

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
    ${TRICK_CPPC) ${TRICK_CXXFLAGS} ${TRICK_SYSTEM_SWIG_CFLAGS} -c build/<path to model_home>/py_header.cpp -o $@
```

4. Create a makefile snippet to tell simulations to include your library. This snippet is usually included in the targeted simulation through the S\_overrides.mk file. Here is an example of some rules to of the snippet

```makefile
TRICK_USER_LINK_LIBS += $(LD_WHOLE_ARCHIVE) <path to my library> $(LD_NO_WHOLE_ARCHIVE)

# These rules copy the input file interface from the library to the sim.
S_main: copy_my_model_py_files
copy_my_model_py_files:
    @bin/cp <path_to_my_library>/trick/* trick
```
