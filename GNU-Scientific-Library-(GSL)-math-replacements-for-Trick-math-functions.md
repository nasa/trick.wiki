Trick includes some matrix and vector math functions as well as some linear algebra routines. Many of Trick's routines are limited to 3x3 matricies.  The GNU Scientific Library includes more generic and faster implementations of these functions.  Here are some examples on how to use the GSL in cases where our provided functions are not adequate.

### dm_add: matrix addition
```c
#include <gsl/gsl_blas.h>
// sum = mat1 + mat2
// example assumes 3x3 matricies
cblas_dcopy(3*3,(double *)mat1,1,(double *)sum,1) ;
cblas_daxpy(3*3,1.0,(double *)mat2,1,(double *)sum,1) ;
```