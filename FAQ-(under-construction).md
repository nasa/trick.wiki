##Trick Versions
* [What are the differences between Trick versions 13, 15, and 16?](#trickVersions)

##Input File
* [Can I access class protected/private variables?](#inputfilePrivate)
* [Are there faster ways to implement events?](#inputfileFasterEvents)

##Templates

* [Are there input file template limitations?](#templateLimtations)
* [How do I use inherited templates in the input file?](#templateInherit)

***
###Trick Versions
####<a name="trickVersions">What are the differences between Trick versions 13, 15, and 16?</a>
The difference between Trick 13 and 15 is Trick 13 is closed source, and Trick 15 is open source.  99% of Trick 13 matched Trick 15 with the exception of a couple of 3rd party directories we do now maintain and cannot open source.  The main difference between Trick 15 and 16 (as of 9/22/15) is the organization of files found in Trick.  We have moved many of the files in Trick to better match the directory and file naming conventions of typical Linux/Mac OSX programs.  There is very little functionality changes between 15 and 16.
  
***
###Input File
####<a name="inputfilePrivate">Can I access class protected/private variables?</a>
If the Trick memory manager and init attribute function is made a friend of a class, we are able to access protected/private variables in the input file through the memory manager.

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
####<a name="inputfileFasterEvents">Are there faster ways to implement events?</a>
Trick has a couple of alternatives to an input file events.  Each method is faster executing than a regular input processor event, but are not as flexible.

1.  [Just in Time (JIT) input file](JIT-Input-Processor).  A JIT input file is C++ code that is compiled and run during simulation execution.
2.  [Realtime Injection](Realtime-Injector).  The realtime injector stages variable assignments and executes them in bulk at the top of a software frame. 

***
###Templates
####<a name="templateLimitations">Are there input file template limitations?</a>
Trick input files understand a lot about templates, but there is a limitations when using them.  Input files cannot access a fixed array of template types directly.  There are memory manager calls accessible from the input file that may be used to to read and write arrayed templates.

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

####<a name="templateInherit">How do I use inherited templates in the input file?</a>

First, here is some documentation on how [SWIG handles templates](http://www.swig.org/Doc1.3/SWIGPlus.html#SWIGPlus_nn30).  When inheriting from a template, we need to tell SWIG about the template using the SWIG %template statement.  The %template statement gives each template/argument combination a name.  The name can be anything, it only has to be unique.  In some cases Trick will write these %template lines out for the user.  In other cases, the user will have manually write the %template statement themselves.

Here are some examples of inheriting from templates and shows where Trick will automatically write the %template statements and when the user is responsible from writing them.

Below we have some classes and templates.  Class A is a normal class type.  Class B is a template inheriting from A.  Class Ca is another template inheriting from B.  Class Cb is a normal class inheriting from B.

When instantiating template typed variables, Trick will automatically create a %template statement for the immediate type it can see.  Trick does not attempt to determine any lower level inheritance to determine if further %template statements.  So in the below example in class D Trick will write out %template statements for the top level of templates for variables my_b (B<double>)and my_ca (Ca<float>). Trick will not follow the inheritance path of my_ca and will not write out the lower level (B<float>) that Ca<float> inherits from.  Therefore we have to write out a %template statement for B<float> manually.

Additionally if we inherit from a specific template directly as is the case for class Cb, then again Trick will not automatically write out the %template statement and it is the user responsibility to write out the template statement. 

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