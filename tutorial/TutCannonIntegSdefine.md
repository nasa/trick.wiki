### Update `S_define` File

```c++
/****************************************************************
PURPOSE: (S_define Header)
LIBRARY_DEPENDENCY: ((cannon/src/cannon_integ.c)
                     (cannon/src/cannon_deriv.c)
                     (cannon/src/cannon_init.c)
                     (cannon/src/cannon_default_data.c))
****************************************************************/
#include "sim_objects/default_trick_sys.sm"
##include "cannon/include/cannon.h"
##include "cannon/include/cannon_proto.h"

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