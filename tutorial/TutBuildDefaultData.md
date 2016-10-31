
## Cannonball Simulation with Trick, Default Data

### Default Data
In the Trickless simulation, variables were declared. After declarations, the
variables were initialized. In the previous sections (3.4.2- 3.4.3), variables
were declared in a structure. In this section, default values will be assigned
to the variables. In Trick there are multiple methods for setting the default
values of variables:

* assignment statements in the input file
* default data file, or
* default data job

The method we will use here will be the **default data** job. The default data job
function is listed below. More information of default data jobs in section 3.5.5.


```c
/******************************* TRICK HEADER ****************************
PURPOSE: (Set the default data values)
*************************************************************************/

/* Model Include files */
#include "../include/cannon.h"

/* Entry Point */
int cannon_default_data( CANNON* C )
{
    const double PI = 3.1415926535;

    C->acc[0] = 0.0;
    C->acc[1] = -9.81;
    C->init_angle = PI/6 ;
    C->init_speed  = 50.0 ;
    C->pos0[0] = 0.0 ;
    C->pos0[1] = 0.0 ;

    C->time = 0.0 ;

    C->impact = No ;
    C->impactTime = 0.0 ;

    return(0) ;
}
```

**Listing 4 - `cannon_default_data.c`**

There are some interesting features to note:

* This is just a C function. Trick will use a C compiler to create an object out
of this routine. Eventually, through Trick parsing, code generation & compilation
(and a little Trick voodoo), the object will be linked into a simulation
executable. Since this is C code, you have the full power of the C language. You
may make full use of any external libraries, whether system libraries or your
own libraries.

* The CANNON structure referenced in the argument list is the typedef found
in `cannon.h`. Trick needs to know what structure the variable is associated
with so it can assign the default value to the appropriate variable.

* If a routine returns an int, which is not mandatory, Trick will use the
value of the returned integer. If the routine returns a negative value, the
simulation will terminate itself, otherwise normal operations occur.

```bash
% cd ../src
% vi cannon_default_data.c
```

Type in the contents of **Listing 4** and save.

|[Previous](TutBuildPrototypes)|[TOC](TutorialHome)|[Next: Cannon Initialization](TutBuildInitialization)|
|---|---|---|