### Update the `S_define` File

Next, our S_define file needs to be updated.

#### Update LIBRARY DEPENDENCIES
In the `LIBRARY_DEPENDENCY` section, replace:
`(cannon/src/cannon_analytic.c)`
with `(cannon/src/cannon_integ.c)` and `(cannon/src/cannon_deriv.c)`.

#### Update ##include Header File

Replace:

```c++
##include "cannon/include/cannon_analytic.h"
```

with:

```c++
##include "cannon/include/cannon_numeric.h"
```

#### Update Scheduled Jobs

Replace:

```c++
(0.01, "scheduled") cannon_analytic( &cannon ) ;
```

with:

```c++
   ("derivative") cannon_deriv( &cannon) ;
   ("integration") trick_ret= cannon_integ( & cannon);
```

#### Add Integration Scheduler
Finally, to the bottom of the S_define file, add:

```c++
IntegLoop dyn_integloop (0.01) dyn ;
```

The updated S_define is:

```c++
/****************************************************************
PURPOSE: (S_define File for SIM_cannon_numeric.)
LIBRARY_DEPENDENCY: ((cannon/src/cannon_init.c)
                     (cannon/src/cannon_integ.c)
                     (cannon/src/cannon_deriv.c))
****************************************************************/
#include "sim_objects/default_trick_sys.sm"
##include "cannon/include/cannon_numeric.h"

class CannonSimObject : public Trick::SimObject {
    public:
    CANNON cannon ;
    CannonSimObject() {
        ("initialization") cannon_init( &cannon ) ;
        ("default_data") cannon_default_data( &cannon ) ;
        ("derivative") cannon_deriv( &cannon) ;
        ("integration") trick_ret= cannon_integ( & cannon);
    }
};

CannonSimObject dyn ;
IntegLoop dyn_integloop (0.01) dyn ;
```

|[Previous](TutCannonIntegSource)|[TOC](TutorialHome)|[Next:](TutCannonIntegInputFile)|
|---|---|---|