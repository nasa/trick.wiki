
## Cannonball Simulation with Trick, Header Files

### Representing the Cannonball

We need to create a structured data type to represent our cannonball as is
listed below in file `cannon.h`. We will call this data structure **CANNON**, and
it will contain the cannon balls state variables, and its initial conditions.

```c
/*************************************************************************
PURPOSE: (Represent the state and initial conditions of a cannonball)
**************************************************************************/
#ifndef CANNON_H
#define CANNON_H

typedef struct {
        
        double pos0[2] ;    /* *i m Init position of cannonball */
        double vel0[2] ;    /* *i m Init velocity of cannonball */
        double acc0[2] ;    /* *i m Init acceleration of cannonball */
        
        double init_speed ; /* *i m/s Init barrel speed */
        double init_angle ; /* *i rad Angle of cannon */
        
        double pos[2] ;     /* m xy-position */
        double vel[2] ;     /* m/s xy-velocity */
        double acc[2] ;     /* m/s2 xy-acceleration  */
        
        double time;        /* s Model time */
        
        int impact ;        /* -- Has impact occured? */
        double impactTime;  /* s Time of Impact */

} CANNON ;

#ifdef __cplusplus
extern "C" {
#endif
int cannon_init(CANNON*) ;
int cannon_default_data(CANNON*) ;
#ifdef __cplusplus
}
#endif

#endif
```

**Listing 2 - `cannon.h`**

In addition to the type definition of our CANNON structure, this file has
specially formatted comments at the top of the file, and to the right of
each structure member.

A comment at the top of a file, containing the keyword :`PURPOSE:` (the colon
is part of the keyword) is call a "Trick header". The presence of a Trick
header lets Trick know that it should scan the remainder of the file to collect
and store information about the data types it contains. Trick header may may
contain additional keywords, but we will get to that later.

To the right of each structure member is a comment that (optionally) provides
the following information for the member:

1. Input/Output Specification
2. Units Specification
3. Description

These are each described in **Figure 2** and in the sections below.

![Data Member Comments](tutorial/images/DataMemberComments.png)

**Figure 2 - Data Member Comments**

#### The Input/Output (I/O) Specification

An I/O specification is an optional field that specifies allowed data flow
direction for a variable. The default, `*io` , specifies that both input and
output are allowed.

* `*i` tells Trick that the parameter will be input only.
* `*o` tells Trick that the parameter is output only.
* `*io` is the default and means the parameter may be used for input or output.
* `**` tells Trick that you do NOT want this parameter processed.

#### Unit Specification
A unit specification states the units of measure for a variable. This allows
unit conversions to be easily performed in the Trick input file processor, Trick
View, and when creating pretty plots.

If the variable you are putting a comment next to is unit-less, use "--" as a
unit. Refer to the Trick users guide for a complete list of units that Trick
understands. To see a summary of the list, issue the following command:

```bash
% trick-ICG -u
```

#### Description
The description field is extracted and used in GUI tools to describe variables.

### Creating The `cannon.h` Header File

Using your favorite text editor, create and save the file `cannon.h` from
**Listing 2**. We will assume from this point that your favorite text editor
is **vi**. So when you see **vi** following the %, just replace it
with **emacs**, **nedit**, **jot**, **wordpad**, **kate**, **bbedit**, or
whatever you like.

```bash
% cd $HOME/trick_sims/SIM_cannon_analytic/models/cannon/include
% vi cannon.h
```

Type in the contents of **Listing 2** and save.


|[Previous](TutBuildCreateWorkspace)|[TOC](TutorialHome)|[Next: Build Prototype Files](TutBuildPrototypes)|
|---|---|---|