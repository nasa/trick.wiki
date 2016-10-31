
## Cannonball Simulation with Trick, Module Source

### Cannonball Model Source - cannon_analytic.c
The data has been declared and initialized. It is time to use the data! For
instructive purposes, the most obvious route will be taken. Assume, given a time
stamp, that the position of the ball is known. In this particular case, the
position is known for each time stamp (i.e., there is an analytical solution).

```c
/*****************************************************************************
PURPOSE:    ( Analytical Cannon )
*****************************************************************************/
#include <stdio.h>
#include <math.h>
#include "../include/cannon_analytic.h"

int cannon_analytic( CANNON* C ) {

    C->acc[0] =  0.00;
    C->acc[1] = -9.81 ;
    C->vel[0] = C->vel0[0] + C->acc[0] * C->time ;
    C->vel[1] = C->vel0[1] + C->acc[1] * C->time ;
    C->pos[0] = C->pos0[0] + (C->vel0[0] + (0.5) * C->acc[0] * C->time) * C->time ;
    C->pos[1] = C->pos0[1] + (C->vel0[1] + (0.5) * C->acc[1] * C->time) * C->time ;
    if (C->pos[1] < 0.0) {
        C->impactTime = (- C->vel0[1] - sqrt( C->vel0[1] * C->vel0[1] - 2 * C->pos0[1]))/C->acc[1];
        C->pos[0] = C->impactTime * C->vel0[0];
        C->pos[1] = 0.0;
        C->vel[0] = 0.0;
        C->vel[1] = 0.0;
        if ( !C->impact ) {
            C->impact = 1;
            fprintf(stderr, "\n\nIMPACT: ModelTime = %.9f, pos = %.9f\n\n", C->impactTime, C->pos[0] ) ;
        }
    }
    /*
     * Increment time by the time delta associated with this job
     * Note that the 0.01 matches the frequency of this job
     * as specified in the S_define.
     */
    C->time += 0.01 ;
    return 0 ;
}
```

**Listing 6 - `cannon_analytic.c`**

This routine looks much like the routine found in our Trick-less simulation. It
is the piece that was surrounded by a while-loop. Underneath, Trick will
surround this job with its own while-loop. As in the case of the `cannon_init()`
routine, there is nothing particularly special about `cannon_analytic()`. It is
just another C function that will be compiled into an object. Later, with much
magic, the object will be linked into a simulation executable.

```bash
% vi cannon_analytic.c
```

Type in the contents of **Listing 6** and save.

### Cannonball Cleanup And Shutdown
We vote for skipping the shutdown routine. Save your fingers some typing!

|[Previous](TutBuildInitialization)|[TOC](TutorialHome)|[Next: Simulation Definition File](TutBuildSdefine)|
|---|---|---|