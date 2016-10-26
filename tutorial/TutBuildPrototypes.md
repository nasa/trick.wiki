
## Cannonball Simulation with Trick, Prototype Files

### Cannon Ball Function Prototypes
For our cannon ball sim, we are also going to create a header file containing
prototypes for the C functions we need to create. A prototype is a declaration
that tells the compiler just enough information about a function so that the
compiler can generate a call to it. A prototype provides the functions name, its
argument types and its return type, but omits the body of the function body.

```c
/****************************************************************
PURPOSE: (Prototypes for Cannonball job functions)
*****************************************************************/
#ifndef _cannon_proto_h_
#define _cannon_proto_h_

#include "cannon.h"

#ifdef __cplusplus
extern "C" {
#endif

int cannon_default_data(CANNON*);
int cannon_init(CANNON*) ;
int cannon_analytic(CANNON*) ;

#ifdef __cplusplus
}
#endif

#endif
```

**Listing 3 - `cannon_proto.h`**

```bash
% vi cannon_proto.h
```

Type in the contents of **Listing 3** and save.

Continue to build [Cannon Default Data](TutBuildDefaultData)

|[Previous](TutBuildHeaders)|[TOC](TutorialHome)|[Next:](TutBuildDefaultData) **Cannon Default Data** |
|---|---|---|