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

###4.3.5 Update `input.py` File

Add the following line at the top of the file:

```
dyn_integloop.getIntegrator(trick.Runge_Kutta_4, 4)
```

`dyn_integloop` is the name of your IntegLoop from the S_define.

`trick.Runge_Kutta_4` is the chosen integration algorithm.

The second argument is the number of variables that are to be integrated. There
are four variables for this simulation (pos[0], pos[1], vel[0], vel[1]).

##4.5 Running The Cannonball With Trick Integration

There is nothing different about running with Trick integration. We just need to
build the simulation and run it.

```
% cd $HOME/trick_sims/SIM_cannon_integ
% trick-CP
```

If the sim builds successfully, then run it.

```
% ./S_main*exe RUN_test/input.py &
```

Run the simulation to completion

###4.5.1 Integration Versus Analytical

Let us compare the analytical "perfect" simulation with latest version using Trick integration.

1. Start the trick data products: `% trick-dp &`.
There should be the two SIMs in the "Sims/Runs" pane of trick-dp:

    1. `SIM_cannon_analytic`, and
    2. `SIM_cannon_integ`.

2. Double click `SIM_cannon_analytic->RUN_test`
This will move `SIM_cannon_analytic/RUN_test` to the selection box.

3. Double click `SIM_cannon_integ->RUN_test`
Now the two RUNs we wish to compare will be present in the selection box.

4. Double click `SIM_cannon_analytic/DP_cannon_xy`
DP_cannon_xy will be moved into the selection box.

5. Click the Co-Plot button (collated white sheets icon) located on the
menu bar.  Voila!  The curves appear the same, but there is a slight difference.
Living with less than a billionth of a meter difference will not cause us to
lose sleep.  However, we still dont like it!  It is no fun being a sloppy
perfectionist!

## TO BE CONTINUED ...

