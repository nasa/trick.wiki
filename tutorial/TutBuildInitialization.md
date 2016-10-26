
## Cannonball Simulation with Trick, Initialization

### Cannonball Initialization Source - cannon_init.c
Data declarations are now complete. Default values have been assigned to the
declared variables. This brings us to routines that initialize data.

```c
/*********************************************************************
PURPOSE: (Initialize the cannonball)
*********************************************************************/
#include <math.h>
#include "cannon/include/cannon.h"
#include "cannon/include/cannon_proto.h"

int cannon_init( CANNON* C) {

    C->pos0[0] = C->pos[0] ;
    C->pos0[1] = C->pos[1] ;

    C->vel[0] = C->init_speed*cos(C->init_angle);
    C->vel[1] = C->init_speed*sin(C->init_angle);
    C->vel0[0] = C->vel[0] ;
    C->vel0[1] = C->vel[1] ;

    C->acc0[0] = C->acc[0] ;
    C->acc0[1] = C->acc[1] ;

    return(0) ;
}
```

**Listing 5 - `cannon_init.c`**

```bash
% vi cannon_init.c
```
Type in the contents of **Listing 5** and save.

|[Previous](TutBuildDefaultData)|[TOC](TutorialHome)|[Next: Module Source ](TutBuildModuleSource)|
|---|---|---|