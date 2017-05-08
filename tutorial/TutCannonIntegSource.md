## Updating the Cannonball Sim to use Numerical Integration

Rather than type everything again, we will first "tidy up" and then copy the
simulation.  When trick-CP builds a simulation, it creates a makefile, that
directs the build process. The generated makefile also contains a procedure
("target" in Make parlance) called "spotless" for removing all of the
intermediate files that were produced during the build but that are not longer
needed.

So, to tidy up, execute the following:

```bash
% cd $HOME/trick_sims/SIM_cannon_analytic
% make spotless
```

And then copy the sim directory.

```bash
% cd ..
% cp -r SIM_cannon_analytic SIM_cannon_integ
```

### Create **cannon_numeric.h.**
In this new simulation, cannon_numeric.h will replace cannon_analytic.h.
```c
/*************************************************************************
PURPOSE: ( Cannonball Numeric Model )
**************************************************************************/

#ifndef CANNON_NUMERIC_H
#define CANNON_NUMERIC_H

#include "cannon.h"

#ifdef __cplusplus
extern "C" {
#endif
int cannon_integ(CANNON*) ;
int cannon_deriv(CANNON*) ;
#ifdef __cplusplus
}
#endif
#endif
```


### Creating a Derivative Class Job for the Cannonball Sim

In the case of the cannon ball sim, we are making numerous simplifications, like
assuming that the acceleration of gravity is constant (in real life, it is not)
and ignoring aerodynamic drag. This means that our cannon ball simulation is not
as accurate as it might be, but for our purposes here, which is to teach how to
use Trick, it should be fine.

```c
/*********************************************************************
  PURPOSE: ( Trick integration )
*********************************************************************/
#include "cannon/include/cannon.h"
#include "cannon/include/cannon_proto.h"
#include <math.h>

int cannon_deriv(CANNON* C) {
    C->acc[0] = 0.0 ;
    C->acc[1] = -9.81 ;
    return(0);
}
```

```bash
% cd SIM_cannon_integ/models/cannon/src
% vi cannon_deriv.c <edit and save>
```

### Creating A Cannonball Integration Job

For our cannon ball sim, our integration job needs to:

1. Load the cannon ball state ( pos[] and vel[] ) into the integrator.
2. Load the cannon ball state derivatives ( vel[] and acc[] )into the integrator.
3. Call the integrate() function.
4. Unload the updated state from the integrator into pos[] and vel[].
5. Return the value that was returned by the integrate() call.

**IMPORTANT**:

The functions `load_state()`, `load_deriv()`, and `unload_state()` take a
variable number of parameters. When calling these functions, the last parameter
**MUST ALWAYS BE NULL**. The NULL value marks the end of the parameter list.
Forgetting the final NULL will likely cause the simulation to crash and ... It
won't be pretty.

```c
/*********************************************************************
  PURPOSE: ( Try Trick integration )
*********************************************************************/
#include <stddef.h>
#include "trick/integrator_c_intf.h"
#include "cannon/include/cannon.h"
#include "cannon/include/cannon_proto.h"

int cannon_integ(CANNON* C) {
    int ipass;

    load_state(
        &C->pos[0] ,
        &C->pos[1] ,
        &C->vel[0] ,
        &C->vel[1] ,
        NULL);

    load_deriv(
        &C->vel[0] ,
        &C->vel[1] ,
        &C->acc[0] ,
        &C->acc[1] ,
        NULL);

    ipass = integrate();

    unload_state(
        &C->pos[0] ,
        &C->pos[1] ,
        &C->vel[0] ,
        &C->vel[1] ,
        NULL );

    return(ipass);
}

```

```bash
% vi cannon_integ.c
```

### Update `cannon_proto.h` File

Because we've created two new functions, we need to add their prototypes to our
`cannon_proto.h` file.

```bash
% cd ../include
% vi cannon_proto.h
```

Delete or comment-out the prototype: `int cannon_analytic(CANNON*);`

Then, add the following two lines into `cannon_proto.h` just above `int cannon_default_data(CANNON*);`

```c
int cannon_integ(CANNON*) ;
int cannon_deriv(CANNON*) ;
```

|[Previous](TutStatePropagation)|[TOC](TutorialHome)|[Next:](TutCannonIntegSdefine)|
|---|---|---|