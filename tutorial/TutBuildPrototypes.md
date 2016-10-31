
## Cannonball Simulation with Trick, Prototype Files

### Cannon Ball Function Prototypes
For our cannon ball sim, we are also going to create a header file containing
prototypes for the C functions we need to create. A prototype is a declaration
that tells the compiler just enough information about a function so that the
compiler can generate a call to it. A prototype provides the functions name, its
argument types and its return type, but omits the body of the function body.

```c
/*************************************************************************
PURPOSE: ( Cannon Analytic Model )
**************************************************************************/
#ifndef CANNON_ANALYTIC_H
#define CANNON_ANALYTIC_H

#include "cannon.h"

#ifdef __cplusplus
extern "C" {
#endif
int cannon_default_data(CANNON*) ;
int cannon_init(CANNON*) ;
int cannon_analytic(CANNON*) ;
#ifdef __cplusplus
}
#endif

#endif
```

**Listing 3 - `cannon_analytic.h`**

```bash
% vi cannon_analytic.h
```

Type in the contents of **Listing 3** and save.

|[Previous](TutBuildHeaders)|[TOC](TutorialHome)|[Next: Cannon Default Data](TutBuildDefaultData)|
|---|---|---|