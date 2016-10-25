## Cannonball Simulation
Now that you are a Trick user, you can begin creating simulations. In this
tutorial, we are going to build a cannonball simulation. We will start out with
non-Trick-based simulation. Then we will build a Trick-based simulation. Then we
will make incremental improvements to our Trick-based simulation, introducing new
concepts as we go.

The commands following `%` should typed in and executed.

## Cannonball Problem Stated

![Cannon](tutorial/images/CannonInit.png)

**Figure 1 Cannonball**

Determine the trajectory and time of impact of a cannon ball that is fired from
with an initial speed and initial angle. Assume a constant acceleration of
gravity (g), and assume no aerodynamic forces.

## A Solution

For this particular problem it's possible to write down equations that
will give us the position, and velocity of the cannon ball for any time (t).
We can also write an equation that will give us the cannon ball’s time of impact.

The cannonball’s acceleration over time is constant. It's just the acceleration of gravity:

![](tutorial/images/equation_acc.png)

On earth, at sea-level, g will be approximately -9.81 meters per second squared.
In our problem this will be in the y direction, so:

![](tutorial/images/equation_init_g.png)

Since acceleration is the derivative of velocity with respect to time, the
velocity [ v(t) ] is found by simply anti-differentiating a(t). That is:

![](tutorial/images/equation_analytic_v_of_t.png)

where the initial velocity is :

![](tutorial/images/equation_init_v.png)

The position of the cannon ball [ p(t) ] is likewise found by anti-differentiating
v(t).

![](tutorial/images/equation_analytic_p_of_t.png)

Once we specify our initial conditions, we can calculate the position and
velocity of the cannon ball for any time t.

Impact is when the cannon ball hits the ground, that is when the cannonball’s
y-coordinate again reaches 0.

![](tutorial/images/equation_analytic_y_of_t_impact.png)

Solving for t (using the quadratic formula), we get the time of impact:

![](tutorial/images/equation_analytic_t_impact.png)

## A Cannonball Simulation Without Trick
Why not code this without a simulation toolkit?  Here
is some code that will simulate the cannonball.

```c
/* Cannonball without Trick */

#include <stdio.h>
#include <math.h>

int main (int argc, char * argv[]) {

    /* Declare variables used in the simulation */
    double pos[2]; double pos_orig[2] ;
    double vel[2]; double vel_orig[2] ;
    double acc[2];
    double init_angle ;
    double init_speed ;
    double time ;
    int impact;
    double impactTime;

    /* Initialize data */
    pos[0] = 0.0 ; pos[1] = 0.0 ;
    vel[0] = 0.0 ; vel[1] = 0.0 ;
    acc[0] = 0.0 ; acc[1] = -9.81 ;
    time = 0.0 ;
    init_angle = M_PI/6.0 ;
    init_speed = 50.0 ;
    impact = 0;

    /* Do initial calculations */
    pos_orig[0] = pos[0] ;
    pos_orig[1] = pos[1] ;
    vel_orig[0] = cos(init_angle)*init_speed ;
    vel_orig[1] = sin(init_angle)*init_speed ;

    /* Run simulation */
    printf("time, pos[0], pos[1], vel[0], vel[1]\n" );
    while ( !impact ) {
        vel[0] = vel_orig[0] + acc[0] * time ;
        vel[1] = vel_orig[1] + acc[1] * time ;
        pos[0] = pos_orig[0] + (vel_orig[0] + 0.5 * acc[0] * time) * time ;
        pos[1] = pos_orig[1] + (vel_orig[1] + 0.5 * acc[1] * time) * time ;
        printf("%7.2f, %10.6f, %10.6f, %10.6f, %10.6f\n", time, pos[0], pos[1], vel[0], vel[1] );
        if (pos[1] < 0.0) {
            impact = 1;
            impactTime = (- vel_orig[1] - 
                          sqrt(vel_orig[1] * vel_orig[1] - 2.0 * pos_orig[1])
                         ) / -9.81; 
            pos[0] = impactTime * vel_orig[0];
            pos[1] = 0.0;
        }
        time += 0.01 ;
    }

    /* Shutdown simulation */
        printf("Impact time=%lf position=%lf\n", impactTime, pos[0]);

    return 0;
}
```

**Listing 1 - Trickless Cannonball Code - cannon.c**

If we compile and run the program in listing 1:

```bash
% cc cannon.c -o cannon -lm
% ./cannon
```

we will see:

```
Impact time=5.096840 position=220.699644
```

Voila! A cannonball simulation.  Who needs Trick?  Since our livelihood rests
on the development of the Trick simulation package, we had better defend the need!

Actually, this simple main() program gives a glimpse of the overall architecture
of Trick.  The program could be divided into five distinct parts:

1. Declarations.
2. Data initialization.
3. Initialization routines.
4. Simulation executive.
5. Cleanup/Shutdown.

## Where The Trickless Simulation Breaks Down
There are some problems in the hand-made simulation

1. Most real-world problems do not have closed-form (analytic) solutions like our
cannon ball simulation. More complex simulation models will probably need to use
numerical integration methods to find solutions.

2. This hand-made simulation architecture will not scale well. The bigger it
gets the more brittle it will become.  As it grows in size and complexity, it
will be harder and harder to maintain.

3. In order to change our simulation parameters, like the angle of the cannon, we
 are forced to modify the program and recompile! It would be nice if it were easier
to change our simulation parameters, without requiring recompilation.

4. This simulation cannot be run in real-time. There is no notion of synchronizing
simulation-time with "wall clock" time. The sim runs as quick as it can in its
while() loop.

5. We can't easily interact with this simulation in real time.

6. There is no notion of units in the simulation.

There are more limitations with the Trickless version, but we will stop at seven
for this tutorial.

After the discussion on the shortcomings of our hand-made simulation, we might
add a few things to the list of things we want from a simulation package:

1. Data recording.
2. Notion of real-time (with an option of running as fast as it can!).
3. Scalability.
4. Modularity.
5. Plotting package.
6. Input file processor so we can change our parameters without recompiling!
7. An integration scheme for propagating states.

Continue to building a cannon ball sim with Trick, [Create the Workspace](TutBuildCreateWorkspace)

|[Previous](TutInstallingTrick)|[TOC](TutorialHome)|[Next](TutBuildCreateWorkspace) : Create the Workspace |
|---|---|---|