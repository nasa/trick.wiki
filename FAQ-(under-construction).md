Inheriting from Templates and SWIG

First, here is some documentation on how [SWIG handles templates](http://www.swig.org/Doc1.3/SWIGPlus.html#SWIGPlus_nn30).  When inheriting from a template, we need to write a %template line to tell SWIG about a specific template.  In some cases Trick will write these %template lines out for the user.  In other cases, the user will have manually write the %template statement themselves.
Here are some examples of inheriting from templates and shows where Trick will automatically write the %template statements and when the user is responsible from writing them.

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

#ifdef SWIG
%template(Bfloat) B<float> ;
#endif

class D {
    public:
        // Trick sees these template variables and auto generates
        // %template(Bdouble) B< double >
        // %template(Cafloat) Ca< floaSystemMessageCache: init
        B< double > my_b;
        Ca< float > my_ca;
        Cb my_cb;
} ;
```