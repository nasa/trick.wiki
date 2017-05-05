
## Cannonball Simulation with Trick, Initializing the Simulation

### Trick's Three Part Initialization
The Trickless simulation performed a two-part initialization of the
simulation variables. The first part assigned default values to the simulation
parameters. The second part performed calculations necessary to initialize the
remaining simulation variables.

Trick based simulations perform a three-part initialization of simulation
variables. The first part runs "**default-data**" jobs, that is, it calls one or
more user-provided C functions, whose purpose is to set default values for the
simulation's variables. In the second initialization step, Trick executes the
simulation's Python "**input file**". In the input file, the simulation user may
specify the actual parameter values to be used. If a parameter value isn't set
in the input file, its default value is used. In the third and final
initialization step, Trick runs "**initialization**" jobs. These perform any
final initialization calculations, needed prior to running the sim.

The two functions in the listing below will serve as the default-data and
initialization jobs for our cannonball simulation. These are the functions for
which we created the prototypes in the cannon.h header file. 

We'll create the python input file in a later section.

```c
/******************************* TRICK HEADER ****************************
PURPOSE: (Set the initial data values)
*************************************************************************/

/* Model Include files */
#include <math.h>
#include "../include/cannon.h"

/* default data job */
int cannon_default_data( CANNON* C ) {

    const double PI = 3.1415926535; 

    C->acc[0] = 0.0;
    C->acc[1] = -9.81;
    C->init_angle = PI/6 ;
    C->init_speed  = 50.0 ;
    C->pos0[0] = 0.0 ;
    C->pos0[1] = 0.0 ;

    C->time = 0.0 ;

    C->impact = 0 ;
    C->impactTime = 0.0 ;

    return 0 ;
}

/* initialization job */
int cannon_init( CANNON* C) {
   
    C->vel0[0] = C->init_speed*cos(C->init_angle);
    C->vel0[1] = C->init_speed*sin(C->init_angle);

    C->vel[0] = C->vel0[0] ; 
    C->vel[1] = C->vel0[1] ; 

    C->impactTime = 0.0;
    C->impact = 0.0;

    return 0 ; 
}
```

**Listing 4 - `cannon_init.c`**

Some important things to note:

* These are just C functions. Trick will have them compiled, and linked into the simulation
executable.

* Both functions take as arguements, a pointer to the CANNON data-type, that we defined in `cannon.h`.

* Both functions return an **int**. Returning 0 indicates success. Non-zero indicates failure. 
The return values can optionally be used (by setting trick_ret in the S_define) to terminate the simulation. 

```bash
% cd $HOME/trick_sims/SIM_cannon_analytic/models/cannon/src
% vi cannon_init.c
```

Type in the contents of **Listing 4** and save.

|[Previous](TutBuildHeaders)|[TOC](TutorialHome)|[Next: Cannon Periodic](TutBuildModuleSource)|
|---|---|---|